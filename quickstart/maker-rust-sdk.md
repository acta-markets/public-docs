# Acta Rust Maker SDK

[`acta-maker-sdk`](https://crates.io/crates/acta-maker-sdk) is the Rust client for the maker WebSocket protocol. It handles auth, reconnects, request/response correlation, and lifecycle bookkeeping.

For bots, the managed client owns the connection, re-authentication, subscription replay, state reads before readiness, and message receiver. `WsClient` is the raw client for tests, recorded sessions, or custom auth.

For JSON-layer integrations, see [`maker-quickstart.md`](maker-quickstart.md). Messages are in [`../reference/maker-api.md`](../reference/maker-api.md); wire conventions are in [`../reference/ws-common.md`](../reference/ws-common.md). Runnable examples: [github.com/acta-markets/rust-maker-sdk](https://github.com/acta-markets/rust-maker-sdk).

---

## Installation

```toml
[dependencies]
acta-maker-sdk = { version = "0.15.0", features = ["ws-client"] }
```

The SDK speaks WS protocol `1.0.0` (`WS_PROTOCOL_VERSION`). The wire is closed: every field is present, a value that may be absent is a nullable field, and decoding rejects unknown message types, error codes, enum values and missing fields. This guide covers ordinary makers; vault operators use the `vault` feature, see the [vault operator guide](vault-operator-guide.md).

Quote-only integrations need `ws-client`. `chain` adds Solana instruction builders; `chain-rpc` adds on-chain reads; `http` adds the read-only HTTP client; `vault` adds `chain::vault` and the vault operator client and implies `ws-client` and `chain`.

One key signs both the auth challenge and every quote: the `quote_signing` key stored in your on-chain Maker account. Acta registers it with the admin-gated, timelocked `RegisterMaker`; it may equal `maker_owner`.

---

## Connection

This fragment runs inside an async function returning `Result`. Supply `url: String`, `maker_owner: [u8; 32]`, and `quote_signing_secret: [u8; 32]`. The signing key must be registered for authentication and quote signing under that maker owner.

```rust
use acta_maker_sdk::{
    Address32, BytesSigner, ShapeSet, WS_PROTOCOL_VERSION,
};
use acta_maker_sdk::ws::maker::{MakerDataClient, MakerQuoteClient};
use acta_maker_sdk::ws::managed::{ManagedWsConfig, MakerWsEndpoint};
use acta_maker_sdk::ws::types::{HelloData, MintScope, OnDisconnect, SubscribeData, WsChannel};
use std::sync::Arc;

let signer = Arc::new(BytesSigner::from_secret(quote_signing_secret));
let owner = Address32::new(maker_owner);

let hello = HelloData {
    protocol_version: WS_PROTOCOL_VERSION.to_string(),
    on_disconnect: OnDisconnect::CancelQuotes,
    client_name: "my-bot".to_string(),
    client_version: env!("CARGO_PKG_VERSION").to_string(),
};

let quote_config = ManagedWsConfig::new(url.clone(), hello.clone(), signer.clone(), owner)
    .low_latency()
    .with_initial_subscribe(SubscribeData {
        shapes: ShapeSet::ALL,
        request_id: uuid::Uuid::new_v4(),
        channels: vec![WsChannel::Rfqs],
        underlying_mints: MintScope::All {},
        quote_mints: MintScope::All {},
    });

let quote_client = MakerQuoteClient::spawn(quote_config)?;
let mut messages = quote_client.subscribe_messages(); // Consume recovery before quoting.

let data_config = ManagedWsConfig::new(url, hello, signer.clone(), owner)
    .with_endpoint(MakerWsEndpoint::Data);

let data_client = MakerDataClient::spawn(data_config)?;
```

`url` accepts `http(s)://` and `ws(s)://` interchangeably. The default endpoint appends `/maker`; `with_endpoint(MakerWsEndpoint::Data)` appends `/maker/data`. `ShapeSet::ALL` quotes single physical options, collars and cash packages of one to four legs with `|ratio|` up to 4; `ShapeSet::PHYSICAL` single options only. `ShapeSet::new(physical_single, collar, cash)` builds any other set; `cash` is `CashShapes::None {}` or `CashShapes::legs(min_legs, max_legs, max_ratio)`, which refuses legs the server would not take (`InvalidShapeSet` unless `1 <= min_legs <= max_legs <= 4` and `1 <= max_ratio <= 4`). RFQ delivery follows it.

`HelloData` has four required fields: `protocol_version` (use `WS_PROTOCOL_VERSION`, exactly `1.0.0`), `on_disconnect`, `client_name` and `client_version`. A different protocol version gets `unsupported_protocol_version` and a close with code 4006; the managed client terminates with `UnsupportedProtocolVersion`. There is no feature negotiation.

`on_disconnect` is `CancelQuotes` or `KeepQuotes`. With `CancelQuotes` the server cancels the connection's active and retained non-winning quotes on disconnect. Selected/executing orders remain obligations. With `KeepQuotes` resting quotes stay live while the maker is offline. Use the same `hello` for the data client; it owns no quotes.

The signer is an `Arc<dyn SignerLike + Send + Sync>`. It signs the auth challenge with the registered key; the fourth argument is the maker owner as an `Address32`, required even when the owner key signs. Pass that same owner to every quote's `.sign(owner, signer)`. `ManagedWsConfig::new_async(url, hello, signer, owner)` takes an `AsyncSignerLike` for HSM- or KMS-backed keys. `BytesSigner` holds an ed25519 keypair in memory and zeroes it on drop.

`low_latency()` uses 2 s ping/pong deadlines, a 1 s write timeout and a larger command buffer. The inbound ring holds 4096 messages by default. The default gap policy is `EndpointDefault`: reconnect on inbound gaps for Quote, surface them for Data. `low_latency()` selects `Reconnect` on either endpoint. A gap on the quote endpoint therefore reconnects, and with `CancelQuotes` the disconnect removes the connection's active and retained non-winning quotes (selected/executing orders survive); keep the receiver draining.

Readiness reads depend on the endpoint:

- Quote: `GetSubscriptions`, then `Unsubscribe` for channels the server holds and the client does not want, then `Subscribe` with the desired target and a wait for its `Reply` `subscribed`. After that it reads `GetActiveRfqs` and `GetMyQuotes { scope: Live }`. Both live reads follow continuation pages before the session reports Ready. A page that claims more rows without a cursor row fails recovery.
- Data: `GetMmSummary`.

`initial_subscribe` seeds the desired subscription target; its `request_id` is not sent on the wire, and recovery uses fresh request IDs. Dynamic subscription changes update the desired target after acknowledgement.

Resume can restore a server-side mint scope. The SDK sends `Subscribe` with both mint lists, including empty lists, to replace it with its local target. `Ready` identifies a connection epoch whose required reads completed; the strategy must consume them and reconcile its own unresolved orders before resuming risk-taking. These reads are not an atomic execution snapshot.

---

## Quoting

After applying recovery, retain that `recovery_epoch: u64` with the strategy state and build quotes from its `RfqBroadcast`. `quote_client.bind_rfq(rfq).await` returns an `RfqBinding`: it verifies the market PDA and terms under `ACTA_PROGRAM_ID` (the same on devnet and mainnet) and carries the market's mint decimals from the session's token cache. An unknown mint refreshes `GetTokens` once; a mint the venue does not list is `BindRfqError::UnknownMint`. Skip the RFQ on any `bind_rfq` error:

```rust
use std::time::Duration;

use acta_maker_sdk::{
    AtomicNonceGenerator, Nonce, QuoteBuildError, QuoteExpiry, QuoteWindow, SignedPrice,
};

static NONCE_GEN: AtomicNonceGenerator = AtomicNonceGenerator::new();

// `venue` is `HttpClient::new(DEVNET_API)?.venue().await?`, fetched at startup; a `Welcome`
// gives the same window. `rfq` is the current borrowed RfqBroadcastMessage; `price` is your
// SignedPrice per package unit from the taker's side: positive, the taker pays.
let window = QuoteWindow::from(&venue);
let valid_until = QuoteExpiry::after(Duration::from_secs(90)).ok_or("clock")?;
let Ok(binding) = quote_client.bind_rfq(rfq).await else { continue };
let quote = match binding
    .quote(window, price, valid_until, Nonce::new(NONCE_GEN.next_u64()?))
    .sign(owner, signer.as_ref())
{
    Ok(quote) => quote,
    // This RFQ cannot take this quote; skip it, keep quoting.
    Err(
        QuoteBuildError::ValidUntilAfterMarketExpiry { .. }
        | QuoteBuildError::Terms(_)
        | QuoteBuildError::PremiumRoundsToZero { .. },
    ) => continue,
    Err(error) => return Err(error.into()),
};

quote_client.quote_in_epoch(quote, recovery_epoch).await?;
```

`binding.quote(window, price, valid_until, nonce)` takes every input the order needs; `.sign(maker_owner, signer)` puts the owner into the preimage, also when the owner key signs, and checks the window at the signing clock: `valid_until` at least `now + min_quote_validity_seconds`, not after the market's expiry, and `valid_until − settlement_buffer_seconds` after now, or on a standing-order RFQ after `window_end` and no later than `handout_end` (`QuoteBuildError::ValidUntilTooSoon`, `ValidUntilAfterMarketExpiry`, `ValidUntilWithinSettlementBuffer`, `ValidUntilAfterHandoutEnd`). `QuoteWindow` comes from the `Venue` (`http` feature) or the session's `Welcome`, or is built from its two `Duration` fields. `sign_with_async_signer(maker_owner, signer)` takes an `AsyncSignerLike`; a vault operator's `client.sign_quote(&builder)` signs with the vault PDA as owner.

On a bare `WsClient` bind by hand: `RfqBinding::from_broadcast(rfq, decimals)?`, with `TokenDecimals { underlying, quote }` from `GetTokens` or `MarketDecimals`. `from_broadcast_for_program` binds to a different locally configured deployment; never take that program ID from the RFQ.

`DEVNET_API`, `DEVNET_WS`, `MAINNET_API` and `MAINNET_WS` are the public origins.

The builder takes the quote's `terms` from the RFQ and maps them and the signed price onto holder, writer, payer and the order layout (`Terms::open`): 182 bytes for a single physical option, 224 for a cash package or collar. It refuses a price the program would not open with `QuoteBuildError::Terms`, and a nonzero price whose premium on the quantity rounds to zero atoms with `QuoteBuildError::PremiumRoundsToZero` (the server rejects that quote). For a single physical option, `.terms(option)` quotes another strike of the ladder in `RfqBinding::offered_terms()`, which follows `order_options`: on `Ladder { strikes }` the same kind and side at each strike, the requested one first; on `Exact` the RFQ's `terms` alone. Every other package is quoted exactly as requested; `.terms` with anything else fails with `QuoteBuildError::TermsNotOffered`. Writing for a taker who holds is covered in [Writing taker buys](#writing-taker-buys). A vault trades as taker with `VaultTrade` (single options and cash packages) when its operator holds the permission for its side; see the [vault operator guide](vault-operator-guide.md).

### Pricing packages

An RFQ carries the package the taker gets. Value it from your per-leg marks with `terms.value(|leg| mark)`, which sums ratio × mark, add your edge, and quote the result as a `SignedPrice`. Never flip a sign for the side: a taker writing a call sends `call K −1`, so its value is negative and so is your bid.

```rust
use acta_maker_sdk::{FeeRates, Rounding, Scale, SignedPrice};

// `rfq` is the borrowed RfqBroadcastMessage; `tokens` the `GetTokens` list (fees and decimals);
// `mark` is your per-leg price in quote per underlying unit.
let fair = rfq.terms.value(|leg| mark(leg));
// Round up: the taker never pays less than the model asks. Then clamp into what the program opens.
let Some(price) = SignedPrice::from_f64(fair + edge, Rounding::Ceil) else { return Ok(()) };
let price = rfq.terms.price_bounds().clamp(price);

let token = |mint| tokens.iter().find(|token| token.mint == mint);
let (Some(underlying), Some(quote)) = (
    token(rfq.market_descriptor.underlying_mint),
    token(rfq.market_descriptor.quote_mint),
) else {
    return Ok(());
};
let scale = Scale {
    quantity: rfq.quantity,
    quote_decimals: quote.decimals,
    underlying_decimals: underlying.decimals,
};
let locked = rfq.terms.maker_collateral(scale)?; // Lock::Quote(atoms) or Lock::Underlying(atoms)
// Fees belong to the quote token.
let TokenProtocolFees::Quote { premium_bps, volume_bps } = quote.protocol_fees else {
    return Ok(());
};
let fee = rfq.terms.fee(price, scale, FeeRates { premium_bps, volume_bps })?;
// fee.gross_premium, .protocol_fee, .net_premium in quote atoms, as the program charges them;
// fee.payer_premium is what the payer sends (net + fee)
```

`SignedPrice::from_f64(value, rounding)` converts the exact binary value of a price in quote per underlying token to the 1e9 grid, rounding `Floor` (the taker pays less) or `Ceil` (the taker pays more); `None` when not finite or out of range. With the `decimal` feature, `SignedPrice::from_decimal(value, rounding)` does the same for a `Decimal`. Round so that the price stays on your side: up when the taker pays you, down when you pay. `rfq.terms.price_bounds()` gives the signed prices the program opens the package at (`PriceBounds { min, max }`, `contains(price)`, `clamp(price)` for the nearest one inside); clamp or skip before signing, or signing fails with `QuoteBuildError::Terms`.

`maker_collateral` is what your side locks at open: the underlying when you write a call or a collar's long-put side, quote atoms otherwise, nothing for a single option you buy. The runnable version is the crate's `package_quote` example (`cargo run --example package_quote --features ws-client,http`). It quotes every shape; its marks are placeholders, use your own model.

### Units

`RfqBroadcast.quantity` and `QuoteFill.quantity` are underlying atoms; `SignedPrice` and leg strikes are 1e9-scaled per underlying token, independent of decimals. `bind_rfq` supplies mint decimals for quoting. For your own bookkeeping, `GetTokens` carries each mint's `decimals`, and `MarketDecimals::observe(&message)` caches `MarketDescriptors` per `market_pda` (`get(market_pda)`). `Terms::fee` gives a fill's gross premium, fee and net premium in quote atoms with the contract's rounding; `Strike::as_decimal()` and `Quantity::to_units(decimals)` are for display.

`QuoteExpiry` stores whole Unix seconds; use `QuoteExpiry::from_unix_seconds(...)` or `QuoteExpiry::after(...)` rather than putting a fractional `SystemTime` into a signed order. See the crate's `managed_quote` example (`cargo run --example managed_quote --features ws-client,http`; API reference on [docs.rs](https://docs.rs/acta-maker-sdk)) for receiving recovery responses, checking epochs and handling stream gaps.

`quote_in_epoch`, `replace_in_epoch` and `batch_quotes_in_epoch` (and their `try_` forms) return `NotReady` if the connection has changed. Do not replace the applied recovery epoch with the latest transport epoch just before sending.

Constraints:

- `now + min_quote_validity_seconds ≤ valid_until ≤ market.expiry_ts`, with `min_quote_validity_seconds` from `GET /api/v1/venue`. `QuoteBuilder` checks both bounds before signing (`ValidUntilTooSoon`, `ValidUntilAfterMarketExpiry`). The server stops offering the quote for selection at `valid_until − settlement_buffer_seconds`, but a selected quote can execute on chain until `valid_until`, so treat it as binding until then ([Quote validity window](../reference/maker-api.md#quote-validity-window)). Size it as `rfq.expires_at + min_quote_validity_seconds` plus a little slack, capped at market expiry.
- The quote's `terms` come from the RFQ. When the taker holds the package, you write it from Maker PDA custody, see [Writing taker buys](#writing-taker-buys).
- Use a fresh nonce and order ID for a new quote; the server validates the hash-bound order ID, not independent nonce uniqueness. `AtomicNonceGenerator` is safe to declare as a `static`.

## Writing taker buys

An RFQ for a package the taker holds asks you to write it: a bought option, a
collar's call side for a quote holder, or a cash package the taker pays for. The
taker is the holder, you are the writer. These RFQs arrive on `Rfqs` like any other,
filtered by your `shapes`; skip the ones you do not write.

- **Custody.** The collateral leaves your Maker PDA custody at open, not your
  wallet: the underlying for a call or a collar, the quote mint otherwise. The net premium lands in custody in the same transaction. Fund custody with
  `ChainClient::maker_deposit` (`MakerDeposit`) from your wallet ATA; a wSOL
  underlying must already be wrapped in that ATA. For native SOL,
  `chain::build_maker_deposit_native_sol_ixs` wraps and deposits in one go and
  `chain::build_maker_withdraw_native_sol_ixs` withdraws and unwraps exactly the
  withdrawn amount through a temporary wSOL account (`chain::unwrap_account`); other
  wSOL in your account stays wrapped.
- **Admission.** The server checks custody before it sends you the RFQ. A short
  custody with nothing spendable in the quote mint turns into `RfqSkipped` with
  `maker_balance_empty { mint }` and the RFQ never
  reaches quoting, so top up when you see the skip, after every fill, or on a timer.
- **Price.** The taker pays your price, so it is positive. The order id signs the
  roles, so a quote cannot fill the other side.
- **Settlement.** The holder deposits strictly before expiry to exercise a physical
  buy. An unfunded in-the-money buy returns all collateral to you and settles as
  `not_exercised`; cash packages settle in cash with no deposit. `PositionInfo`
  names the roles `writer` (you) and `holder` (the buyer). `chain::build_settle_position_ix`
  and `settle_position_sequence` settle a buy you wrote.
- **Competition.** Vaults whose delegate holds `SIGN_WRITER_QUOTES` quote the same buys
  and write from their collateral leg.

See [`examples/taker_buy_quote.rs`](https://github.com/acta-markets/rust-maker-sdk/blob/main/examples/taker_buy_quote.rs).

---

## Quote lifecycle

Lifecycle events arrive through the managed message receiver with a connection epoch and sequence. Apply order IDs and RFQ/order versions to the corresponding local state.

| `QuoteState` | Meaning |
|---|---|
| `Live` | Accepted, and again on every rank change (`is_best`, `best_price`). Resending the same signed quote while it is live returns `Live` again. |
| `Selected` | Quote locked; awaiting the taker signature. |
| `Filled` | Terminal. Position opened on-chain. Carries `market_pda`, `terms`, the signed `price`, `position_pda` and `transaction_signature`. It has no fee or net-premium field. |
| `RefreshRequested` | Terminal. The settlement-buffer cutoff is near: quote again with a fresh order and `valid_until ≥ min_valid_until` to stay in the RFQ. |
| `Rejected` | This submission was refused; see `reason` (`QuoteRejectReason::DuplicateOrderId` for an `order_id` the server already knows). Terminal only if you have not seen the order `Live` or `Selected`. |
| `Expired` | Terminal. The selection cutoff `valid_until − settlement_buffer_seconds` passed ([Quote validity window](../reference/maker-api.md#quote-validity-window)). |
| `Released` | Terminal. Selected, but the trade did not happen; the RFQ reopens with `RfqUpdate` `available`. |
| `Lost` | Terminal. The RFQ closed without filling this quote. |

Every order ends exactly once, with a terminal `QuoteUpdate`; a cancel, your own (`requested`), a replace (`replaced`) or the server's (`risk_check`, `maker_disconnected`), is `cancelled`. `RfqUpdate` (`locked`, `available`, `closed`) tracks the RFQ itself and never ends an order. A `rejected` for an order you already saw `Live` or `Selected` is ignored; that order keeps its state. `rfq_version` grows on every change to an RFQ's book; keep the highest one you have seen per RFQ and drop only lower versions. One change can send several messages at the same version, so apply equal ones.

`QuoteOutcomeTracker` applies this rule to one sent order: feed it every inbound message and call `check(epoch, now)` at your deadline. `outcome().is_final()` is true once the order ended (`Filled`, `Expired`, `RefreshRequested`, `Cancelled`, `Released`, `Lost`, or a `Rejected` before any `Live`). `needs_reconcile()` is true for `Unknown`: the order went unanswered past the deadline, or across a reconnect or a stream gap. It may still be live or trade, so read it with `GetMyQuotes` / `GetOrderStatus`; a later `Selected` or final update also ends it. The deadline turns only an unanswered (`Pending`) order into `Unknown`; an acknowledged or selected one keeps its state.

### Stopping

Connect with `OnDisconnect::CancelQuotes` and send `CancelAllQuotes` before you close, on Ctrl-C, a closed stream or an error, as the crate's examples do:

```rust
use acta_maker_sdk::ws::types::CancelAllQuotesMessage;

let result = tokio::select! {
    result = quoting => result,
    _ = tokio::signal::ctrl_c() => Ok(()),
};
if let Err(error) = quote_client.cancel_all_quotes(CancelAllQuotesMessage::default()).await {
    tracing::warn!(%error, "cancel all quotes failed");
}
quote_client.close().await?;
```

`CancelAllQuotesMessage::default()` cancels on every market. On a locked RFQ a cancel ends your quotes that were not selected; only your own selected quote is refused, with `QuoteLocked` (action `reconcile`): it is an obligation until `filled` or `released`. A lock on another maker's quote is no error.

Use `ReplaceQuote` for repricing. The prior quote is removed only after the replacement validates, so the swap is single-RTT. `CancelQuote` followed by `Quote` creates a gap and adds a round-trip.

```rust
// `quote` is a freshly signed QuoteMessage with a new nonce.
quote_client.replace_in_epoch(quote.into_replacement(replaced_order_id), recovery_epoch).await?;
```

The preimage is constructed identically to a fresh `Quote` with a new `nonce` and `order_id`. On success the old order ends with `QuoteState::Cancelled { reason: QuoteCancelReason::Replaced, .. }`, then the new order gets `QuoteState::Live`, both at the same `rfq_version`.

---

## Positions and money

Position rows (`PositionInfo`, in `MakerPositions`, `MmSummary` and `PositionUpdated`) carry:

- `state: PositionState`: `Open {}`, `Funded {}`, `Liquidated { settlement_price, received }`, `Settled { settlement }` or `TerminalPending { slot, outcome }`. `settlement` is `Physical { settlement_price, is_otm, received }`, `NotExercised { settlement_price, received }`, `Cash { settlement_price, received }` or `Collar { settlement_price, zone, received }` with `zone: CollarZone` (`Put`, `Between`, `Call`); `received: Received { underlying, quote }` (`Balance` atoms) is what your side received. A liquidated writer is paid as if exercised, the holder receives nothing. `TerminalPending` is a position the chain has ended at `slot` before the server sealed it; `outcome` is `Physical { is_otm }`, `Cash {}`, `Collar {}` or `Liquidated {}`. Display it, do not book it.
- `side: PositionSide { terms, premium, premium_atoms, collateral }` from your side: your legs, the premium per unit signed from your side (positive, you paid), the quote atoms you paid at open with the protocol fee (positive) or received (negative), and what your side locked (`Collateral::Underlying` or `Collateral::Quote`). `premium_atoms` (`SignedAtoms`) is the authoritative figure for the position, not `QuoteFill`.
- `revision`: `PositionRevision { slot, transaction_index, instruction_index }`. It orders lexicographically. Keep a row only when `incoming.revision > stored.revision` for the same PDA.

`PositionUpdated` carries the full row and an `update_type`, and is coalesced per PDA by revision. The managed data client receives it, with `TradeExecuted` and `MakerCapsUpdated`, through `subscribe_messages()` after summary recovery.

Cash packages reach only `Open` and `Settled`. They never produce `Funded` or `Liquidated` rows; a collar never produces `Liquidated`.

---

## Querying state

`handle.send_await(msg, timeout)` correlates request and response via `request_id` and returns `Arc<ServerMessage>`. Supported response shapes:

- `GetMyQuotes`, `GetMyTrades`, `GetMakerPositions`, `GetMmSummary`, `GetOrderStatus` — maker state; prefer the data handle
- `GetActiveRfqs`, `GetMarketsForMaker`, `GetMarketDescriptors` — recovery and instrument metadata; prefer the data handle
- `GetSubscriptions` — quote-plane session view
- `GetTokenCaps`, `GetMyCaps` — risk and per-maker limits

`send_await` also supports `Quote` / `ReplaceQuote` (by `order_id`) and subscription/cancellation commands (by `request_id`). A batch has no single answer, so `send_await` refuses it; follow each quote's `QuoteUpdate`. `CancelQuote` and `CancelAllQuotes` wait for their `Reply` `accepted`; the orders they removed end with `QuoteUpdate` `cancelled`. A correlated protocol error is a response to inspect, not a successful cancellation. Commands with no supported correlation key return `SendAwaitError::NoCorrelationKey`.

`AddMints`, `RemoveMints`, `AddChannels`, and `RemoveChannels` mutate subscriptions incrementally. `AddMints` and `RemoveMints` take both mint lists, and an empty list means no change. Each mutation returns `SubscriptionUpdated` with the current channels and both mint lists.

### Filters and pages

Queries take explicit filters. There are no defaults and no optional fields.

- Single-value filters are `QueryFilter::All {}` or `QueryFilter::Only { value }`.
- Time bounds are `Option<SystemTime>`; `None` is unbounded.
- Mint lists and `status: Vec<PositionStatus>` use an empty list for every value.
- All list reads use [common paging](../reference/ws-common.md#paging). Quote scope is `Live {}` or `History {}`; paging fields are top-level.


Normal SDK list calls collect all pages through one helper. Live quotes and catalogs are paged too. Do not use query reads as polling paths.

`MakerDataClient::request_all` and `all_pages` collect every page of a list using the shared helper. Use `request_page` for an explicit page.

```rust
use acta_maker_sdk::ws::types::{GetMakerPositionsMessage, Cursor, QueryFilter};
use std::time::Duration;

let positions = data_client
    .all_pages(
        GetMakerPositionsMessage {
            request_id: uuid::Uuid::new_v4(),
            market: QueryFilter::All {},
            underlying_mint: QueryFilter::All {},
            status: vec![],
            min_expiry_ts: None,
            limit: 200,
            cursor: Cursor::Start {},
        },
        Duration::from_secs(5),
    )
    .await?;
// positions.positions, positions.unrenderable
```

### Recovery after a reconnect

The managed clients run the readiness reads and then report `Ready`. The strategy does the rest:

1. Wait for `Ready` and take the connection epoch. Consume the quote-plane `ActiveRfqs` and `MyQuotes` responses and the data-plane `MmSummary` from the receivers.
2. Apply position revisions from the summary and live recovery pages. If the summary is incomplete, managed recovery reads all open/funded positions. Historical reads remain explicit.
3. Book money from the rows' `premium_atoms`.
4. Reconcile each unfinished local order that is not in the Live set. Query `GetOrderStatus` one order at a time, and stop at the first rejection:

```rust
use acta_maker_sdk::ws::types::{GetOrderStatusMessage, OrderExecutionState};

for order_id in unfinished {
    let status = data_client
        .request_all(
            GetOrderStatusMessage { request_id: uuid::Uuid::new_v4(), order_id },
            Duration::from_secs(5),
        )
        .await?; // a rejected request returns Err; stop and fix the cause
    match &status.state {
        OrderExecutionState::Confirmed { position_pda } => { /* book from the position row */ }
        OrderExecutionState::Expired => { /* never executed; drop the obligation */ }
        OrderExecutionState::Pending | OrderExecutionState::Unknown => { /* keep the obligation */ }
    }
}
```

`pending` and `unknown` keep the order as an open obligation. `unknown`, a timeout and an empty Live set do not prove that an order did not execute.

5. Quote again only with a new signed quote in the recovered epoch.

---

## Reconnection

The SDK reconnects by default. The first handshake is: TCP up -> `Hello` -> `Welcome` + server-issued `AuthRequest` -> challenge signed by `quote_signing` -> `AuthChallenge(maker_owner, signature)` -> authenticated -> subscription acknowledgement and recovery reads -> ready. If no challenge is pending, the SDK sends `StartAuth(maker_owner)`, which maker endpoints ignore. After a disconnect it sends `Hello` and tries [`ResumeAuth`](../reference/maker-api.md#resume) with the last session ID; `session_expired` clears that ID and falls back to the full signed-challenge flow on the same connection. Backoff is 250 ms initial, 5 s cap, +/-20% jitter.

`ManagedWsConfig` also bounds the failure modes: configure `connect_timeout`, `max_reconnect_attempts` (`0` means unlimited), and `reconnect_jitter_ratio`. A production supervisor should treat exhaustion or task exit as loss of readiness and restart or alert.

Trading commands are never automatically replayed across a connection boundary. Typed trading calls require `Ready` and are bound to its `connection_epoch`; non-ready calls return `NotReady`. The strategy must recompute quote validity after recovery. Raw pre-ready reads do not provide the same readiness guarantee.

The writer keeps Quote, BatchQuotes, ReplaceQuote, CancelQuote and CancelAllQuotes in one FIFO data lane. Control traffic such as ping and authentication uses a separate lane. This preserves `Quote; Cancel` ordering rather than allowing cancellation to overtake an earlier quote.

`write_timeout` bounds one socket write, not total queueing time or how long the server takes to apply a cancel. `OnDisconnect::CancelQuotes` provides a disconnect fallback, not a bounded-time halt; selected/executing obligations survive it. Queue admission or a successful socket write alone does not prove the server applied a command.

An inbound receiver that falls behind reports `ManagedReceiveError::Gap`; the configured gap policy decides whether the session reconnects. Keep the strategy's unresolved orders across this boundary and query `GetOrderStatus` after losing an ACK. `unknown`, timeout and an empty Live result are not proof of nonexecution; only `expired` is.

The server does not replay the missed event stream. Handle duplicate lifecycle observations idempotently using order identity and entity versions.

---

## Indicative pricing

When indicative pricing is enabled on the server, a connected quote session subscribed to `rfqs` with matching mint filters may receive `IndicativePricesRequest` for a call or a put (`kind`), once per taker side. There is no separate enrollment, and data sessions do not receive these requests. Prices are non-binding; reply with `IndicativePricesResponse` using the request ID and the request's `side`.

---

For typed integrations, `MakerQuoteClient` exposes trading operations and `MakerDataClient::request` returns the request's typed payload. Raw `ManagedWsHandle::send_await` returns `Arc<ServerMessage>` and requires matching the response variant.

## Errors

`NotReady` means the typed operation has no ready connection epoch; `SubscriptionPending` means a subscription mutation is already awaiting its acknowledgement. Neither requires replaying queued trading commands.

`WsClientError` covers transport failures; the reconnection loop retries. `ManagedWsError::Closed` indicates the handle's connection task is no longer running; `QueueFull` that the outbound queue or writer lane is full. `SendAwaitError::Timeout` signals the `send_await` deadline elapsed; `QueueFull` that the request was never queued to the socket. A dropped connection is `NotSent` when the frame never reached the socket and `Disconnected` when it may have been sent (both on `ManagedWsError` and `SendAwaitError`). `is_definitely_unsent()` on either error is true only when nothing was sent: resend freely then; otherwise reconcile before sending again. Terminal session states surface through `subscribe_state()` as `Closed { reason }`: `Requested`, `SessionReplaced`, `UnsupportedProtocolVersion`, `AuthenticationRejected`, `ReconnectLimitReached`, `SessionPanicked`.

Protocol-level errors arrive as `ServerMessage::Error` (session-level) or a `ServerMessage::Reply` whose `ReplyResult::Error { error, delivery }` is correlated by `request_id`; both carry one `ServerError`. Error codes are a closed `WsErrorCode` enum: `ServerError::Generic { code, message }` carries the typed code, so match on `code`. A code outside the enum fails decoding. Branch on `error.action()`, an `acta_maker_sdk::ws::types::ErrorAction` (`Retry`, `Reauthenticate`, `Refresh`, `Reconcile`, `FixRequest`, `Stop`), never on `message`; for a `Reply` error use `error.action().for_delivery(delivery)`, which turns any action into `Reconcile` when `delivery` is `Unknown`. Quote refusals arrive as `QuoteState::Rejected { reason, message }`; besides validation reasons, `RateLimited` means the `liquidity_provider` bucket is exhausted (the session stays up, retry later) and `TradingPaused` means the venue is paused. `QuoteRejectReason`, `CapError` and `PositionUpdateType` are exhaustive, so a `match` without a wildcard arm is checked against the wire. The full list is in [`../reference/maker-api.md`](../reference/maker-api.md). `ServerError::is_quote_race` marks the normal races of quoting against a moving RFQ (`RfqNotFound`, `RfqNotActive`, `RfqAlreadyLocked`, `QuoteLocked`, `QuoteNotFound`, `QuoteExpired`); the managed session logs those at debug and every other error `Reply` at error. `ServerError::RateLimited { retry_after_ms }` says when to send again.

To count I/O, install a process-wide observer once: `acta_maker_sdk::io_observer::install(fn)`. It receives HTTP requests, statuses and body bytes per endpoint, WebSocket frames per stream and RPC methods. Nothing is recorded until one is installed.

Server-initiated closes carry a close code: `4000 idle_timeout`, `4001 auth_timeout`, `4002 slow_consumer`, `4003 rate_limited`, `4004 session_replaced`, `4005 hello_timeout`, `4006 unsupported_protocol_version`, `4007 vault_session_invalidated` (Vault sessions: the grant changed; the managed client reconnects and authenticates again). The managed client logs the frame and reports it as `ManagedWsEvent::Disconnected { close: Some(ServerClose { code, reason }) }`, including when an `AuthError` / `Error` with the same code precedes the close; `close_code()` decodes it to `Option<CloseCode>`. `WsClient::server_close()` returns it after `next()` ends. The managed client reconnects after all of them except session replacement and an unsupported protocol version, which terminate it. Some server closes carry no code (blacklisted or unregistered maker, expired session, parse-error or auth-attempt limits, server shutdown); then `close` is `None` and the preceding `Error` / `AuthError` usually names the cause. Every opened connection ends with exactly one `Disconnected`, before `Terminated` when the client stops. Codes 4900 (`pong_timeout`) and 4901 (`auth_error`) are the TypeScript client's own drops and never come from the server.

---

## Key rotation

Rotate the quote-signing key with `UpdateMakerQuoteSigning`, signed by the maker owner; the new key needs no SOL:

```rust
use acta_maker_sdk::chain::ix::{UpdateQuoteSigningIxArgs, build_update_quote_signing_ixs};

let ixs = build_update_quote_signing_ixs(
    &program_id,
    &UpdateQuoteSigningIxArgs { maker_owner, new_quote_signing },
);
// Send `ixs` in a transaction signed by `maker_owner` (feature `chain`).
```

Once it lands, restart the quote and data sessions with the new signer; the owner passed to `ManagedWsConfig::new` and to `.sign(maker_owner, signer)` stays the same. Rotate immediately if a quote-signing key may be compromised.

---

## Low-level WsClient

Use the crate's `hello_auth` example (`cargo run --example hello_auth --features ws-client`) for the explicit Hello, challenge and subscription sequence. Supply required request IDs yourself and reconcile after reconnect.

Convenience methods exist for every `ClientMessage` variant. `WsClient` does not reconnect, re-authenticate, or queue outbound messages.

---

## Reference

- [Maker API reference](../reference/maker-api.md) — message catalogue and error variants
- [Maker quickstart (JSON)](maker-quickstart.md) — the same flow at the protocol level
- [Maker wire examples (JSON)](maker-wire-examples.md) — concrete request/response payloads
- [WS common conventions](../reference/ws-common.md) — units, envelopes, error codes
- [Caps reference](../reference/caps.md) — risk and quoting limits
- [FAQ](../reference/faq.md)
