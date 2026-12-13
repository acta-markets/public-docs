# Agents and automation

How to run a headless client (a bot, a strategy loop or an LLM agent) against Acta. The protocol is
the same one the web app uses; this page covers what changes when nobody watches the session.
Examples use the TypeScript SDK (`@acta-markets/ts-sdk` 0.12.0 or later).

## Headless keypair

A taker needs only a Solana keypair: no registration and no on-chain setup. Load it from a file the
agent's process can read and nothing else can:

```typescript
import { readFileSync } from "node:fs";
import { KeypairAuthProvider } from "@acta-markets/ts-sdk";
import { ActaWsClient, SHAPES_ALL } from "@acta-markets/ts-sdk/ws";

const auth = await KeypairAuthProvider.fromJson(readFileSync(process.env.ACTA_KEYPAIR!, "utf8"));
const ws = new ActaWsClient({
  url: "wss://devnet-api.acta.markets",
  role: "taker",
  onDisconnect: "keep_quotes",
  shapes: SHAPES_ALL,
  clientName: "my-agent",
  clientVersion: "0.1.0",
  autoReconnect: true,
});
ws.connectAndAuthenticate(auth);
await ws.waitForAuthenticated(30_000);
```

The same key signs the auth challenge and the sponsored transactions, so it controls the wallet's
funds. Use a dedicated wallet funded only with what the agent may trade. On devnet the venue funds a
new wallet with SOL, USDC-Dev and test assets at its first sign-in, and tops it up later when a
balance is low; see [Sandbox](../reference/sandbox.md).

The SDK reconnects, authenticates again (resume first, a fresh signature after `session_expired`),
resubscribes and re-reads open RFQs and positions on its own. The agent does not handle any of that.

## Price before you ask

Creating an RFQ broadcasts it to makers. To learn a price without that, read indicatives and price
the fill locally:

```typescript
import { cashSecuredPut, describe, grossFromIndicative1e9, previewFill } from "@acta-markets/ts-sdk/ws";

const terms = cashSecuredPut(136_000_000_000n); // write a put: put 136 -1, physical
const fees = quoteToken.protocol_fees; // /tokens or GetTokens, per quote token
// A written option's indicative is net of the fee; the price is the gross, negative: you receive it.
const gross = grossFromIndicative1e9(BigInt(strikePrice), terms, fees); // a strike's `price`, when it is not null
const preview = previewFill({
  terms,
  price: (-gross).toString(),
  quantity: 1_000_000_000n,
  fees,
  underlyingDecimals: 9,
  quoteDecimals: 6,
});
// preview.premium.{grossAtoms, feeAtoms, netAtoms}, preview.collateral.{asset, atoms}
const view = describe(terms, -gross); // view.maxProfit, view.maxLoss, view.breakevens, view.pnl(S)
```

The fee follows the program's rule: a single option pays the smaller of `premium_bps` of the price and
`volume_bps` of the strike; a cash package or collar pays the volume fee. An indicative is the median
of maker answers, net of the fee for a written option and gross for a bought one; it is not a firm
quote. With a real quote, pass `QuoteReceived.price`, which is the signed gross price. Indicatives exist
for covered calls and cash-secured puts only.

## One trade

`ws.tradeRfq` runs one taker trade from RFQ to the order's end: quote choice, accept, verification of
the served transaction, one submit. It uses `createRfqOnce` and `submitOrderOnce` below, so a lost
reply never sends a command twice. Arguments are in the
[web client guide](web-client-ts-sdk.md#11-one-trade-in-one-call).

```typescript
const outcome = await ws.tradeRfq(args);
switch (outcome.type) {
  case "filled":     // outcome.position_pda
    break;
  case "not_traded": // outcome.reason.type; nothing executed
    break;
  case "unknown": {  // submitted, no final OrderUpdate; never trade it again
    const resolved = await ws.reconcileTrade(outcome);
    break;           // filled, still unknown, or not_traded { expired }
  }
}
```

Call `reconcileTrade` again later while it returns `unknown`. It asks `GetOrderStatus`: `confirmed`
gives `filled`, `expired` gives `not_traded { expired }`, `pending` and `unknown` keep it `unknown`.
`not_traded { order_failed }` is `OrderUpdate` `failed`: the transaction cannot land.

## Submit, then reconcile

Two commands can take effect without the agent seeing the reply: `RfqRequest` and
`SubmitSignedSponsoredTx`. Resending either one blindly can open a second RFQ or try to fill an order
twice. The SDK owns both:

```typescript
const created = await ws.createRfqOnce({
  market_pda: market, terms, quantity, timeout_seconds: 30,
});

const outcome = await ws.submitOrderOnce({ orderIdHex, txBase64: signedTx });
switch (outcome.type) {
  case "accepted":   // queued; follow its orderUpdate (submitted, confirmed or failed)
    break;
  case "rejected":   // this attempt was not forwarded; act on outcome.action
    break;
  case "reconciled": // the reply was lost, so the SDK looked the order up
    // outcome.state.type: pending | confirmed | expired | unknown. unknown is not proof of non-execution.
    break;
}
```

- `createRfqOnce` resolves with the `RfqCreated` message; use `created.rfq_id`. It resends a lost reply
  with the same `request_id` while the RFQ could still be open, and the server answers a repeat with the
  RFQ it already created (followed by its `RfqUpdate` `closed` if it ended), never a second RFQ.
- `submitOrderOnce` never sends one order twice. A timeout, a disconnect or `delivery: "unknown"` turns
  into a `GetOrderStatus` lookup, and every later call for that order only looks it up.
- Neither an `orderUpdate` `failed` nor an `expired` or `unknown` status authorizes signing the order again.
  `failed` and `expired` prove it did not execute; pick another quote or open a new RFQ.
- The SDK keeps this record in memory. After a process restart, read `GetMyActiveRfqs` and
  `GetOrderStatus` before submitting anything.

## Errors

Every error maps to one action: `retry`, `reauthenticate`, `refresh`, `reconcile`, `fix_request` or
`stop`. Branch on the action, never on `message` or `reason` text:

```typescript
import { ActaWsRequestError } from "@acta-markets/ts-sdk/ws";

try {
  await ws.acceptQuote(rfqId, maker, orderIdHex);
} catch (err) {
  if (!(err instanceof ActaWsRequestError)) throw err;
  switch (err.action) {
    case "retry": /* back off, send the same request */ break;
    case "refresh": /* fetch fresh quotes or state, build a new request */ break;
    case "reconcile": /* look the command up before anything else */ break;
    case "fix_request": /* the request is invalid; change it */ break;
    case "stop": /* market, venue or account state must change first */ break;
    case "reauthenticate": /* the SDK re-authenticates; resend after it does */ break;
  }
}
```

The action of every code is in the [WS error catalog](../reference/ws-common.md#ws-error-codes) and
the [ServerError catalog](../reference/ws-common.md#servererror-catalog). `errorAction(error, "not_applicable")`
gives the same answer for an `Error` frame.

## Units

Most agent bugs here are unit bugs.

| Value | Unit |
|---|---|
| `quantity`, `size_rule` | Underlying atoms, for every package |
| leg `strike`, `price`, `net_price`, indicatives, `underlying_price` | Quote per whole underlying, scaled by 1e9; `price` and `net_price` are signed, positive when you pay |
| `collateral`, premium totals | Atoms of the collateral mint: underlying for a covered call, quote otherwise |
| `protocol_fees` | Basis points, per quote token |

- `price` is gross. `net_price` is your side after the protocol fee: the receiver gets the gross
  less the fee, the payer pays the gross or the fee when that is larger.
- A cash-secured put is sized in underlying atoms, not in quote. Convert a quote budget with
  `quoteAmountToQuantity`, then snap it to the size rule.
- Amounts are decimal strings on the wire and in the SDK types. Do money math in `bigint`
  (`BigInt(price)`) or with the SDK helpers (`totalPremiumQuoteAtoms`, `previewFill`), never
  in `Number`.

## Pace

- HTTP replies carry `X-RateLimit-Limit`, `X-RateLimit-Remaining` and, on `429`, `Retry-After`.
- `Welcome.rate_limits` lists the WebSocket budgets of the connection. The TS client paces its own
  messages by them: a message over budget waits instead of being rejected or closing the socket.
  The wallet budget is shared by all of a wallet's connections, so keep one connection per wallet.
- Positions and RFQs arrive as events; do not poll them in a loop. Re-read on reconnect, which the SDK
  already does.
