# Acta Taker Quickstart

JSON-layer path for a taker: auth, discover markets, open an RFQ for a package of option legs, accept a quote, sign the sponsored transaction, and track the resulting position. This is the language-neutral protocol walkthrough. A TypeScript SDK wraps the same flow in [`web-client-ts-sdk.md`](web-client-ts-sdk.md).

The message catalogue is in [`../reference/taker-api.md`](../reference/taker-api.md). Units and envelopes are in [`../reference/ws-common.md`](../reference/ws-common.md). Trade mechanics and settlement are in [`../reference/protocol-flow.md`](../reference/protocol-flow.md). Onboarding is in [`../reference/sandbox.md`](../reference/sandbox.md).

A taker needs a Solana wallet keypair. There is no registration and no on-chain setup step: any wallet can open RFQs (rate-limited, and invite-gated on closed mainnet; see [Invite gating](#invite-gating-closed-mainnet)).

The wire is closed. Every field is present on every frame, a value that may be absent is a nullable field, and state-dependent shapes are tagged unions. The server rejects missing fields, unknown message types and unknown enum values.

---

## Endpoint

```
wss://devnet-api.acta.markets/taker
wss://beta-api.acta.markets/taker
```

## Connection and authentication

The first message from the client is `Hello`. The server accepts only `protocol_version` `1.0.0`. Any other value gets an `Error` with `unsupported_protocol_version` and the server closes the connection with code `4006`.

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

`protocol_version`, `on_disconnect`, `client_name` and `client_version` are all required, and `Hello` accepts no other fields. `on_disconnect` is `cancel_quotes` or `keep_quotes`; it sets how a maker's quotes are handled on disconnect.

The server responds with `Welcome`. `server_now_at_ms` is for clock sync, and `min_quote_validity_seconds` and `settlement_buffer_seconds` are the venue's quote window. Taker auth is lazy: you can authenticate immediately, or wait until the first authenticated action. Discovery (`GetMarkets`, `GetMarketDescriptors`, `GetTokenCaps`, `GetIndicativePrices` and others) works before auth; see "Authentication requirements" in [`../reference/taker-api.md`](../reference/taker-api.md).

### Fresh sign

1. Send `StartAuth` with your wallet pubkey. The server replies with `AuthRequest`, which carries a challenge string. The taker challenge includes a `Wallet:` line:

```
Acta RFQ Authentication

Sign this message to authenticate your wallet.

Wallet: {base58_pubkey}
Nonce: {hex_32_random_bytes}
Issued At: {RFC3339_timestamp}
```

2. Validate the full challenge with the [canonical auth rules](../reference/ws-common.md#what-to-sign): the exact domain, wallet, nonce, timestamp and final newline. Reject arbitrary endpoint text. Do this before you sign.
3. Sign the original UTF-8 bytes with your wallet key (Ed25519, no prefix or hashing).
4. Encode the 64-byte signature in base58.
5. Send `AuthChallenge`:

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

The server verifies the signature directly against `pubkey`. Auth must finish in 15 seconds or less after the challenge. With the default limit, the server accepts three failed attempts. On the fourth failed attempt, the server closes the connection. On success, the server sends `AuthSuccess { session_id, expires_at, role }` (`role` is `{ "type": "taker" }` for a taker), then `Snapshot`.

### Session resume

`AuthSuccess.expires_at` is a Unix timestamp in seconds. Store `session_id` and `expires_at`. On reconnect, if `now < expires_at`, send `ResumeAuth` and skip the wallet signature:

```json
{ "type": "ResumeAuth", "data": { "session_id": "60459575-ed18-48e7-a297-83f8491a67d3" } }
```

If the session is valid, the server returns `AuthSuccess`. If the session is invalid, expired or revoked, the server returns `AuthError { reason: "session_expired", message }`. Then use the fresh-sign flow. Sessions have a 24h default TTL (sliding, capped at 7 days) and survive disconnects. A failed `ResumeAuth` counts toward the three-attempt limit.

## Discovery

Fetch market metadata before opening an RFQ. `GetMarketDescriptors` returns the descriptor: `shapes`, `size_rule`, decimals, oracle PDAs and symbols.

```json
{
  "type": "GetMarketDescriptors",
  "data": {
    "request_id": "d876b87a-cf5c-4a4b-a778-057ca6427e99",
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
    "request_id": "bdcca0b2-0709-4667-a8ca-c8df7bd52563",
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
    "request_id": "12182418-8ef3-4e89-ad0e-b8f0dc3ff74c",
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

Query requests require `request_id`, and responses echo it. Discovery returns tradable markets only. Cache descriptors and re-read them when an authenticated session receives `ReferenceChanged`, which also covers a market passing its trading cutoff. Before auth, or without WebSocket, read `GET /api/v1/tokens` and `GET /api/v1/markets` with `If-None-Match` (see [HTTP API](../reference/http-api.md#reference-data)).

### Which packages a market offers

Each market row carries `shapes`, what the pair allows on the market:

```json
{ "physical_single": true, "collar": false, "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 } }
```

- `physical_single`: one physical option, written or bought.
- `collar`: a physical collar.
- `cash`: `{ "type": "none" }`, or `{ "type": "legs", min_legs, max_legs, max_ratio }`: cash packages of `min_legs..=max_legs` legs with every `|ratio|` at most `max_ratio`; `1 <= min_legs <= max_legs <= 4`, `1 <= max_ratio <= 4`.

Every package goes to the one market of its pair and expiry. A market that opens nothing, such as one created before structures (on-chain `position_types` `0`), stays in HTTP `/api/v1/markets?active=false` with `status` `closed` and empty `shapes` while it can still hold positions. Its positions settle as usual, and nothing new opens on it. WS `Snapshot` and `Markets` list only `active` markets, so they leave it out. An RFQ for a package the market does not allow fails with `package_not_allowed`.

> **Size rules.** `size_rule = { min_size, max_size, step }` is in underlying atoms, keyed by underlying mint. A valid `quantity` satisfies `min_size <= quantity <= max_size` and `(quantity - min_size) % step == 0`. If a market's underlying mint has no configured rule, `RfqRequest` is rejected with `missing_size_rule_for_underlying_mint`. `GetMarketDescriptors` and `GetTokens` fail the whole request if any active market lacks a rule. `GetTokens` returns the same rule on each underlying token.

> **Strike tick.** An underlying token carries `strike_tick`, `1e9`-scaled like strikes. Every leg strike must be a multiple of it, or the RFQ fails with `invalid_strikes`.

## The RFQ flow

```
RfqRequest -> RfqCreated -> QuoteReceived (0..N) -> AcceptQuote
  -> SponsoredTxToSign -> [sign] -> SubmitSignedSponsoredTx
  -> OrderUpdate (accepted -> submitted -> confirmed) -> RfqUpdate closed
```

### 1. Open the RFQ

`terms` is the package you get: `settlement` (`cash` or `physical`) and one to four legs `{ kind, strike, ratio }`. A positive `ratio` means you are long the leg; selling a package is its legs negated. A bought single option needs a deposit before expiry to exercise; a cash package needs none.

| Package | `settlement` | `legs` |
|---|---|---|
| Write a covered call | `physical` | `call 136 -1` |
| Write a cash-secured put | `physical` | `put 136 -1` |
| Buy a call | `physical` | `call 136 +1` |
| Protective collar (you hold the underlying) | `physical` | `put 130 +1, call 160 -1` |
| Buy a call spread | `cash` | `call 150 +1, call 160 -1` |
| Sell a put spread | `cash` | `put 130 +1, put 140 -1` |
| Iron condor, sold | `cash` | `put 120 +1, put 130 -1, call 160 -1, call 170 +1` |

Strikes are `1e9`-scaled decimal strings on the wire (`"136000000000"`). A cash package needs call ratios summing to zero and a payoff that is not constant; a collar is a `put K1` and a `call K2` with opposite ratios `±1` and `K1 < K2`. Legs may arrive in any order; the server sorts them.

`quantity` is always in underlying atoms, for every package, and must satisfy `size_rule`. For a UI that collects a quote amount (for example USDC), convert it and snap it to the size rule: see [Quantity and collateral by product](../reference/ws-common.md#quantity-and-collateral-by-product). The wallet must hold the [full collateral](../reference/taker-api.md#rfqrequest-taker---server) when it sends the RFQ.

```json
{
  "type": "RfqRequest",
  "data": {
    "request_id": "c4c27c29-77a6-440f-ab30-f340e5d6f7be",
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
    "quantity": "1000000000",
    "timeout_seconds": 30
  }
}
```

`request_id` is required and is also the idempotency key; it is not the RFQ id. The server answers with `Reply { request_id, result }`: `accepted`, or `error { error, delivery }`. After `accepted` it sends `RfqCreated { rfq_id, rfq_version, terms, request_id, expires_at, created_at, order_options }`, where `rfq_id` is the server's id for the RFQ, and broadcasts the RFQ to eligible makers. `order_options` is the list of `terms` makers may quote. For a single physical option it is a strike ladder of the same kind and side; for every other package it holds exactly your `terms`.

Resending the same `request_id` creates nothing new: the server returns the same `RfqCreated`, followed by `RfqUpdate` `closed` if the RFQ already ended. It remembers the id while it retains the RFQ (`closed_rfq_ttl` after the close). An Active RFQ closes when your connection drops.

### 2. Collect quotes

Makers stream `QuoteReceived`. Each quote is firm and hash-bound through `order_id`:

```json
{
  "type": "QuoteReceived",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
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
    "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
    "price": "-50000000",
    "valid_until": 1710000350,
    "nonce": "42",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "net_price": "-49750000"
  }
}
```

- `terms` is the RFQ's `terms`, or for a single physical option the same kind and side at one of `order_options.strikes`, the strike ladder whose first strike is yours. Every other package has `order_options` `{ "type": "exact" }`.
- `price` is the gross premium per package unit, `1e9`-scaled and signed: positive, you pay; negative, you receive. Lower is better for you. Use it with `order_id` for all order operations.
- `net_price` is a display estimate of the same price after the protocol fee. The authoritative amount is computed on chain at open and appears as `premium_atoms` on the position row.

You pick the winner; the server's ranking is advisory. One quote fills the full quantity, with no partial fills.

### Collateral and premium

- Single option: a written call locks `quantity` underlying, a written put the strike notional. A bought one locks nothing at open and is funded before expiry to exercise.
- Cash package: each side locks its own worst case in quote at open. At expiry the payoff `Σ ratio × intrinsic` moves between the two locks; each side keeps the rest. It goes Open -> Settled and is never funded or liquidated.
- Collar: the side long the put locks `quantity` underlying, the other side the notional at `K1`. Below `K1` the put is exercised, between the strikes both get their deposits back, above `K2` the call side takes the underlying at `K2` if it topped up the difference, or its value in the underlying otherwise.
- The gross premium `|price|` per unit goes from the payer to the other side. Single options pay `min(premium_fee, volume_fee)` on the strike notional; cash packages and collars pay the volume fee alone. Read the quote token's `protocol_fees` (`premium_bps`, `volume_bps`) from `GET /api/v1/tokens`.

Worked numbers are in [`../reference/taker-api.md`](../reference/taker-api.md#collateral-and-premium).

### 3. Accept and sign the sponsored transaction

Name the winning quote by `order_id`:

```json
{
  "type": "AcceptQuote",
  "data": {
    "request_id": "9d1d8cdb-ca7d-40f9-aa7f-65198a1bdc46",
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111"
  }
}
```

The server locks the quote and builds a transaction to sign:

```json
{
  "type": "SponsoredTxToSign",
  "data": {
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "tx_base64": "<base64 v0 VersionedTransaction>",
    "last_valid_block_height": 312456789,
    "signature_deadline_at": 1710000040
  }
}
```

`last_valid_block_height` is the block height the transaction's blockhash is valid through. `tx_base64` is a v0 `VersionedTransaction` with two signature slots. The keeper is the fee payer and co-signer in slot 0. The taker signs slot 1 as the collateral authority. Steps (any language):

1. Base64-decode `tx_base64` to bytes.
2. Verify the transaction before you sign it (see below).
3. Sign the transaction with the taker wallet key.
4. Put the signature in slot 1. Do not change slot 0, the account order or the message.
5. Serialize the partially signed transaction again.
6. Encode it in base64.
7. Send `SubmitSignedSponsoredTx` before `signature_deadline_at` (Unix seconds):

```json
{
  "type": "SubmitSignedSponsoredTx",
  "data": { "request_id": "ee6d4571-8ba1-485e-a75c-6fd266371e2f", "order_id": "1111111111111111111111111111111111111111111111111111111111111111", "tx_base64": "<signed, base64>" }
}
```

`AcceptQuote` and `SubmitSignedSponsoredTx` are answered with a `Reply` (`accepted` or `error`) carrying the same `request_id`. A failed submission also says `delivery`: `not_forwarded` (this request was not sent) or `unknown` (it may have been). If every submission that you made returned `not_forwarded`, the order did not execute. Otherwise, check `GetOrderStatus` before you treat the order as not executed.

> The wallet must support versioned (v0) transaction signing. Browser wallets that only sign legacy transactions will not work. For headless and bot takers, sign the raw message bytes with the keypair directly (see below). If a wallet cannot sign arbitrary bytes at all, WebSocket auth also fails; use a server-side signer.

### Sponsored transaction: raw signing

The TypeScript SDK provides a signing helper that verifies the served transaction. If you sign with any other tool, first verify these items against your accepted order: the program, market, product terms, quantity, price, accounts and all instructions. The [expected instructions](#expected-instructions) are listed below. For a custom byte-level signer you do not need to reconstruct a `VersionedTransaction`. `tx_base64` decodes to Solana's wire transaction format:

```
<shortvec(sig_count)> | sig[0..64] | sig[1..64] | … | <message bytes>
```

- `shortvec(sig_count)` is a compact-u16 (little-endian base128 varint) count of signatures. For a sponsored transaction it is one byte, `0x02`.
- Each signature slot is 64 bytes, ordered to match the message's required signers.
- Slot 0 is the keeper (fee payer), left zeroed at this stage. The keeper fills it after you submit.
- Slot 1 is the taker. It is the one slot you fill.

Check that account key 1 of the message is your pubkey and that account key 0 is the keeper, the `hot_authority` field of the program's `GlobalConfig` account (PDA seed `global_config`).

To sign:

1. Read the `shortvec` at offset 0 to get `sig_count` and its byte length `n`.
2. `msg_start = n + sig_count * 64`. The message bytes are `tx[msg_start..]`.
3. Sign those message bytes with the taker key. The result is a raw 64-byte Ed25519 signature. A signature over the message bytes is a valid transaction signature.
4. Write the 64 bytes into slot 1: `tx[n + 64 .. n + 128] = signature`.
5. Base64-encode the whole buffer.
6. Send the result in `SubmitSignedSponsoredTx`.

Do not modify the message bytes, the account order or slot 0.

> **The maker's signature is not a signer slot.** The maker's Ed25519 signature over `order_id` rides inside the message as an Ed25519-program verify instruction that immediately precedes the open instruction. The only signer slot you touch is the taker's.

Library shortcuts:
- **Rust** (`solana-sdk`): deserialize with `bincode`, sign `tx.message.serialize()` with the taker `Keypair`, set index 1 in `tx.signatures`, or operate on the raw bytes as above.
- **Python** (`solders`): `tx = VersionedTransaction.from_bytes(raw)`, sign `bytes(tx.message)`, assign into index 1 of `tx.signatures`, re-serialize.
- **TypeScript**: `verifyAndSignTakerFill({ txBase64, quote, rfq, keeper, taker, tables, bounds, signer, makerVault })` from `@acta-markets/ts-sdk/ws` (no `@solana/web3.js`).

`verifyAndSignTakerFill` rebuilds the expected transaction from the accepted quote and the RFQ terms and refuses to sign on any mismatch. It checks the program and market PDA, the order ID recomputed from the quote (it must equal `order_id`), the maker's Ed25519 check over it right before the open instruction, the open instruction's accounts and arguments, the keeper fee payer, no extra signers or instructions, and a compute budget within `bounds`. For a cash package or a collar it checks the structure open instruction with the legs and the payer the program will store. `keeper` is the `GlobalConfig.hot_authority` address. Pass the wallet's `signTransaction` to the helper as `signer`. Do not call it on the served transaction directly. Details: [`web-client-ts-sdk.md`](web-client-ts-sdk.md).

### Expected instructions

The keeper is the fee payer. It also pays the rent of the position and of every ATA created here. The taker pays only the wrap transfer. In order:

| # | Program | Instruction | When |
|---|---|---|---|
| 1 | Compute Budget | `SetComputeUnitLimit` | Always |
| 2 | Compute Budget | `SetComputeUnitPrice` | Always |
| 3 | Associated Token | `CreateIdempotent`: the taker's wSOL ATA | A written call or your collar on wSOL, when wSOL falls short |
| 4 | System | `Transfer` from the taker to that ATA: collateral minus existing wSOL | Same |
| 5 | SPL Token | `SyncNative` on that ATA | Same |
| 6 | Associated Token | `CreateIdempotent`: the taker's quote ATA | Always |
| 7 | Associated Token | `CreateIdempotent`: the position's collateral ATA | Always |
| 8 | Ed25519 | Verify the maker's `quote_signing` signature over `order_id` | Always |
| 9 | Acta | The open instruction | Always |

The open instruction depends on the product and the maker:

| Quote | Instruction | Discriminant |
|---|---|---|
| Single option, ordinary maker | `OpenPosition` | `7` |
| Cash package or collar, ordinary maker | `OpenStructure` | `7` |
| Single option, vault maker, you write | `OpenPositionForVaultHolder` | `42` |
| Cash package or collar, vault maker, the vault holds | `OpenStructureForVaultHolder` | `42` |
| Single option, vault maker, you buy | `OpenPositionForVaultWriter`, holder byte `1` | `41` |
| Cash package or collar, vault maker, you hold | `OpenStructureForVaultWriter`, holder byte `1` | `41` |

A single and a structure share one discriminant. The data length tells them apart: a single is 74 bytes and a structure 107, plus the trailing `side` or holder byte where the instruction has one. Discriminants 77 to 80 and 83 to 85 are retired; the program rejects them with `InvalidInstructionData`.

A vault maker's transaction has no steps 3 to 5. When you buy from a vault it has only steps 1, 2, 7, 8 and 9: you sign slot 1, pay the gross premium from your quote ATA, and the vault's delegate key signs the order id in step 8.

The data of `OpenPosition` is the discriminant, `position_type` (`u8`), then `strike`, `quantity`, `price`, `valid_until` and `nonce` (each `u64`, little-endian), then `order_id` (32 bytes), then `side` (`u8`, `1` when you hold). `OpenStructure` carries `quantity`, `price`, `valid_until`, `nonce`, `order_id`, then the holder's `legs` (41 bytes, as in the [order preimage](../reference/maker-api.md#order-id-preimage)), `payer` (`u8`, `0` holder, `1` writer) and `side`. `price` is always the unsigned gross premium per unit. The vault writer instructions end with the holder byte instead of `side`, with the same meaning. Compare these fields with the order. The accounts are in the IDL, `ACTA_IDL` in `@acta-markets/ts-sdk`.

### 4. Track the order

The server relays keeper progress as `OrderUpdate { order_id, order_version, state }`:

| Event | Meaning |
|---|---|
| `OrderUpdate` `accepted` | Signed transaction accepted and queued for execution. An exact `AcceptQuote` retry may also receive it as a liveness ACK. It does not confirm chain execution. |
| `OrderUpdate` `submitted` | Transaction sent to Solana. Carries `transaction_signature`. |
| `OrderUpdate` `confirmed` | Position opened on chain. Carries `position_pda`. Final. |
| `OrderUpdate` `failed` | The order did not execute and its transaction cannot land. Carries `reason { type, message }`. Final. |
| `RfqUpdate` | `available`: the selected order did not trade and the RFQ takes quotes again. `closed`: terminal RFQ event; on a fill it follows `OrderUpdate` `confirmed`. Drop per-RFQ state only on `closed`. |

Drop an update only if its `order_version` or `rfq_version` is lower than the one you hold; equal versions apply.

### 5. Failure and retry

A `failed` `reason` is `{ type, message }`. Branch on `type` (see [`OrderUpdate`](../reference/taker-api.md#orderupdate-server---taker)). Show `message`. No reason permits you to replay the old order. Take another quote or open a new RFQ.

The keeper retries its own submission failures, up to five attempts. It sends `failed` only when the transaction cannot land. If the outcome is uncertain, the keeper sends nothing. If an order gets no final update, reconcile it with `GetOrderStatus`.

If the signature times out or the transaction build fails, the order gets `OrderUpdate` `failed` and the RFQ gets `RfqUpdate` `available`. The server discards only the winning quote. It restores the losing quotes that are still valid.

## Cancelling

```json
{ "type": "CancelRfq", "data": { "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e", "request_id": "da768e65-a1f4-44e1-a0b6-53d2a5ae1815" } }
```

The answer is one `Reply` with the same `request_id`. On success it is `accepted`, and the RFQ, active or awaiting your signature, closes with `RfqUpdate` `closed` and `reason: "taker_cancelled"`. An RFQ of yours that is already closed also gets `accepted`. A failure is a `Reply` `error`: `RfqNotFound`, or `Generic` `order_already_submitted` once your signed transaction is queued (resolve it with `GetOrderStatus`).

## Position lifecycle

Once open, the position's collateral is locked in its own escrow. There is no margin and no early exercise. Settlement requires a finalized market.

`PositionInfo.state` is an object tagged by `type`:

| `type` | Meaning |
|---|---|
| `open` | Collateral locked, premium paid. |
| `funded` | Single options and collars. The holder deposited the settlement asset (`DepositFundsToPosition`): the maker of a sold position, you on a bought one. A withdrawal before expiry (`WithdrawFundsFromPosition`) makes it `open` again. |
| `settled` | Market finalized after expiry and assets distributed. Carries `settlement`. |
| `liquidated` | Single options only. An unfunded in-the-money position was closed by a permissionless liquidator, who fronts the settlement to the taker. Carries `settlement_price` and `received`: the writer is paid as if exercised, the holder receives nothing. |
| `terminal_pending` | The chain has settled or liquidated the position at `slot` and the server has not sealed that slot yet. `outcome` is `physical { is_otm }`, `not_exercised` (an unfunded in-the-money buy), `cash`, `collar` or `liquidated`. Display only. |

For a covered call or cash-secured put that is in the money, the maker supplies the settlement asset. If it remains unfunded, a permissionless liquidator can supply that asset and receive the corresponding collateral. Locked collateral does not guarantee a liquidation deadline: completion depends on someone providing the funding.

A cash package goes from `open` straight to `settled`. Its `settlement` is `{ "type": "cash", "settlement_price", "received" }`. A collar settles as `{ "type": "collar", "settlement_price", "zone", "received" }`, with `zone` `put`, `between` or `call` where the fixing fell, a physical option as `{ "type": "physical", "settlement_price", "is_otm", "received" }`, and an unfunded in-the-money buy as `{ "type": "not_exercised", "settlement_price", "received" }`. `received { underlying, quote }` is what your side received, in atoms.

Every position row carries `revision { slot, transaction_index, instruction_index }`, both decimals and your `side`: `terms`, `premium` (per unit, signed from your side: positive, you paid), `premium_atoms`, the quote atoms you paid with the protocol fee or, negative, received, and `collateral` `{ type: "underlying" | "quote", atoms }`. Track positions in two ways:

- The session receives `PositionUpdated { position, update_type }` for your positions. It holds the full row and needs no subscription. Apply a row only if its `revision` is newer than the stored one for that `pda`.
- Call `GetPositions` for an authoritative read. Every filter is required:

```json
{
  "type": "GetPositions",
  "data": {
    "request_id": "bed38de1-c72c-4d2f-aa15-a91f54760313",
    "market_pda": { "type": "all" },
    "underlying_mint": { "type": "all" },
    "status": { "type": "all" },
    "min_expiry_ts": null,
    "limit": 50,
    "cursor": { "type": "start" }
  }
}
```

Subscribing to `chain_events` additionally delivers `ChainEvent` frames such as `PositionSettled` and `PositionLiquidated`. Settlement mechanics and payoff tables are in [`../reference/protocol-flow.md`](../reference/protocol-flow.md).

## Reconnection and recovery

Subscriptions do not persist across disconnects, and the server does not replay missed events. After you reconnect:

1. Authenticate again (resume or fresh).
2. Subscribe again.
3. Read the current state again with these requests:

```json
{
  "type": "GetMyActiveRfqs",
  "data": {
    "request_id": "be6a5250-d206-47c0-af23-67fae5769ff9",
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
    "request_id": "8bf9b65c-ff7f-4e67-aa70-e9685d430762",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111"
  }
}
```

```json
{
  "type": "GetPositions",
  "data": {
    "request_id": "ceb45eb9-8195-4778-af5d-3e91a001258d",
    "market_pda": { "type": "all" },
    "underlying_mint": { "type": "all" },
    "status": { "type": "all" },
    "min_expiry_ts": null,
    "limit": 50,
    "cursor": { "type": "start" }
  }
}
```

Lifecycle events can be redelivered after recovery. Process them idempotently by `order_id` and gate on `*_version`.

After `AuthSuccess`, reconcile your state with `GetMyActiveRfqs`, `GetPositions` and `GetOrderStatus`. Only a successful resume of the same credential transfers ownership of an unfinished signature. Then:

- If the signature of a pending order in that session was not sent, send the exact same `AcceptQuote` again. The server sends the signing payload again.
- If an order is submitted or enqueued, query its status. Do not send trading commands again.

`OrderStatus` carries `{ request_id, order_id, state }`, with `state` equal to `{ "type": "pending" }`, `{ "type": "confirmed", "position_pda": "..." }`, `{ "type": "expired" }` (never executed and never can) or `{ "type": "unknown" }`. It has no `order_version`; versions apply to lifecycle pushes. `unknown`, missing positions and timeouts leave the outcome unresolved. See [Delivery and recovery](../reference/taker-api.md#delivery-and-recovery).

## Invite gating (closed mainnet)

On closed mainnet the server sends `RequireInvite` after auth if the wallet is not registered, and `RfqRequest` returns `InviteRequired` until an invite is redeemed:

```json
{ "type": "RedeemInvite", "data": { "request_id": "7c84e1bc-7342-44d1-a3de-b22bf7eb3d8f", "code": "abc123" } }
```

The authenticated session proves wallet ownership; no separate signature is needed. After redemption the taker receives a shareable `referral_code`. Devnet is open and needs no invite. Error codes (`invalid_code`, `code_exhausted`, `code_expired`, `code_disabled` and others) are in [`../reference/taker-api.md`](../reference/taker-api.md#invite-error-types).

## Operational defaults

| Topic | Value |
|---|---|
| Application `Ping` | Optional clock sample, for example every 30s. `Pong` carries `server_now_at_ms`. Transport pongs maintain liveness; the default idle timeout is 90s. |
| Server WebSocket ping | Every 30s. Raw clients must answer protocol pings. |
| Reconnect backoff | Exponential with jitter, for example 1s initial, 30s cap, ±20%. |
| Clock skew | Track `offset = server_time − local_time` from `Welcome` and `Pong`. Apply it to `expires_at` and `signature_deadline_at`. |
| Signature deadline | `min(now + 30s, quote effective_expiry, rfq.expires_at)`. Sign promptly after `AcceptQuote`. |
| Rate limits | See [Rate limits and admission](../reference/ws-common.md#rate-limits-and-admission). `RateLimit` errors carry a reason code. |

`valid_until` (on-chain order validity) is the maker's concern. The taker never sets it.

## Integrating from other languages

The reference docs are the language-neutral wire spec. To build a taker client in any language you need:

1. An Ed25519 keypair and the ability to sign raw bytes (challenge auth and transaction signing).
2. A Solana library that can deserialize, partially sign and re-serialize a v0 `VersionedTransaction`, for example `solders` or `solana-py` (Python), `solana-sdk` (Rust), `@solana/web3.js` (TypeScript). Or the raw-byte path above.
3. A WebSocket client that answers protocol pings.
4. A strict JSON codec for the closed wire: required fields, nullable fields and tagged unions.

The RFQ flow itself needs no RPC: markets, quotes, positions and the sponsored transaction arrive over WebSocket. An RPC read of the `GlobalConfig` account is needed only to learn the keeper address for transaction verification. Contact the Acta team for a Rust or Python starter if you are not on TypeScript.

## Reference

- [Taker API reference](../reference/taker-api.md): message catalogue and error variants
- [Taker wire examples](taker-wire-examples.md): complete JSON session and branch scenarios
- [Web client SDK (TypeScript)](web-client-ts-sdk.md): the same flow via `@acta-markets/ts-sdk`
- [Protocol flow](../reference/protocol-flow.md): trade lifecycle, economics, settlement, risk
- [WS common conventions](../reference/ws-common.md): units, envelopes, collateral formulas, timeouts
- [Capacity limits](../reference/caps.md): OI, notional and liability caps
- [Sandbox / Devnet](../reference/sandbox.md): endpoints, faucets, program addresses
- [FAQ](../reference/faq.md)
