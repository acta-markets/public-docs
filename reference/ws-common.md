# Acta WS Common Conventions

## Message envelope

All WS messages use:

```text
{ "type": "MessageType", "data": { ... } }
```

Unit variants have no `data` field, for example:

```json
{ "type": "Logout" }
```

## Encodings and units

### Numbers

One rule covers the WebSocket protocol and the [HTTP API](http-api.md):

- **Token amounts are JSON decimal strings.** Every amount in token atoms or 1e9-scaled
  integers: prices, premiums, leg strikes, quantities,
  collateral, balances, payoffs and returns, fees in atoms, shares, share prices, equity and
  TVL values (`value_1e9`), deposit and withdrawal amounts, notionals, intrinsic values, caps
  and size rules. The quote `nonce` is a full-range `u64` and is a decimal string too. A
  decimal string is canonical: ASCII digits, no leading zero (`"0"`, `"150000000000"`). Only
  signed fields carry a `-`: quote and trade prices, position premiums and intrinsic values
  (`"-5000000000"`); `"-0"` is not canonical.
- **Everything else is a JSON number**: Unix timestamps (`*_ts`, `*_at`, `*_at_ms`,
  `valid_until`, `expires_at`), slots, counts, versions and generations, leg `ratio`, decimals, basis
  points, durations in seconds, rate limits, page limits, and ratios such as `utilization` or
  `apr`. Every integer number is below 2^53, so `JSON.parse` reads it exactly.

The server rejects an amount sent as a number and a number sent as a string. A field has the
same encoding in every message and on both transports.

| Field | Format |
|-------|--------|
| Pubkeys | base58 |
| Signatures | base58 (64 bytes) |
| `order_id` | 64-char hex (optional `0x` prefix) |
| `price` | signed decimal string, per package unit, 1e9 scale, from the taker's side: positive, the taker pays |
| `premium_atoms` | signed decimal string, quote atoms the viewer paid at open, protocol fee included (positive), or received (negative) |
| `terms` | `{ settlement: "cash" \| "physical", legs: [{ kind: "call" \| "put", strike, ratio }] }`; `strike` a decimal string, quote per 1 underlying unit, 1e9 scale; `ratio` a number, `±1` to `±4` |
| `quantity` | decimal string, underlying atomic units |
| `size_rule` | `min_size`, `max_size`, `step`: decimal strings in underlying atomic units; always tied to underlying_mint |
| `strike_tick` | decimal string, strike ladder spacing for an underlying, 1e9 scale |
| `nonce` | decimal string, full-range `u64` |
| Timestamps | number, Unix seconds |
| `server_now_at_ms` | number, Unix milliseconds |

`price` and `strike` are always 1e9 fixed-point per 1 underlying unit, independent of mint decimals.

### Address fields

Address fields are named by what they hold:

| Value | Field | Notes |
|-------|-------|-------|
| Market PDA | `market_pda` | `MarketInfo` and every message and query filter that references a market by address |
| Market descriptor (object) | `market_descriptor` | `RfqBroadcast`, `IndicativePricesRequest`, `MarketDescriptorInfo`; the address is `market_descriptor.market_pda` |
| Maker owner wallet | `maker_owner` | Quote messages (`QuoteReceived`, `QuotesUpdate`, `AcceptQuote`, `RfqUpdate` `closed.winner`) and `MakerRegistered` |
| Maker PDA | `maker_pda` | Trades and chain events: `TradeInfo`, `PositionOpened`, `MakerRegistered`, `MmSummary`, `AuthSuccess.role` |
| Vault PDA | `vault_pda` | Vault messages and every HTTP vault route |
| Counterparty wallet | `counterparty_owner` | HTTP vault positions |
| Position PDA | `position_pda` | `QuoteUpdate` `filled`, `OrderUpdate` `confirmed`, `PositionSettled`, `PositionLiquidated` |
| Mint | `underlying_mint`, `quote_mint` | `MarketInfo`, positions, caps, filters |
| Own address of a position | `pda` | `PositionInfo` |

Derive a maker PDA from its owner with the program's maker seed rather than comparing the two.

Names follow one rule set:

| Suffix | Holds |
|---|---|
| `_pda` | A program-derived account address |
| `_owner` | The wallet behind an account, as opposed to its PDA |
| `_mint` | A token mint |
| `_at` | A Unix time in seconds |
| `_at_ms` | A Unix time in milliseconds |
| `_ts` | A market expiry in Unix seconds, named as in the program: `expiry_ts`, `min_expiry_ts`, `max_expiry_ts`, `active_expiry_ts` |
| `_seconds` | A duration in seconds |
| `_atoms` | An amount in a mint's base units |

A position's own address is `PositionInfo.pda`. Two time fields keep their established names: `valid_until` (Unix seconds, as in the order preimage) and HTTP `as_of` (Unix seconds).


## Reference data

Tokens and markets come from one server snapshot, shared by WS (`GetTokens`, `GetMarkets`,
`GetMarketDescriptors`, `GetExpiries`, `Snapshot.markets`) and HTTP (`/api/v1/tokens`,
`/api/v1/markets`, see [HTTP API](http-api.md#reference-data)). WS discovery always answers from the
active set: markets that are not finalized, not disabled and before their trading cutoff.
For closed and finalized markets use `GET /api/v1/markets?active=false`.

### TokenInfo

One object per mint, on both transports. `role` is a tagged union.

```typescript
type TokenInfo = {
  mint: string;
  symbol: string;
  decimals: number;
  oracle_feed_ids: string[];       // Pyth feed ids, hex without 0x; [] when none is known
  role:
    | { type: "quote" }
    | {
        type: "underlying";
        size_rule: {               // decimal strings, underlying atomic units
          min_size: string;
          max_size: string;
          step: string;
        };
        strike_tick: string;       // decimal string, strike ladder spacing, 1e9 scale
        quote_mints: string[];     // quote mints of its active markets
      };
  schedule:                        // the price feed schedule
    | { type: "unknown" }
    | { type: "continuous" }
    | { type: "pyth"; spec: string };  // Pyth TZ;Mon,..,Sun;MMDD/spec,...
  session:                         // whether the feed trades now (Unix seconds)
    | { type: "continuous" }
    | { type: "open"; closes_at: number }
    | { type: "closed"; opens_at: number }
    | { type: "closed_indefinitely" }
    | { type: "unknown" };
  protocol_fees:                   // fees of markets quoted in this token
    | { type: "not_quote_token" }
    | { type: "unavailable" }      // a quote token whose fee config is not projected yet; not zero
    | { type: "quote"; premium_bps: number; volume_bps: number };
  display:                         // how the token is shown, set by Acta; null: show the symbol
    | {
        name: string;
        logo_url: string;          // https image URL
        asset_class: "crypto" | "stable" | "stock" | "commodity";
        rank: number;              // lower is listed first
      }
    | null;
};
```

While a market is closed the oracle keeps its last price; see [`/api/v1/tokens`](http-api.md#get-apiv1tokens) for the schedule format.

A valid `quantity` satisfies `min_size <= quantity <= max_size` and `(quantity - min_size) % step == 0`.
Only tokens of active markets are listed.

### MarketInfo

Used by `Snapshot.markets`, `Markets` and HTTP `/api/v1/markets`. Markets name tokens by mint.

```typescript
type MarketInfo = {
  market_pda: string;
  underlying_mint: string;
  quote_mint: string;
  expiry_ts: number;
  shapes: ShapeSet;
  status: "active" | "closed" | "finalized";
  settlement_price: string | null; // decimal string, 1e9 scale; null until the market settles
};

type ShapeSet = {
  physical_single: boolean; // one physical option, written or bought
  collar: boolean;          // a physical collar
  cash:
    | { type: "none" }
    | { type: "legs"; min_legs: number; max_legs: number; max_ratio: number };
};
```

`cash.legs` needs `1 <= min_legs <= max_legs <= 4` and `1 <= max_ratio <= 4`; any other set is
refused when the frame is parsed. A cash package fits when its leg count is in `min_legs..=max_legs`
and every leg's `|ratio|` is at most `max_ratio`.

`shapes` lists what the pair allows on the market. Every package, collars included, trades in the
one market of its pair and expiry. A market that opens nothing, such as one created before structures (on-chain `position_types` `0`), stays in HTTP `/api/v1/markets?active=false` with `status` `closed` and empty `shapes` while it can still hold positions. Its positions settle as usual, and nothing new opens on it. WS `Snapshot` and `Markets` list only `active` markets, so they leave it out.

WS responses (`Snapshot`, `Markets`) contain only `active` markets.

### ReferenceChanged

Pushed to every authenticated maker (quote and `/maker/data`), taker and vault operator session, without a subscription, when the token list or
the market list changes, including a market crossing its trading cutoff or expiry. The server checks
for changes every second.

```json
{
  "type": "ReferenceChanged",
  "data": { "tokens_etag": "\"3f2a9c1e\"", "markets_etag": "\"9b1c4d7a\"" }
}
```

The ETags are the HTTP `ETag` values of `/api/v1/tokens` and of unfiltered
`/api/v1/markets?active=false`. On receipt, re-read what you cache (`GetTokens` /
`GetMarketDescriptors` on WS, or the HTTP routes with `If-None-Match`). Vault sessions on `/vault`
re-read the HTTP routes.

### VaultCatalogChanged

Sent on the `vaults` channel to maker and taker sessions after a vault is created, gets a new delegate
key (`SetVaultDelegate` with another key) or is closed. Changing only the delegate's rights does not send it.
It carries only the vault address; re-list vaults (`GET /api/v1/vaults`) to pick up the change.
`/vault` operator sessions do not receive it.

It is a hint, not a feed. It is never replayed: if your outbound queue is full the message is
dropped and the server closes the connection, and nothing sent while you were disconnected is
redelivered. Re-list vaults after every connect and reconnect as well as on this message.

```json
{ "type": "VaultCatalogChanged", "data": { "vault_pda": "BrzbURisaiBieZvzBQYGyjwVSFZdsMU7TscaqcAjqKue" } }
```

### VaultProjectionAdvanced

Sent on the `vaults` channel after the server's projection of a vault advances by a committed
on-chain vault event. `/maker` quote sessions and taker sessions subscribed to `vaults` receive it for every vault; a
`/vault` operator session receives it only for its own vault. It is a change notification, not the
new state: reload `GET /api/v1/vaults/{pda}`. `version` increases with each projected vault event;
events committed together are announced once, with the newest version, so versions can skip. If
you see a gap, or after a reconnect, reload the vault rather than repairing local state. Delivery
follows the same drop-and-disconnect rule as `VaultCatalogChanged`.

```json
{
  "type": "VaultProjectionAdvanced",
  "data": {
    "vault_pda": "BrzbURisaiBieZvzBQYGyjwVSFZdsMU7TscaqcAjqKue",
    "version": 42,
    "slot": 312345678,
    "transaction_index": 3,
    "signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
    "event_index": 1
  }
}
```

`slot`, `transaction_index`, `signature` and `event_index` locate the vault event that produced
`version`.

## Quantity and collateral by product

`quantity` on the wire is always in underlying atomic units, for every package.
Packages differ in what the collateral is:

**Written call, or the underlying side of a collar** — user deposits underlying (e.g. SOL).
`quantity` maps directly to the deposit: `quantity = userInput * 10^underlying_decimals`.

**Written put, or the quote side of a collar** — user deposits quote (e.g. USDC), at the put strike `K1` for a collar.
The collateral is `floor(strike * quantity * 10^quote_decimals / (1e9 * 10^underlying_decimals))`, in quote atoms.
To turn a budget in quote atoms into a quantity, round down, then snap to the [size rule](taker-api.md#marketdescriptors-payload):

```
raw      = floor(quoteAtoms * 1e9 * 10^underlying_decimals / (strike * 10^quote_decimals))
quantity = min_size + floor((raw - min_size) / step) * step
```

Stop if `raw < min_size`, and cap `quantity` at `max_size`. Rounding up would need more collateral than the budget, and a quantity off the step is rejected with `invalid_quantity_size_rule`. For 100 USDC at strike 136 with 9 and 6 decimals, `min_size` 10000000 and `step` 10000000: `raw` is 735294117, `quantity` is 730000000 and the collateral is 99280000.

And to display the deposit back in quote terms:

```
quoteAmount = quantity * strike / 1e9 / 10^underlying_decimals
```

`underlying_decimals` comes from `MarketDescriptorInfo`.

**Cash package** — collateral is quote, and both sides lock. Each side locks its own worst case
per unit, `L`: the most its legs can lose at any settlement price (`10` for a short 130/140 put
spread, `0` for the long side). The lock in quote atoms is
`ceil(L * quantity * 10^quote_decimals / (1e9 * 10^underlying_decimals))`. To size from a quote
budget, use the formulas above with `L` in place of `strike`. A bought single option locks nothing
at open.

### Size rule display for CSP

`size_rule` values (min_size, max_size, step) are in underlying atomic units.
To show constraints in quote terms for a CSP UI, apply the same conversion:

```
min_quote = min_size * strike / 1e9 / 10^underlying_decimals
max_quote = max_size * strike / 1e9 / 10^underlying_decimals
step_quote = step    * strike / 1e9 / 10^underlying_decimals
```

Example: SOL/USDC CSP, strike $90 (90e9), `size_rule = {min: 1e9, max: 10e9, step: 1e8}`:

| Wire (SOL lamports) | Display (USDC) |
|---------------------|----------------|
| min_size = 1,000,000,000 | 90 USDC |
| max_size = 10,000,000,000 | 900 USDC |
| step = 100,000,000 | 9 USDC |

The TS SDK provides helpers for these conversions: `quoteAmountToQuantity`,
`quantityToQuoteAmount`, `sizeRuleInQuoteTerms` (exported from `@acta-markets/ts-sdk/ws`).
`quoteAmountToQuantity` takes whole quote tokens, rounds to the nearest atom and ignores the size
rule, so snap its result before sending.

## Time and clock skew

`server_now_at_ms` is present in:
- `Welcome.server_now_at_ms` (required)
- `Pong.server_now_at_ms` (required)

`Snapshot` does not include `server_now_at_ms` in current protocol.

Client estimate:

```
offset_ms = server_now_at_ms - local_time_ms
estimated_server_now_ms = local_time_ms + offset_ms
```

Use this estimate for `expires_at`, `valid_until`, and `signature_deadline_at`.

## Authentication protocol

### Signing algorithm

Ed25519. Signatures are 64 bytes, base58-encoded on the wire.

### Challenge format

After the client sends `Hello` and receives `Welcome`, the server sends `AuthRequest` with a `challenge` field. The challenge is a multiline plaintext string. The format differs by role:

**Taker challenge** (includes `Wallet:` line):

```
Acta RFQ Authentication

Sign this message to authenticate your wallet.

Wallet: {base58_pubkey}
Nonce: {hex_encoded_32_random_bytes}
Issued At: {RFC3339_timestamp}
```

**Maker challenge** (no `Wallet:` line):

```
Acta RFQ Authentication

Sign this message to authenticate your wallet.

Nonce: {hex_encoded_32_random_bytes}
Issued At: {RFC3339_timestamp}
```

Makers do not need a `Wallet:` line. The server identifies the maker from `AuthChallenge.pubkey`, then looks up the registered signing key from the on-chain maker registry.

**Vault operator challenge** (`/vault` sessions): the taker challenge for the operator key, followed by `\nVault: {vault_pda}` with **no** trailing newline. Because the taker challenge already ends in `\n`, a blank line precedes the `Vault:` line:

```
Acta RFQ Authentication

Sign this message to authenticate your wallet.

Wallet: {operator_pubkey}
Nonce: {hex_encoded_32_random_bytes}
Issued At: {RFC3339_timestamp}

Vault: {vault_pda}
```

### What to sign

Validate the entire challenge **before invoking the signer**. Require the exact text and blank lines above, a nonce of exactly 64 lowercase hex characters, a valid UTC timestamp in `YYYY-MM-DDTHH:MM:SSZ` format, and a final `\n` after that timestamp. A maker challenge must have no `Wallet:` line. A taker challenge must include that line and it must match the wallet being authenticated. A vault challenge must be a valid taker challenge for the operator key followed by exactly `\nVault: {vault_pda}` for the vault you requested, and nothing after it. Reject anything that is not one of these three formats for your role: extra lines, alternate domains, missing final newlines and arbitrary 32-byte strings.

After validation, sign the original UTF-8 bytes without normalization, additional prefix or hashing. The fixed text already supplies the authentication domain. Signing arbitrary endpoint text with the order key can authorize an order instead of authentication.

Rust SDK (`acta-maker-sdk` 0.15.0) and TS SDK (`@acta-markets/ts-sdk` 0.12.0) validate authentication messages before invoking signers in their managed clients. Raw Rust clients use `validate_maker_auth_challenge`, or `validate_vault_auth_challenge(challenge, operator, vault)` for a vault session; raw TS clients use `validateAuthChallenge`, which checks the grammar of the maker and taker formats and rejects the vault format, and `assertVaultAuthChallenge(challenge, operator, vault)` for a vault session. This does not establish endpoint trust or prevent relay of a genuine server challenge.

### AuthChallenge (client -> server)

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

**Maker**: `pubkey` is the `maker_owner` pubkey registered on-chain. Sign the challenge with the maker's registered `quote_signing` key, the same key that signs quotes. The server looks up `maker_owner` and verifies the authentication signature against its `quote_signing` key.

**Taker**: `pubkey` is the taker's wallet pubkey (same as the `Wallet:` value in the challenge). The signature is verified directly against this key.

### Auth constraints

- Max auth attempts per connection: `3`. The 4th attempt closes the connection.
- Auth deadline after challenge issued: `15s`.

### Ping / Pong

```json
{ "type": "Ping" }
```

`Ping` is a unit variant (no `data` field). Server responds with:

```json
{
  "type": "Pong",
  "data": {
    "server_now_at_ms": 1710000000000
  }
}
```

Clients should send `Ping` every ~30s to avoid the 90s idle timeout.

### Connection close codes

When the server closes a connection itself, the close frame carries one of these codes, with the
name as the close reason. An `Error` or `AuthError` frame naming the cause usually precedes it.
Other closes (blacklist, expired session, too many parse or auth errors, shutdown) send a close
frame without a code; the preceding error frame says why.

| Code | Reason | Cause |
|---|---|---|
| `4000` | `idle_timeout` | No traffic within the idle timeout |
| `4001` | `auth_timeout` | Authentication not completed within the auth deadline |
| `4002` | `slow_consumer` | A critical message could not be queued for you, or a socket write to you timed out |
| `4003` | `rate_limited` | Per-connection or per-wallet message rate exceeded, or the inbound queue is full. See [Rate limits and admission](#rate-limits-and-admission) |
| `4004` | `session_replaced` | A newer connection authenticated as the same maker or taker session |
| `4005` | `hello_timeout` | `Hello` not received in time |
| `4006` | `unsupported_protocol_version` | `Hello.protocol_version` is not `1.0.0` |
| `4007` | `vault_session_invalidated` | The Vault grant changed or was revoked; authenticate the Vault session again |

A rejected WebSocket upgrade returns an HTTP status with the same JSON body as the HTTP API,
`{"error": "...", "code": "..."}`: `403 origin_not_allowed`, `429 rate_limited` (too many
connections from your IP), `503 too_many_connections`, `503 server_overloaded`,
`503 server_shutting_down`.

### Rate limits and admission

Limits are server configuration; the values below are the defaults. `Welcome.rate_limits` carries
the values in force on that connection, so a client can pace itself instead of hardcoding them. A
limit is a token bucket: `per_second` tokens refill each second up to `burst`; `per_second` `0` is unlimited. The
rows below apply until the connection authenticates as a maker or Vault operator; then the shared
`liquidity_provider` bucket replaces all of them. Quote messages need that authentication, so they
always spend from the shared bucket. A per-type limit rejects the message with `RateLimited` and
keeps the connection. The per-connection and per-wallet message limits close it.

| `rate_limits` field | Row below |
|---|---|
| `connection` | Message rate |
| `wallet` | Wallet message rate; applies once the wallet authenticates |
| `rfqs`, `queries` | RFQ and query messages |
| `liquidity_provider` | Maker and Vault operator budget on `/maker`, `/maker/data` and `/vault`; `null` on `/taker` |

| Limit | Scope | Default | On exceed |
|---|---|---|---|
| Message rate | Every connection | 30/s, burst 60 | `RateLimited` error, then close `4003` |
| Wallet message rate | All `/taker` and `/vault` connections of one authenticated wallet | 50/s, burst 100 | `RateLimited` error, then close `4003` |
| RFQ messages (`RfqRequest`, `AcceptQuote`, `SwapQuote`, `SwapSubmit`) | Taker and Vault connections | 10/s, burst 20 | `RateLimited` error for that message; the connection stays open |
| Query messages (`Get*`, `CheckQuote`, subscription messages) | Every connection | 20/s, burst 40 | `RateLimited` error for that message; the connection stays open |
| Quote messages (`Quote`, `ReplaceQuote`, `BatchQuotes`) | `/maker` and `/vault` before maker or operator authentication; a taker on `/vault` | 50/s, burst 100 | `QuoteUpdate` `rejected` with reason `rate_limited` for that message; the connection stays open. Not in `Welcome.rate_limits`; these messages are rejected anyway until the session can quote |
| Cancels (`CancelQuote`, `CancelAllQuotes`, `CancelRfq`) | Every connection | 10/s, burst 20 | `RateLimited` error for that message. Cancels pay only this budget, never the ones above or the shared bucket below, so other traffic cannot block a kill switch |

Once a maker or Vault operator authenticates, one shared bucket replaces all of the limits above:
every message except a cancel spends from it, and an exceeded budget rejects the message:
`Quote`, `ReplaceQuote` and each quote of a `BatchQuotes` get `QuoteUpdate` `rejected` with reason
`rate_limited`, and other messages get a
`RateLimited` error. The default is 1000/s, burst 2000 for makers and 100/s, burst 200 for Vault operators. A maker connection
stays open; a Vault connection whose messages keep being rejected for 10 seconds, with no break longer
than a second, is closed with `4003`.

`BatchQuotes` spends one token per quote in the batch, and `SwapQuote` spends five. Every other
message spends one. A batch over `max_batch_quotes` is rejected before the shared bucket and is
charged to the connection message rate instead.

A rate-limit rejection is `{"type": "RateLimited", "data": {"retry_after_ms": 120}}` (in `Error.data`
or in a `Reply` `error`): send the message again after `retry_after_ms`.

Authentication messages (`StartAuth`, `StartVaultAuth`, `AuthChallenge`, `ResumeAuth`, and `Hello` on
`/maker` and `/maker/data`) also spend from a per-IP bucket, 20/s, burst 40 by default. It is not in
`Welcome.rate_limits`. An exceeded budget rejects the message with `RateLimited` and keeps the
connection.

A quote rejected with `rate_limited` carries the wait only in its `message` text. A bucket gains one
token every `1 / per_second` seconds, so wait at least that long, using the message's bucket from
`Welcome.rate_limits`, then back off further on repeated rejections.
After a `4003` close, reconnect with backoff. The typed `RateLimit` error is a different case: its
action depends on the `RateLimitReason` (see the [ServerError catalog](#servererror-catalog)).

Admission limits cap work in flight across the server:

| Limit | Default | On exceed |
|---|---|---|
| Concurrent query handlers | 128 | `server_overloaded` for that message |
| Concurrent sponsored-transaction submissions | 64 | `server_overloaded` for that message |
| Connection command queue (messages received but not yet processed) | n/a | uncorrelated `server_overloaded`, then close `4003` |

Other defaults:

| Setting | Default |
|---|---|
| Max message size | 32 KiB |
| `max_batch_quotes` | 50 |
| Parse error budget | 3 consecutive parse errors |
| Max connections, server total | 7500 |
| Max connections per IP | 50 |
| Max auth attempts | 3 |
| Auth deadline | 15 s |
| Idle timeout | 90 s |
| Hello timeout | 5 s |

### Logout

```json
{ "type": "Logout" }
```

Unit variant, no `data` field. Server responds with `LogoutSuccess` and closes the connection.

```json
{ "type": "LogoutSuccess", "data": {} }
```

## Fee model

The protocol charges a fee per trade. Fees are set per quote mint in basis points (bps). The
on-chain config stores `protocol_fee_bps_premium` and `protocol_fee_bps_volume`; each quote token
publishes its own as `protocol_fees` in `GET /api/v1/tokens` and WS `Tokens`.

- `price` in the `Quote` message is per package unit (1e9 scale), signed from the taker's side. The
  maker signs it; its magnitude goes into the order id preimage as `gross_price`.
- On chain, the gross premium is scaled to quote-token atomic units and moves from the payer to the
  other side. A single physical option pays `min(premium_fee, volume_fee)`: `protocol_fee_bps_premium`
  of the premium, `protocol_fee_bps_volume` of the strike notional. A cash package pays the volume
  fee on both sides' locks, a collar on its call notional; the payer covers any fee the premium does
  not.
- `net_price` in `QuoteReceived` is signed like `price`, for display only. The authoritative
  amount is `premium_atoms` on the position row.
- `premium_atoms` in position rows is what the viewer paid at open in quote atoms, protocol fee
  included (positive), or received (negative): the receiver nets the premium after the fee. It is
  the authoritative money figure. `QuoteUpdate` `filled` carries no fee or premium amount.
- The fee does not change what the maker signs. The contract applies it when the position opens.

## Auth messages

### AuthSuccess

```json
{
  "type": "AuthSuccess",
  "data": {
    "session_id": "60459575-ed18-48e7-a297-83f8491a67d3",
    "expires_at": 1710086400,
    "role": {
      "type": "maker",
      "maker_pda": "HYe9CryCnQ3ZviCwoG8X7REFoSBK7HCjrhWWMpNtTah1"
    }
  }
}
```

`expires_at` wire contract:
- Required JSON integer in Unix seconds, for makers and takers. This is the resume credential deadline, not the lifetime of the authenticated socket.
- Used for session resume by both makers and takers.

`role` wire contract:
- `{ "type": "maker", "maker_pda" }` for authenticated makers, with the on-chain maker account PDA (base58).
- `{ "type": "taker" }` for every other session.

### AuthError

```json
{
  "type": "AuthError",
  "data": {
    "reason": "session_expired",
    "message": "Session expired"
  }
}
```

`reason` is a `snake_case` code from the [WS error code catalog](#ws-error-codes) (frames
marked `AuthError`). `message` is a required string.

## Error format

Two error message types exist:

### Error — connection-level errors

Sent when no `request_id` is available (the message had no `request_id` field, or the error
occurred before routing):

```json
{ "type": "Error", "data": { "type": "RfqNotFound" } }
```

`data` is a tagged `ServerError` variant (`type` + optional nested `data`).

Endpoint-policy violations use a typed error rather than closing the socket:

```json
{
  "type": "Error",
  "data": {
    "type": "WrongEndpoint",
    "data": {
      "endpoint": "maker_data",
      "allowed_endpoints": ["maker"]
    }
  }
}
```

Endpoint values are `maker`, `maker_data`, `taker`, and `vault`.

### Reply: the answer to a command

Every message that carries a `request_id` and has no response message of its own gets exactly one
`Reply` with the same `request_id`. Queries answer with their own message and fail with a `Reply`
`error`.

```json
{ "type": "Reply", "data": { "request_id": "1e3a5c7e-9b0d-4f26-8a4c-6e8a0c2e4f93", "result": { "type": "accepted" } } }
```

`result` is one of:

- `accepted`: the server took the command. It never means anything landed on chain; lifecycle
  pushes stay keyed by `rfq_id` / `order_id` and may arrive before or after the reply.
- `subscribed` `{ channels }` / `unsubscribed` `{ channels }`: the answer to `Subscribe` /
  `Unsubscribe`, listing only the channels this call changed.
- `swap_quote`: the answer to `SwapQuote`.
- `swap_submitted` `{ execution_id }`: the answer to `SwapSubmit`.
- `error` `{ error, delivery }`: the command failed. `error` has the same `ServerError` shape as
  `Error.data`.

```json
{
  "type": "Reply",
  "data": {
    "request_id": "1e3a5c7e-9b0d-4f26-8a4c-6e8a0c2e4f93",
    "result": {
      "type": "error",
      "error": { "type": "Generic", "data": { "code": "vault_swap_quote_expired", "message": "Vault swap quote expired" } },
      "delivery": "not_forwarded"
    }
  }
}
```

`delivery` is `not_applicable` except on failures of `SubmitSignedSponsoredTx` and `SwapSubmit`,
and describes this one request only:

- `not_forwarded`: this request was rejected before it was handed to the keeper (routing gates,
  validation, a pre-enqueue rejection).
- `unknown`: this request may have reached the keeper pipeline (timeouts, queue errors,
  `kernel_timeout`, `order_already_submitted`). Resolve it with `GetOrderStatus` (orders) or
  `GetSwapStatus` / `SwapSettled` (Vault swaps).

It says nothing about earlier attempts with the same signed transaction. Treat an order or swap as
not executed only if every attempt you made returned `not_forwarded`; if any attempt timed out,
was lost with the connection, or returned `unknown`, resolve it by status before re-signing.

Prefer `Reply` handlers over `Error` handlers wherever you pass `request_id` in requests.
Both events fire `error` in the TypeScript SDK (see [Web client SDK](../quickstart/web-client-ts-sdk.md)).

### Parsing rule (applies to both `Error.data` and a `Reply` `error`)

1. Branch on `type`.
2. If `type != "Generic"`, treat it as a typed variant.
3. If `type == "Generic"`, branch on `data.code`.

Generic code example:

```json
{
  "type": "Error",
  "data": {
    "type": "Generic",
    "data": { "code": "parse_error", "message": "invalid payload" }
  }
}
```

Typed variant examples:

```json
{ "type": "Error", "data": { "type": "RfqNotFound" } }
```

```json
{
  "type": "Error",
  "data": {
    "type": "Unauthenticated",
    "data": { "action": "submit_quotes" }
  }
}
```

Generic codes and `AuthError` reasons are listed in the [WS error code catalog](#ws-error-codes).

### Error actions

Every error maps to one action; the [ServerError catalog](#servererror-catalog) and the
[WS error code catalog](#ws-error-codes) list it per `type`, `code` or nested reason. Branch on the
action, not on `message`.

| Action | What the client does |
|---|---|
| `retry` | Transient. Send the same request again after a backoff |
| `reauthenticate` | Authenticate again, then send the same request |
| `refresh` | An input went stale (quote, RFQ, risk authority). Fetch fresh state and build a new request |
| `reconcile` | The command may already have taken effect. Look it up (`GetOrderStatus`, `GetSwapStatus`, `MyActiveRfqs`) before anything else |
| `fix_request` | The request is invalid. Change it before sending again |
| `stop` | No resend succeeds until the venue, market or account state changes |

`delivery: "unknown"` overrides the action: such a submission may still execute, so the action is
`reconcile` whatever the error. Only `retry` and `reauthenticate` allow resending an unchanged
request. The SDKs expose the same table: `errorAction` in TypeScript and `ServerError::action` in
Rust.

### ServerError catalog

This is the closed set of `type` values. A variant without `data` has no `data` key: `{ "type": "RfqNotFound" }`. Enum values are lowercase snake_case strings.

| `type` | `data` | Action | Meaning |
|---|---|---|---|
| `Unauthenticated` | `{ action }` | `reauthenticate` | The action needs an authenticated session |
| `Unauthorized` | `{ role, action }` | `stop` | Only `role` may do this |
| `RfqNotFound` | none | `refresh` | The RFQ does not exist |
| `RfqNotActive` | none | `refresh` | The RFQ is not accepting quotes |
| `RfqAlreadyLocked` | none | `reconcile` | Another of your orders holds the RFQ; `MyActiveRfqs` shows it in `locked_order_id` |
| `InvalidState` | `{ state }` | `stop` | The RFQ is in the wrong state for this command |
| `QuoteLocked` | `{ reason }` | `reconcile` | Your own quote won the RFQ and cannot be changed or cancelled (`rfq_locked` while the taker signs, `order_submitted` once the transaction is queued); it ends `filled` or `released`. Your other quotes on that RFQ are cancelled |
| `QuoteNotFound` | none | `refresh` | The quote does not exist or is already gone |
| `QuoteExpired` | none | `refresh` | The quote has expired |
| `QuoteExpiryTooShort` | `{ min_seconds }` | `fix_request` | `valid_until` is less than `min_seconds` from now |
| `InvalidStrike` | none | `fix_request` | The strike is not allowed on this RFQ |
| `InvalidValidUntil` | none | `fix_request` | `valid_until` is invalid |
| `OrderIdMismatch` | none | `fix_request` | `order_id` does not match the order |
| `UnknownOrder` | none | `refresh` | The server does not know this `order_id` |
| `SignatureTimeout` | none | `refresh` | The signature window closed; select another quote |
| `OracleNotReady` | none | `retry` | The underlying oracle is not available yet; retry |
| `OraclePriceStale` | `{ age_seconds }` | `retry` | The oracle price is `age_seconds` old |
| `OraclePriceNotReady` | none | `retry` | The oracle has no usable price yet |
| `InvalidPositionType` | none | `fix_request` | Not sent by this server: a package the market does not allow fails with `package_not_allowed` |
| `InvalidMarket` | `{ pubkey }` | `fix_request` | `pubkey` is not a valid market |
| `MarketMetadataIncomplete` | `{ details }` | `retry` | Active markets lack oracle PDAs or decimals |
| `TokenMetadataIncomplete` | `{ details }` | `retry` | Active markets lack token decimals |
| `RateLimit` | a `RateLimitReason` string | `too_many_active_rfqs_per_taker`, `too_many_active_rfqs_total`: `retry`; `too_many_failed_orders_per_rfq`: `reconcile`; `too_many_quotes_per_rfq`, `too_many_sessions_per_user`: `stop` | A resource limit was hit |
| `Cap` | a `CapError` object | `caps_unavailable`: `retry`; any exceeded cap: `fix_request` | A cap was hit. See [`caps.md`](caps.md) |
| `InternalError` | none | `retry` | Unexpected server failure |
| `KernelNotAvailable` | none | `retry` | The matching engine is not available; retry |
| `DbDisabled` | `{ feature }` | `stop` | This read needs a database and the server has none |
| `ServerShuttingDown` | none | `retry` | The server is draining; reconnect |
| `InviteRequired` | none | `stop` | The taker wallet must redeem an invite |
| `Invite` | an `InviteErrorReason` string | `internal_error`: `retry`; `invalid_code`: `fix_request`; other reasons: `stop` | The invite was refused |
| `Claim` | a `ClaimErrorReason` string | `internal_error`: `retry`; `not_registered`: `stop`; other reasons: `fix_request` | The referral code claim was refused |
| `WrongEndpoint` | `{ endpoint, allowed_endpoints }` | `fix_request` | The message is not accepted on this endpoint |
| `RateLimited` | `{ retry_after_ms }` | `retry` | A rate limit rejected the message; send it again after `retry_after_ms`. See [Rate limits and admission](#rate-limits-and-admission) |
| `Generic` | `{ code, message }` | by `code` | `code` is in the [WS error code catalog](#ws-error-codes) |

| Field or string | Values |
|---|---|
| `action` | `submit_quotes`, `cancel_quotes`, `create_rfqs`, `accept_quotes`, `submit_signed_tx`, `cancel_rfqs`, `access_rfq`, `request_positions`, `subscribe`, `unsubscribe`, `read_maker_data` |
| `role` | `maker`, `taker`, `owner` |
| `state` | `not_active`, `not_pending_signature`, `cannot_be_cancelled` |
| `reason` | `rfq_locked`, `order_submitted` |
| `min_seconds`, `age_seconds` | Integer seconds |
| `feature` | `maker_positions`, `maker_markets`, `market_descriptors`, `expiries`, `tokens`, `mm_summary`, `my_quotes`, `my_trades` |
| `endpoint`, `allowed_endpoints` | `maker`, `maker_data`, `taker`, `vault` |
| `InviteErrorReason` | `invalid_code`, `code_exhausted`, `code_expired`, `code_disabled`, `code_owner_inactive`, `code_owner_blacklisted`, `already_registered`, `internal_error` |
| `ClaimErrorReason` | `not_registered`, `invalid_format`, `code_taken`, `reserved`, `internal_error` |

`RateLimitReason` is in the [Maker](maker-api.md#ratelimitreason-in-typed-ratelimit-error) and [Taker](taker-api.md#ratelimitreason-in-typed-ratelimit-error) references. `CapError` is in [CapError](maker-api.md#caperror).

```json
{ "type": "Error", "data": { "type": "QuoteLocked", "data": { "reason": "rfq_locked" } } }
```

```json
{ "type": "Error", "data": { "type": "QuoteExpiryTooShort", "data": { "min_seconds": 60 } } }
```

```json
{ "type": "Error", "data": { "type": "OraclePriceStale", "data": { "age_seconds": 120 } } }
```

```json
{ "type": "Error", "data": { "type": "DbDisabled", "data": { "feature": "mm_summary" } } }
```

## WS error codes

The closed set of `Generic.code` values (in `Error.data` and a `Reply` `error`) and
`AuthError.reason` values. The server sends nothing outside this table; typed `ServerError`
variants (`RfqNotFound`, `Unauthenticated`, `WrongEndpoint`, …) are not codes. A client that
receives a code outside this set fails to decode the frame.

| Code | Frames | Action | Meaning |
|---|---|---|---|
| `parse_error` | Generic | `fix_request` | The frame is not valid JSON or not a known message |
| `too_many_parse_errors` | Generic | `fix_request` | Consecutive parse errors exhausted the budget; the connection closes |
| `hello_required` | Generic | `fix_request` | The first message was not `Hello`; the connection closes |
| `hello_timeout` | Generic | `retry` | No `Hello` in time; followed by close `4005` |
| `hello_already_sent` | Generic | `fix_request` | A second `Hello` on one connection |
| `rate_limited` | Generic | `retry` | Not sent on WebSocket: rate limits answer with `RateLimited { retry_after_ms }`. See [Rate limits and admission](#rate-limits-and-admission) |
| `server_overloaded` | Generic | `retry` | The admission limit for this message class is full; retry with backoff. A full connection command queue sends it uncorrelated and closes with `4003` |
| `server_busy` | Generic, AuthError | `retry` | A bounded internal queue (auth, RFQ creation) is full; retry |
| `internal_error` | Generic | `retry` | Unexpected server failure; the message is sanitized |
| `temporarily_unavailable` | Generic, AuthError | `retry` | A dependency (database, matching engine, registry) is not ready; retry with backoff |
| `time_overflow` | Generic | `fix_request` | The requested deadline cannot be represented |
| `trading_paused` | Generic | `stop` | Venue trading is paused; order-path messages are rejected |
| `batch_quotes_too_large` | Generic | `fix_request` | `BatchQuotes` exceeds `max_batch_quotes` |
| `session_replaced` | Generic | `stop` | A newer connection took over this session; do not reconnect automatically |
| `session_expired` | Generic, AuthError | `reauthenticate` | The session or resume credential expired; authenticate again |
| `session_limit_exceeded` | AuthError | `stop` | Too many concurrent sessions for this identity |
| `session_conflict` | Generic | `reauthenticate` | The server no longer binds this session to the identity |
| `blacklisted` | Generic, AuthError | `stop` | The identity is blacklisted; terminal |
| `maker_unregistered` | Generic | `stop` | The maker left the registry while connected; the connection closes |
| `maker_not_registered` | Generic, AuthError | `stop` | The pubkey is not a registered maker |
| `auth_timeout` | AuthError | `reauthenticate` | Authentication did not finish in time; followed by close `4001` |
| `too_many_auth_attempts` | AuthError | `retry` | Auth attempt budget exhausted; the connection closes |
| `already_authenticated` | AuthError | `fix_request` | Auth started on an authenticated connection |
| `challenge_not_issued` | AuthError | `fix_request` | `AuthChallenge` without a preceding `AuthRequest` |
| `challenge_mismatch` | AuthError | `fix_request` | The signed challenge differs from the issued one |
| `pubkey_mismatch` | AuthError | `fix_request` | `AuthChallenge.pubkey` differs from the `StartAuth` pubkey |
| `invalid_signature` | AuthError | `fix_request` | The challenge signature does not verify |
| `operator_mismatch` | AuthError | `fix_request` | The Vault challenge was signed by another operator |
| `vault_auth_not_started` | AuthError | `fix_request` | Vault challenge answered without `StartVaultAuth` |
| `vault_auth_required` | Generic | `reauthenticate` | A Vault message on a session without Vault authority |
| `vault_resume_not_supported` | AuthError | `fix_request` | `ResumeAuth` on `/vault` |
| `vault_operator_unauthorized` | AuthError | `stop` | The operator holds no current grant for the Vault |
| `vault_authorization_unavailable` | AuthError | `retry` | Vault authority could not be read; retry |
| `vault_session_invalidated` | Generic | `reauthenticate` | The Vault grant changed or was revoked; followed by close `4007`, and the session's quotes are cancelled |
| `invalid_vault_subscription` | Generic | `fix_request` | The subscription is not allowed for a Vault session |
| `subscription_scope_too_large` | Generic | `fix_request` | The two mint lists exceed 1024 entries after each is deduplicated; the existing scope stays unchanged. See [Subscribe](maker-api.md#subscribe) |
| `mint_not_in_scope` | Generic | `fix_request` | `RemoveMints` named a mint while that scope is `all`; send `Subscribe` with an `only` scope to drop mints. See [Subscribe](maker-api.md#subscribe) |
| `history_projection_incomplete` | Generic | `stop` | A history read lacks listener metadata; retrying does not help until reconciliation |
| `invalid_limit` | Generic | `fix_request` | Page `limit` outside the accepted range for the query |
| `invalid_cursor` | Generic | `fix_request` | Page cursor is malformed or does not match the requested cursor format |
| `invalid_timeout` | Generic | `fix_request` | `timeout_seconds` outside the venue's `min_rfq_timeout_seconds` to `max_rfq_timeout_seconds` |
| `market_not_found` | Generic | `fix_request` | The market is not in the registry |
| `invalid_program_id` | Generic | `stop` | The server program id is misconfigured |
| `unsupported_protocol_version` | Generic | `stop` | `Hello.protocol_version` is not `1.0.0`; followed by close `4006` |
| `invalid_strike_notional` | Generic | `fix_request` | Strike × quantity is zero or not representable on chain |
| `insufficient_collateral` | Generic | `fix_request` | Wallet taker cannot fund the RFQ collateral. `RfqRequest` is rejected before maker broadcast; `message` includes `required` and `available` in collateral atoms |
| `invalid_quantity_size_rule` | Generic | `fix_request` | The quantity is outside the size rule |
| `package_not_allowed` | Generic | `fix_request` | The pair's `shapes` are absent or do not allow the requested package |
| `missing_size_rule_for_underlying_mint` | Generic | `stop` | No size rule is configured for the underlying |
| `invalid_underlying_mint_key` | Generic | `stop` | The tick configuration key is not a valid mint |
| `missing_tick_for_underlying_mint` | Generic | `stop` | No strike tick is configured for the underlying |
| `ladder_strike_source_unavailable` | Generic | `retry` | The strike ladder source failed |
| `invalid_strikes` | Generic | `fix_request` | A leg strike is off the underlying's strike tick, or the strike set is invalid |
| `package_invalid_strikes` | Generic | `fix_request` | The package strikes are invalid |
| `package_premium_invalid` | Generic | `fix_request` | The program would not open the package at this signed price |
| `duplicate_rfq_id` | Generic | `reconcile` | The RFQ id already exists, or the `request_id` was used for an RFQ with different parameters |
| `rfq_closed` | Generic | `refresh` | The RFQ is closed |
| `market_finalized` | Generic | `stop` | The market is finalized |
| `market_disabled` | Generic | `stop` | The market is disabled |
| `market_expired` | Generic | `stop` | The market expired |
| `market_pre_expiry` | Generic | `stop` | The market is in its pre-expiry window |
| `quote_identity_mismatch` | Generic | `fix_request` | The quote's `terms` are not a package the RFQ offers |
| `quote_refresh_required` | Generic | `refresh` | The quote must be refreshed; the maker got `QuoteUpdate` `refresh_requested` |
| `duplicate_quote` | Generic | `reconcile` | Duplicate quote `order_id` |
| `resource_limit` | Generic | `retry` | A per-identity resource limit was reached |
| `kernel_timeout` | Generic | `reconcile` | The matching engine did not answer in time; a submission's outcome is unknown |
| `caps_authority_unavailable` | Generic | `refresh` | Quote risk authority changed; request a new quote |
| `vault_not_tradable` | Generic | `stop` | A Vault counterparty cannot take this position now |
| `invalid_vault_counterparty` | Generic | `fix_request` | Writer and holder must be distinct Vaults |
| `tx_build_failed` | Generic | `retry` | The sponsored transaction could not be built; the message is from a fixed list |
| `order_already_submitted` | Generic | `reconcile` | The order was already handed to settlement |
| `sponsored_tx_not_ready` | Generic | `retry` | The sponsored transaction is not ready yet |
| `invalid_signed_tx` | Generic | `fix_request` | The signed transaction does not decode or match |
| `invalid_amount` | Generic | `fix_request` | The swap amount is not a positive u64 string |
| `vault_authorization_failed` | Generic | `reauthenticate` | Vault authorization is no longer valid, or the operator lacks the bit for this side (`OPEN_AS_WRITER` to sell, `BUY_FROM_MAKERS` to buy); permissions are read at authentication |
| `vault_projection_unavailable` | Generic | `retry` | Vault state is temporarily unavailable |
| `vault_safety_mode` | Generic | `stop` | Vault safety mode forbids the action |
| `vault_pending_capital` | Generic | `stop` | The idle capital window must be closed and unpriced |
| `vault_trading_closed` | Generic | `stop` | The Vault cycle does not permit trading |
| `vault_mismatch` | Generic | `fix_request` | The request Vault differs from the session Vault |
| `vault_governance_required` | Generic | `stop` | Recovery and closing swaps need governance |
| `vault_swap_invalid_state` | Generic | `stop` | Vault state does not permit this swap |
| `vault_swap_invalid_amount` | Generic | `fix_request` | The swap amount is invalid for the Vault |
| `vault_swap_idempotency_conflict` | Generic | `fix_request` | The swap id is already bound to different swap data |
| `vault_swap_quote_expired` | Generic | `refresh` | The swap quote expired; request a new one |
| `vault_swap_signed_tx_rejected` | Generic | `refresh` | The signed swap transaction was rejected |
| `vault_swap_oracle_stale` | Generic | `retry` | The Pyth price is too old; retry within seconds |
| `vault_swap_route_unavailable` | Generic | `retry` | No swap route right now |
| `vault_swap_service_unavailable` | Generic | `retry` | Another transient swap-service failure |

## Correlation semantics

There's no single global correlation id. Correlation is per-request, via the `request_id` field on messages that have a defined response.

- `Subscribe` / `Unsubscribe` carry a mandatory `request_id`. The server answers with a `Reply` `subscribed` / `unsubscribed` whose `channels` contain only the diff for this call — not the full subscription list.
- `GetSubscriptions` carries `request_id`; `Subscriptions` echoes it.
- Query-style `Get*` operations require `request_id` and echo it in their responses.
- Correlated answers use `Reply { request_id, result }`; `Error` has no request ID.
- `RfqRequest`, `AcceptQuote`, `SubmitSignedSponsoredTx`, `CancelRfq`, `CancelQuote`,
  `CancelAllQuotes`, `Subscribe`, `Unsubscribe`, `SwapQuote` and `SwapSubmit` require `request_id`
  and get exactly one `Reply`, including for routing gates (rate limit, pause, invite gate, wrong
  endpoint, overload). `result` is `accepted`, `subscribed { channels }`,
  `unsubscribed { channels }`, `swap_quote`, `swap_submitted { execution_id }` or
  `error { error, delivery }`. A cancel's reply is `accepted`; the orders it removed end with
  their own `QuoteUpdate` `cancelled`.
- `RfqRequest` gets `Reply` `accepted` and then the `RfqCreated` push. The server assigns
  `rfq_id`; `request_id` only correlates. Sending the same `request_id` again returns the same
  `RfqCreated`; if that RFQ already ended, an `RfqUpdate` `closed` follows. A taker's open RFQs
  close when its connection drops, so a reply lost with the connection is resolved by resending.
- When the server's inbound queue for a connection is full (32 messages), a message it cannot queue
  is answered with an `overloaded` quote rejection or a `Reply` `error` with code
  `server_overloaded`, and the connection stays open. Cancels wait for room instead of being
  refused. Only an unparseable message on a full queue closes the socket with `4003`.
- Indicative pricing uses `request_id` on both `IndicativePricesRequest` (server → maker) and `IndicativePricesResponse` (maker → server).
- Broadcasts (`RfqBroadcast`, `TradeExecuted`, `StatsUpdate`, etc.) don't carry `request_id`.

### Subscribe / Unsubscribe replies

```json
{
  "type": "Reply",
  "data": {
    "request_id": "d60a8e4e-17fb-4eaf-ad0c-99084e2689ee",
    "result": { "type": "subscribed", "channels": ["rfqs", "stats"] }
  }
}
```

`channels` are the channels that were actually added (`subscribed`) or removed (`unsubscribed`) —
channels already subscribed (or already absent) are not repeated.

## Lifecycle terms

Use the same terms across all external docs:

### RFQ lifecycle
- **Terminal RFQ event**: `RfqUpdate` `closed`. Close RFQ state only on this event.
- **Terminal order events (maker)**: every order ends exactly once, with a `QuoteUpdate` other than
  `live` / `selected`; a cancel, your own or the server's, is `cancelled`. See
  [Maker API](maker-api.md).
- **Fill-details event (maker)**: `QuoteUpdate` `filled`. Contains fill details for the winning maker.
- **Order-level confirmation (taker)**: `OrderUpdate` `confirmed`. Confirms the selected order and
  carries `position_pda`; the transaction signature came earlier on `submitted`.

### Position lifecycle (post-fill)
Position rows carry `side { terms, premium, premium_atoms, collateral }` and a required `state`,
an object tagged by `type`: `open`, `funded`, `liquidated { settlement_price, received }`,
`settled { settlement: physical | not_exercised | cash | collar }` or
`terminal_pending { slot, outcome: physical | cash | collar | liquidated }`.

- `open`: position created, collateral locked, premium paid.
- `funded`: the holder deposited the settlement asset via `DepositFundsToPosition`: a single physical option, or a collar's holder topping up the call. `WithdrawFundsFromPosition` before expiry returns the position to `open`.
- `settled`: market finalized, assets distributed. `settlement` is `physical` (or `not_exercised`)
  for a single option, `cash` for a cash package, `collar` for a collar with the `zone` the fixing
  fell in: `put`, `between` or `call`.
- `liquidated`: an unfunded ITM single option was closed by a liquidation transaction. It carries
  the fixing and what the side received: the writer as if exercised, the holder nothing.
- `terminal_pending`: the chain has ended the position at `slot`, the server has not sealed that
  slot yet. Display only; the sealed row replaces it.

Cash packages settle in cash in the quote mint. Their lifecycle is `open` then `settled`.
`PositionUpdated` with `update_type` `funded` or `liquidated` does not occur for them, and
`liquidated` never occurs for a collar.

Trade lifecycle and payoff: [Protocol flow](protocol-flow.md).

## Supported channels

`WsChannel` values and what each carries. Channels are role-oriented — subscribe only to the ones your role consumes.

| Channel | Producer(s) | Audience |
|---|---|---|
| `rfqs` | `RfqBroadcast`, `IndicativePricesRequest`, quote/order lifecycle | **Makers.** Takers do not subscribe — a taker's own RFQ/quote/order events (`RfqCreated`, `QuoteReceived`, `SponsoredTxToSign`, `OrderUpdate`, `RfqUpdate`) are delivered session-addressed regardless of subscription. |
| `trades` | `TradeExecuted` | There is no public trade tape: `TradeExecuted` reaches only the trade's maker and taker, session-addressed, with or without this subscription. |
| `stats` | `StatsUpdate` | Global venue stats. |
| `chain_events` | `ChainEvent` (position opened / settled / liquidated, market finalized) | Anyone watching chain activity. A taker tracks its own positions through owner-direct `PositionUpdated`, not this channel. |
| `markets` | `MarketCreated`, `MarketFinalized` | Anyone tracking the tradable market set. |
| `vaults` | `VaultCatalogChanged`, `VaultProjectionAdvanced` | Maker and taker sessions that list or watch vaults: they receive both, `VaultProjectionAdvanced` for every vault. `/vault` operator sessions are subscribed automatically and receive `VaultProjectionAdvanced` for their own vault only, and no `VaultCatalogChanged`. |

There is no `positions` channel: `PositionUpdated` and `MakerCapsUpdated` are delivered **owner-direct to the maker's session**, with no subscription.

Takers get their own positions owner-direct (`PositionUpdated`) and may add `stats` / `markets`. They do **not** need `rfqs`.

### Delivery criticality

When your outbound queue is full, the server handles a pushed message in one of two ways:

- **Critical**: the message is dropped and the connection is closed with `4002 slow_consumer`. Responses and some pushes are retried briefly first; lifecycle pushes fanned out from chain events are not. Reconnect and re-read state.
- **Best-effort**: the message is dropped silently and the connection stays open.

| Audience | Critical | Best-effort |
|---|---|---|
| `/maker` | `RfqBroadcast`, `QuoteUpdate`, `MarketCreated`, `MarketFinalized`, `VaultCatalogChanged`, `VaultProjectionAdvanced` | `TradeExecuted`, `ChainEvent`, `StatsUpdate`, `RfqSkipped`, `IndicativePricesRequest` |
| `/taker` | everything except `StatsUpdate` | `StatsUpdate` |
| `/maker/data`, `/vault` | everything | — |

Messages addressed to your session alone (responses, your own lifecycle, `PositionUpdated`, `MakerCapsUpdated`) always follow the critical rule.

`TradeExecuted` is a best-effort live hint and may be lost, delayed, or repeated.
Merge it with role-appropriate authoritative history by `trade.id`; never derive
trade counts or irreversible actions from the number of received frames.

## Timeout hierarchy

```
market.expiry_ts
  └─ rfq.expires_at                     # Auction window (no new quotes or accepts after this)

quote.valid_until                        # Cryptographic expiry (on-chain enforcement)
  └─ effective_expiry                    # = valid_until - settlement_buffer_seconds (server-side trading cutoff)
       └─ refresh point                  # = effective_expiry - quote_refresh_lead_seconds (quote freezes)

rfq.signature_deadline_at
  └─ tx_submit_timeout
```

### `rfq.expires_at` vs `quote.valid_until`

`expires_at` is the auction deadline. `valid_until` is the on-chain order validity.

- `rfq.expires_at` controls how long makers can submit quotes and the taker can accept. After this time new quoting/acceptance stops; an enqueued order remains unresolved until execution evidence arrives.
- `quote.valid_until` is the signed-order expiry. The on-chain program rejects opening the position at or after `valid_until`. It does not govern later settlement of an open position.

Choose `valid_until` beyond `expires_at`. A taker can accept in the last second of an auction. The signature deadline is capped at `expires_at`, and the signed transaction confirms on Solana after that. If `valid_until` equaled `expires_at`, the quote would freeze before the auction ended, and the on-chain order could expire before the transaction lands.

### Recommended `valid_until` range

```
hard min:    now + min_quote_validity_seconds             (default 60 s)
recommended: rfq.expires_at + min_quote_validity_seconds  (plus a little slack)
hard max:    market.expiry_ts
```

`min_quote_validity_seconds` and `settlement_buffer_seconds` come from `Welcome` or `GET /api/v1/venue`. The minimum validity covers the settlement buffer and the refresh lead. To calculate the refresh point, read `quote_refresh_lead_seconds` from `GET /api/v1/venue`; `Welcome` does not carry it. At `valid_until - settlement_buffer_seconds - quote_refresh_lead_seconds` the
server freezes the quote and sends `QuoteUpdate` `refresh_requested`, which ends that order. The recommended value keeps that point
at or after `rfq.expires_at`, so the quote stays acceptable for the whole auction.

Values below the hard min are rejected with `quote_expiry_too_short`. Values later than
`market.expiry_ts` are rejected with `market_expired`. A value far above the recommended one is
accepted, but after `rfq.expires_at` the server allows no accepts, so it only widens the maker's
exposure window.

Example: RFQ with `expires_at = now + 60s`, settlement buffer 50 s, refresh lead 10 s:

```
valid_until:      now + 120s
effective_expiry: now + 70s
refresh point:    now + 60s
```

### Invariants

- `quote.valid_until >= now + min_quote_validity_seconds` (default 60 s; the server rejects shorter expiries)
- `quote.valid_until <= market.expiry_ts` (hard server-side bound)
- `effective_expiry = quote.valid_until - settlement_buffer_seconds` (default 50 s)
- `rfq.expires_at < market.expiry_ts` (recommended client-side validation)
- `signature_deadline_at = min(accept time + signature_timeout, effective_expiry, rfq.expires_at)`

`signature_deadline_at` appears in `QuoteUpdate` `selected` (server -> maker; see [maker-api.md](maker-api.md)) and `SponsoredTxToSign` (server -> taker; see [taker-api.md](taker-api.md)).

## Reconciliation safety

Position rows carry `revision { slot, transaction_index, instruction_index }`. Compare revisions
lexicographically and apply a `PositionUpdated` or query row only if its revision is newer than the
stored one. `PositionUpdated` is `{ position, update_type }` with a full row. Equal revisions mean
equal state.

Use entity versions where available:
- `rfq_version` for RFQ lifecycle progression
- `order_version` for order lifecycle progression

`order_version` is present on order lifecycle pushes, not on `OrderStatus`. Lifecycle precedence uses ranks `accepted = 1`, `submitted = 2`, `failed = 3`, `confirmed = 4`. Confirmation can replace a locally recorded failure; a transition may skip a rank and replay keeps the same rank.

`GetOrderStatus` instead returns `state: pending | confirmed { position_pda } | expired | unknown`. Only `expired` proves nonexecution; `unknown` and timeouts do not. Reconnect reads are not an atomic snapshot; keep unresolved obligations separately from transient RFQ/UI caches.

On client side:
- drop an update only if `new_version < current_version`
- apply equal versions: one change can send several messages at the same version (several
  `cancelled`, `lost` then `RfqUpdate` `closed`, `RfqUpdate` `closed` then `filled`,
  `cancelled` `replaced` then the new order's `live`)

## Paging

Every WS list request requires `limit` (1 through 200; `max_page_size` in [`/venue`](http-api.md#get-apiv1venue), `MAX_PAGE_SIZE` in the Rust SDK, `PAGE_LIMIT` in the TS SDK) and `cursor`. Start with
`{"type":"start"}`. Each response includes `next_cursor`, an opaque string or
null. For the next page, send `{"type":"after","id":"<next_cursor>"}` with the
same filters. Stop at null. Never construct a cursor from a returned row.

```json
{"type":"GetMarkets","data":{"request_id":"00000000-0000-4000-8000-000000000001","limit":200,"cursor":{"type":"start"}}}
```

REST uses optional `limit` and `cursor` query parameters. `limit` defaults to 50
and allows 1 through 200. Omit `cursor` for the first page, then pass the opaque
`next_cursor` string directly as its value, URL-encoded as a query parameter.
Do not wrap a REST cursor in JSON. For example, request
`GET /api/v1/vaults?limit=100`, then
`GET /api/v1/vaults?limit=100&cursor=abc` if `next_cursor` is `abc`.
Vault deposit and withdrawal request routes allow at most 100 rows.
Out-of-range limits return `invalid_limit`; malformed cursors return
`invalid_cursor`. WS messages missing required fields fail decoding. Limits are
rejected, never clamped. Compound replies share one page budget across their
collections. Scalars repeat on each page. Token-market strike lists can span
pages; merge fragments by market PDA, `kind` and `side`.

Rust SDK `0.15.0` and TypeScript SDK `0.12.0` use one shared `fetch_all` or
`fetchAllPages` helper. Their normal list methods collect every page. Use an
explicit page method for incremental UI loading, such as
`getPositionsPageAsync` in TypeScript. Raw WS `request` methods return one page.
Keep push updates received during a read and apply position revisions before
replacing local state. Paged reads are recovery and history reads, not polling.

Public and admin Hello remain `1.0.0`. There is no compatibility layer. Old
clients can complete Hello but changed list calls fail request decoding or
response decoding. Previous limits of 500 or 1000 now return `invalid_limit`.
Push and cancellation acknowledgement shapes are unchanged and retain their
server hard bounds.
