# Agents and automation

How to run a headless client (a bot, a strategy loop or an LLM agent) against Acta. The protocol is
the same one the web app uses; this page covers what changes when nobody watches the session.
Examples use the TypeScript SDK (`@acta-markets/ts-sdk` 0.13.0 or later).

## MCP server

An LLM agent can also trade through Acta's MCP server, [`@acta-markets/mcp`](https://www.npmjs.com/package/@acta-markets/mcp)
0.6.1. It runs on your machine over stdio. On its first call it makes its own devnet wallet in
`~/.acta-mcp`, so setup needs no key.

```bash
claude mcp add --scope user acta -- npx -y @acta-markets/mcp@0.6.1
```

A read-only server, which holds no key and cannot trade, is at `https://devnet.acta.markets/mcp`
(Streamable HTTP). The agent skill that uses the server is in
[acta-markets/agent-skills](https://github.com/acta-markets/agent-skills).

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

The same key signs the auth challenge and the sponsored transactions. Thus the key controls the
funds of the wallet. Use a dedicated wallet. Put in it only the funds that the agent can trade. On
devnet, the venue funds a new wallet with SOL, USDC-Dev and test assets at its first sign-in. The
venue adds funds again later when a balance is low. See [Sandbox](../reference/sandbox.md).

The SDK does these steps on its own: it reconnects, authenticates again, subscribes again and reads
open RFQs and positions again. To authenticate, it tries resume first, and a fresh signature after
`session_expired`. The agent does not do any of these steps.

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

The fee follows the rule of the program. A single option pays the smaller of `premium_bps` of the
price and `volume_bps` of the strike. A cash package or collar pays the volume fee. An indicative is
the median of maker answers. For a written option it is net of the fee. For a bought option it is
gross. An indicative is not a firm quote. With a real quote, pass `QuoteReceived.price`, which is the signed gross price. Indicatives exist
for covered calls and cash-secured puts only.

## One trade

`ws.tradeRfq` runs one taker trade from the RFQ to the end of the order. It chooses the quote,
accepts it, verifies the served transaction and submits once. It uses `createRfqOnce` and `submitOrderOnce` below, so a lost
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

- `createRfqOnce` resolves with the `RfqCreated` message. Use `created.rfq_id`. If a reply is lost,
  it sends the request again with the same `request_id`, while the RFQ can still be open. The server
  answers a repeat with the RFQ that it already created, never with a second RFQ. If that RFQ ended,
  its `RfqUpdate` `closed` follows.
- `submitOrderOnce` never sends one order twice. After a timeout, a disconnect or
  `delivery: "unknown"`, it does a `GetOrderStatus` lookup. Every later call for that order only
  does the lookup.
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

- `price` is gross. `net_price` is your side after the protocol fee. The receiver gets the gross
  minus the fee. The payer pays the gross, or the fee if the fee is larger.
- A cash-secured put is sized in underlying atoms, not in quote. Convert a quote budget with
  `quoteAmountToQuantity`, then snap it to the size rule.
- Amounts are decimal strings on the wire and in the SDK types. Do money math in `bigint`
  (`BigInt(price)`) or with the SDK helpers (`totalPremiumQuoteAtoms`, `previewFill`), never
  in `Number`.

## Pace

- HTTP replies carry `X-RateLimit-Limit`, `X-RateLimit-Remaining` and, on `429`, `Retry-After`.
- `Welcome.rate_limits` lists the WebSocket budgets of the connection. The TS client paces its own
  messages by these budgets. A message over budget waits. The server does not reject it, and the
  socket does not close. All connections of a wallet share the wallet budget. Thus, keep one
  connection for each wallet.
- Positions and RFQs arrive as events; do not poll them in a loop. Re-read on reconnect, which the SDK
  already does.
