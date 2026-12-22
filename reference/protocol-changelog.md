# Protocol changelog

## 2026-12-22: vault delegate without permission bits, cancel fee, fee on the whole premium

On devnet since 2026-12-22. The WS protocol string stays `1.0.0`. SDKs: `acta-maker-sdk` 0.18.1 and
`@acta-markets/ts-sdk` 0.15.0. Older SDKs build `CancelDeposit` and `VaultLiquidatePosition` with
the wrong accounts for this program.

**Fees.** The premium fee of a single option is `ceil(gross_premium * protocol_fee_bps_premium /
10_000)`, on the whole premium. Before, it was rounded up per unit. At usual prices the fee changes
by about 1 atom; at a very low unit price it no longer takes a large part of the premium. The volume
fee, and the fee of cash packages and collars, do not change. See [Fees](protocol-flow.md#fees).

**Vault delegate.** The delegate has no permission bits: governance or the primary delegate can do
every trading, swap, funding and capital operation. Only the primary delegate signs quotes.
`SetVaultDelegate` (47) takes only the new key (33 bytes) and works only in Idle. `VaultAuthSuccess`
has no `permissions` field. Error `VaultPermissionDenied` (1075) is gone; another signer fails with
`VaultDelegateInvalid` (1074).

**Deposit cancel fee.** `CancelDeposit` (34) takes a ninth account, the vault's main ATA (writable).
It pays `Vault.deposit_cancel_fee_bps` of the requested amount, rounded up, into the vault, while the
vault is `normal`. The fee is at most 1%: 0.5% in a new vault, 0 in a vault created before this
release. Acta sets it through the timelock (`SetVaultDepositCancelFee`, 97; event 96). Event 97,
`VaultDepositCancelFeeCharged`, reports a charge. Withdrawal cancels pay no fee.

**Vault rules.**

- `VaultLiquidatePosition` (87) takes the GlobalConfig PDA as its last account and fails with
  `ProtocolPaused` while the protocol is paused. `LiquidatePosition` stays open.
- `RequestWithdraw` refuses a request only if its payout at the last share price is zero.
- A waiting request no longer delays `SetVaultManagerStakeMinBps` and `SetVaultCapitalFallbackDelay`.

**Standing orders.** A schedule change applies three rounds later, or four when it moves the
deadline earlier in the week. The round in between is skipped. The owner is the only signer of
`UpdateStandingOrder`; the operator key is gone. `build_settle_position_ix` in `acta-maker-sdk`
0.18.1 settles a position that a standing order wrote.

## 2026-12-14: precise error codes, the protocol fee rounds up

The program and the SDKs change; the WS protocol string stays `1.0.0`. SDKs: `acta-maker-sdk`
0.16.1 and `@acta-markets/ts-sdk` 0.13.1.

**Errors.** Each check returns the error for its exact failure. A failure that returned a general
code, for example `InvalidAccountData` (1004), can now return a specific one. Match errors by name
(`ACTA_CONTRACT_ERROR__*` in the TS SDK), not by number.

- New codes 1129-1150: `UnknownInstruction`, `InvalidFlag`, `ZeroAmount`, `ZeroAddress`,
  `InvalidFeeBps`, `InvalidMask`, `NonZeroPadding`, `InvalidScheduleParams`, `InvalidOrderTerms`,
  `InvalidOrderSlot`, `InvalidPositionTerms`, `UnwrapNotAllowed`, `NotTimelocked`,
  `PendingActionTooLarge`, `UnsupportedCalculationVersion`, `InvalidSwapSelector`,
  `VaultUpdateNoChange`, `NotWritable`, `TokenOwnerMismatch`, `TransferAmountMismatch`,
  `DestinationBlocked`, `NotOrderOwner`.
- Renamed, the code stays: `InvalidInstructionData` is `InvalidDataLength` (1027),
  `VaultInvalidStateEncoding` is `VaultStateInconsistent` (1058), `VaultAccountMismatch` is
  `AccountMismatch` (1072), `VaultUnsupportedMint` is `UnsupportedMint` (1080),
  `VaultUnsupportedTokenAccount` is `UnsupportedTokenAccount` (1083), `VaultPythFeedMissing` is
  `VaultPriceRouteMissing` (1099).
- Removed: `VaultArithmeticOverflow` (1069). The program returns `MathOverflow` (1028).
- An unassigned opcode (51-54, 62, 77-80, 83-85, 94) or empty instruction data fails with
  `UnknownInstruction` (1129). A wrong data length fails with `InvalidDataLength` (1027).

**Fees.** The protocol fee rounds up: `ceil(amount × bps / 10000)` for the premium rate and for
the volume rate. A fee can be 1 atom higher, and a net premium 1 atom lower, than before.
`Terms::fee` (Rust) and `computeUserPriceFromGross` and `previewFill` (TS) use the same rule. See
[Protocol flow](protocol-flow.md).

**Standing orders.** Pausing a locked order fails with `OrderLocked` (1126). A pause byte above 1
fails with `InvalidFlag` (1130). Settling a position that a standing order wrote with the unwrap
flag fails with `UnwrapNotAllowed` (1140); the proceeds stay in the order's escrow.

**Vaults.** A withdrawal whose payout rounds to zero returns its shares to the holder and closes
the request (`VaultWithdrawalSharesReturned`). Before, it burned the shares and paid nothing.

## 2026-12-13: six open instructions, weekly standing-order rounds

Breaking on chain and on the wire; the protocol string stays `1.0.0`. Released on devnet with
`acta-maker-sdk` 0.16.0 and `@acta-markets/ts-sdk` 0.13.0.

**Opens.** The 13 open instructions are now 6. A single and a structure share one opcode, and
the data length tells them apart: a single is 74 bytes, a structure 107, plus the trailing side
or holder byte where the instruction has one. Account lists, flags, errors and the order-id
preimage are unchanged.

| Was | Now |
|---|---|
| `OpenStructure` (77) | `7`, the same body |
| `OpenStructureForVaultWriter` (78) | `41`, the same body and holder byte |
| `OpenStructureForVaultHolder` (79) | `42`, the same body |
| `OpenStructureForVaultTakerBuy` (83) | `82`, the same body |
| `OpenPositionBetweenVaults` (61), `OpenStructureBetweenVaults` (80) | `61` with a new trailing side byte `0` |
| `OpenPositionBetweenVaultsTakerBuy` (84), `OpenStructureBetweenVaultsTakerBuy` (85) | `61` with side byte `1` |

Opcodes 77, 78, 79, 80, 83, 84 and 85 fail with `InvalidInstructionData`. `OpenPositionsForOrders`
(93) is unchanged. In `61`, `actor` is the writer vault's delegate (`OPEN_AS_WRITER`) with side `0`
and the holder vault's delegate (`BUY_FROM_MAKERS`) with side `1`.

**Standing orders.**

- Standing orders run in weekly rounds per asset instead of a daily auction window.
  `StandingOrderConfig`, `SetStandingOrderConfig` (94) and errors 1122 (`OrderFrozen`) and 1123
  (`OutsideAuctionWindow`) are gone. Opcode 62 is gone.
- New account `StandingOrderSchedule` at `["standing_order_schedule", underlying_mint]`: weekday,
  deadline (seconds of the UTC day), maximum lock (1 s to 6 h) and `min_instant_notional`. Set by
  `SetStandingOrderSchedule` (96, timelocked; event `StandingOrderScheduleSet`, kind 91). A change
  applies from the second round after the current one; a second change before then fails with
  `ScheduleChangePending` (1125).
- `StandingOrder` has a new layout (512 bytes): the terms add `cadence_weeks` (1 or 2), and the
  order keeps pending terms and its round fields. Create and update take `cadence_weeks`. Every
  standing-order instruction takes the schedule account.
- A due order is locked from its round's deadline until its pooled fill or the end of the lock:
  an owner close, and a withdrawal of the sold mint beyond what was deposited since the deadline,
  fail with `OrderLocked` (1126). An update while the order is locked, or while it has a position
  that has not expired, waits as pending terms for its next round (event
  `StandingOrderTermsApplied` when it applies).
- `OpenPositionsForOrders` (93) takes `mode`: 0 pooled (a locked order, once per round; else
  `NotInRound`, 1127), 1 instant (an order that is not locked, at notional ≥
  `min_instant_notional`; else `InstantBelowMinimum`, 1128). The market must expire at least 4 h
  before the deadline of the order's next round (`OrderTenorTooLong`). `StandingOrderOpened`
  carries `round` and `pooled`.
- `CloseStandingOrder` (92) takes `by_keeper`. In keeper mode the hot authority closes the order,
  also during a lock; everything still goes to the owner. The protocol uses it to finish an
  order after an exercise.
- The `wheel` rule (2) is gone; a rule is `accumulate` (0) or `distribute` (1).
- `min_apr_bps` must be above zero on create and update.
- A position a standing order writes has the new `Position.flags` bit 3, `ORDER_WRITER` (`0x08`).
  Settling or liquidating it emits the new `StandingOrderPaid { order, account, mint, amount }`
  (kind 94).
- `Bid` stores `payer`. `CloseBid` takes `payer` as its fourth account, writable, equal to
  `Bid.payer`, and returns the rent to it.

**Wire.**

- The deal type `accumulator` is `standing_order`; `AccumulatorAllocation` is
  `StandingOrderAllocation`.
- The `standing_order` deal is `{ round, pooled, handout_end, allocations }`. It has no
  `window_end`. `round` is the asset round; `pooled` is true for a round's pooled auction and
  false for the instant auction of one order. The RFQ's `taker_owner` is the schedule PDA.
- A quote has to stay valid past the end of quoting and end by `handout_end`. A later
  `valid_until` is refused with `invalid_valid_until`. If the selected quote's buyer fails, the
  server falls back to the next best quote, at most three times, until `handout_end`.

## 2026-12-10: plain caps and nullable fields

Breaking on the wire; the protocol string stays `1.0.0`. A value that may be absent is now a
nullable field; tagged unions stay only where the variants carry different data.

| Was | Now |
|---|---|
| WS token, market and quote caps `current_*`, `limit: unlimited \| limited { max, utilization }` | `used`, `max`, `utilization`; `max` `"0"` is unlimited |
| maker position and notional caps `current`, `limit` | `used`, `max` (`0` is unlimited) |
| quote liability caps `current_liability`, `policy: unlimited \| limited { max_liability, headroom }` | `used`, `max` |
| `EarnSummary` `cap: unavailable \| unlimited \| limited`, `apr: unavailable \| available` | `cap: { used, max, utilization } \| null`, `apr: { min, max } \| null` |
| `best_price`, indicative strike `price`: `none \| quoted { price }` | price string or `null` |
| `Welcome.rate_limits`: `unlimited \| bucket`, `liquidity_provider: not_applicable \| shared` | `{ per_second, burst }` (`0` is unlimited); `liquidity_provider` `null` on `/taker` |
| `GlobalStats.usd`, token `display`, position `underlying_price`: `unavailable \| available`, `unset \| described` | object or `null` |
| `min_expiry_ts` / `max_expiry_ts`: `unbounded \| bounded { value }` | Unix seconds or `null` |
| `SwapStatus` `amounts: projected \| not_projected`, `transaction: sent \| not_sent` | `amounts: { amount_in, amount_out } \| null`, `transaction_signature \| null` |
| `RfqUpdate` `closed.winner: none \| winner { ..., transaction }` | `{ maker_owner, price, transaction_signature \| null } \| null` |
| `MyActiveRfqs` `lock: unlocked \| locked { order_id }` | `locked_order_id \| null` |
| `MarketInfo.settlement: pending \| fixed { price }` (WS and HTTP `/markets`) | `settlement_price \| null` |
| HTTP `/venue` `max_quotes_per_rfq`, `max_active_rfqs_per_taker`: `CountLimit` | numbers, `0` is unlimited |
| HTTP vault `capacity`, `deposit_window`, `balances`, `staging`, `tvl_usd`, `metadata`, `listing` unions | `cap_limit` (`"0"` is no cap), `deposit_window_set_at`, `active_expiry_ts`, `last_hwm_reset_at`; objects or `null`; `metadata.featured: { rank, estimate \| null } \| null` |
| HTTP vault stats, positions, exposure, cycles: `available \| unavailable`, `known \| unknown`, `at \| no_checkpoint` | value or `null`; `generation.started_at` |
| HTTP vault `transaction: known \| unknown` | `transaction_signature` (`null` when unknown; always present on swaps) |
| HTTP depositor `deposit_request`, `withdraw_request`, `totals`: `none \| ...` | object or `null` |
| HTTP depositor history `boundary_price`, `second_amount` on every event | fields per `action`; processed events carry `share_price` |

## 2026-12-10: unions instead of sentinels, vault rights in the vault

Breaking on the wire; the protocol string stays `1.0.0`.

| Was | Now |
|---|---|
| `shapes.cash_min_legs`, `cash_max_legs`, `max_ratio`, all `0` for none | `shapes.cash`: `{ "type": "none" }` or `{ "type": "legs", "min_legs", "max_legs", "max_ratio" }` |
| `Subscribe`, `GetMarketsForMaker` mint lists, `[]` for every mint | `{ "type": "all" }` or `{ "type": "only", "mints" }`; `SubscriptionUpdated` and `Subscriptions` answer the same; `RemoveMints` from `all` is refused with `mint_not_in_scope` |
| `GetPositions.status`, `GetMakerPositions.status`, `[]` for every status | `{ "type": "all" }` or `{ "type": "only", "value" }` |
| caps `max_oi` / `max_notional` and `utilization`; maker `limit` `0` for unlimited | `limit`: `{ "type": "unlimited" }` or `{ "type": "limited", "max", ... }` |
| `EarnSummary` `cap_filled_pct`, `cap_total`, `cap_used` | `cap`: `unavailable`, `unlimited { used }` or `limited { used, max, utilization }` |
| `RfqSkipped` `maker_insufficient_balance { required: 0 }` | `maker_balance_empty { mint }` |
| `MyReferralInfo.next_slot_frees_in_seconds` | `next_slot`: `available`, `frees_in { seconds }` or `none` |
| `MarketInfo.pda` | `market_pda` (WS and HTTP `/markets`) |
| maker-plane trades (`MyTrades`, `TradeExecuted`): the viewer's legs and `premium` | the taker's legs and `price`, 1e9 per package unit, positive when the taker paid |
| `OrderUpdate` / `OrderStatus` `failed.reason`: a string | `{ "type", "message" }`; `OrderStatus` gains `failed`; `failed` is final |
| `SwapStatus` `failed.reason`: a string | `{ "type", "message" }`, `type` one of `invalid_handoff`, `market_unavailable`, `submission_failed`, `rejected_on_chain` |
| accumulator quote `QuoteUpdate` `filled` | `distributed { positions, filled, closed }` |
| `terminal_pending.outcome` | adds `not_exercised` |
| client frames with unknown fields | refused |
| HTTP vault `policy` | gone: no on-chain position limit, swap drift bound or main-liquidity floor |

On chain: `VaultPolicy` and `VaultDelegate` are retired. The delegate's bits are
`Vault.delegate_permissions`, set with `SetVaultDelegate` (47) and never expiring; `MigrateAccounts`
(62, cold) moves legacy accounts. A swap's `minimum_out` `0` sets no bound; a `stage` that receives
nothing is refused; only recovery swaps carry a price section.

## 2026-12-10: structures wire

Breaking on the wire; the protocol string stays `1.0.0`. Released with `acta-maker-sdk` 0.15.0 and
`@acta-markets/ts-sdk` 0.12.0.

| Was | Now |
|---|---|
| `shapes { physical_single, collar, cash_max_legs }` | `shapes { physical_single, collar, cash_min_legs, cash_max_legs, max_ratio }`: no cash is all three `0`, otherwise `1 <= cash_min_legs <= cash_max_legs <= 4` and `1 <= max_ratio <= 4`; a maker gets a cash RFQ only if its leg count and every `\|ratio\|` fit |
| position rows: flat `terms`, `premium`, `premium_atoms`, `collateral`, `state: "open"`, `settlement` | `side { terms, premium, premium_atoms, collateral }` and `state { type, ... }`; unknown fields are refused at every level |
| collar `settlement { settlement_price, received }` | adds `zone`: `put`, `between` or `call` |
| `terminal_pending.outcome`: `settled { is_otm }` or `liquidated` | by kind: `physical { is_otm }`, `cash`, `collar` or `liquidated` |
| `state: liquidated` with no fields | `liquidated { settlement_price, received }`: the writer as if exercised, the holder nothing |
| HTTP vault position `close`: `settled { closed_at, is_otm, received }`, `liquidated { closed_at }` | `settled { closed_at, settlement }`, `liquidated { closed_at, settlement_price, received }` |
| `order_options`: a list of `terms` | `{ "type": "ladder", "strikes" }` for a single physical option, requested strike first, or `{ "type": "exact" }` |
| `market_descriptor.chain_id` | gone; the order preimage signs the constant `0` |
| `RfqBroadcast.sent_at_ms` | `sent_at`, Unix seconds |
| `spread_trades_24h` (WS `GlobalStats`, HTTP `/stats`) | `structure_trades_24h` |

Rust SDK: `RfqBinding::from_broadcast(rfq, decimals)` or `client.bind_rfq(rfq)`, then
`binding.quote(window, price, valid_until, nonce).sign(maker_owner, signer)` with a `QuoteWindow`
from the venue or `Welcome`; `SignedPrice::from_f64(x, Rounding)`, `PriceBounds::clamp`;
`ShapeSet::new` and getters; `PositionSummaryInfo` amounts are `Balance` and `SignedAtoms`. TS SDK:
`orderPackages(order_options, terms)`, `shapesAdmit`, `SHAPES_ALL`, `SHAPES_PHYSICAL`.

## 2026-12-10: SDK clients and cancels

`acta-maker-sdk` 0.15.0 and `@acta-markets/ts-sdk` 0.12.0.

- `CancelQuote` and `CancelAllQuotes` on a locked RFQ end your quotes that were not selected (each
  `cancelled`, none returns after a rollback) and refuse only your own selected quote with
  `QuoteLocked`, whose action is now `reconcile` for both reasons. A lock on another maker's quote
  is no error.
- Decimals come from the client: Rust `bind_rfq(rfq)` on the managed handle, `MakerQuoteClient`
  and `VaultOperatorClient`, TS `ActaWsClient.signQuoteFromRfq`, both from a per-session
  `GetTokens` cache. `RfqBinding::from_broadcast(rfq, decimals)` / `decimals` only override it.
- Rust: `QuoteOutcome::is_terminal` is `is_final` and `needs_reconcile`; `ManagedWsError::NotSent`
  and `SendAwaitError::NotSent` mean nothing was sent (`is_definitely_unsent()`), `Disconnected`
  that it may have been. Vault operators run deposit windows, equity, withdrawals and finalization
  with `VaultOperatorConfig::with_capital_cycle(CapitalCycle::new(chain, policy))`.
- TS: `cancelQuote` and the new `cancelAllQuotes` return promises settled by the `Reply`; cancels
  skip the rate pacer. A frame dropped unwritten rejects its request with `not_sent` or is emitted
  as `notSent`.

## 2026-12-10: vaults buy the accumulator

A vault may quote an accumulator RFQ as holder (`SIGN_HOLDER_QUOTES`). On chain,
`OpenPositionsForOrders` takes `buyer_kind` `1` with the vault as `buyer`, now writable, and the
vault's policy, delegate, share mint, manager stake ATA and the market's two mints after the shared
accounts. `distributed` (`OrderStatus.state`, trade `position`) gains a required `closed`: true
once the quote's bid is gone and `filled` is final.

## 2026-12-10: wallet results in the position summary

Additive, required fields on every `PositionSummary` group: `realized_pnl` (signed atoms),
`settled_positions`, `wins`, `losses`, `break_even`, `premium_paid_all_time`, and the APR base
`open_sold_positions`, `open_sold_collateral`, `open_sold_annualized_premium`. They cover the
wallet's whole history. See [GetPositionSummary](taker-api.md#getpositionsummary).

## 2026-12-10: packages in legs

Breaking on the wire; the protocol string stays `1.0.0`. Released with `acta-maker-sdk` 0.15.0 and
`@acta-markets/ts-sdk` 0.12.0.

| Was | Now |
|---|---|
| `terms { type: covered_call \| cash_secured_put \| call_spread \| put_spread \| cash_put, strike, lower_strike, upper_strike }` | `terms { settlement: cash \| physical, legs: [{ kind, strike, ratio }] }`, one to four legs from the taker's side in RFQs and quotes |
| `side` on RFQs, quotes, `CheckQuote`, `QuoteUpdate` and position rows | gone: selling a package is its legs negated |
| unsigned `price`, compared by side | signed `price` per package unit: positive, the taker pays; lower is better |
| `Subscribe.products`, market `products` | `shapes { physical_single, collar, cash_max_legs }` |
| `taker_buy_rfqs` channel | gone: one `rfqs` channel, filtered by `shapes` |
| position and trade `side`, `price` | the viewer's `terms`, `premium` signed from the viewer, and the viewer's `collateral` |
| `PositionOpened` `side`, `price` | the taker's `terms` and signed `premium_atoms` |
| position `total_premium` (unsigned, after the fee) | `premium_atoms`: quote atoms the viewer paid, fee included (positive), or received (negative) |
| position `collateral` (atoms) | `collateral { type: underlying \| quote, atoms }` |
| settlement `holder`/`writer`, `holder_payoff`/`writer_return`, `holder_underlying`/`holder_quote`/`writer_quote` | `received { underlying, quote }`: what the viewer received, on every settlement type including `not_exercised` |
| 182- and 190-byte order preimages | 182 bytes for a single option, 224 bytes with the holder's legs and the payer for a cash package or collar |
| `OpenSpread*` instructions | `OpenStructure*`, same opcodes |
| vault position `position_type`, `strike`, `product { physical \| spread \| structure }`, `close: open \| closed { closed_at, is_otm }` | the vault's `terms` and `collateral { type: underlying \| quote, atoms }`; `close` is `open`, `liquidated { closed_at }` or `settled { closed_at, is_otm, received { underlying, quote } }` |
| error code `product_not_allowed` | `package_not_allowed` |
| quote liability caps: both sides' quote locks | the maker's own quote lock: its side of a cash package, the put notional of a collar it holds, zero for a collar it writes |
| vault `capabilities` bits 0–2; structures need `CAN_SELL_OPTIONS` / `CAN_BUY_OPTIONS` by risk | new bit `8` `CAN_TRADE_STRUCTURES`, required for any structure or collar on either side, on top of the risk bits; `vault_missing_capability` without it |
| a call market and a put market per pair and expiry; market `is_put`; `MarketDescriptor.collateral_mint` / `settlement_mint`; `is_put` filters on `GetExpiries`, `GetMarketsForMaker` and HTTP `/markets` | one market per pair and expiry opening the position types the venue enables (`shapes`); those fields and filters are gone, collateral and settlement follow from `terms`; an RFQ for a type the market does not open now fails with `package_not_allowed`; the earlier call and put markets open nothing and run out their positions |

- Accumulator auctions: `RfqBroadcast` and `ActiveRfqs` carry a required `deal`, `regular` or
  `accumulator { window_end, allocations: [{ order, quantity }] }`; an accumulator quote is one
  quote for the whole quantity, handed out to standing orders. `OrderStatus.state` and trade
  `position` gain `distributed { positions: [{ order, position_pda, quantity }], filled, closed }`.
- Vaults liquidate: `VaultLiquidatePosition` (87), under the delegate's `REBALANCE`, pays the
  writer of another party's unfunded ITM option from the vault's capital and takes its
  collateral.
- New packages: collars (physical, settled with `SettleCollar`, `settlement: collar`) and cash
  packages of up to four legs. Cash packages and collars pay the volume fee only.
- A single physical option is still a strike ladder in `order_options`; every other package is quoted
  exactly as requested.
- Off-tick leg strikes are `invalid_strikes`; a price the program would not open is
  `package_premium_invalid`, invalid package strikes `package_invalid_strikes` (was
  `spread_invalid_strikes`). `invalid_products` and `spread_tick_violation`, never sent, are gone.
- `net_price`, indicatives and earn APR come from the program's fee function in quote atoms for one
  whole underlying unit, so they round as a fill does.
- Indicative prices price single physical options only. `IndicativePricesRequest`,
  `IndicativePricesResponse`, `GetIndicativePrices`, `IndicativePrices`, the token-market
  `indicatives` and `EarnSummary` assets carry `kind` (`call` or `put`) instead of `position_type`;
  `call` sorts before `put` in their pages.

## 2026-11-25

Program instructions 82-85, `acta-maker-sdk` 0.13.1 and `@acta-markets/ts-sdk` 0.9.0, live on devnet.
Breaking on the wire; the protocol string stays `1.0.0`, so an older client passes `Hello` and then
fails on the first quote, RFQ or reply message.

| Was | Now |
|---|---|
| `QuoteAcknowledged`, `QuoteBestStatus`, `QuoteOutbid` | `QuoteUpdate` `live { rfq_version, is_best, best_price }` |
| `QuoteRefreshRequested` | `QuoteUpdate` `refresh_requested`; it ends the order |
| `QuoteSelected`, `QuoteFilled`, `QuoteRejected`, `QuoteExpired` | `QuoteUpdate` `selected`, `filled` (no `expiry_ts`; read it from the market), `rejected`, `expired` |
| A replace named the old order in the new `live` | The old order ends with `cancelled { reason: "replaced" }` at the same `rfq_version`, before the new `live` |
| `QuoteRejected` ended the quote | `rejected` refuses one submission: it ends the order only if you have not seen it `live` or `selected` |
| (none) | `QuoteUpdate` `released` (selected, did not trade) and `lost` (the RFQ closed without it) |
| `RfqLocked`, `RfqAvailableAgain`, `RfqClosed` | `RfqUpdate { rfq_id, rfq_version, state }`, `state` `locked`, `available`, `closed`; `your_quote` is gone |
| `CommandAccepted`, `CancelQuoteAck`, `CancelAllQuotesAck`, `RequestError`, `SubscribeAck`, `UnsubscribeAck`, `SwapQuoteResult`, `SwapSubmitResult` | `Reply { request_id, result }`, `result` `accepted`, `subscribed { channels }`, `unsubscribed { channels }`, `swap_quote`, `swap_submitted { execution_id }`, `error { error, delivery }` |
| `QuoteCancelled`, and the cancel reply's `order_ids` | `QuoteUpdate` `cancelled { rfq_version, reason }` per order; a cancel's `Reply` is `accepted` |
| `OrderAccepted`, `OrderSubmitted`, `OrderConfirmed`, `OrderFailed` | `OrderUpdate { order_id, order_version, state }`, `state` `accepted`, `submitted`, `confirmed`, `failed`; `confirmed` and `failed` end the order |
| A bare `Error` when a selected order fell back (signature timeout, build failure) | `OrderUpdate` `failed { reason }`, then `RfqUpdate` `available` |
| `CancelRfq` success sent no reply | `Reply` `accepted` |
| `BatchQuotesAck` | none: each batched quote gets its own `QuoteUpdate` (`live` or `rejected`); an oversized batch gets one `Error` `batch_quotes_too_large` |
| `Generic` `rate_limited` | `RateLimited { retry_after_ms }` |

- Every order ends exactly once, with a terminal `QuoteUpdate`: any state but `live` and `selected`.
  A `rejected` for an order you already saw `live` or `selected` is ignored.
  `CancelAllQuotes` has no size cap.
- `rfq_version` grows on every change to an RFQ's book. Book states of `QuoteUpdate`, `RfqUpdate`
  and `GetMyQuotes` rows carry it; per RFQ keep the highest seen. One change can send several
  messages at the same version: drop only lower versions. Same for `order_version`.
- `QuoteCancelReason` is `requested`, `risk_check`, `maker_disconnected` or `replaced`.
- `RfqRequest`: `request_id` only correlates; the server assigns `rfq_id`. A repeat returns the same
  `RfqCreated` and, if the RFQ ended, its `RfqUpdate` `closed`, even while prices are unavailable.
  The same `request_id` with different market, terms, side, quantity or timeout is rejected with
  `duplicate_rfq_id`.
- Quote reject reasons `rfq_locked`, `quote_locked`, `replaced_order_not_found`,
  `invalid_valid_until`, `overloaded`. A vault buy `RfqRequest` is accepted. A full inbound queue rejects
  the message it cannot queue and keeps the socket. Cancels have their own rate budget.
- Vaults buy as taker. Delegate permission `BUY_FROM_MAKERS` (`1 << 7`); a sell needs
  `OPEN_AS_WRITER`, a buy `BUY_FROM_MAKERS`, otherwise `vault_authorization_failed`.
  `OpenPositionForVaultTakerBuy` (82) and `OpenSpreadForVaultTakerBuy` (83) buy from a Maker,
  `OpenPositionBetweenVaultsTakerBuy` (84) and `OpenSpreadBetweenVaultsTakerBuy` (85) from another
  vault. Account 1 of the between-vaults opens is `actor`.
- HTTP: `/vaults/{pda}` carries `next_capital_step`; `GET /vaults/{pda}/positions/{position}`
  returns the vault's side of one position.
- HTTP: `GET /tokens/{mint}/markets` and `GET /earn-summary` serve `TokenMarketsInfo` and `EarnSummary`
  without `request_id`. A 503 on `/tokens/{mint}/markets` concerns only that token.
- TS SDK: `tradeRfq` runs one taker trade to `filled`, `not_traded` or `unknown`; `reconcileTrade`
  resolves `unknown`.
- A Vault grant change ends the session: `Error vault_session_invalidated`, then close 4007
  `vault_session_invalidated`; the session's quotes are cancelled. Authenticate again.
- `GetOrderStatus` adds `expired`: the order never executed and never can. Without that proof the
  answer stays `unknown`.
- After submit, `OrderUpdate` `failed` means the transaction cannot land; an uncertain outcome sends
  nothing.

### SDK compatibility

| Server | `acta-maker-sdk` | `@acta-markets/ts-sdk` |
|---|---|---|
| Before 2026-11-25 | 0.12.0 | 0.8.2 |
| From 2026-11-25 | 0.13.1 | 0.9.0 |

## 2026-11-16

Program instruction `WithdrawFundsFromPosition` (discriminant 81) and `@acta-markets/ts-sdk`
0.8.1–0.8.2. Additive: no wire change.

- The holder of a `funded` covered call or cash-secured put (maker of a sold position, buyer of
  a bought one) takes the deposit back strictly before `expiry_ts`; the position is `open` again.
  New event `PositionUnfunded` (kind 83). [Layout](sandbox.md#withdrawfundsfromposition).
- `flows.buildWithdrawFundsIxs` and `flows.buildDepositFundsBatchIxs` (several deposits of one
  holder per transaction) in `@acta-markets/ts-sdk/chain`.

`acta-maker-sdk` 0.11.0 and `@acta-markets/ts-sdk` 0.8.0. Breaking: one [number
encoding](ws-common.md#numbers) on WS and HTTP. The protocol string stays `1.0.0`, so an older
client passes `Hello` and then fails on the first amount.

- WS token amounts that were JSON numbers are decimal strings: `price`, `net_price`,
  `your_price`, strikes in `terms` and `order_options`, `quantity`, `settlement_price`, payoffs
  and received atoms, `total_premium`, `size_rule`, `strike_tick`, `reference_price`, caps and
  cap errors, balances, stats volumes, and `nonce`. Client messages send them as strings too.
- HTTP fields that were decimal strings but are not amounts are numbers: vault times, slots,
  counts, generations and `capital_fallback_delay_seconds`; position, exposure, cycle and
  depositor times; `cycle_number`.

`acta-maker-sdk` 0.10.0 and `@acta-markets/ts-sdk` 0.7.0. Breaking: address and time fields are renamed after what they hold. The protocol string stays
`1.0.0`, so an older client passes `Hello` and then fails on the renamed fields. The program and
the order ID preimage are unchanged; signatures stay valid.

| Was | Now | Where |
|---|---|---|
| `market` (address or filter) | `market_pda` | `RfqRequest`, `PositionInfo`, `TradeInfo`, `ActiveRfqInfo`, `MyActiveRfqInfo`, `MakerQuoteInfo`, indicative prices, `GetPositions`, `GetMakerPositions`, `GetMyTrades`, `CancelAllQuotes`, `PositionOpened`, `MarketCreated`, `MarketFinalized` |
| `market` (descriptor object) | `market_descriptor` | `RfqBroadcast`, `IndicativePricesRequest`, `MarketDescriptorInfo` |
| `market_id` | `market_pda` | `RfqSkipped`, `CheckQuote`, `MarketCapInfo`, cap error `market_oi_cap_exceeded` |
| `maker` (owner wallet) | `maker_owner` | `QuoteReceived`, `QuotesUpdate`, `AcceptQuote`, `RfqClosed.winner` |
| `maker` (maker PDA) | `maker_pda` | `TradeInfo`, `PositionOpened` |
| `owner` | `maker_owner` | `MakerRegistered` |
| `owner` | `maker_owner` | HTTP `/makers` |
| `taker` | `taker_owner` | `TradeInfo`, `MakerTradeInfo`, `RfqBroadcast`, `ActiveRfqInfo`, `QuoteFilled`, `QuoteSelected`, `PositionOpened` |
| `tx_signature` | `transaction_signature` | `TradeInfo`, `MakerTradeInfo`, `QuoteFilled`, `OrderSubmitted` |
| `vault` | `vault_pda` | HTTP vault positions, depositors and depositor events |
| `counterparty` | `counterparty_owner` | HTTP vault positions |
| `active_expiry` | `active_expiry_ts` | HTTP vault |
| `position` | `position_pda` | `PositionSettled`, `PositionLiquidated`, HTTP vault positions and exposure |
| `underlying`, `quote` | `underlying_mint`, `quote_mint` | `MarketInfo` (WS and `GET /markets`) |
| `old_order_id` | `replaced_order_id` | `ReplaceQuote` |
| `sent_at_unix_ms` | `sent_at_ms` | `RfqBroadcast` |
| `server_time_unix_ms` | `server_now_at_ms` | `Welcome`, `Pong` |
| `signature_deadline` | `signature_deadline_at` | `QuoteSelected`, `SponsoredTxToSign` |
| `expiry` | `expiry_ts` | HTTP vault cycles and exposure |
| `event_time` | `occurred_at` | HTTP depositor events and vault cycles |
| `from_time`, `to_time` | `window_start_at`, `window_end_at` | HTTP vault performance windows |
| `spot_time`, `price_time` | `spot_published_at`, `price_published_at` | HTTP vault exposure, vault |
| `deposit_window_set_ts`, `last_hwm_reset_ts`, `last_hwm_update_ts`, `last_settlement_ts` | `*_at` | HTTP vault |
| `capital_fallback_delay_secs` | `capital_fallback_delay_seconds` | HTTP vault |
| query `underlying`, `quote`, `expiry` | `underlying_mint`, `quote_mint`, `expiry_ts` | `GET /markets`; the old names return 400 instead of an unfiltered list |

- `RfqAlreadyLocked` is `reconcile`: another of your orders holds the RFQ, and `MyActiveRfqs` shows it in `lock`. `RfqNotFound` and `RfqNotActive` are `refresh`. All three were `stop`.
- `TokenInfo.protocol_fees` is `quote { … }`, `not_quote_token` or `unavailable` (was `none` for both). `unavailable` is not a zero fee.
- `TokenMarketsInfo.session`: `continuous`, `open { closes_at }`, `closed { opens_at }`, `closed_indefinitely` (no session in two weeks) or `unknown` (no schedule published or loaded), from the underlying's price-feed schedule.
- A settled physical position's `settlement` says what each side received: `holder` and `writer`, each `{ collateral_atoms, settlement_atoms }`. Out of the money the holder gets its settlement deposit back only if it made one.
- `SwapQuoteResult.valid_until` is a number of Unix seconds, like every other `valid_until`.
- HTTP vault routes no longer use `null` for absent facts; each group is a tagged union: `balances` (`observed` or `unobserved`), `deposit_window`, `staging` (`none` or `staged`), `tvl_usd` (`priced` or `unpriced`), `stats` (`not_indexed`, `behind` or `current` with its `generation`), `metadata` (`none` or `set`); derived amounts are `{ "type": "available", "atoms" }` or `unavailable`, windowed metrics `available` or `insufficient_history`. Positions carry `funded_amount`, `close` (`open` or `closed { closed_at, is_otm }`) and `transaction`; exposure rows `decimals`, `spot`, `moneyness`, `intrinsic`; cycles `capital_generation` and `state` (`running`, `priced`, `finished`); depositors `deposit_request`, `withdraw_request` (`none` or `pending`), `totals` (`none` or `recorded`) and `boundary_price`. `product` is tagged by `type`, not `kind`. `null` remains only in `next_cursor` and the operator's free-text metadata.
- `QuoteLocked { rfq_locked }`, `QuoteNotFound` and `UnknownOrder` are `refresh` (were `stop`): they are races with state that moved on.
- `Welcome.rate_limits` no longer has `quotes`: quote messages need maker or Vault authentication, after which the shared `liquidity_provider` bucket is the only limit.
- `TokenInfo.session` (was the raw schedule) is now whether the feed trades now, the same union as `TokenMarketsInfo.session`: `continuous`, `open { closes_at }`, `closed { opens_at }`, `closed_indefinitely` or `unknown`. The schedule moved to `TokenInfo.schedule`: `unknown`, `continuous` or `pyth { spec }` (was `pyth_schedule { schedule }`). The token list is rebuilt at each session change.

## 2026-11-11: 0.9.1 and 0.6.1

Additive; no client changes required.

- `GET /api/v1/venue` adds `max_batch_quotes`, the most quotes one `BatchQuotes` message may carry. `acta-maker-sdk` 0.9.1 and `@acta-markets/ts-sdk` 0.6.1 read it.
- Vault deposit and withdraw request pages accept `limit` up to 200, like every other list (was 100).
- Docs: sell indicative requests reach only `rfqs` subscribers, indicatives go stale 60 seconds after the last answered round, the writer bears the protocol fee on a taker buy, and [address fields](ws-common.md#address-fields) lists which name each message uses for market, maker and position addresses.

## 2026-11-11

`acta-maker-sdk` 0.9.0 and `@acta-markets/ts-sdk` 0.6.0. Breaking: absent facts are tagged unions
instead of `null`. The protocol string stays `1.0.0`, so older clients pass `Hello` and then fail on
the changed messages. The program is unchanged.

- `AuthSuccess.role`: `{ type: "taker" }` or `{ type: "maker", maker_pda }` (was nullable `maker_pda`).
- Indicatives: `freshness` is `no_data`, `fresh { updated_at }` or `stale { updated_at }` (was `updated_at: 0` and `is_stale`); each strike has `price: { type: "none" } | { type: "quoted", price }` (was nullable `best_price`).
- `ActiveRfqInfo.best_price`, `MyActiveRfqInfo.best_price`, `QuoteBestStatus.current_best_price` and `QuoteOutbid.current_best_price` are `QuotedPrice`; `MyActiveRfqInfo.lock` is `unlocked` or `locked { order_id }` (was `locked_order_id`).
- `RfqClosed.winner` is `none` or `winner { maker, price, transaction }` with `transaction` `pending` or `sent { signature }`; `your_quote` is `none` or `quoted { order_id, status, price }`.
- `QuoteAcknowledged.replaced` is `none` or `replaced { order_id }` (was `replaced_order_id`).
- `MarketInfo.settlement` is `pending` or `fixed { price }` (was nullable `settlement_price`); `GlobalStats.usd` is `unavailable` or `available { … }`.
- `MakerTradeInfo.position` is `pending` or `confirmed { position_pda }`.
- `SwapQuoteResult.staging` is `"none"`, `"stage"` or `"unstage"`; `RequestError.delivery` gains `not_applicable` instead of `null`.
- Always set now: `RfqCreated.request_id` (equals `rfq_id`), `QuoteFilled.expiry_ts`, `QuoteReceived.net_price` (equals `price` without a fee configuration).
- `PositionInfo` carries `underlying_symbol` and `quote_symbol`; `MakerPositionInfo` is gone, maker reads return `PositionInfo`.
- `null` remains only for `next_cursor` on the last page.

## 2026-11-10

`acta-maker-sdk` 0.8.3 and 0.8.4, `@acta-markets/ts-sdk` 0.5.3 to 0.5.5. The program is unchanged and every change is additive.

- `Welcome.rate_limits` advertises the connection's message budgets: `connection`, `wallet`, `rfqs`, `quotes`, `queries` (each `unlimited` or `bucket` with `per_second` and `burst`) and `liquidity_provider` (`shared` or `not_applicable`). See [Rate limits and admission](ws-common.md#rate-limits-and-admission). The TS client paces its messages by them.
- Every error has an action: `retry`, `reauthenticate`, `refresh`, `reconcile`, `fix_request` or `stop`, listed in the [error catalogs](ws-common.md#error-actions). Rust: `ServerError::action`; TS: `errorAction` and `ActaWsRequestError.action`.
- TS: `createRfqOnce` and `submitOrderOnce` resend a lost reply only when it is safe and reconcile otherwise; `previewFill` prices a fill locally; `grossFromIndicative1e9` turns a sell indicative into the gross price `previewFill` takes. See [Agents and automation](../quickstart/agents.md).
- A repeated `RfqRequest` with an open RFQ's id is rejected with `duplicate_rfq_id`; the docs used to say it returned the RFQ.

## 2026-11-09 (later)

`acta-maker-sdk` 0.8.2 and `@acta-markets/ts-sdk` 0.5.2. The program is unchanged. One breaking change: `/venue` no longer carries protocol fees, so `venue()` in 0.8.1 and 0.5.1 fails; everything else is additive.

- `TokenInfo.session` (`/tokens`, WS `Tokens`): `continuous`, or `pyth_schedule` with the Pyth trading-hours string of the token's feed, so a maker no longer configures TSLA or XAU hours by hand.
- `/venue` reports `max_page_size` (200). The Rust SDK exports `paging::MAX_PAGE_SIZE`.
- Protocol fees moved from `/venue` to each quote token: `TokenInfo.protocol_fees` (`quote` with `premium_bps` and `volume_bps`, or `none`). Quote tokens can have different fees; `/venue` used to answer `503` when they did.
- The indicative response window is 5 seconds (it was 800 ms). The [indicative rules](maker-api.md#indicative-rules) document timing, replacement, partial answers, units, fees and rate limits.
- Rust SDK: `build_maker_withdraw_native_sol_ixs` unwraps exactly the withdrawn amount; other wSOL stays wrapped.
- TS SDK: a `PositionUpdated` push keeps the token symbols of a maker row in the client cache.
- Taker-facing prices (`net_price`, indicatives, `MyActiveRfqs.best_price`, earn APR) apply the protocol fee as the program does: the smaller of the premium fee and the volume fee on the strike or spread width. Spreads and cash puts now carry `net_price`; before, it was `null` for them and the volume cap was ignored.

## 2026-11-09

`acta-maker-sdk` 0.8.1 and `@acta-markets/ts-sdk` 0.5.1. The wire changes below are breaking; the protocol version string stays `1.0.0`, so an older client passes `Hello` and then fails on the changed messages. `acta-maker-sdk` 0.8.0 and `@acta-markets/ts-sdk` 0.5.0 sent `1.1.0` and are refused at `Hello`; use 0.8.1 and 0.5.1. The program is unchanged.

- Indicatives are per taker side. `IndicativePricesRequest`, `IndicativePricesResponse`, `GetIndicativePrices`, `IndicativePrices` and each `TokenMarketIndicatives` carry a required `side`. Makers echo the request's `side`. Buy requests reach only `taker_buy_rfqs` subscribers. `best_price` is the median of maker prices: net of the protocol fee for `sell`, the gross price paid for `buy`.
- `PositionInfo` in `Positions` and `PositionUpdated` carries a required `underlying_price`: `{ type: "available", price, published_at }` or `{ type: "unavailable" }`, the trusted oracle price the server prices RFQs with. `MakerPositionInfo` (`MakerPositions`, `MmSummary`) carries it too and is `PositionInfo` plus token symbols.
- `RfqLocked { rfq_id, rfq_version, locked_at }` tells every other maker on an RFQ that the taker accepted a quote. Their quotes stay as backups until `RfqAvailableAgain` or `RfqClosed`.
- `RfqClosed.reason` gains `server_shutdown`: a graceful stop closes every RFQ whose order has not reached the keeper and cancels its quotes.
- On a buy, `QuoteReceived.net_price`, `QuotesUpdate` quotes and `MyActiveRfqs.best_price` are the gross price the buyer pays; they were shown net of the fee. The TS client keeps the lowest quote as a buy RFQ's best price.
- Query failures are `RequestError` with the request's `request_id`: `GetIndicativePrices`, `GetTokenMarketsInfo`, `GetPositions`, `GetMyActiveRfqs`, `GetMakerPositions`, `GetMyTrades`, `GetMyCaps`, `CheckQuote` and maker market reads sent an uncorrelated `Error` for some failures. `GetTokenMarketsInfo` for an underlying without active markets returns `market_not_found` instead of no response.
- Quoting races (`RfqNotActive`, `QuoteLocked` and the like) are logged at debug, not error; `ServerError::is_quote_race` tells them apart.
- Native SOL custody helpers: `chain::build_maker_deposit_native_sol_ixs` and `chain::build_maker_withdraw_native_sol_ixs`.
- `io_observer` counts HTTP, WebSocket and RPC traffic. HTTP and RPC reuse connections and accept compressed responses.

## 2026-11-05

SDKs `@acta-markets/ts-sdk` 0.4.3 and `acta-maker-sdk` 0.7.3; the program is unchanged.

- A wallet can fund a physical option it bought from a vault (`flags` vault writer + taker buy). The SDK deposit builders refused any vault flag before; only a vault holder is refused, as on chain. Without the deposit such a buy settled as `not_exercised`.
- A funded buy from a vault can settle with a SOL unwrap to the wallet holder. The ts-sdk refused it before; the contract SDK adds `flows::build_settle_position_with_sol_unwrap`, which places the owner after the vault accounts as the program reads it.
- The RFQ close reason `ladder_timeout` is removed. The server never sent it; both SDKs now reject it like any unknown reason.

## 2026-11-04

Program upgrade; SDKs `@acta-markets/ts-sdk` 0.4.2 and `acta-maker-sdk` 0.7.2.

- Vaults write what wallets buy. A vault session receives `buy` RFQs on the `vaults` channel when its delegate holds the new permission `SIGN_WRITER_QUOTES` (`64`), and quotes an ask. The buyer signs `OpenPositionForVaultWriter` (41) or `OpenSpreadForVaultWriter` (78) with holder byte `1` (data length 75 or 83); the vault's delegate signs only the order id. A holder byte `0` is the existing sale to a maker. No price floor applies.
- A vault receives RFQs for any expiry while Idle and only its cycle expiry while Active, on both sides. A buy the vault's last observed collateral leg cannot cover is not sent.
- Names follow position roles; opcodes and bytes are unchanged: `OpenPositionForVaultHolder` (42), `OpenSpreadForVaultHolder` (79), `FundPositionForVaultHolder` (43); delegate bits `OPEN_AS_WRITER` (1), `SIGN_HOLDER_QUOTES` (2), `FUND_HOLDER` (4).
- Program events are version 2. `PositionOpened` (kind 11) is emitted once per open on every path, with writer, holder, `flags` (bit 0 vault writer, 1 vault holder, 2 taker buy), terms, gross and net premium and collateral; `VaultCycleOpened` (kind 48) once per vault side. They replace `OpenPosition`, `OpenSpread`, `OpenTakerBuy`, `OpenTakerBuySpread`, `VaultPositionOpened` and `VaultSpreadOpened`. `SettleSpread` is kind 79, `VaultSpreadClosed` 80, `TakerBuyFunded` 81, `TakerBuyNotExercised` 82. The SDKs do not decode version 1 events.
- Program error `NotPositionHolder` (1111): a deposit signer that is not the position holder.

## 2026-11-02

- Every list request takes required `limit` (at most 200) and a tagged `cursor` (`start`, or `after` with `id`). Every list response has a required nullable `next_cursor`. This replaces timestamp cursors, `has_more`, nested quote-scope paging and dual MM cursors. A larger limit is rejected with `invalid_limit`, a bad cursor with `invalid_cursor`.
- `GetPositionSummary` returns premium totals per quote mint across all products. It is cached for 5 seconds per wallet.
- REST lists take optional `limit` (default 50, at most 200, 100 for vault requests) and optional opaque `cursor`. Omit it for the first page.
- Configuration-sized pushes are capped at 1000 items.
- RFQ admission: new RFQs are rejected before fan-out with `server_overloaded`, `insufficient_collateral` or `temporarily_unavailable`.
- The version stays 1.0.0, so a client built for the previous shapes passes Hello and fails on the changed requests.

## 2026-10-30

- `QuoteRefreshRequested.reason` and `QuoteExpired.reason` are the closed `QuoteExpiryReason` (`expired` | `expiring_soon`). `RfqSkipped` drops its string `reason`; `cap_detail` is required and names the failing cap.
- `total_premium` on position rows is `Balance`: net premium in quote atoms after the protocol fee.
- Market rows list only the pair's products for the market's side; a market with none is not listed.
- SDK wire types drop `#[non_exhaustive]`.

## 2026-10-29

- Required pair product policies are stored in PostgreSQL and edited through audited admin commands; catalog rows carry products and admission rejects disallowed products.
- Adds cash_put {strike: K}, executed as the existing put-spread tag 3 with K1=0/K2=K, including user/vault opens and cash settlement. SOL/USDC enables all five products; call spreads still require a positive lower strike.
- Every position row carries the last applied event revision {slot, transaction_index, instruction_index}; complete lifecycle updates merge only when newer. Migration 064 backfills canonical coordinates and aborts with unresolved PDAs; verified rows require complete coordinates.

- `/api/v1/venue` adds required on-chain `protocol_fee_bps_premium` and `protocol_fee_bps_volume`, refreshed with the config projection.
- PositionInfo and MakerPositionInfo flatten one required `state` (`open`, `funded`, `liquidated`, or `settled` with physical/cash settlement), plus decimals and revision. Orphan rows are excluded in SQL. PositionUpdated coalesces full rows by PDA/revision for maker and taker sessions, independently of caps; caps_snapshot is removed.
- WS protocol `1.0.0` removes feature negotiation. Hello requires `on_disconnect`, `client_name` and `client_version`; Subscribe requires nonempty `products` and both mint lists. Spreads are base protocol, QuoteExpired is unconditional, and the raw Hello version is checked before strict decoding, so any other version receives `unsupported_protocol_version` and close 4006 promptly.
- The wire is closed: every field is always serialized; absent facts are explicit null; state-dependent shapes are tagged unions (`TokenInfo.role`, liability `policy`, `QuoteCheck.verdict`, `EarnAssetSummary.apr`, venue limits, vault capacity). Queries use `QueryFilter`/`TimeBound`, typed status lists, required `limit` (`invalid_limit` outside range) and `PageCursor`; `GetMyQuotes.scope` is tagged. Unknown types, codes and enum values are rejected by both SDKs. Never-populated `stats_delta`/`stats` are removed.
- Wire addresses use validated base58 `Address32` (TypeScript `Address`); invalid addresses reject at decoding. Vault authentication records a typed actor identity.
- RFQ and quote commands carry required `OptionTerms` through Core. Checked commands return `CoreError`; failures do not mutate state, and the runtime maps errors to wire responses.
- Public products and chain tags are distinct; cash_put converts only through canonical terms conversion. Redis RFQ/quote cache v2 requires complete OptionTerms without legacy defaults. Subscribe decodes a validated ProductSet, and pair policy checks share the registry authority.
- `/maker/data` is the read-only data plane: up to four concurrent sessions per maker owner, independent of its quote session.

## 2026-10-28

- Renamed capability `spreads_v2` to `spreads` (order bytes unchanged).
- All position opens use keeper-sponsored v0 transactions with address lookup tables (ALT).

