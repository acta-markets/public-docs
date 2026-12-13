# Acta Maker API Reference

## Endpoint

Quote plane:

```
wss://devnet-api.acta.markets/maker
wss://beta-api.acta.markets/maker
```

Data plane:

```
wss://devnet-api.acta.markets/maker/data
wss://beta-api.acta.markets/maker/data
```

Use `/maker` for RFQ subscriptions, quote submission, quote replacement, and
quote cancellation. Use `/maker/data` for private maker reads and recovery
queries such as `GetMyQuotes`, `GetMakerPositions`, `GetMyTrades`, and
`GetMmSummary`. These reads are also accepted on `/maker`. Use a separate data
connection to keep read requests off the quote connection.

`GetMmSummary` is for dashboard bootstrap and recovery on `/maker/data`. Do not
call it from a timer loop. Use it after connect/auth, reconnect, explicit manual
refresh, detected drift, or post-transaction reconciliation when no owner-direct
push is expected.

## Wire rules

The wire is closed.

- Every field is present on every frame. A value that can be absent is a nullable field (`null`). A missing key is a decode error.
- A shape that depends on state is a tagged union, for example `terms`, `state`, `scope`, `cursor`, `verdict` and `role`.
- Unknown message types, error codes, enum values and fields are rejected.
- Requests have no defaults. Filters, limits and cursors are required fields.

## Connection flow

```
Connect -> Hello -> Welcome -> AuthRequest -> AuthChallenge -> AuthSuccess -> Snapshot -> Subscribe -> ...
```

Makers are auto-challenged on a fresh connection. The server sends `AuthRequest`
immediately after `Welcome`; `StartAuth` is unnecessary and ignored on maker
endpoints. A reconnect may instead send `ResumeAuth` with the previous maker
session ID. Resume credentials are endpoint-role bound: a maker credential is
rejected on the taker endpoint.

`AuthSuccess.expires_at` is the Unix-second deadline for starting another
connection with that maker resume credential. An already-authenticated
connection remains live until disconnect, replacement, logout, blacklist, or
server shutdown.

### Data connection

`/maker/data` has the same handshake as `/maker`: `Hello`, `Welcome`, an automatic `AuthRequest`, `AuthChallenge`, `AuthSuccess`, `Snapshot`. Sign with `quote_signing` and send the `maker_owner` pubkey, as on `/maker`. Send the same `Hello`. `on_disconnect` is required, but a data session owns no quotes.

After `Snapshot`, do not send `Subscribe`: it is rejected with `WrongEndpoint`. Send `GetMmSummary`. Owner pushes start after it is answered. A data session never replaces the `/maker` session; the limit is under [owner-direct delivery](#server---maker-owner-direct-no-subscription).

### Resume

`ResumeAuth` reconnects without a new signature, on `/maker` and on `/maker/data`. Send it after `Welcome` with `session_id` from the last `AuthSuccess`:

```json
{ "type": "ResumeAuth", "data": { "session_id": "3a5c7e9b-1d2f-4e60-8a4c-6b8d0f2a4c71" } }
```

The server has already sent `AuthRequest`. Keep that challenge, and do not answer it while the resume is pending.

- On success you get `AuthSuccess` with the same `session_id`, then `Snapshot`. The session's server-side subscriptions are restored, and the pending challenge no longer applies.
- On `AuthError` with reason `session_expired`, the connection stays open and the pending challenge is still valid. Sign it and send `AuthChallenge` before the auth deadline.
- Any other `AuthError` reason is in the [WS error code catalog](ws-common.md#ws-error-codes).

A failed resume counts as a failed auth attempt.

### Hello (first message)

Protocol constraints:

- `Hello` MUST be the first client message.
- `Hello` timeout: `5000ms`.
- `protocol_version` must equal the server's `1.0.0` exactly. There is no range check.
- All four fields are required. Extra fields are rejected.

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

`on_disconnect` sets what the server does with the quotes this connection owns when it ends:

| Value | Effect |
|-------|--------|
| `cancel_quotes` | On an actual disconnect (socket close or liveness timeout), the server removes active and retained non-winning quotes still owned by that physical session, including retained quotes in locked RFQs. Ownership takeover preserves quotes; late cleanup of the replaced connection cannot cancel the new owner's book. Quotes a taker has already accepted (`QuoteUpdate` `selected`) stay locked and settle or expire on their own timers. Session resume does not restore cancelled quotes; re-quote after reconnecting. |
| `keep_quotes` | Resting quotes survive a disconnect and can be filled while the maker is offline. |

Every order ends with exactly one terminal event (see [Quote lifecycle](#quote-lifecycle-quoteupdate-server---maker)). There is no feature negotiation.

**One trading session per maker.** A new authentication of the same maker retires the old connection with `SessionReplaced` and moves its quotes to the new session. A dashboard or a second process must not authenticate as the trading maker; use `/maker/data` for reads. On a server restart the socket closes. After any reconnect, re-read `GetMyQuotes` (live and history) and `GetOrderStatus` for unresolved orders, and apply the `rfq_version` rule.

A different `protocol_version` gets an `Error` frame and a WebSocket close with code `4006`:

```json
{
  "type": "Error",
  "data": {
    "type": "Generic",
    "data": {
      "code": "unsupported_protocol_version",
      "message": "Protocol 0.9.0 is not supported; expected 1.0.0"
    }
  }
}
```

### Welcome (server -> client)

```json
{
  "type": "Welcome",
  "data": {
    "protocol_version": "1.0.0",
    "server_version": "0.1.0",
    "min_supported_version": "1.0.0",
    "server_now_at_ms": 1710000000000,
    "min_quote_validity_seconds": 60,
    "settlement_buffer_seconds": 50,
    "rate_limits": {
      "connection": { "per_second": 30, "burst": 60 },
      "wallet": { "per_second": 0, "burst": 0 },
      "rfqs": { "per_second": 0, "burst": 0 },
      "queries": { "per_second": 20, "burst": 40 },
      "liquidity_provider": { "per_second": 1000, "burst": 2000 }
    }
  }
}
```

`server_now_at_ms` is required. Use it for clock skew estimation (see [WS common conventions](ws-common.md)).

`min_quote_validity_seconds` and `settlement_buffer_seconds` are the venue quote window, the same values as `GET /api/v1/venue`: `valid_until` must be at least `now + min_quote_validity_seconds`, and the server offers a quote for selection only while `valid_until - settlement_buffer_seconds > now` ([Quote validity window](#quote-validity-window)). The Rust `QuoteBuilder::welcome(&welcome)` applies both.

### Subscribe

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

All fields are required. The server answers with a `Reply` `subscribed { channels }` listing the channels that were newly added.

- `shapes` is the set of packages you quote: `physical_single`, `collar`, and cash packages of `cash.min_legs` to `cash.max_legs` legs with `|ratio|` at most `cash.max_ratio`. See [Shapes](#shapes). RFQ fan-out follows it; quoting, the active-RFQ snapshot, positions, history and recovery reads do not.
- `underlying_mints` and `quote_mints` filter market broadcasts. `{ "type": "all" }` follows every mint, `{ "type": "only", "mints": [...] }` only those; `only` with no mints follows none.
- Each `Subscribe` replaces `shapes` and both mint lists. Channels are additive.

The two mint lists may contain at most 1024 entries in total after each list is deduplicated. A mint present in both lists counts twice. An oversized `Subscribe` or `AddMints` returns a correlated `Reply` `error` with code `subscription_scope_too_large`; the existing scope and channels stay unchanged.

### Connection policy defaults

- Auth deadline (after challenge issued): `15s`
- Idle timeout: `90s`
- Server WS ping interval: `30s`
- Max consecutive parse errors before close: `3`
- Inbound message size: `32 KiB`
- Rate limits: [Rate limits and admission](ws-common.md#rate-limits-and-admission).

### Snapshot (server -> maker)

```json
{
  "type": "Snapshot",
  "data": {
    "markets": [
      {
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "expiry_ts": 1710600000,
        "shapes": {
          "physical_single": true,
          "collar": false,
          "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
        },
        "status": "active",
        "settlement_price": null
      }
    ]
  }
}
```

`Snapshot.markets` lists the active markets as compact [`MarketInfo`](ws-common.md#marketinfo). `settlement_price` is `null` until the market settles, then the 1e9-scaled price. `shapes` is described under [Shapes](#shapes). This is a different DTO from the `MarketDescriptor` in `RfqBroadcast`, which has additional fields (`chain_id`, `program_id`, `market_pda`, `underlying_mint`, `quote_mint`). Use `GetMarketDescriptors` for the full market descriptor.

---

## Message index

### Client -> Server

- `Hello`, `AuthChallenge`, `ResumeAuth`, `Logout`
- `Subscribe`, `Unsubscribe`, `Ping`
- `AddMints`, `RemoveMints`, `AddChannels`, `RemoveChannels`
- `Quote`, `ReplaceQuote`, `BatchQuotes`, `CancelQuote`, `CancelAllQuotes`
- `IndicativePricesResponse`
- `GetOrderStatus`, `GetMyQuotes`, `GetMakerPositions`, `GetMarketsForMaker`, `GetMmSummary`, `GetMyTrades`, `GetTokenCaps`, `GetMyCaps`, `CheckQuote`, `GetSubscriptions`
- `GetActiveRfqs`, `GetMarkets`, `GetMarketDescriptors`, `GetExpiries`, `GetTokens`

### Server -> Maker (direct)

- `Welcome`, `LogoutSuccess`
- `AuthRequest`, `AuthSuccess`, `AuthError`
- `Snapshot`, `ReferenceChanged`
- `RfqBroadcast`, `RfqSkipped`
- `QuoteUpdate`, `RfqUpdate`
- `IndicativePricesRequest`
- `SubscriptionUpdated`
- `Reply`, `Error`, `Pong`

### Server -> Maker (responses / query results)

- `OrderStatus`, `MyQuotes`, `MakerPositions`, `MakerMarkets`, `MmSummary`, `MyTrades`, `TokenCaps`, `MyCaps`, `QuoteCheck`, `Subscriptions`
- `ActiveRfqs`, `Markets`, `MarketDescriptors`, `Expiries`, `Tokens`

### Server -> Maker (owner-direct, no subscription)

- `PositionUpdated`, `MakerCapsUpdated`, `TradeExecuted`

Delivered to the owner's quote session and ready `/maker/data` sessions. Data
sessions become eligible after a successful `GetMmSummary` response; authentication
alone does not enable pushes. No subscription is needed. Up to four authenticated
data sessions per owner are allowed; the fifth receives `AuthError` with
`reason = "session_limit_exceeded"`. Disconnect or logout releases its slot.
A full data queue closes only that session (`4002 slow_consumer`). Reconcile on
restart/reconnect: these pushes are not replayed.

### Server -> Maker (broadcast if subscribed)

- `StatsUpdate`, `ChainEvent`
- `MarketCreated`, `MarketFinalized`
- `VaultCatalogChanged`, `VaultProjectionAdvanced` (`vaults` channel; see [ws-common](ws-common.md#vaultcatalogchanged))

### Delivery by endpoint

Pushes reach a session in one of three ways: a channel the session subscribed
to (`Subscribe` is accepted on `/maker` and `/vault`, not on `/maker/data`),
the session that sent the quote, or the maker owner's `/maker` and ready
`/maker/data` sessions regardless of subscriptions. Query responses (`MyQuotes`, `MakerPositions`,
`MmSummary`, ...) return on the connection that asked.

| Message | `/maker` | `/maker/data` | `/vault` |
|---|---|---|---|
| `RfqBroadcast` | `rfqs` channel, within `shapes` and the mint scope | no | sessions with `sign_maker_quotes`, no subscription |
| `RfqSkipped` | `rfqs` channel, makers the caps prefilter skipped | no | sessions with `sign_maker_quotes` the prefilter skipped |
| `IndicativePricesRequest` | `rfqs` channel, within the mint scope, both `side` values | no | no |
| `QuoteUpdate` | the session that owns the order | no | the session that owns the order |
| `RfqUpdate` `locked` | every session that quoted the RFQ except the accepted one | no | every session that quoted the RFQ except the accepted one |
| `RfqUpdate` `available`, `closed` | every session that quoted the RFQ | no | every session that quoted the RFQ, and the taker session |
| `OrderUpdate`, `SponsoredTxToSign` | never: these go to the taker | no | only as the taker of its own RFQ |
| `TradeExecuted` | owner's session, no subscription | owner's ready sessions, no subscription | no |
| `PositionUpdated`, `MakerCapsUpdated` | owner's session, no subscription | owner's ready sessions, no subscription | no |
| `ReferenceChanged` | every session | every ready session | every session |
| `MarketCreated`, `MarketFinalized` | `markets` channel | no | no |
| `StatsUpdate` / `ChainEvent` | `stats` / `chain_events` channel | no | no |
| `VaultCatalogChanged` | `vaults` channel | no | no |
| `VaultProjectionAdvanced` | `vaults` channel | no | `vaults` channel, own vault only |

A maker learns of its fill from `QuoteUpdate` `filled` (and `TradeExecuted`), never from
`OrderUpdate`. `PositionUpdated` and `MakerCapsUpdated` reach the owner's
`/maker` session and its ready `/maker/data` sessions; a client with neither
recovers them with `GetMakerPositions`, `GetMyCaps` or `GetMmSummary`.

---

## Packages and terms

Every RFQ, quote, position and trade carries `terms`: a settlement and up to four option legs.

```json
{
  "settlement": "cash",
  "legs": [
    { "kind": "call", "strike": "100000000000", "ratio": 1 },
    { "kind": "call", "strike": "120000000000", "ratio": -1 }
  ]
}
```

- `kind` is `call` or `put`. `strike` is a decimal string scaled by 1e9 per underlying token, independent of mint decimals; `strike_tick` from `GetTokens` is on the same scale. `ratio` is a signed integer, `±1` to `±4`: positive means the party is long the leg.
- Legs may arrive in any order; the server sorts them by strike, then `call` before `put`, and every frame it sends is in that order. A repeated strike and kind, a zero ratio or a ratio beyond `±4` fails to parse: the server answers `parse_error`.
- In an RFQ and a quote, `terms` is the package the **taker gets**. Selling a package is its legs negated: a taker selling a call spread sends `call 100 -1, call 120 +1`; a taker writing a covered call sends `call K -1` with `physical` settlement.
- In positions and history, `terms` is the viewer's own side, so a maker and a taker read the same position with opposite ratios.
- Every leg strike must be a multiple of the underlying mint's `strike_tick`. A strike off the tick is rejected with `invalid_strikes`; a mint without a tick with `missing_tick_for_underlying_mint`.

| `settlement` | Legs | Example |
|---|---|---|
| `physical` | one leg with ratio `±1` | a covered call is `call K -1` for its writer; a cash-secured put is `put K -1`; a bought option is `+1` |
| `physical` | a collar: `put K1` and `call K2` with opposite ratios `±1`, `K1 < K2` | `put K1 +1, call K2 -1` protects a holder of the underlying |
| `cash` | one to four legs whose call ratios sum to zero and whose payoff is not constant | spreads, butterflies, condors, a cash put `put K +1` |

Every package, collars included, trades in the one market of its pair and expiry.

### Signed price

A quote's `price` is per package unit, scaled by 1e9 like strikes, as a signed decimal string from the **taker's** side: positive means the taker pays, negative means the taker receives. Lower is always better for the taker, and the server ranks quotes on the signed price alone. You price a package as Σ ratio × leg price plus your edge and never flip a sign for the side.

The program opens a package only at a price it admits:

- A single physical option: the price is not zero, positive when the taker buys and negative when the taker writes.
- A cash package: the side that pays holds the position on chain, so a positive price makes the taker the holder and a negative one makes you the holder of the negated legs. The payer must be able to gain more than it pays: `|price|` stays below the payer's best payoff per unit. At zero, the side that can gain holds.
- A collar: the legs fix the roles. The side long the put holds the underlying and is the writer on chain; the other side is the holder. Either may pay, and the price may be zero. A paying writer pays less than `K1`.

A quote whose price the program would not admit is rejected with `package_premium_invalid`. The SDKs return the chain mapping from the terms and the price (`Terms::open` in Rust), so you never assemble holder, writer or payer yourself.

### Shapes

`Subscribe.shapes` states what you quote, and every market row (`Snapshot`, `Markets`, `MarketDescriptors`, `MakerMarkets`, `MarketCreated`, `GET /api/v1/markets`) carries the `shapes` its pair allows:

```json
{ "physical_single": true, "collar": false, "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 } }
```

- `physical_single`: single physical options, written or bought.
- `collar`: physical collars.
- `cash`: `{ "type": "none" }`, or `{ "type": "legs", min_legs, max_legs, max_ratio }`: cash packages of `min_legs..=max_legs` legs with every `|ratio|` at most `max_ratio` (`none` for no cash packages); `1 <= min_legs <= max_legs <= 4`, `1 <= max_ratio <= 4`. Any other set is refused when the frame is parsed.

RFQ delivery is filtered by your `shapes`: you are sent a cash package only if `cash` is `legs`, its leg count is in range and every leg's `|ratio|` is at most `max_ratio`. Quoting and the active-RFQ snapshot are not filtered. An RFQ or quote for a package the pair does not allow is rejected with `package_not_allowed`. A market whose pair allows nothing is not listed.

### Strike ladder

An RFQ for a single physical option is a ladder: `order_options` is `{ "type": "ladder", "strikes": [...] }`. The first strike is always the requested one, then up to four neighbouring strikes on the underlying's ladder. You may quote the same kind and side at any of them; the best quote is kept per strike. Every other package, collars included, is quoted exactly as requested: `order_options` is `{ "type": "exact" }`, and the only package is the RFQ's `terms`.

### Collateral, fees and settlement

With `ud` underlying decimals, `qd` quote decimals and `quote(x) = x * quantity * 10^qd / (1e9 * 10^ud)`:

- Single physical option: the writer locks `quantity` underlying for a call and `floor(quote(K))` for a put. The holder funds the settlement asset before expiry to exercise.
- Cash package: each side locks its own worst case in quote, `ceil(quote(max loss per unit))`, at open. Settlement at price S pays the holder `Σ ratio × intrinsic(S)` from the writer's collateral when it is positive, and the writer from the holder's collateral when it is negative, rounded up; each side gets the rest of its collateral back. Cash packages have no funded state, no liquidation and no early close.
- Collar: the writer locks `quantity` underlying, the holder `floor(quote(K1))`. Below `K1` the holder takes the underlying and the writer the quote; between the strikes both get their deposits back; above `K2` a holder who topped up `quote(K2 - K1)` buys the underlying at `K2`, otherwise the call settles net in the underlying. Collars are not liquidated.
  - The holder chooses, and may top up at any time, after expiry too. So a collar writer above `K2` receives either `quote(K2)` and gives up all the underlying, or keeps `quantity - floor(quantity × (S - K2) / S)` underlying and receives no quote, worth the same at the fixing `S`. Book a written collar in both assets until it settles.
- Gross premium: `floor(quote(|price|))` in quote atoms, from the payer to the other side.
- Volume fee: `ceil(notional * protocol_fee_bps_volume / 10000)`. The notional is `quote(K)` for a single option, both sides' cash lock for a cash package, and `quote(K2)` for a collar.
- Single option: protocol fee `min(premium fee, volume fee)`, where premium fee is `gross - floor(quote(|price| - ceil(|price| * protocol_fee_bps_premium / 10000)))`. Both fees round up, so rounding never favours a trader. Cash packages and collars pay the volume fee alone, since they often trade at zero cost.
- The receiver nets `gross - fee`; when the fee exceeds the premium, the payer covers the rest. `protocol_fee_bps_premium` and `protocol_fee_bps_volume` are the quote token's `protocol_fees` in `GET /api/v1/tokens`.

Worked example. A call spread 100 to 120 bought by the taker on 1 SOL (`quantity` 1000000000, `ud` 9, `qd` 6) at `price` 5000000000, volume fee 10 bps:

| Value | Atoms |
|---|---|
| taker lock (holder, max loss 0) | 0 |
| maker lock (writer, max loss 20) | 20000000 |
| `gross` | 5000000 |
| volume fee on 20000000 | 20000 |
| maker nets | 4980000 |

The Rust SDK computes these with `Terms::collateral`, `Terms::maker_collateral` and `Terms::fee`, with the contract's rounding.

---

## Quote flow

### RfqBroadcast (server -> maker)

```json
{
  "type": "RfqBroadcast",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "market_descriptor": {
      "program_id": "33Ezs5eoa16QyPW8wifnyz2nCyMEcq2crqkVBNjnTE8U",
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
      "underlying_mint": "So11111111111111111111111111111111111111112",
      "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
      "expiry_ts": 1710600000
    },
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
    "quantity": "1000000000",
    "expires_at": 1710000050,
    "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
    "order_options": {
      "type": "ladder",
      "strikes": [
        "160000000000",
        "150000000000"
      ]
    },
    "deal": { "type": "regular" },
    "sent_at": 1710000000
  }
}
```

`terms` is the package the taker gets. `order_options` says what else you may quote. `sent_at` is when the server sent the broadcast, Unix seconds like `expires_at`.

- `ladder` (single physical options only): the quote's `terms` are the same kind and side at a strike from `order_options.strikes`, the [strike ladder](#strike-ladder). `strikes[0]` is the RFQ's own strike. Another strike is rejected with `invalid_strike`.
- `exact` (every other package): the quote's `terms` equal the RFQ's `terms`. Any other package is rejected with `quote_identity_mismatch`.

`deal` says what the quote buys: `regular`, a taker's RFQ, or `standing_order`, an auction for standing orders.

#### Standing-order deals

Standing orders sell covered calls or cash-secured puts at their owners' terms. Each underlying
asset has a weekly round with a deadline. The server sends two kinds of standing-order auction,
each as a regular `RfqBroadcast` with a `standing_order` deal:

- **Pooled** (`pooled: true`): after a round's deadline, the server pools the orders that are due
  in the round, by market, side and strike. One RFQ per pool.
- **Instant** (`pooled: false`): one order on its own, outside a round. For example, a new order,
  a deposit, or an order that got no pooled fill in its round.

```json
{ "type": "standing_order", "round": 2914, "pooled": true, "handout_end": 1710008700, "allocations": [ { "order": "Fz9q7wAq2Yc2jW8vK5mUe1tGJvW7r3bQ6m1nC4s5d7Ex", "quantity": "50000" }, { "order": "9xQeWvG816bUx9EPjHmaT23yvVM2ZWbrrpZb9PusVFin", "quantity": "15000" } ] }
```

- `round` is the asset's week number. `allocations` lists the orders and their quantities in the
  order of the hand-out.
- Quote it like any RFQ. The `order_id` signs `terms`, the RFQ's whole `quantity` and
  `taker_owner`. The `taker_owner` is the standing-order schedule PDA of the underlying mint
  (`["standing_order_schedule", underlying_mint]`). One quote buys everything; quotes are not
  split between makers.
- When quoting ends, the server takes the best quote for the whole quantity. Your price is the
  price of every position.
- The keeper hands the quote out to `allocations`, in order, over one or more transactions. Each
  order gets its own position, written by the order and held by you, at
  `["position", sha256(order_id ‖ quantity handed out before it, as u64 little-endian)]`.
- `QuoteUpdate` and `GetOrderStatus` answer `distributed` with the positions opened so far
  (`{ order, position_pda, quantity }`), `filled` of the quoted quantity and `closed` once nothing
  more opens.
- Keep the quote valid past the end of quoting, and no later than `handout_end`. The server
  rejects a quote valid after `handout_end` (`invalid_valid_until`). If the selected quote's
  buyer fails, the server falls back to the next best quote until `handout_end`. What is not
  handed out by `valid_until` is released; the keeper closes the bid, and its rent goes back to
  the bid's payer.
- The program checks every order at the hand-out: the strike is the order's strike, the net
  premium meets the order's minimum yield, and the market expires at least 4 h before the
  order's next round. An instant fill also needs the asset's minimum size.
- A vault bids the same way over `/vault`, as holder through its delegate
  (`SIGN_HOLDER_QUOTES`, `maker_owner` the vault PDA). It pays the premiums from its quote-mint leg
  and holds every position; each one passes the vault's admission. Caps hold one position per
  order of the auction.

### RfqSkipped (server -> maker)

Sent instead of `RfqBroadcast` when cap limits pre-filter the maker. `cap_detail` is the failing cap; the full catalog is in [CapError](#caperror).

```json
{
  "type": "RfqSkipped",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "quantity": "1000000000",
    "cap_detail": {
      "token_oi_cap_exceeded": {
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "current": "1000000000000",
        "limit": "1000000000000"
      }
    }
  }
}
```

The filter runs before broadcast and knows no premium; a maker with nothing spendable in the RFQ's quote mint gets `maker_balance_empty { mint }`.

### Quote (maker -> server)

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

A cash package or collar quote uses the same fields with the RFQ's `terms`:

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

`price` is per package unit, scaled by 1e9, signed from the taker's side: positive, the taker pays. See [Signed price](#signed-price).

Rules:
- `valid_until` MUST be >= `now + min_quote_validity_seconds` (from `Welcome` or `GET /api/v1/venue`). A shorter expiry is rejected with `quote_expiry_too_short`.
- `valid_until` MUST be <= the market's `expiry_ts`. A later expiry is rejected with `market_expired`.
- The server stops offering the quote at `valid_until - settlement_buffer_seconds`; the chain can still execute it until `valid_until`. See [Quote validity window](#quote-validity-window). Set `valid_until` to at least `rfq.expires_at + min_quote_validity_seconds` so the quote stays selectable for the whole auction.
- `order_id = sha256(preimage)`. The preimage is 182 bytes for a single physical option and 224 bytes for a cash package or collar. See [Order id preimage](#order-id-preimage).
- The maker signs only the 32-byte `order_id`.
- `terms` must be offered by the RFQ as described under [RfqBroadcast](#rfqbroadcast-server---maker).

### Quote validity window

Three moments bound a quote, each checked in a different place:

| Moment | Checked by | Rule |
|---|---|---|
| Admission | Server, on `Quote` | `now + min_quote_validity_seconds <= valid_until <= market.expiry_ts` (default 60 s). Otherwise `rejected` with `quote_expiry_too_short` or `market_expired`. |
| Selection cutoff | Server | `valid_until - settlement_buffer_seconds` (default 50 s). After it the taker cannot select the quote, a quote still in the book ends with `expired`, and the taker's signature deadline never runs past it. |
| Chain execution | Program, block `Clock` | The open succeeds only while `Clock.unix_timestamp < valid_until` (strict). |

The gap between the cutoff and `valid_until` is the network margin: a quote the taker selected and signed before the cutoff is sent by the keeper and has to land in a block before `valid_until`. Only the keeper can execute a quote on chain, and only one selected before the cutoff. Treat a quote as binding until `valid_until`, not until the cutoff: a `selected` quote can fill up to `valid_until`.

### Order id preimage

Before building the preimage, derive the market PDA locally using Solana PDA seeds
`["market", underlying_mint[32], quote_mint[32], expiry_ts_u64_le[8]]`
under the Acta program ID from your deployment configuration. The program ID is the same on devnet and mainnet. `GET /api/v1/venue` returns it as `program_id`. Require that configured program ID and equality with `market_pda`. The descriptor carries no chain ID: the preimage's `chain_id` is the constant `0` (Solana). Also check that
the mints on the RFQ's `market_descriptor` are the ones you price. Collateral and settlement follow from `terms`: underlying collateral and quote settlement for a single call and a collar, quote collateral and underlying settlement for a single put, quote for both in a cash package. Do not copy an endpoint-selected program ID
into the derivation. Rust `RfqBinding::from_broadcast` and TS
`buildSignedQuoteFromRfq` perform these checks before signing. Both also refuse a
non-zero price that rounds to zero premium atoms and a `validUntil` after the
market's expiry, so they need the market's decimals, which the RFQ broadcast does not
carry. The SDK clients supply them from a per-session token cache: Rust
`client.bind_rfq(rfq).await` (managed handle, `MakerQuoteClient`, `VaultOperatorClient`),
TS `ActaWsClient.signQuoteFromRfq`. An unknown mint refreshes `GetTokens` once, then the
RFQ is refused. Pass decimals yourself only on a bare connection or to override:
`RfqBinding::from_broadcast(rfq, decimals)` in Rust, `decimals: { underlying, quote }` on `signQuoteFromRfq`,
`underlyingDecimals` and `quoteDecimals` on `buildSignedQuoteFromRfq`. Strategy mint
allowlists and pricing inputs remain your responsibility; PDA verification does
not certify an endpoint's prices or mint decimals.

The preimage binds what the program opens, not the wire terms: the holder, the holder's legs and who pays. The SDKs derive it from `terms` and the signed `price` (`Terms::open` in Rust).

- A single physical option opens as a covered call (`position_type` 0) or a cash-secured put (1) at its strike. `is_taker_buy` is `1` when the taker is long.
- A cash package (2) opens with the payer as holder: `is_taker_buy` is `1` when `price > 0`. The legs are the holder's, the payer byte is `0`.
- A collar (3) opens with the short-put side as holder; `is_taker_buy` is `1` when that is the taker. The payer byte is `0` when the holder pays and `1` when the writer pays.
- `gross_price` is `|price|`. `strike` is `0` for cash packages and collars.

All numeric fields use little-endian encoding. The domain tag is `ACTA` for both layouts.

Physical layout, 182 bytes (offset, size):
- `0,4` -> `domain_tag` (`"ACTA"`)
- `4,8` -> `chain_id` (`u64`, `0` for Solana)
- `12,32` -> `program_id`
- `44,1` -> `is_taker_buy` (`u8`)
- `45,1` -> `position_type` (`u8`)
- `46,32` -> `market`
- `78,8` -> `strike` (`u64`)
- `86,8` -> `quantity` (`u64`)
- `94,8` -> `gross_price` (`u64`)
- `102,8` -> `valid_until` (`u64`, unix seconds)
- `110,32` -> `maker` (the `maker_owner` pubkey)
- `142,32` -> `taker`
- `174,8` -> `nonce` (`u64`)

Structure layout (cash package, collar), 224 bytes: the physical layout, then
- `182,41` -> `legs`: the leg count (`u8`), then per leg `strike` (`u64`), `kind` (`u8`: `0` call, `1` put) and `ratio` (`i8`), four slots with unused ones zeroed, legs in canonical order
- `223,1` -> `payer` (`u8`: `0` holder, `1` writer)

`maker` is the `maker_owner` pubkey. It is not the maker PDA (`AuthSuccess.role.maker_pda`) and not the `quote_signing` key. For a vault operator's quote it is the vault PDA. `taker` is `RfqBroadcast.taker`.

#### Test vectors

These vectors come from the Rust SDK fixture `tests/fixtures/open_order_vectors.json` (`covered_call_written`, `call_spread_bought`, `protective_collar_paid`; the fixture holds 25 cases, refusals included). Each opened case also carries its `fee` split in quote atoms (`gross`, the `premium` and `volume` fee candidates, and the charged `protocol` fee) at the rates in its input. Test your builder against them before quoting. All three use `chain_id` 0, `program_id` 32 bytes of `0x04`, `market` 32 bytes of `0x01`, `maker` 32 bytes of `0x02`, `taker` 32 bytes of `0x03`, `quantity` 2000000, `valid_until` 123 and `nonce` 999. `order_id` here is plain hex; the wire accepts it with or without a `0x` prefix.

Covered call written by the taker, `call 120000000000 -1` physical at `price` -5000000000: 182 bytes, `is_taker_buy` 0, `position_type` 0.

```text
preimage: 41435441000000000000000004040404040404040404040404040404040404040404040404040404040404040000010101010101010101010101010101010101010101010101010101010101010100b08ef01b00000080841e000000000000f2052a010000007b0000000000000002020202020202020202020202020202020202020202020202020202020202020303030303030303030303030303030303030303030303030303030303030303e703000000000000
order_id: e60c1ca08871dba334ef4e5a31645848a297cddf814bc97a186b541e12d9c26c
```

Call spread bought by the taker, `call 100000000000 +1, call 120000000000 -1` cash at `price` 7000000000: 224 bytes, `is_taker_buy` 1, `position_type` 2, payer 0.

```text
preimage: 414354410000000000000000040404040404040404040404040404040404040404040404040404040404040401020101010101010101010101010101010101010101010101010101010101010101000000000000000080841e000000000000863ba1010000007b0000000000000002020202020202020202020202020202020202020202020202020202020202020303030303030303030303030303030303030303030303030303030303030303e7030000000000000200e8764817000000000100b08ef01b00000000ff000000000000000000000000000000000000000000
order_id: ab8798634ebc57c425060bfd51bf6d0cc8feed020ac1a47c1c7dce5f76034758
```

Protective collar, `put 90000000000 +1, call 120000000000 -1` physical at `price` 1000000000: the taker holds the underlying and pays, so it is the writer and the payer. 224 bytes, `is_taker_buy` 0, `position_type` 3, legs from the holder's side, payer 1.

```text
preimage: 414354410000000000000000040404040404040404040404040404040404040404040404040404040404040400030101010101010101010101010101010101010101010101010101010101010101000000000000000080841e000000000000ca9a3b000000007b0000000000000002020202020202020202020202020202020202020202020202020202020202020303030303030303030303030303030303030303030303030303030303030303e7030000000000000200046bf41400000001ff00b08ef01b0000000001000000000000000000000000000000000000000001
order_id: 1c0cbce12122332ebf885b79fcf3fa535d7f1c3fedceb1bc30d3eb2bb234da1f
```

### ReplaceQuote (maker -> server)

Atomic cancel-and-resubmit for a specific quote. Cancels the quote identified by `replaced_order_id` and submits a new quote in a single operation. The old quote is removed **only if** the new quote passes all validation (caps, signature, `valid_until`). If validation fails, the old quote remains active.

```json
{
  "type": "ReplaceQuote",
  "data": {
    "replaced_order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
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
    "price": "-5500000000",
    "valid_until": 1710000120,
    "nonce": "43",
    "order_id": "b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3",
    "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
  }
}
```

`replaced_order_id` identifies the specific quote being replaced. On success the old order gets `QuoteUpdate` `cancelled` with reason `replaced`, then the new order gets `live`, both at the same `rfq_version`. On failure the new order gets `rejected`.

**Errors:**
- `rejected` with a standard reason (`invalid_strike`, `cap_exceeded`, …): the new quote failed validation; the old quote remains active.
- `rejected` with `{ "quote_locked": "rfq_locked" }` while the taker's signature is pending, or `{ "quote_locked": "order_submitted" }` once the signed transaction is queued: the old quote cannot be replaced.
- `rejected` with reason `replaced_order_not_found`: the old quote already ended (cancelled, expired, frozen).

### BatchQuotes (maker -> server)

Submit multiple quotes in one message. A batch must contain at most `max_batch_quotes` quotes (`GET /api/v1/venue`, 50 by default). The server charges one quote-rate-limit token per quote element; an empty batch costs one token. A larger batch is refused as a whole with one `Error` `batch_quotes_too_large` and no quote is processed. Within an accepted batch, each quote is validated like a standalone `Quote` and answered by its own `QuoteUpdate`, `live` or `rejected`; there is no batch-level answer. Partial success is allowed.

```json
{
  "type": "BatchQuotes",
  "data": {
    "quotes": [
      {
        "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
        "terms": {
          "settlement": "physical",
          "legs": [
            {
              "kind": "call",
              "strike": "150000000000",
              "ratio": -1
            }
          ]
        },
        "price": "-4500000000",
        "valid_until": 1710000120,
        "nonce": "44",
        "order_id": "aaaa2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
        "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
      },
      {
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
        "nonce": "45",
        "order_id": "bbbb2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
        "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
      }
    ]
  }
}
```

Each entry in `quotes` has the same schema as a standalone `Quote` message. Quotes are processed sequentially — a rejection of one quote does not block subsequent quotes. The batch has no answer of its own: each quote gets its own `QuoteUpdate`, `live` or `rejected`, exactly as if it were sent alone, correlated by `order_id`.

### Quote lifecycle: QuoteUpdate (server -> maker)

Every change to one of your quotes arrives as one `QuoteUpdate`, keyed by `order_id`:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": { "type": "live", "rfq_version": 3, "is_best": true, "best_price": "5000000000" }
  }
}
```

| `state.type` | Fields | Meaning |
|---|---|---|
| `live` | `rfq_version`, `is_best`, `best_price` | Accepted, and again on every rank change; a repeat is a new rank, not a new quote. Resending the same signed quote returns `live` again |
| `refresh_requested` | `rfq_version`, `terms`, `min_valid_until`, `reason` | **Ends the order.** Quote again with a fresh order and `valid_until >= min_valid_until` to stay in the RFQ |
| `selected` | `rfq_version`, `taker_owner`, `price`, `quantity`, `terms`, `signature_deadline_at` | The taker picked this quote and is signing |
| `filled` | `rfq_version`, `market_pda`, `terms`, `taker_owner`, `price`, `quantity`, `position_pda`, `transaction_signature`, `filled_at` | The position opened on chain |
| `distributed` | `positions` (`{ order, position_pda, quantity }`), `filled`, `closed` | A standing-order auction quote, instead of `filled`: the positions its bid opened so far and `filled` of its quantity, sent on every change. `filled` only grows; `closed` is final |
| `rejected` | `reason`, `message` | This submission was refused; see `reason`. Ends the order only if you have not seen it `live` or `selected` |
| `expired` | `rfq_version`, `reason` | The selection cutoff (`valid_until - settlement_buffer_seconds`) passed while the quote was in the book; see [Quote validity window](#quote-validity-window) |
| `released` | `rfq_version`, `reason` | Selected, but the trade did not happen (`signature_timeout`, `tx_failed`, `tx_build_failed`); the quote left the book |
| `lost` | `rfq_version`, `reason` | The RFQ closed without filling this quote; `reason` is the RFQ close reason |
| `cancelled` | `rfq_version`, `reason` | Withdrawn: `requested` by your own `CancelQuote` / `CancelAllQuotes`, `replaced` by your newer quote on the same `(rfq, terms)`, `risk_check` or `maker_disconnected` by the server |

A quote that replaces your earlier quote on the same `(rfq, terms)` first ends the old order with `cancelled` `replaced`, at the same `rfq_version` as the new order's `live`. If the old order already ended (`refresh_requested`), nothing more is sent for it. `best_price` is the best price on the RFQ, which may be another maker's, or `{ "type": "none" }`.

**Every order ends exactly once**, with a `QuoteUpdate` other than `live` / `selected`. A `rejected` for an order you already hold as live, selected or ended is not its end: ignore it. Free the order's capacity and state on that event and on nothing else; an `RfqUpdate` alone never ends an order.

**Ordering.** `rfq_version` grows on every change to the RFQ's book. Book states, `RfqUpdate` and `GetMyQuotes` rows carry it. A `GetMyQuotes` snapshot and a push can arrive in either order: per RFQ keep the highest version you have seen and drop only lower versions. One change can send several states at the same version (several `cancelled`, `lost` then `RfqUpdate` `closed`, `RfqUpdate` `closed` then `filled`, `cancelled` `replaced` then `live`), so apply equal versions.

**Known order ids.** `rejected` refuses one submission, not an order. A `Quote`, `ReplaceQuote` or batch item naming an order the server already knows (live in another RFQ, selected, retained by a locked RFQ, ended, refreshed, or the same id with a different payload) gets `rejected` with reason `duplicate_order_id`. An identical resend of an order still live in the open book answers `live` again. Every other refusal (rate limit, overload, trading paused, caps) is also `rejected` for that submission; if you already hold the order as live or selected, it keeps its state.

**Refresh.** The refresh timer fires at `valid_until - settlement_buffer_seconds - quote_refresh_lead_seconds`. `min_valid_until` is the authoritative lower bound for the replacement and already includes the settlement buffer and the admission minimum. A frozen order is gone from `GetMyQuotes` live.

**Fills.** `filled` is the fill fact for the winning maker. `market_pda` and `terms` (the taker's package, with the signed `price`) identify the market and package without the RFQ, so a fill can be attributed after a restart; the expiry and mint decimals come from `GetMarketDescriptors`. It is sent before any chain event reaches the server, so it has no fee, premium amount or collateral fields. What you paid or received is `premium_atoms` on the `PositionUpdated` row, applied by `revision`; `MakerPositions` and `MmSummary` return the same row. To have the amounts at once, compute them locally with the quote token's rates (`protocol_fees` in `GET /api/v1/tokens`): the Rust SDK's `Terms::fee` for any package. `quantity` is in underlying atoms and `price` is 1e9-scaled per underlying token, so the gross premium in quote atoms is `floor(price * quantity * 10^quote_decimals / (1e9 * 10^underlying_decimals))` (the Rust SDK's `total_premium_quote_atoms` and the TS SDK's `totalPremiumQuoteAtoms`).

A cap rejection carries the failing dimension inside the reason, so it cannot arrive without its detail:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "rejected",
      "reason": { "cap_exceeded": { "maker_position_cap_exceeded": { "current": 3, "limit": 3 } } },
      "message": "Maker position cap exceeded (3/3)"
    }
  }
}
```

The value under `cap_exceeded` is a `CapError`: a bare string for `caps_unavailable`, otherwise an object keyed by the cap code (see [caps.md](caps.md)). The server reserves capacity for every live quote, so a quote that would overlap your other live quotes beyond your balance or limits is rejected here, not at fill.

### QuoteRejectReason

| Value | Meaning |
|-------|---------|
| `package_not_allowed` | The pair's `shapes` do not allow the quoted package |
| `unauthorized` | Session is not an authenticated maker, or a vault maker that may not trade or hold this position (see `message`) |
| `invalid_strike` | The strike of a single physical option is not on the RFQ's ladder |
| `package_premium_invalid` | The program would not open these terms at this price; see [Signed price](#signed-price) |
| `quote_identity_mismatch` | The quote's `terms` are not a package the RFQ offers |
| `market_expired` | `valid_until` is after the market's expiry, or the market has expired |
| `quote_expiry_too_short` | `valid_until` below `now + min_quote_validity_seconds` |
| `invalid_valid_until` | `valid_until` is not representable, or a standing-order auction quote is valid after the deal's `handout_end` |
| `invalid_signature` | Maker signature verification failed |
| `maker_not_registered` | Maker not found in on-chain registry |
| `order_id_mismatch` | `order_id` does not match `sha256(preimage)` |
| `{ "cap_exceeded": CapError }` | Platform or maker cap limit exceeded; the failing dimension with `current`/`limit` is the payload |
| `rfq_not_found` | RFQ does not exist |
| `rfq_not_active` | RFQ is no longer accepting quotes |
| `rfq_locked` | The RFQ is locked on a selected quote; quote again if it becomes available |
| `{ "quote_locked": "rfq_locked" \| "order_submitted" }` | The quote you are replacing is in a trade |
| `replaced_order_not_found` | The quote named in `replaced_order_id` already ended |
| `duplicate_order_id` | The `order_id` already belongs to a known order (selected, retained by a locked RFQ, ended, in another RFQ, or a different payload); that order keeps its state |
| `rate_limited` | The `liquidity_provider` bucket is empty; back off and retry. See [Rate limits](ws-common.md#rate-limits-and-admission) |
| `overloaded` | A transient server or market-data condition; retry later |
| `trading_paused` | Trading is paused venue-wide; retry after it resumes |
| `internal_error` | Server-side failure; the quote was not accepted, retry is safe |

### RfqUpdate (server -> maker)

Every change to an RFQ you take part in:

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 6,
    "state": {
      "type": "closed",
      "reason": "filled",
      "winner": {
        "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
        "price": "5500000000",
        "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S"
      },
      "at": 1710000042
    }
  }
}
```

| `state.type` | Fields | Meaning |
|---|---|---|
| `locked` | `at` | The taker accepted another quote and is signing. Your quotes stay as backups; the RFQ takes no new quotes until it becomes available or closes |
| `available` | `reason`, `at` | The selected quote failed (`signature_timeout`, `tx_failed`, `tx_build_failed`); the RFQ takes quotes again. The failed order itself ends with `released` |
| `closed` | `reason`, `winner`, `at` | Terminal for the RFQ. Every participant gets the same message; each of your orders still ends with its own `QuoteUpdate` |

`reason` on `closed` is one of `expired`, `taker_cancelled`, `filled`, `market_expired`, `no_eligible_makers`, `server_shutdown` (see [RfqCloseReason](#rfqclosereason)). `winner` is `{ "maker_owner", "price", "transaction_signature" }` on `filled` and `null` otherwise; `transaction_signature` is `null` until the transaction is sent.

On a fill the winning maker gets `RfqUpdate` `closed` and then `QuoteUpdate` `filled`; the taker gets `OrderUpdate` `confirmed` and then `RfqUpdate` `closed`. Your other orders on that RFQ end with `lost`.

---

## Quote management

### CancelQuote (maker -> server)

```json
{
  "type": "CancelQuote",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
}
```

Cancels **all** of this connection's active quotes on the given RFQ (across all terms). There is no per-order_id cancel — use `CancelQuote` per rfq_id. The answer is a `Reply` `accepted`, and every order it removed ends with its own `QuoteUpdate`:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": { "type": "cancelled", "rfq_version": 5, "reason": "requested" }
  }
}
```

An `accepted` with no `cancelled` updates is a valid, idempotent answer: nothing of yours was left to end. While the taker's signature is pending or the signed transaction is queued, the RFQ is locked on the selected quote. `CancelQuote` still removes all of this connection's non-winning quotes on it: each ends with its own `cancelled` `requested`, and none returns to the book if the RFQ reverts. If the selected quote is yours, the `Reply` is `error` `QuoteLocked`, action `reconcile` (`rfq_locked` while the signature is pending, `order_submitted` once the transaction is queued): that order, the one you hold as `selected`, is the only thing that cannot be cancelled, and it ends with `filled` or `released`. If another maker's quote holds the lock, the `Reply` is `accepted`. `RfqNotFound` and `RfqNotActive` also come as `Reply` `error`.

### CancelAllQuotes (maker -> server)

```json
{
  "type": "CancelAllQuotes",
  "data": {
    "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "market_pda": { "type": "only", "value": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi" }
  }
}
```

`market_pda` is a `QueryFilter`. `{ "type": "all" }` considers all markets; `only` restricts cancellation to that market. CancelAll removes this connection's active and retained non-winning quotes, including those inside locked RFQs, with no limit on how many. Removed retained quotes cannot return on rollback. Selected/awaiting-signature and executing orders are preserved. Cancel-on-disconnect (`on_disconnect: "cancel_quotes"`) applies the same cleanup once the server processes the disconnect. Neither operation is an account-wide persistent halt.

The answer is a `Reply` `accepted`; every order this command ended gets a `QuoteUpdate` `cancelled` with `reason` `requested`. No such updates means this command removed no quotes; it does not establish that no selected or executing obligations remain. An invalid `market_pda` returns a `Reply` `error` `InvalidMarket`; it does not broaden cancellation to all markets.

Cancels have their own rate budget (10/s, burst 20) that no other traffic spends, and they wait for room when the connection's inbound queue is full, so a kill switch is never refused for load.

Quote, batch, replacement and cancellation commands from one connection retain FIFO order from the SDK writer through the server's processing. Commands before a cancellation may execute first; commands sent afterward may create new quotes. Cancellation is not a persistent account halt.

If the connection drops before the `Reply`, retain an unknown outcome and reconcile instead of automatically replaying the command.

### Dynamic subscription management

Modify subscriptions incrementally. Every field is required.

```json
{ "type": "AddMints", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000101", "underlying_mints": ["So11111111111111111111111111111111111111112"], "quote_mints": [] } }
```

```json
{ "type": "RemoveMints", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000102", "underlying_mints": ["So11111111111111111111111111111111111111112"], "quote_mints": [] } }
```

```json
{ "type": "AddChannels", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000103", "channels": ["trades"] } }
```

```json
{ "type": "RemoveChannels", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000104", "channels": ["stats"] } }
```

In `AddMints` and `RemoveMints`: `AddMints` adds to an `only` scope (an `all` scope already follows every mint). `RemoveMints` drops from an `only` scope; removing a mint from an `all` scope is refused with `mint_not_in_scope`, and removing the last mint leaves `only` with none. `[]` changes nothing for that list. All four respond with `SubscriptionUpdated` containing the full subscription state:

```json
{
  "type": "SubscriptionUpdated",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000101",
    "channels": ["rfqs", "trades"],
    "underlying_mints": { "type": "only", "mints": ["So11111111111111111111111111111111111111112"] },
    "quote_mints": { "type": "all" }
  }
}
```

In responses, an empty mint list means that dimension is unfiltered.

### Unsubscribe (maker -> server)

```json
{
  "type": "Unsubscribe",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000105",
    "channels": ["trades"]
  }
}
```

Server responds with a `Reply` `unsubscribed { channels }` listing the channels that were removed. Use `GetSubscriptions` to verify the subscription state.

### Ping (maker -> server)

```json
{ "type": "Ping" }
```

Unit variant, no `data` field. Server responds with `Pong`.

---

## Discovery

### Discovery requests

All discovery requests require `request_id` (UUID). The server echoes `request_id` in the corresponding response. Maker-private and recovery reads should be sent on `/maker/data`; `GetSubscriptions` stays on `/maker` because it describes the live quote-plane subscription state.

```json
{
  "type": "GetMyQuotes",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000001",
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

```json
{
  "type": "GetOrderStatus",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000002",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a"
  }
}
```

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
    "request_id": "a1b2c3d4-0000-4000-8000-000000000005",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetTokenCaps",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000006",
    "include_markets": true,
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetMyCaps",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000007",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetMarkets",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000008",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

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

Request notes:
- `GetMarketDescriptors.market_pda` is `{ "type": "all" }` or `{ "type": "only", "value": "<market pda>" }`.
- `GetMarkets`, `GetMarketDescriptors`, `GetExpiries` and `GetTokens` answer from the [reference snapshot](ws-common.md#reference-data): **tradable** markets only — non-finalized, non-disabled, and before the pre-expiry trading cutoff. Re-read on [`ReferenceChanged`](ws-common.md#referencechanged).
- `GetMyQuotes` takes `scope: { "type": "live" }` or `{ "type": "history" }`, with top-level `limit` and `cursor`. Live reads unfinished owner quotes across connections, including retained and selected quotes. History reads persisted historical rows. Both use [common paging](ws-common.md#paging).
- `GetMarketsForMaker` uses the wider active set (non-finalized, non-disabled, `expiry_ts > now`), so it still lists a market during its final pre-expiry no-trade window.

### Filters and pages

All lists use [common paging](ws-common.md#paging).
`QueryFilter` is `all` or `only { value }`. `min_expiry_ts` and `max_expiry_ts` are Unix
seconds, or `null` for no bound.
Position, quote-history and trade pages run newest first. Unrenderable maker
positions consume page slots and are covered by the returned cursor.

### GetMakerPositions

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "GetMakerPositions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000011",
    "market_pda": { "type": "all" },
    "underlying_mint": { "type": "only", "value": "So11111111111111111111111111111111111111112" },
    "status": { "type": "only", "value": ["open", "funded"] },
    "min_expiry_ts": 1710000000,
    "limit": 100,
    "cursor": { "type": "start" }
  }
}
```

`status` is `{ "type": "all" }` or `{ "type": "only", "value": [...] }` of `open`, `funded`, `liquidated`, `settled`. `min_expiry_ts` keeps positions whose market expiry is at or after the bound. Follow its required nullable `next_cursor`.

### GetMarketsForMaker

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "GetMarketsForMaker",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000012",
    "underlying_mints": { "type": "only", "mints": ["So11111111111111111111111111111111111111112"] },
    "quote_mints": { "type": "all" },
    "min_expiry_ts": 1710000000,
    "max_expiry_ts": null,
    "limit": 200,
    "cursor": { "type": "start" }
  }
}
```

The request has no result cap. Use filters for dashboard views and avoid polling it.

### Markets payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "Markets",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000008",
    "markets": [
      {
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "expiry_ts": 1710600000,
        "shapes": {
          "physical_single": true,
          "collar": false,
          "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
        },
        "status": "active",
        "settlement_price": null
      }
    ],
    "next_cursor": null
  }
}
```

Same compact [`MarketInfo`](ws-common.md#marketinfo) shape as `Snapshot.markets`; active markets only. `status` is `active`, `closed` or `finalized`. `settlement_price` is `null` until the market settles.

### Expiries payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "Expiries",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-00000000000b",
    "expiries_ts": [
      1710600000,
      1711200000
    ],
    "next_cursor": null
  }
}
```

List of distinct market expiry timestamps (Unix seconds) matching the request filters.

### Tokens payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "Tokens",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-00000000000a",
    "tokens": [
      {
        "mint": "So11111111111111111111111111111111111111112",
        "symbol": "SOL",
        "decimals": 9,
        "oracle_feed_ids": ["ef0d8b6fda2ceba41da15d4095d1da392a0d2f8ed0c6c7bc0f4cfac8c280b56d"],
        "role": {
          "type": "underlying",
          "size_rule": { "min_size": "100000000", "max_size": "1000000000000", "step": "100000000" },
          "strike_tick": "500000000",
          "quote_mints": ["EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"]
        },
        "schedule": { "type": "continuous" },
        "session": { "type": "continuous" },
        "protocol_fees": { "type": "not_quote_token" },
        "display": null
      },
      {
        "mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "symbol": "USDC",
        "decimals": 6,
        "oracle_feed_ids": ["eaa020c61cc479712813461ce153894a96a6c00b21ed0cfc2798d1f9a9e9c94a"],
        "role": { "type": "quote" },
        "schedule": { "type": "continuous" },
        "session": { "type": "continuous" },
        "protocol_fees": { "type": "quote", "premium_bps": 1250, "volume_bps": 50 },
        "display": {
          "name": "USD Coin",
          "logo_url": "https://acta.example/tokens/usdc.svg",
          "asset_class": "crypto",
          "rank": 100
        }
      }
    ],
    "next_cursor": null
  }
}
```

Each mint once; see [`TokenInfo`](ws-common.md#tokeninfo). `role` is `quote` or `underlying`. Underlyings carry `size_rule`, `strike_tick` (1e9-scaled, like strikes) and `quote_mints`.

### MarketDescriptorInfo (from `MarketDescriptors`)

Uses [common paging](ws-common.md#paging).

Token decimals live here and in `Tokens`, nowhere in `RfqBroadcast`: `RfqBroadcast.quantity`,
`QuoteUpdate` `filled` `quantity` and `size_rule` are underlying atoms. A raw client caches
`underlying_decimals` / `quote_decimals` by `market_descriptor.market_pda`; the SDK clients
do it for you (`bind_rfq`, `signQuoteFromRfq`).

```typescript
type MarketDescriptor = {
  program_id: string;
  market_pda: string;
  underlying_mint: string;
  quote_mint: string;
  expiry_ts: number;
};

type MarketDescriptorInfo = {
  shapes: { physical_single: boolean; collar: boolean; cash: { type: "none" } | { type: "legs"; min_legs: number; max_legs: number; max_ratio: number } };
  market: MarketDescriptor;
  underlying_oracle_pda: string;
  quote_oracle_pda: string;
  underlying_decimals: number;
  quote_decimals: number;
  size_rule: {                       // decimal strings, underlying atoms
    min_size: string;
    max_size: string;
    step: string;
  };
  underlying_symbol: string;
  quote_symbol: string;
};
```

### MakerPositions payload

Uses [common paging](ws-common.md#paging).

`MakerPositions` returns `PositionInfo[]`, the same row takers get, with token symbols:

```json
{
  "type": "MakerPositions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000011",
    "positions": [
      {
        "revision": { "slot": 250000000, "transaction_index": 12, "instruction_index": 1 },
        "pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP",
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "underlying_symbol": "SOL",
        "underlying_decimals": 9,
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "quote_symbol": "USDC",
        "quote_decimals": 6,
        "side": {
          "terms": {
            "settlement": "physical",
            "legs": [{"kind": "call", "strike": "160000000000", "ratio": 1}]
          },
          "premium": "5000000000",
          "premium_atoms": "5000000",
          "collateral": { "type": "quote", "atoms": "0" }
        },
        "state": { "type": "funded" },
        "quantity": "1000000000",
        "created_at": 1710000042,
        "expiry_ts": 1710600000,
        "underlying_price": { "price": "151000000000", "published_at": 1710000040 }
      },
      {
        "revision": { "slot": 250900000, "transaction_index": 3, "instruction_index": 0 },
        "pda": "9xQeWvG816bUx9EPjHmaT23yvVM2ZWbrrpZb9PusVFin",
        "market_pda": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "underlying_symbol": "SOL",
        "underlying_decimals": 9,
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "quote_symbol": "USDC",
        "quote_decimals": 6,
        "side": {
          "terms": {
            "settlement": "cash",
            "legs": [
              { "kind": "call", "strike": "100000000000", "ratio": 1 },
              { "kind": "call", "strike": "120000000000", "ratio": -1 }
            ]
          },
          "premium": "5000000000",
          "premium_atoms": "5000000",
          "collateral": { "type": "quote", "atoms": "0" }
        },
        "state": {
          "type": "settled",
          "settlement": {
            "type": "cash",
            "settlement_price": "110000000000",
            "received": { "underlying": "0", "quote": "10000000" }
          }
        },
        "quantity": "1000000000",
        "created_at": 1709900000,
        "expiry_ts": 1710000000,
        "underlying_price": null
      }
    ],
    "unrenderable": [],
    "next_cursor": null
  }
}
```

Field semantics:
- `side` is your side of the position: `terms`, `premium`, `premium_atoms` and `collateral`, below.
- `state` is an object tagged by `type`: `open` and `funded` carry nothing; `liquidated` carries `settlement_price` and `received`; `settled` carries `settlement`; `terminal_pending` carries `slot` and `outcome`. `settlement` is a tagged union by kind of position:
  - Every arm carries `received { underlying, quote }`: the atoms of each mint your side received at settlement. The server knows your role, so you do not derive holder or writer from the legs.
  - `{ "type": "physical", "settlement_price", "is_otm", "received" }` for single physical options. `is_otm` is derived from the market settlement price and the strike; a settlement price equal to the strike is out of the money. Amounts are computed as the program does (the quote leg of a covered call is `floor(strike * quantity * 10^qd / (1e9 * 10^ud))`). In the money the holder receives the writer's collateral and the writer the holder's deposit. Out of the money the writer gets its collateral back, and the holder gets its deposit back if it made one. The program moves the whole balance of the position's accounts, so a transfer is never below these amounts.
  - `{ "type": "not_exercised", "settlement_price", "received" }` for an unfunded in-the-money buy: all collateral returns to the writer.
  - `{ "type": "cash", "settlement_price", "received" }` for cash packages; only `quote` moves. The writer's amount includes any donated collateral.
  - `{ "type": "collar", "settlement_price", "zone", "received" }` for collars: underlying and quote. `zone` is where the fixing fell: `put` (below the put strike), `between` or `call` (above the call strike).
- `liquidated`, `{ "type": "liquidated", "settlement_price", "received" }`, is an unfunded in-the-money single physical option closed by a liquidator: the writer is paid as if exercised (the strike in quote for a call, the underlying for a put), the holder receives nothing.
- `settlement_price` is 1e9-scaled.
- A `terminal_pending` state, `{ "type": "terminal_pending", "slot", "outcome" }`, is a position the chain has already settled or liquidated at `slot` while the server has not sealed that slot. It usually lasts under a second. `outcome` follows the kind of position: `{ "type": "physical", "is_otm" }`, `{ "type": "not_exercised" }` (an unfunded in-the-money buy: all collateral goes back to the writer), `{ "type": "cash" }`, `{ "type": "collar" }` or `{ "type": "liquidated" }`. Show it, but do not count it: caps and balances follow the sealed state, and the sealed row replaces it.
- `revision` is `{ slot, transaction_index, instruction_index }` of the last applied lifecycle event. See [Position revisions](#position-revisions).
- `side.premium_atoms` is the quote atoms you paid at open, protocol fee included (positive), or received (negative). It is the authoritative money figure for the position; the wire `price` alone does not give it.
- `side.terms` are your own side of the position: your legs, so the maker and the taker of one position read opposite ratios.
- `side.premium` is per package unit, 1e9 scale, signed from your side: positive, you paid; negative, you received.
- `side.collateral` is `{ "type": "underlying" | "quote", "atoms" }`: what your side locked at open, in atoms of the mint it locks: underlying for a written call or a collar's writer, quote otherwise.
- `underlying_symbol` / `quote_symbol` / `underlying_decimals` / `quote_decimals` are pre-resolved token metadata so the maker does not need a separate `GetTokens` lookup.
- `underlying_price`: `{ price, published_at }` or `null`, the trusted oracle price of the underlying in the quote token (`1e9`) that the server prices RFQs with. Assets with trading sessions keep their last price and its timestamp while closed.
- `unrenderable` lists stored positions whose market projection is incomplete (a position waiting for its seal is `terminal_pending`, not unrenderable): `{ pda, market, created_at, missing }`, where `missing` names the fields the projection could not supply. They count toward the page limit. Retrying does not repair them.
- all amount fields are `u64` decimal strings, `side.premium` and `side.premium_atoms` signed; timestamps are Unix seconds, as numbers.

#### Position revisions

Every full position row (`PositionInfo` in `MakerPositions`, `MmSummary` and `PositionUpdated`) carries `revision`. Compare `(slot, transaction_index, instruction_index)` lexicographically. Apply a row only when its revision is greater than the stored revision for the same `pda`. Rows with equal revisions describe the same state on every read path (`PositionUpdated`, `GetMakerPositions`, `MmSummary`), regardless of filters.

`PositionUpdated` is coalesced per `pda` to the newest revision. It is not a log with one message per transition.

#### Position state by package

| Package | States it can reach |
|---|---|
| single physical option | `open`, `funded`, `liquidated`, `settled` (physical) |
| collar | `open`, `funded` (the holder topped up the call), `settled` (collar) |
| cash package | `open`, `settled` (cash) |

### MyQuotes payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "MyQuotes",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000001",
    "quotes": [
      {
        "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
        "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "underlying_symbol": "SOL",
        "underlying_decimals": 9,
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "quote_symbol": "USDC",
        "quote_decimals": 6,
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
        "quantity": "1000000000",
        "valid_until": 1710000120,
        "state": {
          "type": "active",
          "rank": "best",
          "rfq_version": 1
        },
        "created_at": 1710000010
      }
    ],
    "next_cursor": null
  }
}
```

| `state.type` | Fields | Meaning |
|---|---|---|
| `active` | `rank` (`best` or `outbid`), `rfq_version` | In the active book. |
| `retained` | `rfq_version` | Non-selectable quote: a locked non-winner or a frozen refresh quote. It may return on rollback/requote unless removed. |
| `awaiting_signature` | `rfq_version` | Selected quote awaiting the taker signature. |
| `executing` | `rfq_version` | Selected quote whose execution is unresolved. |
| `historical` | `status` | History only; persisted projection, not live authority. |

Historical `status` is one of `submitted`, `filled`, `cancelled`, `replaced`, `expired`, `lost`. There is no top-level `status` or `selected`. Both scopes use the returned `next_cursor`.

```json
{
  "type": "GetMyQuotes",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000013",
    "scope": {
      "type": "history"
    },
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

A History row uses the same identity/amount fields with, for example, `"state": { "type": "historical", "status": "filled" }`. Live and History never mix in one response.

### GetOrderStatus / OrderStatus

```json
{ "type": "GetOrderStatus", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000002", "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a" } }
```

```json
{ "type": "OrderStatus", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000002", "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a", "state": { "type": "pending" } } }
```

Available to the authenticated owner on `/maker`, `/maker/data`, `/taker`, and to the operator on `/vault`. Makers should use `/maker/data` to keep execution lookups off the quote connection. `state` is `pending`, `confirmed` (with `position_pda`), `distributed` (a [standing-order auction quote](#standing-order-deals): `positions` as `{ order, position_pda, quantity }`, `filled`, and `closed`, true once the bid is gone and `filled` is final), `expired` (never executed and never can), or `unknown`, encoded as a tagged object. See the shared [execution lookup contract](taker-api.md#orderstatus-server---taker).

A lost ACK leaves the command outcome unknown. Keep unresolved orders in strategy state across reconnect; neither an empty Live response, a missing position, a timeout nor `unknown` proves nonexecution; only `expired` does. Execution lookup failures return a `Reply` `error` with the request ID.

### MakerMarkets payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "MakerMarkets",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000012",
    "markets": [
      {
        "shapes": {
          "physical_single": true,
          "collar": false,
          "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
        },
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "expiry_ts": 1710600000,
        "is_finalized": false,
        "underlying_symbol": "SOL",
        "quote_symbol": "USDC"
      }
    ],
    "next_cursor": null
  }
}
```

### MmSummary payload

Uses [common paging](ws-common.md#paging).

`MmSummary` pages positions, live quotes, markets, tokens and caps with one shared limit and cursor. See [common paging](ws-common.md#paging).

Send `GetMmSummary` on `/maker/data`. Valid triggers are initial connect/auth,
reconnect, manual refresh, detected drift, and post-transaction reconciliation
when no owner-direct push is expected. Do not poll it. It costs one query token, but it is a
heavy read.

```json
{
  "type": "MmSummary",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000003",
    "maker_pda": "HYe9CryCnQ3ZviCwoG8X7REFoSBK7HCjrhWWMpNtTah1",
    "caps": {
      "positions": { "used": 5, "max": 100 },
      "notional": [
        {
          "underlying_mint": "So11111111111111111111111111111111111111112",
          "symbol": "SOL",
          "used": "50000000000",
          "max": "200000000000"
        }
      ],
      "balances": [
        {
          "mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
          "symbol": "USDC",
          "decimals": 6,
          "deposited": "1000000000",
          "committed": "500000000",
          "available": "500000000"
        }
      ],
      "quote_liabilities": [
        {
          "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
          "symbol": "USDC",
          "used": "20000000",
          "max": "100000000"
        }
      ]
    },
    "positions": [],
    "active_quotes": [],
    "markets": [],
    "tokens": [],
    "computed_at": 1710000042,
    "unrenderable_positions": [],
    "next_cursor": null
  }
}
```

Field semantics:
- `maker_pda`: on-chain maker account PDA (base58)
- `caps`: the [`MyCaps`](#mycaps-payload) fields `positions`, `notional`, `balances`, `quote_liabilities`; no `request_id` or `next_cursor` (the summary's own `request_id` is top-level)
- `positions`: `PositionInfo[]` — see [MakerPositions payload](#makerpositions-payload). Positions are ordered newest first; follow `next_cursor` to continue the compound reply.
- `active_quotes`: `MakerQuoteInfo[]` — see [MyQuotes payload](#myquotes-payload)
- `markets`: `MakerMarketInfo[]` — see [MakerMarkets payload](#makermarkets-payload)
- `tokens`: `TokenInfo[]` — see [`TokenInfo`](ws-common.md#tokeninfo)
- `computed_at`: server-side snapshot timestamp (Unix seconds)
- `unrenderable_positions`: positions the summary holds but cannot describe; same shape as `MakerPositions.unrenderable`

All balance values are in their respective token atomic units (use `decimals` from `caps.balances` to format).

### ActiveRfqs payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "ActiveRfqs",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000005",
    "rfqs": [
      {
        "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
        "terms": {
          "settlement": "physical",
          "legs": [{"kind": "call", "strike": "160000000000", "ratio": -1}]
        },
        "quantity": "1000000000",
        "expires_at": 1710000050,
        "quotes_count": 3,
        "best_price": "-5500000000",
        "order_options": { "type": "ladder", "strikes": ["160000000000", "150000000000"] },
        "deal": { "type": "regular" }
      }
    ],
    "next_cursor": null
  }
}
```

`best_price` is `null` if no quotes have been submitted yet.

### GetMyTrades (maker -> server)

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "GetMyTrades",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000014",
    "limit": 50,
    "cursor": {
      "type": "start"
    },
    "market_pda": {
      "type": "only",
      "value": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi"
    }
  }
}
```

All four fields are required.

- `limit`: page size in `1..=200`.
- `cursor`: the tagged cursor from [common paging](ws-common.md#paging).
- `market_pda`: a `QueryFilter` on the market PDA.

### MyTrades payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "MyTrades",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000014",
    "trades": [
      {
        "id": "7c2e9a41-6b3d-4f58-9e1a-0d4b6f8a2c35",
        "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "underlying_symbol": "SOL",
        "underlying_decimals": 9,
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "quote_symbol": "USDC",
        "quote_decimals": 6,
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
        "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
        "quantity": "1000000000",
        "price": "-5000000000",
        "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
        "position": {
          "type": "confirmed",
          "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP"
        },
        "confirmed_at": 1710000042
      }
    ],
    "next_cursor": null
  }
}
```

Field semantics:
- `terms` and `price`: the RFQ's package as quoted, the taker's legs, and the signed price per package unit, 1e9 scale, positive when the taker paid (as in your `Quote`)
- `confirmed_at`: Unix timestamp seconds when the trade was confirmed on-chain
- `transaction_signature` is always present; `position` is `{ "type": "confirmed", "position_pda" }` or `{ "type": "pending" }`

`MyTrades` returns **confirmed trades only** — in-flight orders are visible via `GetOrderStatus` and the order push flow, not here. The cursor is therefore stable.

### TokenCaps payload

Uses [common paging](ws-common.md#paging).

Platform-level OI and notional caps. Full schema (fields, unlimited semantics, `include_markets` behavior): [caps.md](caps.md#platform-caps).

### MyCaps payload

Uses [common paging](ws-common.md#paging).

Per-maker position count, notional, balance and quote-liability caps. Full schema (fields, `decimals` rendering, unlimited semantics): [caps.md](caps.md#maker-caps).

### CheckQuote / QuoteCheck

Dry run of the cap checks a `Quote` of `quantity` at `price` on `market_pda` (the market PDA) would face. Allowed on `/maker`, `/maker/data` and `/vault`. Nothing is reserved: a passing check is advice, not a hold. It checks spread collateral `C` against the quote-liability caps as well as premium capacity.

```json
{
  "type": "CheckQuote",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000015",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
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
    "quantity": "1000000000",
    "price": "-5000000000"
  }
}
```

```json
{
  "type": "QuoteCheck",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000015",
    "verdict": { "type": "rejected", "cap_detail": { "maker_position_cap_exceeded": { "current": 10, "limit": 10 } } }
  }
}
```

`verdict` is `{ "type": "admissible" }` or `{ "type": "rejected", "cap_detail": CapError }`. `quantity` is in underlying base units; `price` is the signed price per package unit scaled by 1e9, as on `Quote`. `cap_detail` is the [CapError](caps.md#caperror-variants) a `rejected` quote would carry. `"cap_detail": "caps_unavailable"` means retry, not a cap. An unknown `market_pda` returns an uncorrelated `Error` with `Generic` code `market_not_found`.

### Subscriptions payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "Subscriptions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000004",
    "channels": [
      "rfqs",
      "chain_events"
    ],
    "underlying_mints": { "type": "all" },
    "quote_mints": { "type": "all" },
    "next_cursor": null
  }
}
```

An empty mint list means that dimension is unfiltered; filtered lists contain base58 mint addresses. The response does not include `shapes`.

---

## Broadcast events

Received when subscribed to the corresponding channel.

### TradeExecuted (owner-direct)

Sent only to the trade's maker and taker, session-addressed, with or without a `trades` subscription; there is no public trade tape.

```json
{
  "type": "TradeExecuted",
  "data": {
    "trade": {
      "id": "7c2e9a41-6b3d-4f58-9e1a-0d4b6f8a2c35",
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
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
      "quantity": "1000000000",
      "price": "-5000000000",
      "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
      "maker_pda": "HYe9CryCnQ3ZviCwoG8X7REFoSBK7HCjrhWWMpNtTah1",
      "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
      "executed_at": 1710000042
    }
  }
}
```

`trade.terms` are the taker's legs and `trade.price` the signed price per package unit, 1e9 scale, positive when the taker paid. `TradeExecuted` is a live hint: it can be lost, delayed or repeated. Merge it with `GetMyTrades` by `trade.id`. Do not derive correctness from event counts.

### StatsUpdate (channel: `stats`)

```json
{
  "type": "StatsUpdate",
  "data": {
    "stats": {
      "usd": {
        "notional_24h": "1500.00",
        "premium_24h": "49.00",
        "priced_trades_24h": 149
      },
      "total_volume_24h": "1000000",
      "total_trades_24h": 150,
      "structure_trades_24h": 12,
      "total_price_24h": "500000",
      "active_markets": 12,
      "active_makers": 5,
      "active_rfqs": 3
    }
  }
}
```

`stats.usd` contains exact decimal USD strings: underlying notional and gross
premium. It is `null` when no USD valuation is available. Only confirmed orders with a captured oracle valuation contribute;
`priced_trades_24h` exposes coverage against `total_trades_24h`. Volume and price aggregates cover single physical options; cash packages and collars are counted in `structure_trades_24h`. The numeric volume/price aggregates are not dollars and can retain
the last representable value after overflow; prefer the USD object.

### PositionUpdated (owner-only push)

`PositionUpdated` is delivered **directly to the session of the maker that owns the position**. It is never broadcast and needs no subscription (there is no `positions` channel). It carries the full position row and the update type. See [Protocol Flow](protocol-flow.md).

```json
{
  "type": "PositionUpdated",
  "data": {
    "position": {
      "revision": { "slot": 250000000, "transaction_index": 12, "instruction_index": 1 },
      "pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP",
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
      "underlying_mint": "So11111111111111111111111111111111111111112",
      "underlying_symbol": "SOL",
      "underlying_decimals": 9,
      "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
      "quote_symbol": "USDC",
      "quote_decimals": 6,
      "side": {
        "terms": {
          "settlement": "physical",
          "legs": [{"kind": "call", "strike": "160000000000", "ratio": 1}]
        },
        "premium": "5000000000",
        "premium_atoms": "5000000",
        "collateral": { "type": "quote", "atoms": "0" }
      },
      "state": { "type": "funded" },
      "quantity": "1000000000",
      "created_at": 1710000042,
      "expiry_ts": 1710600000,
      "underlying_price": { "price": "151000000000", "published_at": 1710000040 }
    },
    "update_type": "funded"
  }
}
```

`update_type` follows the row's state: `open` gives `created`, and `funded`, `liquidated` and `settled` map to the same names. Cash packages only produce `created` and `settled`. Apply the row only if its `revision` is newer than the stored one for the same `pda`. The row has no symbol fields. The push has no caps data; caps arrive in `MakerCapsUpdated`.

### MakerCapsUpdated (owner-only push)

Sent to the owner's sessions when the maker's capacity changes without a position event: a settled or liquidated position released capacity, or an administrator changed a limit.

```json
{
  "type": "MakerCapsUpdated",
  "data": {
    "caps_snapshot": {
      "positions": { "used": 6, "max": 100 },
      "notional": [
        {
          "underlying_mint": "So11111111111111111111111111111111111111112",
          "symbol": "SOL",
          "used": "51000000000",
          "max": "200000000000"
        }
      ],
      "balances": [
        {
          "mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
          "symbol": "USDC",
          "decimals": 6,
          "deposited": "1000000000",
          "committed": "550000000",
          "available": "450000000"
        }
      ],
      "quote_liabilities": []
    },
    "reason": "lifecycle"
  }
}
```

`reason` is `lifecycle` or `policy`. `caps_snapshot` has the shape of `caps` in [`MmSummary`](#mmsummary-payload). Use it to keep local caps in sync without calling `GetMyCaps`.

### MarketCreated (channel: `markets`)

```json
{
  "type": "MarketCreated",
  "data": {
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "underlying_mint": "So11111111111111111111111111111111111111112",
    "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
    "expiry_ts": 1710600000,
    "shapes": {
      "physical_single": true,
      "collar": false,
      "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
    },
    "status": "active",
    "settlement_price": null
  }
}
```

### MarketFinalized (channel: `markets`)

```json
{
  "type": "MarketFinalized",
  "data": {
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "settlement_price": "160000000000"
  }
}
```

### ChainEvent (channel: `chain_events`)

`ChainEvent` is an internally tagged enum. The `event_type` field inside `data` indicates the variant. Event-specific fields are flat alongside `event_type` (not nested in a sub-`data` object).

```json
{
  "type": "ChainEvent",
  "data": {
    "event_type": "PositionOpened",
    "signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
    "instruction_index": 0,
    "slot": 250000000,
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "maker_pda": "HYe9CryCnQ3ZviCwoG8X7REFoSBK7HCjrhWWMpNtTah1",
    "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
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
    "quantity": "1000000000",
    "premium_atoms": "-5000000000",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a"
  }
}
```

Variants:

| `event_type` | Additional fields |
|--------|-------------------|
| `PositionOpened` | `market_pda`, `maker_pda`, `taker_owner`, `terms` (the taker's legs), `quantity`, `premium_atoms` (quote atoms the taker paid, fee included, or received), `order_id` |
| `MarketCreated` | `market_pda`, `underlying_mint`, `quote_mint`, `expiry_ts` |
| `MarketFinalized` | `market_pda`, `settlement_price` |
| `MakerRegistered` | `maker_owner`, `maker_pda`, `quote_signing` |
| `PositionSettled` | `position_pda` |
| `PositionLiquidated` | `position_pda` |

All variants require `signature` (tx signature, base58), `instruction_index` (instruction coordinate) and `slot` (Solana slot number). Deduplicate by `(signature, instruction_index)`; one transaction may contain multiple events.

---

## Delivery and recovery

When your outbound queue is full, a *critical* message is dropped and the server **closes the connection** (`4002 slow_consumer`), so its loss always surfaces as a disconnect. Best-effort broadcasts are dropped silently. For `/maker` the critical set is `RfqBroadcast`, the quote lifecycle (`QuoteUpdate`), `MarketCreated`, `MarketFinalized`, `VaultCatalogChanged`, `VaultProjectionAdvanced`, and every message addressed to your session alone (responses, `PositionUpdated`, `MakerCapsUpdated`). `ChainEvent`, `StatsUpdate`, `RfqSkipped` and `IndicativePricesRequest` broadcasts are best-effort. Owner-direct `TradeExecuted` uses addressed delivery and closes the affected session on queue overflow. The full table is in [WebSocket common](ws-common.md#delivery-criticality).

The wire has no replay cursor or stream sequence number. The server does not replay events missed during a disconnect. Do not infer execution from absent events. SDK receiver sequence gaps are local delivery gaps, distinct from the wire.

### Recovery after reconnect

After every reconnect, authenticate (`ResumeAuth` or the full challenge) and run these steps.

Quote plane, `/maker`. The managed Rust SDK does this before it reports `Ready`:

1. Send `GetSubscriptions`.
2. If the server holds channels the client does not want, send `Unsubscribe` for them. Wait for its `Reply` `unsubscribed`.
3. Send `Subscribe` with the desired `shapes`, channels and both mint lists (empty lists included). Wait for its `Reply` `subscribed`. This replaces any mint scope that a resumed session restored.
4. Send `GetActiveRfqs` and `GetMyQuotes { scope: live }`. `ActiveRfqs` supplies each RFQ's taker and market PDA for the quote preimage. The SDK follows every live quote page before reporting readiness.

Data plane, `/maker/data`:

5. Send `GetMmSummary`. Owner pushes start after it is answered.

These reads span live server state and the database. They are not an atomic snapshot. Then, in the strategy:

6. Rebuild the live position book. Apply revisions from `MmSummary`. If it has a continuation, read all `GetMakerPositions` pages with `status: ["open", "funded"]`. Historical positions remain an explicit read. Preserve newer push revisions received during paging.
7. Book money from position rows. `premium_atoms` is what you paid at open, fee included (positive), or received (negative). `QuoteUpdate` `filled` has no fee or premium amount.
8. Reconcile unfinished orders. For each local order with no terminal outcome that is not in the Live set, send `GetOrderStatus` and wait for its response before sending the next. Stop at the first `Reply` `error`. Fix the cause and restart the loop from that order. `pending` and `unknown` keep the order as an open obligation. `confirmed` gives the `position_pda`; book it from the position row.
9. Drop signed quotes from before the disconnect. Sign new ones with a fresh `valid_until`, `nonce` and `order_id`.

An empty Live set, a timeout and `unknown` do not prove that an order did not execute.

`TradeExecuted` is a live hint, not authoritative. The DB-backed reads (`GetMmSummary`, `GetMakerPositions`, `GetMyTrades`) are the recovery authority. On any doubt, re-read rather than trusting the last live push. Also reconcile via `GetMmSummary` after your own transactions and when you detect drift, not on a timer.

---

## Indicative pricing workflow

Indicative pricing covers covered calls and cash-secured puts only. Each request names one taker `side`: `sell` asks what you pay a taker who writes the option, `buy` what you charge a taker who buys it. Both reach sessions subscribed to `rfqs`. Echo `side` in the response; a response without it does not parse, and repeated parse errors close the connection. The server publishes the median of maker prices per strike. An indicative is a per-strike price of one physical option, so these messages name it by `kind` (`call` or `put`) and `side`; every other message speaks in `terms` and legs.

### Request from taker-side cache (server -> maker)

```json
{
  "type": "IndicativePricesRequest",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000021",
    "market_descriptor": {
      "program_id": "33Ezs5eoa16QyPW8wifnyz2nCyMEcq2crqkVBNjnTE8U",
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
      "underlying_mint": "So11111111111111111111111111111111111111112",
      "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
      "expiry_ts": 1710600000
    },
    "kind": "call",
    "side": "sell",
    "strikes": [
      "150000000000",
      "160000000000"
    ]
  }
}
```

### Response (maker -> server)

```json
{
  "type": "IndicativePricesResponse",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000021",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "kind": "call",
    "side": "sell",
    "prices": [{ "strike": "150000000000", "price": "4200000000" }]
  }
}
```

### Indicative rules

- **Timing.** The server asks every market about every 30 seconds, once per side. A `request_id` stays open for 5 seconds; a response after that, or for an unknown `request_id`, is dropped without an error.
- **One answer per request.** Only your first response to a `request_id` counts. Each round replaces the previous one: the published price per strike is the median of the answers that round.
- **Partial and empty answers.** Price any subset of the requested strikes; strikes not in the request are ignored. An empty `prices` means you abstain this round; it does not clear other makers' prices. A strike nobody prices shows `price: null` to takers.
- **Strikes.** A request carries the strike ladder the taker sees, usually 4 to 10 strikes, at most 1000.
- **Price.** Per one unit of the underlying, `1e9`-scaled, gross like a `Quote` price; there is no size. The server applies the protocol fee when it shows the price to takers.
- **Freshness.** Takers see a market's indicatives as `stale` 60 seconds after the last round any maker answered.
- **Rate limits.** A response the server accepts does not count against any rate limit. A late or unknown one counts against the session message bucket, which for a registered maker rejects excess frames instead of closing the connection.
- **Commitment.** Indicatives are not binding and never become orders.

---

## Errors

Errors come as `Error` (connection-level) or as a `Reply` `error` (request-correlated).
See [WS common conventions](ws-common.md) "Error format" for the envelope.

Parsing rule for maker integrations:

1. Handle `Reply` `error` where you pass `request_id` (e.g. query requests, `Subscribe`).
2. Handle `Error` for connection-level failures (auth, WS errors, unknown request).
3. For both, switch on `ServerError.type`.
4. If `type == "Generic"`, switch on `data.code`.
5. The set of error codes is closed. A frame whose code is not in the catalog does not match the 1.0.0 schema; treat it as a version mismatch.

Every typed `ServerError` variant and its `data` is in the [ServerError catalog](ws-common.md#servererror-catalog).

Quote-specific validation failures are sent as `QuoteUpdate` `rejected` with a typed `reason`; see [QuoteRejectReason](#quoterejectreason).

`Generic` codes are listed, with their frames, in the [WS error code catalog](ws-common.md#ws-error-codes); match on `code`. The codes introduced by packages and queries are:

| Code | Meaning |
|---|---|
| `unsupported_protocol_version` | `Hello.protocol_version` is not `1.0.0`; the server closes with `4006` |
| `invalid_limit` | A page `limit` is outside the range of its request |
| `package_not_allowed` | The pair's `shapes` do not allow the RFQ's package |
| `invalid_strikes` | A leg strike is off the underlying mint's strike tick |
| `missing_tick_for_underlying_mint` | The underlying mint has no strike tick |

Operational handling recommendations:
- for `RateLimited`: send again after `retry_after_ms`. A quote rejected with reason `rate_limited` carries the delay only in its `message` text: wait at least `1 / per_second` of `Welcome.rate_limits.liquidity_provider`, then retry with exponential backoff and jitter. An authenticated maker connection stays open; before authentication the `connection` bucket closes it with `4003`. See [Rate limits and admission](ws-common.md#rate-limits-and-admission).
- for `session_replaced`: another connection replaced this session — stop; do not auto-reconnect in a loop.
- for `parse_error`: treat as payload bug and stop retries until fixed.
- for `too_many_parse_errors`: reconnect only after fixing payload/codec mismatch.
- for `unsupported_protocol_version`: upgrade the client. Retrying does not help.

---

## Enums reference

### RfqCloseReason

| Value | Meaning |
|-------|---------|
| `expired` | RFQ expired without fill |
| `taker_cancelled` | Taker cancelled the RFQ |
| `filled` | RFQ was filled on-chain |
| `market_expired` | The underlying market expired |
| `no_eligible_makers` | No maker could receive the RFQ; sent to the taker only |
| `server_shutdown` | A graceful server stop closed the RFQ before its order reached the keeper; your orders end with `lost` |

### QuoteCancelReason (in the `cancelled` state)

| Value | Meaning |
|-------|---------|
| `requested` | Your own `CancelQuote` / `CancelAllQuotes` removed it |
| `replaced` | Your newer quote on the same `(rfq, terms)` took its place |
| `risk_check` | The server cancelled for risk, for example a vault delegate rotation that revoked the signing operator |
| `maker_disconnected` | Session had `on_disconnect: "cancel_quotes"` and disconnected |

### QuoteExpiryReason (in `refresh_requested` and `expired` states)

| Value | Meaning |
|-------|---------|
| `expired` | The quote passed its selection cutoff (`expired` state) |
| `expiring_soon` | The quote reached its refresh point before the settlement-buffer cutoff (`refresh_requested` state) |

### RfqAvailableAgainReason (in `RfqUpdate` `available` and `QuoteUpdate` `released`)

| Value | Meaning |
|-------|---------|
| `signature_timeout` | Taker did not sign in time |
| `tx_failed` | On-chain transaction failed |
| `tx_build_failed` | Transaction could not be built |

When `reason = "tx_build_failed"`, a corresponding `Error` or `Reply` `error` is also sent to
the taker with `generic.code = "tx_build_failed"` and a `message` field
describing what went wrong.

### OnDisconnect (in `Hello`)

| Value | Meaning |
|-------|---------|
| `cancel_quotes` | The server removes the connection's active and retained non-winning quotes on disconnect |
| `keep_quotes` | Resting quotes stay live after disconnect |

### TakerSide (`side`, indicative pricing only)

Indicative requests and responses name a single physical option by `kind` and `side`. Every other frame carries `terms` and a signed price.

| Value | Meaning |
|-------|---------|
| `sell` | The taker writes the option; the maker or vault holds it. |
| `buy` | The taker buys; the maker or vault writes it. |

### PositionStatus (in `GetMakerPositions.status`)

Uses [common paging](ws-common.md#paging).

| Value | Meaning |
|-------|---------|
| `open` | Position created on-chain but maker has not yet escrowed settlement asset. |
| `funded` | The holder called `DepositFundsToPosition`. Settlement asset is escrowed; `WithdrawFundsFromPosition` before expiry returns it and the state to `open`. |
| `liquidated` | Unfunded ITM position seized by a third-party liquidator. |
| `settled` | Position settled at expiry; assets distributed per ITM/OTM outcome, or paid in cash. |

The status filter takes lowercase snake_case strings. `liquidated` applies to single physical options only, `funded` to single physical options and collars.

### PositionState (on position rows)

`state` is `{ "type": ..., ...fields }`.

| `type` | Extra fields |
|-------|---------|
| `open` | none |
| `funded` | none |
| `liquidated` | `settlement_price`, `received` |
| `settled` | `settlement`: `physical { settlement_price, is_otm, received }`, `not_exercised { settlement_price, received }`, `cash { settlement_price, received }` or `collar { settlement_price, zone, received }`; `received { underlying, quote }` is what your side received |
| `terminal_pending` | `slot`, `outcome`: `physical { is_otm }`, `not_exercised {}`, `cash {}`, `collar {}` or `liquidated {}` |

### PositionUpdateType (in `PositionUpdated`)

| Value | Row state |
|-------|---------|
| `created` | `open`. Position opened on-chain. |
| `funded` | `funded`. The holder called `DepositFundsToPosition`. |
| `liquidated` | `liquidated`. Unfunded ITM position liquidated by a third party. |
| `settled` | `settled`. Position settled at expiry. |

Physical transitions: `created` -> `funded` -> `settled`. An unfunded position (`created`) goes to `settled` if OTM and to `liquidated` if ITM. A funded position cannot be liquidated. Cash packages go `created` -> `settled`; a collar settles from `created`, or from `funded` once its holder topped up the call.

See [Protocol Flow](protocol-flow.md) for the physical scenarios.

### RateLimitReason (in typed `RateLimit` error)

| Value | Meaning |
|-------|---------|
| `too_many_active_rfqs_total` | Platform-wide RFQ limit reached |
| `too_many_active_rfqs_per_taker` | Per-taker active RFQ limit reached |
| `too_many_quotes_per_rfq` | Max quotes per RFQ reached |
| `too_many_failed_orders_per_rfq` | `AcceptQuote` refused: too many failed orders on this RFQ are still unresolved. Create a new RFQ |
| `too_many_sessions_per_user` | Too many concurrent sessions |

### CapError

Used in the typed `cap` error, the `rejected` quote reason, `RfqSkipped.cap_detail` and `QuoteCheck.verdict`.

Full variant catalog (`token_oi_cap_exceeded`, `market_oi_cap_exceeded`, `maker_position_cap_exceeded`, `maker_notional_cap_exceeded`, `maker_insufficient_balance`, `maker_balance_empty`, `quote_notional_cap_exceeded`, `maker_quote_notional_cap_exceeded`, `quote_liability_cap_exceeded`, `maker_quote_liability_cap_exceeded`, `caps_unavailable`) with fields and rejection semantics: [caps.md](caps.md#caperror-variants).

---

## Quirks and constraints

Details that are easy to miss in the schemas.

### Multiple quotes per RFQ

When `RfqBroadcast.order_options` is a ladder of several strikes, you can quote each strike independently — each quote needs a distinct `order_id` and `nonce`. Submitting a new quote on the same `(rfq_id, terms)` pair replaces your prior quote on that pair; `live.replaced` (`replaced { order_id }`) tells you which one was displaced. Across all makers, `max_quotes_per_rfq` from `GET /api/v1/venue` bounds the quotes per RFQ.

### `order_options` validation

On a `ladder`, the quote's strike must be one of `strikes`. Anything else returns `invalid_strike`. On `exact`, the quote must carry the RFQ's `terms` exactly, or it returns `quote_identity_mismatch`.

### Subscribe / Unsubscribe

Both require a `request_id`. The ack carries the *diff* of channels added or removed by this call, not the full subscription. For the full set, query `GetSubscriptions`.

### Sessions and disconnects

One active quote connection per maker pubkey. A new quote connection replaces the previous quote connection; the separate data connection is for reads. On replacement, the displaced session gets `Error { generic.code = "session_replaced" }` and is closed.

The client chooses cancel-on-disconnect with `Hello.on_disconnect`. The Rust SDK examples connect with `OnDisconnect::CancelQuotes` and send `CancelAllQuotes` before exiting; production makers should do both, so a crashed or stopped bot leaves no resting quotes. Selected and executing quotes remain obligations. Reconcile `GetMyQuotes { scope: live }` and execution status after reconnect.

A resumed maker auth session restores server-side routing and mint scope. After fresh auth, establish subscriptions again. The managed SDK restores its own desired target after either path by sending `Subscribe` with both mint lists, including empty lists.

### Max message size

32 KB inbound. A larger frame closes the connection without an error frame.

### Nonce

`nonce` is a `u64` baked into the order-id preimage. The server doesn't enforce uniqueness on the nonce itself — it's validated only as part of `sha256(preimage)` matching the submitted `order_id`.

### `order_id` hex

Accepted with or without `0x` prefix; case-insensitive. Must decode to exactly 32 bytes.

### Message ordering after auth

After `AuthSuccess`, the server sends `Snapshot` before any broadcast events. You can safely initialise state from `Snapshot` before processing push messages.

### `is_taker_buy`

In the order-id preimage, `is_taker_buy` is `1` when the taker holds the position on chain. See [Order id preimage](#order-id-preimage).

### `gross_price` in preimage

The `gross_price` at preimage offset 94 is `|price|` of the `Quote`: the premium per package unit, 1e9 scale. `premium_atoms` in position data includes the protocol fee on the paying side, so it is not derivable from the wire `price` alone. The fee formula is under [Collateral, fees and settlement](#collateral-fees-and-settlement).

---

## Related

- [Maker quickstart](../quickstart/maker-quickstart.md)
- [Maker wire examples](../quickstart/maker-wire-examples.md)
- [WS common conventions](ws-common.md)
