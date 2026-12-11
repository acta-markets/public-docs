# Acta Taker API Reference

## Endpoint

```
wss://devnet-api.acta.markets/taker
wss://beta-api.acta.markets/taker
```

The examples use sample values. Send real base58 addresses, UUIDs, order IDs (64 hex characters, optional `0x`) and timestamps.

## Wire rules

The protocol version is `1.0.0`. The wire is closed:

- Every field is present on every frame. A value that may be absent is a nullable field, for example `settlement_price: null` on a market that is not settled.
- State-dependent shapes are tagged unions (`terms`, `state`, `settlement`, `role`, query filters, cursors).
- A client sends all required fields. The server rejects unknown message types, unknown enum values and missing fields.
- Amounts are [decimal strings](ws-common.md#numbers). Prices and strikes are `u64` with a `1e9` scale. Quantities are underlying atoms. Premiums and collateral are quote atoms. Timestamps are Unix seconds unless the field name ends in `_ms`.

Envelope, units and error codes: [WS common conventions](ws-common.md).

## Connection flow

```
Connect -> Hello -> Welcome -> Auth -> AuthSuccess -> Snapshot -> Subscribe -> ...
```

Auth is one of:
- **Resume** (returning user): `ResumeAuth { session_id }` -> `AuthSuccess`
- **Fresh sign**: `StartAuth { pubkey }` -> `AuthRequest` -> `AuthChallenge` -> `AuthSuccess`

### Hello and Welcome

`Hello` must be the first client message. The server waits `5000ms` for it. A client that sends another message first gets `hello_required`; a missing `Hello` gets `hello_timeout` and close `4005`.

```json
{
  "type": "Hello",
  "data": {
    "protocol_version": "1.0.0",
    "on_disconnect": "keep_quotes",
    "client_name": "my-app",
    "client_version": "0.1.0"
  }
}
```

| Field | Rule |
|---|---|
| `protocol_version` | Must be exactly `1.0.0`. |
| `on_disconnect` | `cancel_quotes` or `keep_quotes`. Required on every connection. It sets how a maker's quotes are handled on disconnect. |
| `client_name`, `client_version` | Required strings. |

`Hello` accepts no other fields. A second `Hello` gets `hello_already_sent`. Any other `protocol_version` gets an `Error` with `unsupported_protocol_version`, then the server closes the connection with code `4006`. There is no feature negotiation.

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
      "wallet": { "per_second": 50, "burst": 100 },
      "rfqs": { "per_second": 10, "burst": 20 },
      "queries": { "per_second": 20, "burst": 40 },
      "liquidity_provider": null
    }
  }
}
```

`min_quote_validity_seconds` and `settlement_buffer_seconds` are the venue's quote window, also served by `GET /api/v1/venue`. `rate_limits` are this connection's message budgets; see [Rate limits and admission](ws-common.md#rate-limits-and-admission).

### Connection policy defaults

- `auth_deadline`: `15s` after the auth challenge was issued
- `idle_timeout`: `90s`
- server WebSocket ping interval: `30s`
- max consecutive parse errors before close: `3`
- max message size: `32 KiB`
- max connections per IP: `50`

Rate limits: [Rate limits and admission](ws-common.md#rate-limits-and-admission). Retry with exponential backoff and jitter.

### Taker auth lifecycle

- Taker auth is lazy: `StartAuth` and `ResumeAuth` can be sent right after `Welcome` or later.
- `Snapshot` is sent after `AuthSuccess`.

### ResumeAuth (session resume)

```json
{ "type": "ResumeAuth", "data": { "session_id": "6d1f0c2a-9b7e-4a35-8c41-2e5f7a9b0d13" } }
```

The server answers with `AuthSuccess` if the session is valid, or `AuthError { reason: "session_expired", message }` if it is invalid, expired or revoked. On `AuthError`, fall back to `StartAuth`.

A failed `ResumeAuth` counts as an auth attempt. The default allows three failed attempts; the fourth gets `too_many_auth_attempts` and the connection closes.

**Session lifetime:**
- Sessions have a default TTL of 24 hours and survive WebSocket disconnects.
- `expires_at` extends on activity (sliding window) up to an absolute maximum of 7 days.
- Persist `session_id` and `expires_at`, and use `ResumeAuth` on reconnect while `now < expires_at`.

### StartAuth / AuthRequest / AuthChallenge (fresh sign)

```json
{ "type": "StartAuth", "data": { "pubkey": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84" } }
```

```json
{
  "type": "AuthRequest",
  "data": {
    "challenge": "Acta RFQ Authentication\n\nSign this message to authenticate your wallet.\n\nWallet: 5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84\nNonce: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\nIssued At: 2026-09-15T00:00:00Z\n"
  }
}
```

Validate the challenge ([What to sign](ws-common.md#what-to-sign)), sign its UTF-8 bytes with the wallet key, and reply:

```json
{
  "type": "AuthChallenge",
  "data": {
    "challenge": "Acta RFQ Authentication\n\nSign this message to authenticate your wallet.\n\nWallet: 5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84\nNonce: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\nIssued At: 2024-03-09T12:00:00Z\n",
    "signature": "5V994XKESUifbX9zQ5ydLfse5Mkghbnb9E1yPgwmmbq3UNj4rfunARGjRD2Qyxbhjt8CfKD3UesBhJ7PWuMqVovG",
    "pubkey": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84"
  }
}
```

### AuthSuccess

```json
{
  "type": "AuthSuccess",
  "data": {
    "session_id": "6d1f0c2a-9b7e-4a35-8c41-2e5f7a9b0d13",
    "expires_at": 1710086400,
    "role": {
      "type": "taker"
    }
  }
}
```

`expires_at` is the resume credential deadline in Unix seconds, not the lifetime of the authenticated socket. `role` is `{ "type": "taker" }` for a taker. Persist `session_id` and `expires_at`.

### AuthError

```json
{
  "type": "AuthError",
  "data": {
    "reason": "session_expired",
    "message": "session expired"
  }
}
```

`reason` is a code from the [WS error code catalog](ws-common.md#ws-error-codes). `message` is a required string.

### Subscribe

```json
{
  "type": "Subscribe",
  "data": {
    "request_id": "4e9a2b17-8c6d-4f31-a5e0-7d3b1c9f2a64",
    "channels": [
      "chain_events",
      "trades"
    ],
    "shapes": {
      "physical_single": true,
      "collar": false,
      "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
    },
    "underlying_mints": { "type": "all" },
    "quote_mints": { "type": "all" }
  }
}
```

Every field is required.

- `channels`: `stats`, `rfqs`, `trades`, `chain_events`, `markets`, `vaults`. A taker needs none of them for its own RFQ, quote and order events, which arrive on the session. See [Supported channels](ws-common.md#supported-channels).
- `shapes`: `{ physical_single, collar, cash }`, see [`MarketInfo`](ws-common.md#marketinfo). The server applies it to maker and vault sessions only; it does not filter what a taker receives.
- `underlying_mints`, `quote_mints`: mint scopes. `{ "type": "all" }` follows every mint, `{ "type": "only", "mints": [...] }` only those; `only` with no mints follows none. `Subscribe` replaces both scopes together.

The server answers with a `Reply` `subscribed { channels }`, listing the channels this request added. Subscriptions do not persist across WebSocket disconnects; resend `Subscribe` after reconnect.

### Snapshot (server -> taker)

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

`Snapshot.markets` lists the active markets as [`MarketInfo`](ws-common.md#marketinfo). `shapes` lists what the pair allows and the market opens now: `physical_single`, `collar`, and cash packages of `cash.min_legs` to `cash.max_legs` legs with every `|ratio|` at most `cash.max_ratio` (`cash` is `none` for no cash packages). A market that opens nothing is not listed. Use `GetMarketDescriptors` for the descriptor with `program_id` and oracle PDAs.

---

## Message index

### Client -> Server

- `Hello`, `ResumeAuth`, `StartAuth`, `AuthChallenge`, `Logout`
- `Subscribe`, `Unsubscribe`, `Ping`
- `AddMints`, `RemoveMints`, `AddChannels`, `RemoveChannels`
- `RfqRequest`, `AcceptQuote`, `CancelRfq`, `SubmitSignedSponsoredTx`
- `GetIndicativePrices`, `GetEarnSummary`, `GetTokenMarketsInfo`
- `GetMarkets`, `GetMarketDescriptors`, `GetExpiries`, `GetTokens`
- `GetPositions`, `GetMyActiveRfqs`, `GetOrderStatus`, `GetSubscriptions`
- `GetTokenCaps`
- `RedeemInvite`, `ClaimReferralCode`, `GetMyReferralInfo`

### Server -> Taker (direct)

- `Welcome`, `LogoutSuccess`
- `AuthRequest`, `AuthSuccess`, `AuthError`
- `Snapshot`, `ReferenceChanged`
- `Reply`
- `RfqCreated`, `QuoteReceived`, `QuotesUpdate`
- `SponsoredTxToSign`, `OrderUpdate`
- `RfqUpdate` (`available`, `closed`)
- `PositionUpdated`
- `IndicativePrices`, `EarnSummary`
- `RequireInvite`, `InviteRedeemed`, `ReferralCodeClaimed`, `MyReferralInfo`
- `SubscriptionUpdated`
- `Error`, `Pong`

### Server -> Taker (responses / query results)

- `Markets`, `MarketDescriptors`, `Expiries`, `Tokens`
- `Positions`, `MyActiveRfqs`, `OrderStatus`, `Subscriptions`
- `TokenCaps`, `TokenMarketsInfo`

### Server -> Taker (broadcast if subscribed)

- `TradeExecuted`, `StatsUpdate`, `ChainEvent`
- `MarketCreated`, `MarketFinalized`
- `VaultCatalogChanged`, `VaultProjectionAdvanced` (`vaults` channel; see [ws-common](ws-common.md#vaultcatalogchanged))

---

## Packages and terms

`terms` is the package you get: a `settlement` and one to four legs. Strikes are `1e9`-scaled decimal strings; `ratio` is a signed integer, `±1` to `±4`, positive when you are long the leg.

```json
{
  "settlement": "physical",
  "legs": [{ "kind": "call", "strike": "136000000000", "ratio": -1 }]
}
```

| `settlement` | Legs | Market |
|---|---|---|
| `physical` | one leg, ratio `-1` to write it or `+1` to buy it: a covered call is `call K -1`, a cash-secured put `put K -1` | the pair's market for the expiry |
| `physical` | a collar: `put K1` and `call K2`, opposite ratios `±1`, `K1 < K2` | the pair's market for the expiry |
| `cash` | one to four legs, call ratios summing to zero, payoff not constant | the pair's market for the expiry |

Selling a package is its legs negated. A call spread you buy is `call 150 +1, call 160 -1`; the one you sell is `call 150 -1, call 160 +1`. A protective collar for a holder of the underlying is `put K1 +1, call K2 -1`; the reverse collar is its negation. Legs may arrive in any order; the server sorts them by strike, then `call` before `put`, and echoes them in that order.

A vault session needs `BUY_FROM_MAKERS` for a package it holds and `OPEN_AS_WRITER` for one it writes; a cash package whose holder depends on the price needs both. Without the bit the request fails with `vault_authorization_failed`. A vault pays premium from its quote leg; see the [vault operator guide](../quickstart/vault-operator-guide.md).

Admission rules for `RfqRequest`:

- The pair must allow the package, otherwise `package_not_allowed`. `MarketInfo.shapes` lists what it allows: `physical_single`, `collar`, and cash packages, when `cash` is `legs`, whose leg count is within `min_legs..=max_legs` and whose every `|ratio|` is at most `max_ratio`.
- Every leg strike must be a multiple of the underlying's `strike_tick` (a `TokenInfo` field, `1e9`-scaled), otherwise `invalid_strikes`. A missing tick fails with `missing_tick_for_underlying_mint`.
- Physical strikes must give a positive collateral amount that fits on chain (`invalid_strike_notional`).
- `quantity` must satisfy the underlying's size rule (`invalid_quantity_size_rule`).
- You must hold what your side locks: see [Collateral](#collateral-and-premium).

A single physical option is a strike ladder: makers may quote it at the requested strike or up to four neighbouring strikes, listed in `RfqCreated.order_options.strikes`. Every other package is quoted exactly as requested.

### Prices

A quote's `price` is per package unit, `1e9`-scaled, a signed decimal string: positive means you pay, negative means you receive. Lower is better for you, and `best_price` is the lowest price. `net_price` is the same price after the protocol fee, for display only.

The program opens a package only at a price it admits, so you never receive a quote outside these rules:

- A single physical option: positive when you buy, negative when you write, never zero.
- A cash package: the side that pays holds the position on chain, and pays less than the most it can gain.
- A collar: the side long the put holds the underlying and is the writer on chain; either side may pay, and the price may be zero. A paying writer pays less than `K1`.

### Collateral and premium

With `quote(x) = x * quantity * 10^quote_decimals / (1e9 * 10^underlying_decimals)`:

- Single option: the writer locks `quantity` underlying for a call and `floor(quote(K))` for a put. A buyer funds the settlement asset before expiry to exercise.
- Cash package: each side locks its own worst case, `ceil(quote(max loss per unit))`, at open. At expiry the holder receives `Σ ratio × intrinsic` from the writer's lock when it is positive, the writer from the holder's lock when it is negative, rounded up; each side gets the rest of its lock back. Cash packages go Open -> Settled; they are never funded or liquidated.
- Collar: the writer locks `quantity` underlying, the holder `floor(quote(K1))`. Below `K1` the holder takes the underlying and the writer the quote; between the strikes both get their deposits back; above `K2` a holder who topped up `quote(K2 - K1)` buys the underlying at `K2`, otherwise the call settles net in the underlying.
- Gross premium `floor(quote(|price|))` goes from the payer to the other side. Single options pay `min(premium fee, volume fee)` on the strike notional; cash packages and collars pay the volume fee on their notional (both locks of a cash package, `quote(K2)` for a collar). The receiver nets `gross - fee`, and a payer covers whatever fee the premium does not. Read both rates from the quote token's `protocol_fees` in `GET /api/v1/tokens`.
- Position rows are from your side: `premium` per unit, `premium_atoms` (quote atoms you paid, fee included, or, negative, received), `collateral` and, once settled, what you `received`.

Example: you sell a put spread, `put 130 +1, put 140 -1` cash, 5 SOL (`quantity = 5000000000`), SOL has 9 decimals and USDC has 6. The 5 SOL in these examples may exceed a deployment's `max_size`; read `size_rule` first.

| Quantity | Value |
|---|---|
| your lock (worst case 10 per unit) | `50000000` (50 USDC) |
| maker's lock | `0` |
| `price` | `-1200000000`: you receive, gross premium `6000000` |
| Volume fee at 10 bps on `50000000` | `50000` |
| You receive (`premium_atoms`) | `-5950000` |
| Settlement price `133` | maker `35000000`, you `15000000` |
| Settlement price `140` or above | maker `0`, you `50000000` |
| Settlement price `130` or below | maker `50000000`, you `0` |

The fee bps in the example are illustrative. `QuoteReceived.net_price` shows the same per-unit result; the position's `premium_atoms` is the exact figure in quote atoms. The maker's `QuoteUpdate` `filled` carries no fee or premium amount.

---

## RFQ flow

### RfqRequest (taker -> server)

```json
{
  "type": "RfqRequest",
  "data": {
    "request_id": "7a4c4b3e-2f1d-4c55-9a51-4f0d0e2b6a42",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "put",
          "strike": "130000000000",
          "ratio": 1
        },
        {
          "kind": "put",
          "strike": "140000000000",
          "ratio": -1
        }
      ]
    },
    "quantity": "5000000000",
    "timeout_seconds": 30
  }
}
```

`request_id` only correlates; it is not the RFQ id. The server assigns `rfq_id` and returns it in `RfqCreated`, which echoes your `request_id`. The reply is exactly one `Reply { request_id, result }`: `accepted`, followed by the `RfqCreated` push, or `error`; see [correlation semantics](ws-common.md#correlation-semantics). Resending the same `request_id` on the same wallet creates nothing new: the server returns the same `RfqCreated`, and if that RFQ already ended, an `RfqUpdate` `closed` follows; this does not depend on prices being available. The same `request_id` with a different market, `terms`, `quantity` or `timeout_seconds` is rejected with `duplicate_rfq_id`. This holds while the server retains the RFQ (`closed_rfq_ttl` after it closes). `createRfq` and `createRfqOnce` in the TypeScript SDK resolve with the `RfqCreated` message. An Active RFQ closes when its taker's connection drops. `quantity` is in underlying atoms for every package. `timeout_seconds` must be within the venue range `min_rfq_timeout_seconds` to `max_rfq_timeout_seconds`; a value outside it is rejected with `invalid_timeout`.

A wallet taker's collateral is checked before broadcast. The wallet's token account must hold the full amount, or the RFQ is rejected with `insufficient_collateral`. If the server cannot read the balance, the RFQ goes ahead and an underfunded fill fails on chain:

- a written call, or a collar you hold the underlying for: `quantity` of the underlying;
- a written put: the strike notional at the highest strike in `terms` and the `order_options` ladder;
- the other side of a collar: the notional at `K1`;
- a cash package: your side's worst case, as under [Collateral and premium](#collateral-and-premium).

A bought single option locks nothing at open. The premium does not count, although it reaches the wallet in the same transaction, before the collateral leaves. For a written call or a collar on wSOL, native SOL counts too: the wSOL balance plus the wallet's SOL, less `1200000` lamports. The transaction wraps the shortfall. The keeper pays the transaction fee and the rent of new accounts.

### Reply (server -> client)

```json
{ "type": "Reply", "data": { "request_id": "7a4c4b3e-2f1d-4c55-9a51-4f0d0e2b6a42", "result": { "type": "accepted" } } }
```

`accepted` means the server accepted `RfqRequest`, `AcceptQuote` or `SubmitSignedSponsoredTx`. It does not mean the order executed; follow the lifecycle pushes. A failure is `result: { "type": "error", "error": <ServerError>, "delivery": ... }`; see [Reply](ws-common.md#reply-the-answer-to-a-command).

### RfqCreated (server -> taker)

```json
{
  "type": "RfqCreated",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 1,
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "put",
          "strike": "130000000000",
          "ratio": 1
        },
        {
          "kind": "put",
          "strike": "140000000000",
          "ratio": -1
        }
      ]
    },
    "request_id": "7a4c4b3e-2f1d-4c55-9a51-4f0d0e2b6a42",
    "expires_at": 1710000030,
    "created_at": 1710000000,
    "order_options": { "type": "exact" }
  }
}
```

`terms` echoes the RFQ. `request_id` is the `request_id` of the `RfqRequest` that created the RFQ; `rfq_id` is the server's id for it. `order_options` is what makers may quote, the same value makers receive in `RfqBroadcast.order_options`. For a single physical option it is `{ "type": "ladder", "strikes" }`, a server-computed strike ladder of the same kind and side whose first strike is the requested one; the number of strikes depends on the market and the index price. For every other package it is `{ "type": "exact" }`: makers quote exactly the requested `terms`.

### QuoteReceived (server -> taker)

```json
{
  "type": "QuoteReceived",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "put",
          "strike": "130000000000",
          "ratio": 1
        },
        {
          "kind": "put",
          "strike": "140000000000",
          "ratio": -1
        }
      ]
    },
    "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
    "price": "-1200000000",
    "valid_until": 1710000350,
    "nonce": "42",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "net_price": "-1194000000"
  }
}
```

- `terms` is the RFQ's `terms`, or for a ladder the same kind and side at one of `order_options.strikes`.
- `price` is the gross price from the maker. It is hash-bound through `order_id`; use it for `AcceptQuote` and all order operations.
- `net_price` is signed like `price`, for display only: your price per unit after the protocol fee, worked out in quote atoms for one whole underlying unit as the program rounds them. Without a fee configuration it equals `price`. The contract computes the authoritative fee at open after token-decimal scaling.

### QuotesUpdate (server -> taker)

The server sends the current executable quote snapshot to the RFQ owner whenever the quote set changes. An empty `quotes` array means no executable quote remains. Each element has the `QuoteReceived` shape.

```json
{
  "type": "QuotesUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "quotes": [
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
        "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
        "price": "-50000000",
        "valid_until": 1710000350,
        "nonce": "42",
        "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
        "net_price": "-49750000"
      }
    ]
  }
}
```

### AcceptQuote (taker -> server)

```json
{
  "type": "AcceptQuote",
  "data": {
    "request_id": "0c9e1d52-6c0b-4f7e-b1a9-7d8f3c2e5a10",
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111"
  }
}
```

### CancelRfq (taker -> server)

```json
{
  "type": "CancelRfq",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "request_id": "b3d5f7a9-1c2e-4f40-8b6d-9e0a2c4e6f81"
  }
}
```

The answer is one `Reply` with the same `request_id`. On success it is `accepted`, and the RFQ, active or awaiting your signature, closes with `RfqUpdate` `closed` and `reason: "taker_cancelled"`. Cancelling an RFQ of yours that is already closed also gets `accepted`. A failure is a `Reply` `error`: `RfqNotFound`, or `Generic` `order_already_submitted` once your signed transaction is queued (resolve it with `GetOrderStatus`).

### SponsoredTxToSign (server -> taker)

```json
{
  "type": "SponsoredTxToSign",
  "data": {
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "tx_base64": "AQABAg...",
    "last_valid_block_height": 312456789,
    "signature_deadline_at": 1710000040
  }
}
```

`tx_base64` is a v0 `VersionedTransaction` with two signature slots. The keeper (fee payer) is slot 0 and the taker is slot 1. The keeper fills slot 0 after you submit. `last_valid_block_height` is the block height the transaction's blockhash is valid through. `signature_deadline_at` is Unix seconds. Byte-level signing: [Taker quickstart](../quickstart/taker-quickstart.md#sponsored-transaction-raw-signing).

### SubmitSignedSponsoredTx (taker -> server)

```json
{
  "type": "SubmitSignedSponsoredTx",
  "data": {
    "request_id": "5f2b8a61-3d4e-4b7c-8e9f-1a2b3c4d5e6f",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "tx_base64": "AQABAg..."
  }
}
```

A failure is a `Reply` `error` whose `delivery` is `not_forwarded` or `unknown`. Unless every submission you made for the order returned `not_forwarded`, resolve it with `GetOrderStatus` before signing anything new. See [Reply](ws-common.md#reply-the-answer-to-a-command).

### OrderUpdate (server -> taker)

Every change to your order after `AcceptQuote`. `order_version` ranks them: accepted `1`, submitted `2`, failed `3`, confirmed `4`; drop one only if its version is lower than what you hold. `confirmed` and `failed` both end the order.

```json
{
  "type": "OrderUpdate",
  "data": {
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "order_version": 4,
    "state": { "type": "confirmed", "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP" }
  }
}
```

| `state` | Meaning |
|---|---|
| `{ "type": "accepted" }` | `SubmitSignedSponsoredTx` was accepted and queued. Not chain confirmation. An exact `AcceptQuote` retry on a locked order may also receive it while its signing payload is built, or after enqueueing. |
| `{ "type": "submitted", "transaction_signature": "5eyk...base58sig" }` | The transaction was sent. |
| `{ "type": "confirmed", "position_pda": "..." }` | Confirmed on chain; this is the resulting position. |
| `{ "type": "failed", "reason": { "type": "rejected_on_chain", "message": "..." } }` | The order did not execute and its transaction cannot land: the submission was never forwarded, or the keeper reported a final failure. Also sent when a selected order falls back (`signature_timeout`, `tx_build_failed`), followed by `RfqUpdate` `available`. An uncertain keeper outcome sends nothing; the order stays `accepted` or `submitted`. |

`reason` is `{ "type", "message" }`: branch on `type`, show `message` (diagnostic text, not an enum). `type` is `rfq_closed` (the RFQ closed while the order waited for its signature), `signature_timeout`, `tx_build_failed`, `sponsored_tx_not_ready`, `unknown_order`, `order_id_mismatch`, `order_already_submitted`, `not_submitted` (the server could not hand the transaction to its keeper), `expired` (`valid_until` passed before it landed), `rejected_on_chain` (the finalized chain rejected it) or `settlement_failed` (the keeper gave up).

No `failed` reason type authorizes a client-side replay. Treat every one as non-retryable and reconcile execution instead.

The keeper retries retryable submission failures within a five-attempt budget. Exhausting it does not prove nonexecution or guarantee a WebSocket `failed` or `RfqUpdate` `available`. An uncertain keeper failure leaves the order queued; only a locally proven-unforwarded failure can reopen or close the RFQ. Follow `RfqUpdate` `available` and `closed`, and query `GetOrderStatus` for unresolved execution. Rollback discards the winner; refresh the available quotes instead of replaying that order.

### OrderStatus (server -> taker)

`GetOrderStatus` is an owner-scoped execution lookup for authenticated takers and makers. It returns the strongest execution evidence currently available for `order_id`:

```json
{
  "type": "OrderStatus",
  "data": {
    "request_id": "e5a7c9e1-2b4d-4c68-9f1a-3c5e7a9b1d48",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "state": { "type": "confirmed", "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP" }
  }
}
```

| `state` | Meaning |
|---|---|
| `{ "type": "pending" }` | The venue still has a pending execution obligation. |
| `{ "type": "confirmed", "position_pda": "..." }` | Execution is confirmed; this is the resulting position. |
| `{ "type": "failed", "reason": { "type", "message" } }` | The order failed, as the `failed` push said; `reason` as in [`OrderUpdate`](#orderupdate-server---taker). Final. |
| `{ "type": "expired" }` | The order never executed and never can: the finalized chain clock passed the quote's `valid_until` plus 60 s, and the listener's complete scan up to that point holds no position for it. |
| `{ "type": "unknown" }` | Available evidence cannot establish the outcome. This is not proof of nonexecution. |

The response has no `order_version`, `rfq_id` or `transaction_signature`. Lookup failures return a correlated `Reply` `error`. Neither an empty position list nor `unknown` authorizes replaying the order; `expired` ends it for good.

### RfqUpdate (server -> taker)

The RFQ's state changes. `state.type` is `available` or `closed` for the taker; `locked` goes only to makers. Per RFQ keep the highest `rfq_version` seen and drop only lower versions; several messages can share one version.

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 3,
    "state": { "type": "available", "reason": "tx_failed", "at": 1710000015 }
  }
}
```

`available.reason` is `signature_timeout`, `tx_failed` or `tx_build_failed`: the selected order did not trade and the RFQ takes quotes and `AcceptQuote` again.

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 4,
    "state": {
      "type": "closed",
      "reason": "filled",
      "winner": {
        "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
        "price": "1200000000",
        "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S"
      },
      "at": 1710000012
    }
  }
}
```

`reason` is `expired`, `taker_cancelled`, `filled`, `market_expired`, `no_eligible_makers` or `server_shutdown`. `no_eligible_makers` means no maker could receive the RFQ (none subscribed, or every one skipped for caps or custody), so the server closes it at once instead of at its timeout. `server_shutdown` means a graceful server stop closed the RFQ before its order reached the keeper; open a new RFQ after reconnecting. `winner` is `{ "type": "none" }` or `{ "type": "winner", maker_owner, price, transaction }`, where `transaction` is `{ "type": "pending" }` until the signature is known, then `{ "type": "sent", signature }`.

### Terminal semantics: OrderUpdate confirmed vs RfqUpdate closed

- `OrderUpdate` `confirmed` is the order-level confirmation: the selected order is confirmed on chain. It carries `position_pda`. `transaction_signature` is delivered earlier, on `submitted`.
- `RfqUpdate` `closed` is the terminal RFQ event. Treat the RFQ as closed for further quoting and accept actions.
- On a fill, takers receive `OrderUpdate` `confirmed` followed by `RfqUpdate` `closed` in close succession.

---

## Positions

### GetPositions (taker -> server)

Uses [common paging](ws-common.md#paging).

Every filter is required. `{ "type": "all" }` for `status` and `null` for `min_expiry_ts` select everything.

```json
{
  "type": "GetPositions",
  "data": {
    "request_id": "f1b3d5e7-9a2c-4d84-8e6a-4b6c8d0e2f59",
    "market_pda": { "type": "all" },
    "underlying_mint": { "type": "all" },
    "status": { "type": "all" },
    "min_expiry_ts": null,
    "limit": 50,
    "cursor": { "type": "start" }
  }
}
```

| Field | Values |
|---|---|
| `market_pda`, `underlying_mint` | `{ "type": "all" }` or `{ "type": "only", "value": "<base58>" }` |
| `status` | `{ "type": "all" }` or `{ "type": "only", "value": [...] }` of `open`, `funded`, `liquidated`, `settled` |
| `min_expiry_ts` | Unix seconds or `null`; positions that expire before it are excluded |

`limit` is required and must be 1 to 200. `cursor` is required: use
`{"type":"start"}` for the first page and `{"type":"after","id":"<next_cursor>"}`
for the next. `Positions.next_cursor` is always present and is null on the final
page. Rows are newest first by creation time and PDA, using an indexed keyset.
Unprojectable rows are logged and skipped; an empty page may still have a cursor.
Keep the filters unchanged while continuing. Invalid limits and cursors return
`invalid_limit` and `invalid_cursor`, without clamping.

`GetPositions.price` is the gross price the maker signed, taken from the on-chain event that opened the position. It is never derived from the net premium. If the server has not verified that event for a position, or later finds a gap in its verified chain history up to it, the whole read fails with a `Reply` `error` (`Generic` code `temporarily_unavailable`). Retry with backoff; it clears once the server has reconciled the chain history.

### GetPositionSummary

Uses [common paging](ws-common.md#paging).

Send `GetPositionSummary` with a request ID and the [common paging fields](ws-common.md#paging).
The reply is `PositionSummary` with the same `request_id` and `summaries`.
Each quote-mint group contains `quote_mint`, `quote_decimals`, `premium_all_time`,
`premium_30d`, `open_positions` and `daily: [{day, premium}]`.
Premium fields are decimal strings in quote atoms, summed from the positions' net premiums.
`daily` contains today and the previous 29 UTC dates in ascending order, including
zero days. The 30-day premium uses that same window. Open count includes open and
funded positions of every package: single options, collars and cash packages.
Different quote mints are never combined.

Each group also carries the wallet's results, computed over its whole history, not a page:

| Field | Meaning |
|---|---|
| `realized_pnl` | Signed quote atoms (`"-1000000"`): over settled positions, what the wallet received at settlement less its collateral and the premium it paid, or plus the premium it received. A physical option settled in the money counts the move past the strike; a collar's underlying is valued at the settlement price. Liquidated positions are not counted. |
| `settled_positions`, `wins`, `losses`, `break_even` | Settled positions in `realized_pnl`, split by the sign of each one's result. |
| `premium_paid_all_time` | Quote atoms paid for bought positions, fee included. |
| `open_sold_positions`, `open_sold_collateral`, `open_sold_annualized_premium` | APR base over open and funded positions where the wallet received the premium: collateral is the notional at the strike for a single option, the wallet's own collateral for a cash package, and for a collar writer its underlying at the call strike; annualized premium is each premium × one year ÷ its term from opening to expiry. APR = `open_sold_annualized_premium / open_sold_collateral`. |

The server caches the SQL aggregate for five seconds per wallet and shares an
in-flight load. No row history or RPC read is needed. Database or metadata failures
return `temporarily_unavailable`; they do not become zero income.

### Positions payload

Uses [common paging](ws-common.md#paging).

`Positions` returns `PositionInfo[]`. Every field is present. `state` is flattened into the row; `settlement` is present only when `state` is `settled`.

Open put spread:

```json
{
  "type": "Positions",
  "data": {
    "request_id": "f1b3d5e7-9a2c-4d84-8e6a-4b6c8d0e2f59",
    "positions": [
      {
        "revision": { "slot": 312456800, "transaction_index": 14, "instruction_index": 2 },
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
            "settlement": "cash",
            "legs": [
              { "kind": "put", "strike": "130000000000", "ratio": 1 },
              { "kind": "put", "strike": "140000000000", "ratio": -1 }
            ]
          },
          "premium": "-1200000000",
          "premium_atoms": "-5970000",
          "collateral": { "type": "quote", "atoms": "50000000" }
        },
        "state": { "type": "open" },
        "quantity": "5000000000",
        "created_at": 1710000012,
        "expiry_ts": 1710600000,
        "underlying_price": { "price": "136000000000", "published_at": 1710300000 }
      }
    ],
    "next_cursor": null
  }
}
```

Settled cash position (settlement price `133`), the same row after settlement:

```json
{
  "revision": { "slot": 312999000, "transaction_index": 3, "instruction_index": 1 },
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
      "settlement": "cash",
      "legs": [
        { "kind": "put", "strike": "130000000000", "ratio": 1 },
        { "kind": "put", "strike": "140000000000", "ratio": -1 }
      ]
    },
    "premium": "-1200000000",
    "premium_atoms": "-5950000",
    "collateral": { "type": "quote", "atoms": "50000000" }
  },
  "state": {
    "type": "settled",
    "settlement": {
      "type": "cash",
      "settlement_price": "133000000000",
      "received": { "underlying": "0", "quote": "15000000" }
    }
  },
  "quantity": "5000000000",
  "created_at": 1710000012,
  "expiry_ts": 1710600000,
  "underlying_price": null
}
```

A settled position carries what your side received, in atoms. A funded 1 SOL covered call struck at 160 USDC that expired out of the money: the holder reads `"state": { "type": "settled", "settlement": { "type": "physical", "settlement_price": "150000000000", "is_otm": true, "received": { "underlying": "0", "quote": "160000000" } } }` and the writer `"received": { "underlying": "1000000000", "quote": "0" }`. The rules are in the [maker reference](maker-api.md).

Field semantics:
- `side`: your side of the position, `{ terms, premium, premium_atoms, collateral }`.
- `state`: an object tagged by `type`: `open`, `funded`, `liquidated { settlement_price, received }`, `settled { settlement }` or `terminal_pending { slot, outcome }`.
- `settlement.type`: `physical` (with `is_otm`), `not_exercised`, `cash` or `collar` (with `zone`: `put`, `between` or `call`, where the fixing fell against the strikes). Each carries `settlement_price` and `received { underlying, quote }`: the atoms of each mint your side received; a cash package moves only quote. `settlement_price` is `1e9`-scaled.
- `liquidated`: an unfunded in-the-money single option closed by a liquidator. The writer is paid as if exercised; the holder's `received` is zero.
- `terminal_pending`: the chain has settled or liquidated the position at `slot` and the server has not sealed that slot yet, usually for under a second. `outcome` is `physical { is_otm }`, `not_exercised` (an unfunded in-the-money buy), `cash`, `collar` or `liquidated`. Display it; the sealed row replaces it.
- `side.terms`: your side's legs; the maker of the same position reads them negated.
- `side.premium`: per package unit, `1e9`-scaled, signed from your side: positive, you paid; negative, you received.
- `side.collateral`: `{ "type": "underlying" | "quote", "atoms" }`, what your side locked at open and in which mint (underlying for a written call or a collar's writer, quote otherwise).
- `side.premium_atoms`: quote atoms you paid at open, protocol fee included (positive), or received (negative). It is the authoritative money figure.
- `underlying_decimals`, `quote_decimals`: token decimals for converting `quantity` and `premium_atoms`.
- `underlying_price`: `{ price, published_at }` or `null`. `price` is the trusted oracle price of the underlying in the quote token, `1e9`-scaled, the one the server prices RFQs with; `published_at` is its publish time in unix seconds. Assets with trading sessions (TSLA, XAU) keep their last price and its old timestamp while the market is closed. `null` means the server has no trusted price, for example after the market was finalized. With `terms` it gives the position's value if it settled now.
- `revision`: the last applied lifecycle event in chain order. See below.
- All amounts are `u64` decimal strings; `side.premium` and `side.premium_atoms` are signed.

### PositionUpdated (server -> taker)

The server pushes `PositionUpdated` to the session of the position's taker (and maker) whenever the position changes. It needs no subscription.

```json
{
  "type": "PositionUpdated",
  "data": {
    "position": {
      "revision": { "slot": 312999000, "transaction_index": 3, "instruction_index": 1 },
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
          "settlement": "cash",
          "legs": [
            { "kind": "put", "strike": "130000000000", "ratio": 1 },
            { "kind": "put", "strike": "140000000000", "ratio": -1 }
          ]
        },
        "premium": "-1200000000",
        "premium_atoms": "-5970000",
        "collateral": { "type": "quote", "atoms": "50000000" }
      },
      "state": {
        "type": "settled",
        "settlement": {
          "type": "cash",
          "settlement_price": "133000000000",
          "received": { "underlying": "0", "quote": "15000000" }
        }
      },
      "quantity": "5000000000",
      "created_at": 1710000012,
      "expiry_ts": 1710600000,
      "underlying_price": { "price": "151000000000", "published_at": 1710000010 }
    },
    "update_type": "settled"
  }
}
```

`update_type` is `created`, `funded`, `liquidated` or `settled`. Cash packages only produce `created` and `settled`. The row is complete, not a delta.

Keep positions by `pda`. Apply a `PositionInfo` from any source (`GetPositions`, `PositionUpdated`) only if its `revision` is newer than the stored one. Compare `(slot, transaction_index, instruction_index)` lexicographically. Equal revisions mean equal state. Updates for one position coalesce to the newest revision, so the stream is not a log of every transition. After a reconnect, re-read with `GetPositions`.

### MyActiveRfqs payload

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "MyActiveRfqs",
  "data": {
    "request_id": "d2f4a6c8-7e9b-4b13-8d5f-0a2c4e6a8b37",
    "rfqs": [
      {
        "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "terms": {
          "settlement": "physical",
          "legs": [
            {
              "kind": "put",
              "strike": "136000000000",
              "ratio": -1
            }
          ]
        },
        "quantity": "20000000",
        "expires_at": 1710000030,
        "state": "active",
        "locked_order_id": null,
        "quotes_count": 3,
        "best_price": "-50000000"
      }
    ],
    "next_cursor": null
  }
}
```

`state` is `active`, `pending_signature` or `enqueued`. `locked_order_id` is the order the RFQ is locked on (`pending_signature` or `enqueued`), otherwise `null`. `best_price` is `null` when no quote exists. It is the best price after the protocol fee, signed like `price`, for display.

### Position lifecycle (taker perspective)

**Covered call and cash-secured put** (physical):

1. The position opens. The taker's collateral is locked and the net premium is paid to the taker.
2. The maker may deposit the settlement asset before market expiry (`funded`).
3. After expiry the market is finalized with an oracle price.
4. If the position is out of the money, the taker gets the collateral back. If it is in the money, the taker receives the maker's settlement asset.
5. If the maker did not fund an in-the-money position, normal settlement fails until a liquidator submits a liquidation transaction. The taker receives the settlement asset when that transaction lands.

These steps are for a covered call or cash-secured put that the taker writes. If you buy a single option, you are the holder: you lock nothing at open and pay the premium. To exercise it, deposit the settlement asset with `DepositFundsToPosition` strictly before expiry. An unfunded in-the-money buy settles as `not_exercised`.

**Collar** (physical): the side long the put locks `quantity` underlying, and the other side, the holder, locks the notional at `K1`. The holder can top up to the notional at `K2` until the market is finalized. Settlement depends on the zone of the fixing: `put`, `between` or `call`.

**Cash packages** (spreads, butterflies, condors, a cash put): each side locks its own worst case in the quote mint at open, and the payer pays the gross premium. After the market is finalized, the payoff `Σ ratio × intrinsic` moves between the two locks in the quote mint, and each side keeps the rest. There is no funding step and no liquidation.

See [Protocol Flow](protocol-flow.md) for the settlement scenarios.

---

## Delivery and recovery

Delivery is best-effort, with loss surfaced as a disconnect. Everything a taker receives except `StatsUpdate` is critical: owner-direct pushes (`RfqCreated`, `QuoteReceived`, `QuotesUpdate`, `RfqUpdate`, `PositionUpdated`, `TradeExecuted`, and the order lifecycle `SponsoredTxToSign` and `OrderUpdate`) and subscribed broadcasts (`ChainEvent`, market events). Each is delivered reliably or, if it cannot be delivered under backpressure, dropped, after which the server closes the connection. A lost critical message therefore always surfaces as a disconnect. Only `StatsUpdate` may drop silently.

After `AuthSuccess`, re-read `GetMyActiveRfqs`, `GetPositions` and `GetOrderStatus` for unresolved orders. These reads have different authorities: live RFQs come from live server state; positions are a chain-derived database projection; the execution lookup combines pending obligations and execution evidence. They are not one atomic snapshot, and absence from a single response does not prove nonexecution.

A successful `ResumeAuth` completes the handoff before `AuthSuccess`: ownership transfers from the previous physical connection of the same auth session. A fresh credential for the same wallet does not perform that transfer.

| Recovered state | Client action |
|---|---|
| Same credential, same `rfq_id` and locked `order_id`, `pending_signature`, signature not sent | Repeat the exact `AcceptQuote` to retrieve the existing signing payload. While building it, the server may return `OrderUpdate` `accepted`. Keep the original signature deadline. |
| `enqueued`, or `SubmitSignedSponsoredTx` already sent | Reconcile execution with `GetOrderStatus`; do not resubmit or sign again automatically. |
| `unknown`, missing RFQ/position, timeout or failed lookup | Keep the outcome unresolved. Missing evidence does not close the obligation. |

Preserve the selected order identity and whether the signature was sent across reconnect. Ignore wallet results that belong to an older connection or selection. A signature timeout arrives as `OrderUpdate` `failed` for the selected order, then `RfqUpdate` `available`.

There is no stream replay cursor. Reconcile entity versions on lifecycle pushes, and apply owner-scoped reads after reconnect. `OrderUpdate` `confirmed` establishes execution; `RfqUpdate` `closed` closes the auction, not every possible unresolved execution record.

---

## Discovery

Taker discovery requests. `request_id` is required on each.

```json
{
  "type": "GetMarkets",
  "data": {
    "request_id": "47bab862-f3fb-45c5-aa90-c9765dc921a4",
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
    "request_id": "946a3660-22ed-4c05-a58f-7e7f38e9ded0",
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
    "request_id": "c2c9ad79-a08c-4512-a2d2-6de6bc221b2f",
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
    "request_id": "a10f7707-4670-4a7c-a39b-2a791ea45d6b",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetMyActiveRfqs",
  "data": {
    "request_id": "e8edc3cc-fff1-45d8-a3d1-411d71eaebb1",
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
    "request_id": "879df2f2-1f46-44a5-ae3a-4f9c1a33ab4c",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111"
  }
}
```

```json
{
  "type": "GetSubscriptions",
  "data": {
    "request_id": "a1a7f155-3347-4422-a57e-9cee5761ef29",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetIndicativePrices",
  "data": {
    "request_id": "fd6aef6c-6ec3-4980-a39b-df683f79ec27",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "kind": "call",
    "side": "sell",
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
    "request_id": "d77c8226-2851-446c-aa6d-7e5343e78486",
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
  "type": "GetEarnSummary",
  "data": {
    "request_id": "968d0453-0567-452c-a61b-34ee24a84512",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetTokenMarketsInfo",
  "data": {
    "request_id": "275a192a-96ad-4798-ac14-0fbc92a589d2",
    "underlying_mint": "So11111111111111111111111111111111111111112",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

`GetExpiries` filters take `{ "type": "all" }` or `{ "type": "only", "value": ... }` (a base58 mint). `GetMarketDescriptors.market_pda` takes the same filter with a base58 market address: ask for the one market you are about to trade rather than for every market. `GetPositions` is described above.

Responses echo the same `request_id`: `Markets`, `MarketDescriptors`, `Expiries`, `Tokens`, `Positions`, `MyActiveRfqs`, `OrderStatus`, `Subscriptions`, `IndicativePrices`, `TokenCaps`, `EarnSummary`, `TokenMarketsInfo`.

`GetMarkets`, `GetMarketDescriptors`, `GetExpiries` and `GetTokens` answer from the server's [reference snapshot](ws-common.md#reference-data): tradable markets only, meaning non-finalized, non-disabled and before the pre-expiry trading cutoff. Closed and finalized markets are on HTTP `GET /api/v1/markets?active=false`. Re-read on [`ReferenceChanged`](ws-common.md#referencechanged).

```json
{
  "type": "Expiries",
  "data": {
    "request_id": "275a192a-96ad-4798-ac14-0fbc92a589d2",
    "expiries_ts": [
      1710600000,
      1711200000
    ],
    "next_cursor": null
  }
}
```

### Discovery strict policy

- Every underlying of an active market needs a configured size rule. If one is missing, `GetMarketDescriptors` and `GetTokens` fail as a whole with `missing_size_rule_for_underlying_mint`.
- `GetMarketDescriptors` also fails as a whole (`MarketMetadataIncomplete`) when an active market has no oracle PDA. Partial discovery is not supported.

### MarketDescriptors payload

Uses [common paging](ws-common.md#paging).

`MarketDescriptors` returns `markets: MarketDescriptorInfo[]`:

```typescript
type MarketDescriptorInfo = {
  shapes: ShapeSet;                // as MarketInfo.shapes
  market: {
    program_id: string;
    market_pda: string;
    underlying_mint: string;
    quote_mint: string;
    expiry_ts: number;
  };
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

`size_rule` semantics (per underlying mint, underlying atoms):
- `min_size <= quantity <= max_size`
- `(quantity - min_size) % step == 0`
- if the rule for the market's underlying mint is missing, the server rejects the RFQ with `missing_size_rule_for_underlying_mint`

`size_rule` constrains the underlying quantity on the wire for every package, including cash-secured puts and cash packages, not the quote deposit. Frontends that collect input in quote terms (for example USDC) must convert before sending `RfqRequest`. See [Quantity and collateral by product](ws-common.md#quantity-and-collateral-by-product).

`program_id` is the same on devnet and mainnet. `GET /api/v1/venue` returns the authoritative `program_id`.

### Tokens payload

Uses [common paging](ws-common.md#paging).

```jsonc
{ "type": "Tokens", "data": { "request_id": "uuid", "tokens": [ /* TokenInfo */ ] } }
```

`tokens` lists each mint once; see [`TokenInfo`](ws-common.md#tokeninfo). `role` is `{ "type": "quote" }` or `{ "type": "underlying", "size_rule", "strike_tick", "quote_mints" }`. `strike_tick` is `1e9`-scaled, like strikes. The same objects are served by HTTP `GET /api/v1/tokens`.

---

## Dynamic subscription management

Modify subscriptions without replacing the full set. Both mint lists are required. `AddMints` adds to an `only` scope (an `all` scope already follows every mint). `RemoveMints` drops from an `only` scope; removing a mint from an `all` scope is refused with `mint_not_in_scope`, and removing the last mint leaves `only` with none. `[]` changes nothing for that list.

```json
{ "type": "AddMints", "data": { "request_id": "646c6315-31b7-4339-a6df-d6efe1ad91f6", "underlying_mints": ["So11111111111111111111111111111111111111112"], "quote_mints": [] } }
```

```json
{ "type": "RemoveMints", "data": { "request_id": "51505842-cbf3-4987-aaed-3e3f079a7925", "underlying_mints": ["So11111111111111111111111111111111111111112"], "quote_mints": [] } }
```

```json
{ "type": "AddChannels", "data": { "request_id": "46386d14-f110-4618-ae33-4b439c3f58a3", "channels": ["trades"] } }
```

```json
{ "type": "RemoveChannels", "data": { "request_id": "74287024-dc0a-4ec6-aa38-0684c26e1004", "channels": ["stats"] } }
```

```json
{ "type": "Unsubscribe", "data": { "request_id": "16e5def7-d6e5-45a8-a73a-d29c13c8443b", "channels": ["trades"] } }
```

The four `Add*`/`Remove*` messages respond with `SubscriptionUpdated`, which holds the subscription state after the operation. `Unsubscribe` responds with a `Reply` `unsubscribed { channels }`. `GetSubscriptions` responds with `Subscriptions`, which has the same fields as `SubscriptionUpdated`.

```json
{
  "type": "SubscriptionUpdated",
  "data": {
    "request_id": "16e5def7-d6e5-45a8-a73a-d29c13c8443b",
    "channels": ["markets", "trades"],
    "underlying_mints": { "type": "only", "mints": ["So11111111111111111111111111111111111111112"] },
    "quote_mints": { "type": "all" }
  }
}
```

---

## Invite gating (closed mainnet)

During closed mainnet, takers need an invite code to trade. The server sends `RequireInvite` after auth if the taker is not registered.

### RequireInvite (server -> taker)

```json
{ "type": "RequireInvite" }
```

Unit variant, no `data` field. Sent once after `AuthSuccess` if the taker has not redeemed an invite.

### RedeemInvite (taker -> server)

```json
{
  "type": "RedeemInvite",
  "data": {
    "request_id": "c8e2a4f6-3b5d-4a71-9c0e-5f7a9b1d3e26",
    "code": "abc123"
  }
}
```

The authenticated taker session proves wallet ownership; `RedeemInvite` carries no signature.

### InviteRedeemed (server -> taker)

```json
{
  "type": "InviteRedeemed",
  "data": {
    "request_id": "c8e2a4f6-3b5d-4a71-9c0e-5f7a9b1d3e26",
    "referral_code": "MYCODE"
  }
}
```

After redemption, the taker receives a personal `referral_code` it can share. Response codes use uppercase ASCII letters and digits.

### ClaimReferralCode (taker -> server)

```json
{
  "type": "ClaimReferralCode",
  "data": {
    "request_id": "0ff97f12-fe3c-4f16-ad82-6d6e7e5babc0",
    "code": "mypreferred"
  }
}
```

Claims a custom referral code and replaces the auto-assigned one. The reply is `ReferralCodeClaimed`:

```json
{
  "type": "ReferralCodeClaimed",
  "data": {
    "request_id": "0ff97f12-fe3c-4f16-ad82-6d6e7e5babc0",
    "referral_code": "MYPREFERRED"
  }
}
```

### GetMyReferralInfo (taker -> server)

```json
{ "type": "GetMyReferralInfo", "data": { "request_id": "ef7ee3c7-0323-4b88-a121-e633a995c570" } }
```

```json
{
  "type": "MyReferralInfo",
  "data": {
    "request_id": "ef7ee3c7-0323-4b88-a121-e633a995c570",
    "referral_code": "MYCODE",
    "status": "active",
    "total_invited": 3,
    "invited_this_period": 1,
    "max_invites_per_period": 5,
    "next_slot": { "type": "available" }
  }
}
```

`next_slot` is `available` while `invited_this_period < max_invites_per_period`, otherwise `{ "type": "frees_in", "seconds" }` until the oldest invite of the period frees a slot, or `none` when no invite of the period holds one (a zero limit).

### Invite error types

Invite errors are typed `ServerError` variants, delivered as a `Reply` `error` when the request has a `request_id`.

**`InviteRequired`** is returned when an unregistered taker attempts a trading action.

**`Invite`** (`RedeemInvite` errors). The wire shape is `{ "type": "Invite", "data": "invalid_code" }`.

| Value | Meaning |
|-------|---------|
| `invalid_code` | Code does not exist |
| `code_exhausted` | Code has no remaining uses |
| `code_expired` | Code has expired |
| `code_disabled` | Code has been disabled |
| `code_owner_inactive` | Code owner is inactive |
| `code_owner_blacklisted` | Code owner is blacklisted |
| `already_registered` | Taker already registered |
| `internal_error` | Server error |

**`Claim`** (`ClaimReferralCode` errors):

| Value | Meaning |
|-------|---------|
| `not_registered` | Taker not registered (must redeem an invite first) |
| `invalid_format` | Code format invalid |
| `code_taken` | Code already claimed by another user |
| `reserved` | Code is reserved |
| `internal_error` | Server error |

---

## Token caps

Platform-level open interest, notional and spread-liability caps. Use them to show remaining capacity. No authentication required.

### GetTokenCaps (taker -> server)

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "GetTokenCaps",
  "data": {
    "request_id": "9b538045-696d-4d85-a339-18ae04aa6792",
    "include_markets": true,
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

`include_markets` is required. The server ignores it and always returns every configured cap.

### TokenCaps (server -> taker)

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "TokenCaps",
  "data": {
    "request_id": "9b538045-696d-4d85-a339-18ae04aa6792",
    "tokens": [
      {
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "symbol": "SOL",
        "used": "500000000000",
        "max": "1000000000000",
        "utilization": 0.5
      }
    ],
    "markets": [
      {
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "used": "100000000000",
        "max": "250000000000",
        "utilization": 0.4
      }
    ],
    "quotes": [
      {
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "symbol": "USDC",
        "used": "2000000000",
        "max": "10000000000",
        "utilization": 0.2
      }
    ],
    "quote_liabilities": [
      {
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "symbol": "USDC",
        "used": "120000000",
        "max": "1000000000"
      }
    ],
    "next_cursor": null
  }
}
```

All four arrays are always present and may be empty. Amounts are `u64` decimal strings: underlying atoms for OI, quote atoms for notional and liability. `quote_liabilities` reports the quote liability per quote mint: the quote makers locked, their own side of every cash package and the put notional of every collar they hold. `policy` is a tagged union: `unlimited` (counted, no enforced budget) or `limited` with `max_liability` and `headroom`. See [Capacity limits](caps.md) for the semantics of each cap.

---

## TokenMarketsInfo

`GetTokenMarketsInfo { request_id, underlying_mint }` is available after `Welcome` without authentication. It returns one market-page snapshot:

```json
{
  "type": "TokenMarketsInfo",
  "data": {
    "request_id": "9b538045-696d-4d85-a339-18ae04aa6792",
    "underlying_symbol": "SOL",
    "underlying_decimals": 9,
    "quote_symbol": "USDC",
    "quote_decimals": 6,
    "size_rule": { "min_size": "100000000", "max_size": "10000000000", "step": "100000000" },
    "reference_price": "150000000000",
    "session": { "type": "continuous" },
    "markets": [
      {
        "shapes": {
          "physical_single": true,
          "collar": false,
          "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
        },
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "expiry_ts": 1710600000,
        "indicatives": [
          {
            "kind": "call",
            "side": "sell",
            "freshness": { "type": "fresh", "updated_at": 1710000000 },
            "strikes": [{"strike": "160000000000", "price": "50000000"}]
          }
        ]
      }
    ],
    "next_cursor": null
  }
}
```

`reference_price` is the backend-validated underlying/quote spot, `1e9`-scaled. `session` says whether the underlying's price feed trades now: `continuous` (around the clock), `open { closes_at }`, `closed { opens_at }` (Unix seconds), `closed_indefinitely` (no session in the next two weeks) or `unknown` (Pyth publishes no schedule for the feed, or it is not loaded yet). Outside a session `reference_price` and the oracle are the last published price, and RFQs still price against it. `indicatives` has one entry per `kind` (`call` or `put`) and taker `side` with data, `call` first. Each strike's `price` is `{ "type": "quoted", "price" }` with the median of the makers' non-binding indicative premiums per underlying unit, `1e9`-scaled, as the taker sees it. For `side: "sell"` it is net of the protocol fee (what the writer receives); for `side: "buy"` it is the gross price the buyer pays. It is an estimate, not an executable quote. Size-rule quantities are underlying atoms. Examples illustrate units, not current prices or limits.

The response does not echo `underlying_mint`; keep it with the request ID. Use spot and premiums from the same response for an APR estimate, and suppress the estimate when the indicative is stale or missing. `freshness` describes the maker indicative premiums, not the oracle spot: `{ "type": "no_data" }` before any maker answered, otherwise `fresh` or `stale` with `updated_at` (Unix seconds). The response has no oracle publish timestamp, confidence or age.

The backend owns Pyth/Hermes access and price validation. A browser does not need a Pyth key. This endpoint supplies a current snapshot, not historical chart data or a binding execution quote.

**Failure behavior:** missing size rules, incomplete metadata or unavailable oracle prices return a `Reply` `error` with the request's `request_id` (for example `OraclePriceNotReady`). An underlying without active markets returns a `Reply` `error` with `market_not_found`. Show unavailable data and discard stale responses by request ID.

## Indicative prices

Indicative prices exist for single physical options only: `kind` is `call` (a covered call) or `put` (a cash-secured put), per taker `side`. `price` is the median of maker indicatives per strike: net of the protocol fee for `sell`, the gross price paid for `buy`; `null` when no maker priced the strike. Packages have no indicatives, because their price depends on every leg the taker selects. A pair that does not allow `physical_single` returns `package_not_allowed`.

### GetIndicativePrices (taker -> server)

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "GetIndicativePrices",
  "data": {
    "request_id": "b8b91cb9-0fd1-4476-a0eb-12fd63557eff",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "kind": "call",
    "side": "sell",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

### IndicativePrices (server -> taker)

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "IndicativePrices",
  "data": {
    "request_id": "b8b91cb9-0fd1-4476-a0eb-12fd63557eff",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "kind": "call",
    "side": "sell",
    "freshness": {
      "type": "fresh",
      "updated_at": 1710000000
    },
    "strikes": [
      {
        "strike": "450000000000",
        "price": "5000000"
      },
      {
        "strike": "460000000000",
        "price": null
      }
    ],
    "next_cursor": null
  }
}
```

---

## Earn summary

Aggregated earn data per asset and `kind` (`call` or `put`): APR range, capacity utilization, nearest market. Rows are ordered by underlying mint, quote mint, then `kind`, `call` first. No authentication required.

### GetEarnSummary (taker -> server)

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "GetEarnSummary",
  "data": {
    "request_id": "941f7bc7-5562-4ae2-a853-2bfbd9da245a",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

### EarnSummary (server -> taker)

Uses [common paging](ws-common.md#paging).

```json
{
  "type": "EarnSummary",
  "data": {
    "request_id": "941f7bc7-5562-4ae2-a853-2bfbd9da245a",
    "assets": [
      {
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "underlying_symbol": "SOL",
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "quote_symbol": "USDC",
        "kind": "call",
        "apr": { "min": 5.2, "max": 18.7 },
        "cap": { "used": "45000000000", "max": "100000000000", "utilization": 0.45 },
        "strikes_count": 3,
        "nearest_market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "markets_count": 2,
        "nearest_expiry_ts": 1710600000
      }
    ],
    "computed_at": 1710000000,
    "next_cursor": null
  }
}
```

Field semantics:
- `apr`: `null` while no strike has a fresh indicative premium, otherwise `{ "min", "max" }`, an annualized percentage rate range across active strikes.
- `cap`: the underlying's open-interest cap `{ "used", "max", "utilization" }`, or `null` while the caps snapshot lacks the token. `used` and `max` are underlying atoms, `max` `"0"` is unlimited; `utilization` is not clamped to 1.0 and may exceed it after limits are tightened. See [caps](caps.md#monitoring-caps).
- `nearest_market_pda`: market with the nearest expiry. Use it to navigate to the market page.
- `nearest_expiry_ts`: Unix seconds of the nearest market expiry.
- `computed_at`: Unix seconds when the summary was computed.

---

## Broadcast messages

Delivered when subscribed to the channel.

```json
{
  "type": "TradeExecuted",
  "data": {
    "trade": {
      "id": "fb615fb5-33c0-4018-a3cf-39a5b4cf9088",
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
      "terms": {
        "settlement": "physical",
        "legs": [
          {
            "kind": "call",
            "strike": "136000000000",
            "ratio": -1
          }
        ]
      },
      "quantity": "5000000000",
      "price": "-50000000",
      "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
      "maker_pda": "HYe9CryCnQ3ZviCwoG8X7REFoSBK7HCjrhWWMpNtTah1",
      "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
      "executed_at": 1710000012
    }
  }
}
```

`trade.terms` are your legs and `trade.price` the signed price per package unit, 1e9 scale, positive when you paid. `TradeExecuted` is a best-effort live hint. Merge it with authoritative history by `trade.id`; do not derive counts from frame counts.

```json
{ "type": "ChainEvent", "data": { "event_type": "PositionSettled", "signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S", "instruction_index": 2, "slot": 312999000, "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP" } }
```

`event_type` is `PositionOpened`, `MarketCreated`, `MarketFinalized`, `MakerRegistered`, `PositionSettled` or `PositionLiquidated`. A chain event is identified by `(signature, instruction_index)`.

```json
{ "type": "MarketFinalized", "data": { "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi", "settlement_price": "133000000000" } }
```

`MarketCreated` carries a [`MarketInfo`](ws-common.md#marketinfo) as `data`. `StatsUpdate` carries `{ "stats": GlobalStats }` with `usd` (`{ notional_24h, premium_24h, priced_trades_24h }` or `null`), `total_volume_24h`, `total_trades_24h`, `structure_trades_24h`, `total_price_24h`, `active_markets`, `active_makers` and `active_rfqs`.

---

## Authentication requirements

### Does not require auth

- `GetMarkets`
- `GetMarketDescriptors`
- `GetExpiries`
- `GetTokens`
- `GetTokenCaps`
- `GetIndicativePrices`
- `GetEarnSummary`
- `GetTokenMarketsInfo`
- `GetSubscriptions`
- `AddMints`, `RemoveMints`, `AddChannels`, `RemoveChannels`
- `ResumeAuth`, `StartAuth`, `AuthChallenge` (these perform auth)

### Requires auth

- `GetPositions`
- `GetMyActiveRfqs`
- `GetOrderStatus`
- `RfqRequest`, `AcceptQuote`, `CancelRfq`, `SubmitSignedSponsoredTx`
- `Subscribe`, `Unsubscribe`
- `RedeemInvite`, `ClaimReferralCode`, `GetMyReferralInfo`

### Requires auth + invite

- `RfqRequest` (the server returns `InviteRequired` if the taker has not redeemed an invite)

---

## Errors

Errors arrive as `Error` (connection-level) or as a `Reply` with `result.type: "error"` (request-correlated). See [WS common conventions](ws-common.md#error-format) for the envelope.

```json
{
  "type": "Reply",
  "data": {
    "request_id": "1e3a5c7e-9b0d-4f26-8a4c-6e8a0c2e4f93",
    "result": {
      "type": "error",
      "error": {
        "type": "Generic",
        "data": {
          "code": "invalid_quantity_size_rule",
          "message": "quantity violates min/max/step"
        }
      },
      "delivery": "not_applicable"
    }
  }
}
```

`delivery` is `not_applicable` except for `SubmitSignedSponsoredTx` and `SwapSubmit` failures, where it is `not_forwarded` or `unknown`.

Parsing rule for taker integrations:

1. Handle a `Reply` `error` for any request where you passed a `request_id`.
2. Handle `Error` for connection-level failures (auth, WebSocket errors, unknown request).
3. For both, switch on `ServerError.type`.
4. If `type == "Generic"`, switch on `data.code`.

`WsErrorCode` is a closed set. Every code is in the [WS error code catalog](ws-common.md#ws-error-codes).

Every typed `ServerError` variant and its `data` is in the [ServerError catalog](ws-common.md#servererror-catalog).

`Generic` codes a taker meets on `RfqRequest`: `invalid_timeout`, `vault_authorization_failed`, `package_not_allowed`, `invalid_strikes`, `missing_tick_for_underlying_mint`, `invalid_strike_notional`, `invalid_quantity_size_rule`, `missing_size_rule_for_underlying_mint`, `insufficient_collateral`. The catalog lists the market-state and server-state codes.

### RateLimitReason (in typed `RateLimit` error)

| Value | Meaning |
|-------|---------|
| `too_many_active_rfqs_total` | Platform-wide RFQ limit reached |
| `too_many_active_rfqs_per_taker` | Per-taker RFQ limit reached |
| `too_many_failed_orders_per_rfq` | `AcceptQuote` refused: too many failed orders on this RFQ are still unresolved. Create a new RFQ |
| `too_many_quotes_per_rfq` | The RFQ holds the maximum number of quotes |
| `too_many_sessions_per_user` | Too many concurrent sessions |

---

## Related

- [Taker quickstart](../quickstart/taker-quickstart.md): narrative flow and raw sponsored-tx signing
- [Taker wire examples](../quickstart/taker-wire-examples.md): complete JSON session and branch scenarios
- [Taker TS SDK quickstart](../quickstart/web-client-ts-sdk.md)
- [Protocol flow](protocol-flow.md): trade lifecycle, economics, settlement, risk
- [WS common conventions](ws-common.md): units, envelopes, timeouts
- [Capacity limits](caps.md): OI, notional and liability caps
- [Sandbox / Devnet](sandbox.md): endpoints, faucets, program addresses
- [FAQ](faq.md)


`GetMyActiveRfqs` uses [common paging](ws-common.md#paging) over live memory without SQL.

Position summaries use [common paging](ws-common.md#paging) over the cached quote-mint aggregates:

```json
{
  "type": "GetPositionSummary",
  "data": {
    "request_id": "00000000-0000-4000-8000-000000000001",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "PositionSummary",
  "data": {
    "request_id": "00000000-0000-4000-8000-000000000001",
    "summaries": [],
    "next_cursor": null
  }
}
```

An empty `summaries` array means the wallet has no qualifying positions. A failed query returns an error. The per-wallet cache retains one coherent authoritative snapshot for five seconds, including its authority check. Concurrent misses share one SQL load. Data and authority changes become visible at the next cache refresh. An expired result is never returned after a failed refresh.
