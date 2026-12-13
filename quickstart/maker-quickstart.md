# Acta Maker Quickstart

This page shows the JSON-layer path for a maker connection: auth, subscribe, quote, handle fills, reconnect. For a Rust integration, start with [`maker-rust-sdk.md`](maker-rust-sdk.md). TypeScript makers use `ActaWsClient` with `role: "maker"` and `signQuoteFromRfq` from `@acta-markets/ts-sdk/ws`. Payload examples are in [`maker-wire-examples.md`](maker-wire-examples.md). Onboarding is in [`../reference/sandbox.md`](../reference/sandbox.md). Units and envelopes are in [`../reference/ws-common.md`](../reference/ws-common.md). The message catalogue is in [`../reference/maker-api.md`](../reference/maker-api.md).

The wire is closed. Every frame contains every field. A value that can be absent is a nullable field. A shape that depends on state is a tagged union. The server and your decoder reject unknown message types, error codes, enum values and missing fields.

---

## Connection and authentication

The first message from the client is `Hello`. All four fields are required.

```json
{
  "type": "Hello",
  "data": {
    "protocol_version": "1.0.0",
    "on_disconnect": "cancel_quotes",
    "client_name": "maker-bot",
    "client_version": "0.1.0"
  }
}
```

- `protocol_version` must equal the server's version, `1.0.0`. There is no version range. Any other value gets an `Error` with `Generic` code `unsupported_protocol_version`, then a close with code `4006`.
- `on_disconnect` sets what happens to this connection's quotes when it ends. With `cancel_quotes`, the engine cancels the session's active and retained non-winning quotes. With `keep_quotes`, resting quotes stay live while the maker is offline. Selected and executing orders survive both.
- There is no feature negotiation. Every order ends with exactly one terminal event.

The server sends `Welcome`, then `AuthRequest` with a challenge string. `server_now_at_ms` in `Welcome` is for clock sync. To authenticate:

1. Validate the full [canonical auth challenge](../reference/ws-common.md#what-to-sign). Do this before you call your signer.
2. Sign the original UTF-8 bytes of the challenge with the `quote_signing` key.
3. Encode the signature in base58.
4. Send `AuthChallenge`:

```json
{
  "type": "AuthChallenge",
  "data": {
    "challenge": "Acta RFQ Authentication\n\nSign this message to authenticate your wallet.\n\nNonce: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\nIssued At: 2024-03-09T12:00:00Z\n",
    "signature": "5V994XKESUifbX9zQ5ydLfse5Mkghbnb9E1yPgwmmbq3UNj4rfunARGjRD2Qyxbhjt8CfKD3UesBhJ7PWuMqVovG",
    "pubkey": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP"
  }
}
```

`pubkey` is the `maker_owner` wallet registered on-chain, not the `quote_signing` key. The server looks up the registered signing key from `maker_owner` and verifies against it. Auth must finish in 15 seconds or less after the challenge. With the default limit, the server accepts three failed attempts. On the fourth failed attempt, the server closes the connection.

## Subscription

A resumed maker auth session restores server-side routing and mint scope. After a fresh auth, you must set up the subscriptions again. In both cases, `Subscribe` replaces the product selection and both mint lists. Send `Subscribe` after every connect.

```json
{
  "type": "Subscribe",
  "data": {
    "request_id": "a1b2c3d4-e5f6-4890-abcd-ef1234567890",
    "shapes": {
      "physical_single": true,
      "collar": false,
      "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
    },
    "channels": [
      "rfqs",
      "chain_events"
    ],
    "underlying_mints": { "type": "all" },
    "quote_mints": { "type": "all" }
  }
}
```

All fields are required. `request_id` is a UUID that the server echoes in its `Reply` `subscribed`.

- `shapes` is what you quote: `physical_single`, `collar`, and cash packages of `cash.min_legs` to `cash.max_legs` legs. In a cash package, every `|ratio|` is at most `cash.max_ratio`. For no cash, `cash` is `{ "type": "none" }`. Otherwise `1 <= min_legs <= max_legs <= 4` and `1 <= max_ratio <= 4`. RFQ fan-out follows `shapes`.
- `underlying_mints`, `quote_mints`: `{ "type": "all" }` follows every mint, `{ "type": "only", "mints": [...] }` only those; `only` with no mints follows none.
- Channels are additive across `Subscribe` calls. `shapes` and mints are replaced.

`AddMints`, `RemoveMints`, `AddChannels`, and `RemoveChannels` change subscriptions one step at a time. `AddMints` and `RemoveMints` take both mint lists. `AddMints` adds to an `only` scope (an `all` scope already follows every mint). `RemoveMints` removes from an `only` scope. If you remove a mint from an `all` scope, the server refuses with `mint_not_in_scope`. If you remove the last mint, `only` has no mints. `[]` changes nothing for that list. Each mutation returns `SubscriptionUpdated` with the current channels and both mint lists.

## Packages

Every RFQ, quote, position and trade carries `terms`: a `settlement` (`cash` or `physical`) and one to four legs `{ kind, strike, ratio }`.

- In an RFQ and a quote, `terms` is the package the **taker** gets. A positive `ratio` means the taker is long the leg. For example, a taker who writes a covered call sends `call K -1` physical. A taker who buys a call spread sends `call K1 +1, call K2 -1` cash.
- `physical` is one leg with ratio `±1`, or a collar: `put K1` and `call K2` with opposite ratios `±1`. `cash` is one to four legs whose call ratios sum to zero.
- Strikes are 1e9-scaled. Every leg strike is a multiple of the underlying mint's `strike_tick` from `GetTokens`.
- Every package trades in the one market of its pair and expiry. A market's `shapes` lists what its pair allows.
- You can write for a taker who holds: a bought option, the call side of a collar, or a debit package. Then the collateral of your side locks from Maker PDA custody. Vaults with `SIGN_WRITER_QUOTES` quote the same packages.
- Cash packages settle in cash from `open` to `settled`. They have no funded state and no liquidation.

Details: [Packages and terms](../reference/maker-api.md#packages-and-terms).

## Quoting

Units: `rfq.quantity` (and `size_rule`, the `filled` `quantity`) is in underlying atoms. Strikes and `price` are 1e9-scaled per underlying token, independent of decimals. `RfqBroadcast` does not contain decimals. Read `underlying_decimals` and `quote_decimals` from `GetMarketDescriptors`, or each mint's `decimals` from `GetTokens`. Cache them by `market_descriptor.market_pda`. The SDKs keep that cache for you: Rust `client.bind_rfq(rfq).await`, TS `ActaWsClient.signQuoteFromRfq`. The gross premium (before protocol fees) in quote atoms is `floor(price * quantity * 10^quote_decimals / (1e9 * 10^underlying_decimals))`. This is the rounding of the contract.

At startup, read `min_quote_validity_seconds` from `GET /api/v1/venue`. Do not hardcode it. Check your preimage builder against the [test vectors](../reference/maker-api.md#test-vectors).

When you receive `RfqBroadcast`, do these steps:

1. Verify the [market PDA and terms](../reference/maker-api.md#quote-flow) against your configured Acta program. The program ID is the same on devnet and mainnet. `GET /api/v1/venue` returns it as `program_id`.
2. Choose the terms to quote:
   - A single physical option: `order_options` is `{ "type": "ladder", "strikes" }`. Quote `rfq.terms`, or the same kind and side at any of `strikes`. `strikes[0]` is the requested strike.
   - Every other package: `order_options` is `{ "type": "exact" }`. Quote exactly `rfq.terms`.
3. Set `price` to Σ ratio × leg price plus your edge. `price` is per package unit. Its sign is from the side of the taker. If it is positive, the taker pays you. If it is negative, you pay the taker. Do not flip the sign for the side.
4. Set `valid_until` so that `now + min_quote_validity_seconds <= valid_until <= market_descriptor.expiry_ts`.
5. Make sure that `valid_until − settlement_buffer_seconds` is after now. That time is the selection cutoff. A selected quote binds you until `valid_until` ([Quote validity window](../reference/maker-api.md#quote-validity-window)).
6. Build the [order preimage](../reference/maker-api.md#order-id-preimage): 182 bytes for a single physical option, 224 bytes for a cash package or collar. Set its `chain_id` to the constant `0`. The market descriptor has no chain ID. Set its `maker` field to the `maker_owner` pubkey.
7. Hash the preimage to get `order_id`.
8. Sign the 32-byte hash with the `quote_signing` key.
9. Send `Quote`:

```json
{
  "type": "Quote",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "terms": {
      "settlement": "physical",
      "legs": [
        {
          "kind": "call",
          "strike": "160000000000",
          "ratio": -1
        }
      ]
    },
    "price": "-5000000000",
    "valid_until": 1710000120,
    "nonce": "42",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
  }
}
```

A cash package quote repeats the RFQ's `terms` exactly:

```json
{
  "type": "Quote",
  "data": {
    "rfq_id": "00000000-0000-0000-0000-000000000001",
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "call",
          "strike": "100000000000",
          "ratio": -1
        },
        {
          "kind": "call",
          "strike": "120000000000",
          "ratio": 1
        }
      ]
    },
    "price": "-5000000000",
    "valid_until": 1799999900,
    "nonce": "999",
    "order_id": "0101010101010101010101010101010101010101010101010101010101010101",
    "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
  }
}
```

The sign of `price` names the payer. The program opens a cash package only when the payer pays less than the most that it can gain. The program opens a single option only at a nonzero price. The sign of that price must match the side of the taker. Otherwise the program rejects the quote with `package_premium_invalid`. Example: the 100/120 call spread above with 1 SOL (`quantity` 1000000000, 9 and 6 decimals). You lock 20000000 quote atoms, and the gross premium is 5000000.

A single option pays `min(premium fee, volume fee)`; a cash package or collar pays the volume fee. Each quote token publishes its fees as `protocol_fees` (`premium_bps`, `volume_bps`) on `GET /api/v1/tokens`. The formulas are under [Collateral, fees and settlement](../reference/maker-api.md#collateral-fees-and-settlement). What a fill paid or received, fee included, is `premium_atoms` on its position row.

If an RFQ permits several strikes, send one quote for each strike. When you quote several strikes or RFQs, prefer `BatchQuotes`. It sends one frame instead of one message per quote. Each quote still gets its own `QuoteUpdate`. Each quote must have its own `order_id` and `nonce`. A new quote on the same `(rfq_id, terms)` replaces the earlier quote for that pair. The earlier order ends with `cancelled` `replaced`.

To change the price of a quote, use `ReplaceQuote`. The swap is atomic and takes one round-trip. If you send `CancelQuote` and then `Quote`, the book has a gap during the cancel. You also use one more round-trip.

`is_taker_buy` in the order-id preimage is `1` when the taker holds the position on chain. The SDKs derive it from `terms` and the signed `price`. They also derive the legs of the holder and the payer. A preimage that you build by hand must do the same. See [Order id preimage](../reference/maker-api.md#order-id-preimage).

### With the TypeScript SDK

`ActaWsClient` (`role: "maker"`) checks the market binding, derives the preimage and signs. `signQuoteFromRfq` gets the decimals of the mints from the client cache of `Tokens` and `MarketDescriptors` replies. For an unknown mint, it reads `GetTokens` once. It refuses a mint that the server does not list:

```typescript
ws.on("rfqBroadcast", async (rfq) => {
  try {
    const quote = await ws.signQuoteFromRfq({
      rfq, terms: rfq.terms, price: "-1000000000", validUntil, nonce, makerOwner, makerSigner,
      // decimals: { underlying: 9, quote: 6 }, only to override the cache
    });
    ws.submitQuote(quote);
  } catch (err) {
    // zero-atom premium, validUntil after expiry, unknown mint: skip this RFQ
  }
});

await ws.cancelQuote(rfqId);                   // resolves on Reply accepted
await ws.cancelAllQuotes({ type: "all" });     // before closing
```

`cancelQuote` and `cancelAllQuotes` return promises that the `Reply` settles. They skip the rate pacer of the client. They go out before quotes that wait for the rate limit. The client drops the waiting quotes that a cancel covers, and emits them as `notSent`. A cancel rejects with `QuoteLocked` only when your own quote won the RFQ.

A `rejected` quote carries `reason` and a `message`. Fix the cause before you retry. If you send the same payload, it fails again. Two reasons are not about the payload:

- `rate_limited`: the connection's `liquidity_provider` bucket is empty. Back off, then sign again with a fresh nonce.
- `trading_paused`: the venue is paused. Wait until it resumes.

## Lifecycle events

Every change to one of your quotes is one `QuoteUpdate` keyed by `order_id`.

| `QuoteUpdate` `state` | Description |
|---|---|
| `live` | Accepted, and again on every rank change (`is_best`, `best_price`). Resending the same signed quote while it is live returns `live` again. |
| `selected` | Quote locked; awaiting the taker signature. |
| `filled` | Terminal. Position opened on-chain. Carries `market_pda`, `terms`, the signed `price`, `position_pda` and `transaction_signature`. It has no fee or net-premium field. |
| `refresh_requested` | Terminal. The settlement-buffer cutoff is near: quote again with a fresh order and `valid_until ≥ min_valid_until` to stay in the RFQ. |
| `rejected` | This submission was refused; see `reason` (`duplicate_order_id` for an `order_id` the server already knows). Terminal only if you have not seen the order `live` or `selected`. |
| `expired` | Terminal. The selection cutoff `valid_until − settlement_buffer_seconds` passed ([Quote validity window](../reference/maker-api.md#quote-validity-window)). |
| `released` | Terminal. Selected, but the trade did not happen; the RFQ reopens with `RfqUpdate` `available`. |
| `lost` | Terminal. The RFQ closed without filling this quote. |

Every order ends exactly once, with a terminal `QuoteUpdate`. Every cancel ends the order with `cancelled`: your own cancel (`requested`), a replace (`replaced`) or a server cancel (`risk_check`, `maker_disconnected`). `RfqUpdate` (`locked`, `available`, `closed`) tracks the RFQ itself and never ends an order. Ignore a `rejected` for an order that you already saw `live` or `selected`. That order keeps its state.

To process `rfq_version`:

1. Keep the highest `rfq_version` that you saw for each RFQ. The version increases on every change to the RFQ's book.
2. Drop a message only if its version is lower.
3. Apply a message with an equal version. One change can send several messages at the same version.

Book money from the position row, not from the fill. `PositionUpdated` carries the full row with `side.premium_atoms`. A positive value is the quote atoms that you paid at open, protocol fee included. A negative value is the quote atoms that you received after the fee. Each row has a `revision`. Apply a row only if its revision is newer than the stored revision for the same `pda`. Position `state` is an object tagged by `type`: `open`, `funded`, `liquidated` (with `settlement_price` and `received`), `settled` (with `settlement`: `physical`, `not_exercised`, `cash`, or `collar` with its `zone`) or `terminal_pending` (with `slot` and `outcome`, display only).

## On-chain responsibilities

Quoting and the lifecycle above are entirely off-chain (WebSocket). Your only on-chain actions as a maker are funding-related:

- `MakerDeposit` — deposit program quote balance; **required before quoting** (the fill's premium debit draws from it). [Layout](../reference/sandbox.md#on-chain-maker-instructions). `MakerWithdraw` retrieves idle balance.
- `DepositFundsToPosition` — optional, after a fill where you hold a single physical option. Fund the settlement leg (`open` → `funded`). This prevents the ITM-unfunded liquidation loss. If you hold a collar, the same instruction adds funds up to the notional at `K2`, until the market is finalized. Cash packages have no funded step. [Layout](../reference/sandbox.md#on-chain-maker-instructions).
- `WithdrawFundsFromPosition` — optional, strictly before expiry. Take that deposit back (`funded` → `open`). For example, do this when the position is safely out of the money. The position then settles as unfunded, or someone liquidates it in the money as unfunded. [Layout](../reference/sandbox.md#withdrawfundsfromposition).

You do **not** settle or liquidate. The operator publishes the settlement price and finalizes markets. The keeper drives settlement. Anyone can liquidate ITM-unfunded physical positions. Your downside has a limit. Fund the settlement leg of a physical position. If you do not, a third party liquidates it and fronts the taker payout. See [`../reference/protocol-flow.md`](../reference/protocol-flow.md) for the risk model.

## Indicative pricing

The server can have indicative pricing enabled. Then a connected `/maker` session can receive `IndicativePricesRequest` for a call or a put (`kind`), once for each taker side. The session must subscribe to `rfqs` with matching mint filters. There is no separate enrollment. `/maker/data` does not receive these requests. Prices do not bind you. Reply with `IndicativePricesResponse`. Use the request ID and the `side` of the request:

```json
{
  "type": "IndicativePricesResponse",
  "data": {
    "request_id": "c4e8f1a2-6b3d-4e5f-8a7b-9c0d1e2f3a4b",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "kind": "call",
    "side": "sell",
    "prices": [
      { "strike": "150000000000", "price": "4500000000" },
      { "strike": "160000000000", "price": "5000000000" }
    ]
  }
}
```

## Reconnection

With `on_disconnect: "cancel_quotes"`, the engine removes the connection's active and retained non-winning quotes on disconnect; selected/executing obligations survive. With `keep_quotes`, resting quotes can remain fillable while offline. Resume restores server subscriptions; fresh auth requires restoring them. The server does not replay events missed during the disconnect window. Events already in flight can arrive again after recovery, so process lifecycle events idempotently by `order_id`.

A graceful server stop drains first. Then it closes each RFQ whose order did not reach the keeper, with `RfqUpdate` `closed` (`reason: "server_shutdown"`). Your orders on that RFQ end with `lost`. An order already forwarded for execution is not closed and can still land on chain. After a crash, the server closes nothing. The engine starts empty. No RFQ, resting quote or selection stays. In both cases, treat the restart as a disconnect:

- Reconnect.
- Do the recovery steps below.
- Do not count the collateral of a selected order as free until step 5 resolves that order.

Recover in this order after reauthentication. Use `/maker/data` for the data reads and `/maker` for the quote plane.

**1. Quote plane, `/maker`.** This is what the managed Rust SDK does before it reports `Ready`.

- Send `GetSubscriptions`. If the server holds channels you do not want, send `Unsubscribe` for them.
- Send `Subscribe` with your desired `shapes`, channels and both mint lists. Wait for its `Reply` `subscribed`.
- Send `GetActiveRfqs` and `GetMyQuotes` with `scope: { "type": "live" }`.

```json
{
  "type": "GetSubscriptions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000004",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetActiveRfqs",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000001",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetMyQuotes",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000002",
    "scope": {
      "type": "live"
    },
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

**2. Data plane, `/maker/data`.** Send `GetMmSummary`. Owner pushes (`PositionUpdated`, `TradeExecuted`, `MakerCapsUpdated`) start after it is answered. Do not poll it.

```json
{
  "type": "GetMmSummary",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000003",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

**3. Position book.** Apply position revisions. Complete the reads of open and funded positions before you trade. Historical positions need an explicit read.

**4. Money.** Book premium from `premium_atoms` on the position rows: what you paid, fee included, or received.

**5. Unfinished orders.** Find each local order that has no terminal outcome and is not in the Live set. Do these steps for each such order:

- Send `GetOrderStatus`.
- Wait for the response before you send the next request.
- If the server rejects the request (`Reply` `error`), stop. Fix the cause, then continue from that order.

```json
{ "type": "GetOrderStatus", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000021", "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a" } }
```

`state` is `pending`, `confirmed` with `position_pda`, `expired`, or `unknown`. `expired` proves the order never executed and never can; drop it. An empty Live response, a timeout and `unknown` do not prove that an order did not execute. Keep it as an obligation.

**6. Quote again.** Do not send the quotes from before the disconnect again. Sign new quotes with a fresh `valid_until`, `nonce` and `order_id`.

### Paging

Position, trade and quote-history reads are paged. `limit` and `cursor` are required. Normal SDK list calls collect all pages through one helper. Live quotes and catalogs are paged too. Do not use query reads as polling paths.


See [common paging](../reference/ws-common.md#paging). History reads run newest first:

```json
{
  "type": "GetMakerPositions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000011",
    "market_pda": { "type": "all" },
    "underlying_mint": { "type": "all" },
    "status": { "type": "all" },
    "min_expiry_ts": null,
    "limit": 200,
    "cursor": { "type": "start" }
  }
}
```

`{ "type": "all" }` matches every status, market or mint. `GetMyQuotes` with `scope: { "type": "live" }` uses the same paging contract; never substitute History for recovery. See [`../reference/maker-api.md`](../reference/maker-api.md#filters-and-pages).

If many maker workers can reconnect at the same time, add a small random delay before the expensive
recovery reads. Then the workers do not all send reads to the data plane in the same second.

## Discovery

Fetch static metadata on `/maker/data` at startup and re-read it when the server sends `ReferenceChanged`. Do not refresh these requests on a fixed interval.

```json
{
  "type": "GetMarketDescriptors",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000009",
    "market_pda": {
      "type": "all"
    },
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetExpiries",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-00000000000b",
    "underlying_mint": {
      "type": "all"
    },
    "quote_mint": {
      "type": "all"
    },
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetTokens",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-00000000000a",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetMarketsForMaker",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000012",
    "underlying_mints": { "type": "all" },
    "quote_mints": { "type": "all" },
    "min_expiry_ts": null,
    "max_expiry_ts": null,
    "limit": 200,
    "cursor": { "type": "start" }
  }
}
```

Discovery returns tradable markets only (non-finalized, non-disabled, before the pre-expiry trading cutoff). The same data is on HTTP: `GET /api/v1/venue`, `/api/v1/tokens` and `/api/v1/markets` (`active=false` adds closed and finalized markets), with ETag revalidation. See [Reference data](../reference/ws-common.md#reference-data).

## Operational defaults

| Topic | Recommendation |
|---|---|
| Application Ping | Approximately every 30 seconds. Each `Pong` carries an updated `server_now_at_ms`. |
| Reconnect backoff | Exponential with jitter, e.g. 250 ms initial, 5 s cap, ±20%. |
| `valid_until` margin | `rfq.expires_at + min_quote_validity_seconds` plus a little slack, capped at `market.expiry_ts`, with `min_quote_validity_seconds` from `GET /api/v1/venue`. Values below `now + min_quote_validity_seconds` or after market expiry are rejected; going far beyond the auction plus the settlement buffer only widens the maker's exposure window. |
| Clock skew | Track `offset = server_time − local_time` from `Welcome` and `Pong`. Apply when computing `valid_until`. |
| Quote concurrency | One active quote per `(rfq_id, terms)`. Repricing via `ReplaceQuote`. |
| Rate limits | [Rate limits and admission](../reference/ws-common.md#rate-limits-and-admission). Once authenticated, an exhausted budget rejects the message (`RateLimited` with `retry_after_ms`, or a `rate_limited` quote) and the connection stays open; only the pre-authentication connection budget closes it with `4003`. Cancels have their own budget, so a kill switch is never refused for load. A full inbound queue rejects the message instead of closing the socket. |
| Message size | `32 KiB` inbound WS message limit. |
| Batch quotes | Prefer one `BatchQuotes` over many single `Quote` messages. |
| Stopping | Connect with `on_disconnect: "cancel_quotes"`. Before you close, send `CancelAllQuotes` `{ "type": "all" }`. With these two steps, a crash or a stop leaves no resting quotes. A `QuoteLocked` reply means that your own quote won the RFQ. That quote is an obligation until `filled` or `released`. Reconcile it. |

The server sends WebSocket protocol pings every 30 seconds and closes idle connections after 90 seconds. WebSocket libraries that do not answer protocol pings will disconnect. If a correct client still disconnects, check for proxies or firewalls that close idle TCP connections.
