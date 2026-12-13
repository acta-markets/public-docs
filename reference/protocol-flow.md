# Protocol Flow

Acta is an RFQ options venue on Solana. Positions are fully collateralized against on-chain escrow accounts. There is no continuous margin engine, no leverage, and no early exercise.

A trade is a package of up to four option legs. A single option or a collar settles physically; any other package settles in cash in the quote mint.

API payloads are in [Maker API](maker-api.md), [Taker API](taker-api.md), and [WS common conventions](ws-common.md).

## Actors

| Actor | Role | Access |
| --- | --- | --- |
| **Taker** | Opens the RFQ for the package it gets, picks a quote and signs the open. | Open. Any wallet; no registration, no KYC. Only rate-limited (active RFQ count). |
| **Maker** | Quotes the other side of the package at a signed price. For a physical option it holds, may fund the settlement leg. | Permissioned. On-chain `RegisterMaker` is admin-gated and timelocked. Subject to caps. |
| **Keeper** (hot authority) | Co-signs the open instructions, calls `FinalizeMarket`, settles positions. | Protocol-operated. |
| **Oracle setter and settlement attestor** | Compute the expiry fixing and publish it to the oracle accounts. | Protocol-operated. See [Settlement fixing](#settlement-fixing). |
| **Liquidator** | Closes ITM single options the holder never funded; fronts the settlement to the writer. | Permissionless. Anyone can run it. |

Every RFQ and quote carries `terms`, the package the taker gets, and quotes a signed `price` per package unit: positive, the taker pays. The program turns them into on-chain roles: the holder of the position, the writer, and who pays the premium (`is_taker_buy` and the payer byte in the order-id preimage). A single option's taker is the holder when long; a cash package's holder is the side that pays; a collar's writer is the side long the put, which holds the underlying. A taker who holds is written for by a maker from Maker PDA custody or by a vault from its collateral leg. A vault also trades as taker: a vault session needs `BUY_FROM_MAKERS` to hold and `OPEN_AS_WRITER` to write, and the position opens with instructions 82-85.

A holder of a single option pays the premium and needs a deposit strictly before `expiry_ts` to exercise. With no deposit all collateral returns to the writer, also when in the money, and the position reads `not_exercised`. A cash package takes no deposit: both sides lock their worst case at open.

## Packages

`terms` is `{ settlement, legs }`, each leg `{ kind, strike, ratio }` with a signed `ratio` from the party's side. Strikes and `strike_tick` are scaled by `1e9`.

| Package | Legs | Market | Settlement | Each side locks at open |
| --- | --- | --- | --- | --- |
| Single option | one leg, ratio `±1` | the pair's market for the expiry | Physical | writer: `quantity` underlying for a call, `floor(strike × quantity)` quote for a put; holder: nothing |
| Collar | `put K1`, `call K2`, opposite ratios `±1`, `K1 < K2` | the pair's market for the expiry | Physical | writer (long put): `quantity` underlying; holder: `floor(K1 × quantity)` quote |
| Cash package | one to four legs, call ratios summing to zero | the pair's market for the expiry | Cash, quote mint | each side: `ceil(worst loss × quantity)` quote |

A cash put is the one-leg cash package `put K`; a spread is two legs, a butterfly three, a condor four. One market per pair and expiry trades calls, puts, structures and collars alike. Market rows list in `shapes` what their pair allows and the market opens now; a market that opens nothing is not listed. The call and put markets from before one market per expiry open nothing: their open positions fund, settle and liquidate as before until expiry.

## Position lifecycles

### Physical: a single option

The on-chain position account has two live states, `open` and `funded`. `settled` and `liquidated` are terminal outcomes; the account is closed when they happen.

| From | Instruction | Signer | Conditions | To |
| --- | --- | --- | --- | --- |
| (none) | `OpenPosition` | taker, maker Ed25519 quote, keeper | Protocol not paused; market not expired | `open` |
| `open` | `DepositFundsToPosition` | holder (maker owner of a sold position, buyer of a bought one) | Sold: none on the market's expiry or finalization. Bought: strictly before `expiry_ts` | `funded` |
| `funded` | `WithdrawFundsFromPosition` | holder | Strictly before `expiry_ts` | `open` |
| `open` | `SettlePosition` | any signer | Market finalized; position OTM | `settled` |
| `funded` | `SettlePosition` | any signer | Market finalized | `settled` |
| `open` | `LiquidatePosition` | any signer | Market finalized; position ITM | `liquidated` |

A `funded` position cannot be liquidated. An `open` ITM position cannot be settled (`PositionNotFunded`). An OTM position cannot be liquidated (`PositionNotItm`).

### Physical: a collar

The collar opens with `OpenStructure`: the writer locks the underlying, the holder the quote at `K1`. The holder may top up the call to `K2` with `DepositFundsToPosition` (`open` → `funded`). `SettlePosition` settles it, permissionless once the market is finalized, and emits the `SettleCollar` event. Below `K1` the holder takes the underlying and the writer the holder's quote; between the strikes both get their deposits back; above `K2` a funded holder buys the underlying at `K2`, and an unfunded one receives the call's value in the underlying. A collar is never liquidated. Which of the two a writer gets above `K2`, quote or kept underlying, is the holder's choice up to settlement; both are worth the same at the fixing.

### Cash packages

The lifecycle is `open` → `settled`. There is no `funded` state and no liquidation. `DepositFundsToPosition` and `LiquidatePosition` reject cash positions. Neither side owes anything after the open. `SettlePosition` is permissionless and needs only a finalized market.

`PositionUpdated` rows for cash packages never carry `funded` or `liquidated`.

## Standing orders

A standing order sells options from its owner's escrow without a session: covered calls on the underlying it holds, or cash-secured puts on the quote.

| Field | Meaning |
| --- | --- |
| `rule` | `accumulate`: sells puts at `put_strike`. `distribute`: sells calls at `call_strike`. There is no other rule; the program rejects any other value. |
| `lot` | The unit it sells, in underlying atoms; every sale is every whole lot the escrow covers. |
| `min_apr_bps` | The net premium floor, above zero: a position opens only if the premium after the protocol fee is at least this APR of the notional over the time to expiry. The program rejects 0 on create and update. |
| `cadence_weeks` | 1 or 2: the order is due every week or every second week of its asset's rounds. |
| `operator` | A key that may update the terms and pause besides the owner; it cannot move funds. |
| `paused` | A paused order is not sold. |

The order is a program account `["order", owner, id]` with one escrow ATA per mint. Up to four positions can be live per order; a settled position frees its slot.

**Rounds.** Each underlying asset has a schedule, the account `["standing_order_schedule", underlying_mint]`. It sets a weekly deadline (weekday and time of day, UTC), a lock of at most 6 h after the deadline, and the minimum size of an instant fill. Governance changes it through the timelock; a change applies from the second round after the current one. An order is due in the round after its creation, then every `cadence_weeks` rounds.

**Pooled fill.** At the deadline the server reads the escrows of the asset's orders. It pools the orders that are due by market, side and strike, and opens one RFQ per pool with a [standing-order deal](maker-api.md#standing-order-deals) (`pooled: true`). The market is the last one of the pair that expires at least 4 h before each order's next round. Makers and vaults quote the whole quantity of a pool; the best quote wins after at most five minutes. The keeper then opens one position per order with `OpenPositionsForOrders`, written by the order and held by the buyer, at the quoted price; the net premium goes to the order's escrow. If the winner's side fails, the server falls back to the next best quote, at most three times, until `handout_end`.

**Lock.** From the deadline until its pooled fill, or until the lock ends, a due order is locked:

- a withdrawal of the mint the order sells takes only what was deposited after the deadline;
- the owner cannot close the order;
- deposits, the other mint and `paused` are free;
- new terms wait and apply in the order's next round. They also wait while the order has a position that has not expired.

**Instant fill.** An order that is not locked can be sold on its own (`pooled: false`), for example after its creation, after a deposit, or when it got no pooled fill in its round. An instant fill needs the asset's minimum size. The program refuses an instant fill of a locked order and a pooled fill of an order that is not locked.

**Settlement.** A position a standing order writes has the `ORDER_WRITER` flag (`0x08`). At expiry it settles into the escrow like any other, and the settlement or liquidation emits `StandingOrderPaid { order, account, mint, amount }`. Out of the money, the collateral returns to the escrow and the order continues. If a position is exercised, the order is finished: once no position is live, the protocol closes it and pays both escrows and the rent to the owner. The owner can also close the order when no position is live and it is not locked.

## What an RFQ does

There is no order book. The taker drives a sealed auction, makers stream signed quotes, and the taker picks the winner.

- The taker sends `RfqRequest` (market, `terms`, quantity, timeout). The backend broadcasts it to eligible makers.
- Makers reply with signed `Quote`s. Each quote is a `(terms, price, valid_until)` against the fixed request, with a signed `price` per package unit: positive, the taker pays; negative, the taker receives. Makers cannot quote partial size or change the terms.
- The taker selects the winner by sending `AcceptQuote { maker, order_id }`. Whatever `order_id` the taker names wins. The server's "best price" (`is_best` / `best_price` on `QuoteUpdate` `live`) is advisory only and never selects the winner.
- Winner-take-all: one quote is locked for the full RFQ quantity. No partial fills, no multiple winners. Every live quote reserves full capacity against caps (open interest, notional, position count) for its validity window; the reservation is released on cancel, expiry, or rejection, and converts into position exposure on fill. See [caps.md](caps.md#how-quotes-consume-capacity).
- A maker's live quote is keyed by `(rfq_id, terms)`. A new quote with the same key replaces the previous one: the old order ends with `QuoteUpdate` `cancelled` `replaced`, then the new order gets `live`.
- The advisory "best" ranking (used only for `is_best` / `best_price`) is per strike of a ladder (one bucket for any other package): the lowest signed price wins, the same rule for buying and selling, so a credit beats a debit. Ties go to the earlier `received_at`, then the smaller `order_id`.

Indicative pricing: after connecting, makers may receive `IndicativePricesRequest`, one per taker side, and reply with non-binding reference prices per strike. Takers see the median per strike while browsing, before opening an RFQ.

When the taker accepts a quote, the makers on the RFQ receive `RfqUpdate` `locked`. The other quotes stay as backups: a failed signature reopens the RFQ with `RfqUpdate` `available`, and the selected quote ends with `QuoteUpdate` `released`.

## Trade lifecycle

```
market traded
  -> RFQ active            (taker requests quotes)
  -> quotes streaming      (makers submit signed quotes)
  -> quote accepted        (taker picks order_id; sponsored tx built)
  -> position open         (atomic risk transfer on-chain)
  -> position funded?      physical only, optional (maker deposits settlement leg)
  -> market finalized      (settlement price written after expiry)
  -> settled / liquidated  (liquidated: physical, ITM, unfunded)
```

### 1. Market

A market carries underlying mint, quote mint, expiry timestamp, the position types it opens and the oracle accounts of both mints for that expiry. The hot authority sets those types at creation and can switch them until the market is finalized; an open checks them, open positions are unaffected. Strikes belong to orders and positions, not the market identity. Backend tradability also applies the pre-expiry cutoff, the disable state and the finalization state; market expiry alone is not an admission check. After expiry, finalization is required before any settlement or liquidation. See [Expiries and the trading cutoff](#expiries-and-the-trading-cutoff).

### 2. RFQ

The taker sends `RfqRequest` with market, `terms` and quantity. `quantity` is always in underlying atomic units. Before broadcasting, the backend checks: market is active, taker can trade, trading is not paused, size and tick rules pass, caps do not block. A maker blocked by caps may receive `RfqSkipped` instead of `RfqBroadcast`.

### 3. Quote

Makers receive `RfqBroadcast`, price the package, build a 32-byte `order_id`, sign it, and send `Quote`. The quoted `price` is per package unit, scaled by `1e9`, signed from the taker's side. The `order_id` commits to market, the on-chain roles and terms, quantity, `|price|`, validity, maker, taker, and nonce. A single option uses the 182-byte preimage; a cash package or collar uses the 224-byte preimage that also commits the holder's legs and the payer. Backend checks: order-id and maker signature match, quote still valid, maker registered, maker has enough deposited quote balance for the premium, maker and platform caps pass.

The program admits a single option at a nonzero price signed by the taker's side, a cash package when its payer pays less than the most it can gain, and a collar when a paying writer pays less than `K1`.

### 4. Accept and open

The taker sends `AcceptQuote { maker, order_id }`. The backend returns a sponsored transaction; the taker signs it and returns it with `SubmitSignedSponsoredTx`. On chain, the open instruction (`OpenPosition` for a single option, `OpenStructure` for a cash package or collar) requires the taker's signature, the maker's Ed25519 signature over `order_id` in the preceding instruction, and the keeper co-signature. It fails with `ProtocolPaused` while the protocol is paused. If the checks pass, the position opens atomically; risk transfers here (see [Risk model](#risk-model)).

## Timing and deadlines

Defaults below are the server's configuration defaults; all are configurable.

<!-- generated:rfq-timing-defaults -->
| Parameter | Default | Meaning |
| --- | --- | --- |
| RFQ window | taker-chosen | `expires_at = created_at + request.timeout`. The auction deadline. |
| `settlement_buffer` | 50 s | The trailing window reserved for settlement confirmation. A quote's effective trading cutoff is `valid_until - settlement_buffer`; quotes whose `valid_until` is closer than `settlement_buffer + quote_refresh_lead` are rejected. |
| `quote_refresh_lead` | 10 s | At `effective_expiry - quote_refresh_lead` the server freezes the quote and sends `QuoteUpdate` `refresh_requested`, which ends that order; quote again with a fresh order to stay in the RFQ. |
| `signature_timeout` | 30 s | Max time the taker has to sign the sponsored tx after `AcceptQuote`. The signature deadline is the minimum of `now + signature_timeout`, the quote's effective expiry, and the RFQ's `expires_at`. |
| `submitted_watchdog_timeout` | 120 s | After this the server flags a submitted trade that has not resolved. The RFQ stays locked to the selected quote until the trade confirms on-chain or the server knows the transaction was never sent. |
| `closed_rfq_ttl` | 300 s | How long a closed RFQ is retained before purge. |
| `max_quotes_per_rfq` | 50 | Cap on quotes per RFQ across all makers. |
| `max_rfqs_per_taker / max_active_rfqs` | 50 / 1000 | Concurrency limits; each must be within `1..=1000`. |
| `max_active_rfqs_per_ip` | 50 | Unfinished RFQs per source IP, counted across wallets and reconnects; must be within `1..=1000`. A breach rejects `RfqRequest` with a resource-limit error. |
<!-- /generated:rfq-timing-defaults -->

`rfq.expires_at` is the auction deadline; `quote.valid_until` is the on-chain order validity. They are distinct clocks. `valid_until` may not exceed the market expiry.

On a signature timeout or tx-build failure, the locked (winning) quote is discarded and only the still-valid losing quotes are restored; the RFQ reverts to active if it has not yet expired. The taker gets `OrderUpdate` `failed`, then `RfqUpdate` `available`.

### Expiries and the trading cutoff

An expiry is the `expiry_ts` of a market. Markets are created on chain by the hot wallet with any `expiry_ts` in the future. For each expiry the market needs one oracle account per mint, created before the market. Neither the contract nor the backend enforces an expiry grid or a creation cadence, so the set of expiries is whatever markets exist. Read it from `GET /api/v1/markets` or the `GetExpiries` query, and re-read on `ReferenceChanged`.

New RFQs stop `pre_expiry_cutoff_seconds` before expiry. `GET /api/v1/venue` returns this default (the server's built-in default is 10,800 s). An operator can set an explicit absolute cutoff on a single market, which replaces the default for that market. `/venue` does not report such overrides. A disabled or finalized market is not tradable regardless of the cutoff. The cutoff gates new RFQs and admission only; it does not close existing positions.

## Economics

### Units

`PRICE_SCALE = 1_000_000_000`.

| Field | Meaning |
| --- | --- |
| `price` | Signed premium per package unit, 1e9 scale, from the taker's side |
| leg `strike`, `strike_tick` | Quote per 1 underlying unit, 1e9 scale |
| `quantity` | Underlying atomic units |
| `premium_atoms` | Quote atomic units the viewer paid at open, protocol fee included (positive), or received (negative) |

Quote-side atomic amount, rounded down or up:

```
scaled_quote_amount(x, quantity)      = floor(x * quantity * 10^quote_decimals / (PRICE_SCALE * 10^underlying_decimals))
scaled_quote_amount_ceil(x, quantity) = ceil( x * quantity * 10^quote_decimals / (PRICE_SCALE * 10^underlying_decimals))
```

`scaled_quote_amount(|price|, quantity)` is the gross premium. `scaled_quote_amount(strike, quantity)` is the notional of a physical option: put collateral and call settlement amount. Cash package locks and payoffs use the ceiling form.

### Cash flow at open

On a successful open:

1. The payer sends the net premium to the other side in the quote token; a maker pays from its Maker PDA.
2. The payer sends the protocol fee to the protocol fee account.
3. Each side's collateral moves into the position escrow.
4. Position state becomes `open`.

### Collateral

| Package | Writer collateral (locked at open) | Holder settlement asset (physical, if ITM) |
| --- | --- | --- |
| Covered call | `quantity` underlying atomic units | `scaled_quote_amount(strike, quantity)` quote atomic units |
| Cash-secured put | `scaled_quote_amount(strike, quantity)` quote atomic units | `quantity` underlying atomic units |
| Cash package | each side `scaled_quote_amount_ceil(worst loss, quantity)` quote atomic units | None |
| Collar | writer `quantity` underlying, holder `scaled_quote_amount(K1, quantity)` quote | holder's optional top-up `scaled_quote_amount(K2 - K1, quantity)` |

Each side's collateral is fully locked at open. For a single option the holder's settlement leg is **not** locked at open: it may deposit the settlement asset later with `DepositFundsToPosition` (`open` → `funded`). Cash packages have no settlement leg. The maker needs a deposited program quote balance (via `MakerDeposit`) for the premium debit; idle balance is retrieved with `MakerWithdraw`.

### Fees

The maker signs the price. The contract nets the fee during open; `gross_premium` moves from the payer to the other side:

```
gross_premium = scaled_quote_amount(|price|, quantity)

notional = scaled_quote_amount(strike, quantity)          (single option)
         = writer lock + holder lock                       (cash package)
         = scaled_quote_amount(K2, quantity)               (collar)
volume_fee = ceil(notional * protocol_fee_bps_volume / 10_000)

single option:
  price_after_premium_fee_bps = |price| - ceil(|price| * protocol_fee_bps_premium / 10_000)
  premium_fee = gross_premium - scaled_quote_amount(price_after_premium_fee_bps, quantity)
  fee_total   = min(premium_fee, volume_fee)
cash package, collar:
  fee_total   = volume_fee

net_premium = max(gross_premium - fee_total, 0)   (what the receiver gets)

Both fee rates round up (`ceil`), so rounding never favours a trader.
payer_sends = net_premium + fee_total              (= max(gross_premium, fee_total))
```

The on-chain `Position.total_premium` holds `net_premium`. The wire field `premium_atoms` is signed from the viewer's side: `payer_sends` for the side that paid, `-net_premium` for the side that received. `protocol_fee_bps_premium` and `protocol_fee_bps_volume` are on-chain config of each quote token, set by governance (each ≤ 10000 bps), and are published as the token's `protocol_fees` by `GET /api/v1/tokens`. `net_price` in WS payloads is a display estimate only; for accounting use the formula above or `premium_atoms`.

### Cash payoff

For a cash package at settlement price `S`, the holder's payoff per unit is `P(S) = Σ ratio × intrinsic(leg, S)` over the holder's legs, with `intrinsic = max(S − K, 0)` for a call and `max(K − S, 0)` for a put:

```
owed = scaled_quote_amount_ceil(|P(S)|, quantity)
P(S) >= 0:  holder receives holder_lock + min(owed, writer_lock)
P(S) <  0:  holder receives holder_lock - min(owed, holder_lock)
writer receives the rest of the escrow
```

Neither side can lose more than its lock plus any premium it paid.

## Settlement and payoff

After expiry the hot wallet publishes one scalar price per oracle account (one for the underlying mint and one for the quote mint) and then calls `FinalizeMarket`:

```
settlement_price = floor(underlying_price * PRICE_SCALE / quote_price)
```

`FinalizeMarket` needs both oracle prices published at or after expiry. The market stores `settlement_price`, which the market rows return as `settlement_price: null` until then. Settlement prices are determined as described in [Settlement fixing](#settlement-fixing).

At-the-money counts as OTM.

| Product | OTM | ITM |
| --- | --- | --- |
| Covered call | `settlement_price <= strike` | `settlement_price > strike` |
| Cash-secured put | `settlement_price >= strike` | `settlement_price < strike` |
| Cash package, collar | Settled by payoff, not by moneyness | |

### Physical outcomes

| State | Moneyness | Token movement |
| --- | --- | --- |
| `open` | OTM | The writer gets its collateral back. |
| `funded` | OTM | The writer gets its collateral back; the holder gets the settlement deposit back. |
| `funded` | ITM | The writer's collateral goes to the holder; the holder's settlement deposit goes to the writer (a swap at the strike). |
| `open` | ITM | A sold option: `SettlePosition` fails and the position must be liquidated. A bought option settles as `not_exercised`. |

| | Covered call | Cash-secured put |
| --- | --- | --- |
| Writer posts (collateral) | Underlying | Quote |
| Writer receives (premium) | Quote (net) | Quote (net) |
| Holder pays (premium) | Quote | Quote |
| Holder funds (settlement, if ITM) | Quote | Underlying |
| ITM: writer receives | Quote (holder's settlement) | Underlying (holder's settlement) |
| ITM: holder receives | Writer's underlying collateral | Writer's quote collateral |
| OTM: each side keeps | Writer keeps collateral; holder keeps settlement deposit | Same |

### Cash outcomes

`SettlePosition` pays `holder_payoff` to the holder and `writer_return` to the writer, both in the quote mint, and closes the position. If one owner is on both sides, both amounts go to distinct quote accounts or one shared account. The final `state` is `settled { settlement: cash { settlement_price, received } }`. A collar settles through `SettlePosition` (event `SettleCollar`) and ends as `settled { settlement: collar { settlement_price, received } }`. `received { underlying, quote }` is what the viewer of the row received: a position row is always one side's view.

## Funding deadline (physical positions)

For a sold position the contract sets no deadline for `DepositFundsToPosition`. It accepts a deposit while the position is `open`, before or after expiry and before or after market finalization. The only thing that ends the window is a terminal instruction. A bought position is funded by its buyer strictly before `expiry_ts`.

Before `expiry_ts` the holder can take the deposit back with `WithdrawFundsFromPosition`; the position is `open` again and settles as unfunded unless it is funded again.

- **Before finalization.** Funding is always safe.
- **After finalization, position OTM.** Funding has no effect on the outcome. `SettlePosition` returns both sides' assets.
- **After finalization, position ITM and `open`.** `LiquidatePosition` is permissionless. Anyone can call it once the market is finalized. The first of the maker's `DepositFundsToPosition` and a liquidation to land wins. If the deposit lands first, the position is `funded` and `LiquidatePosition` fails; settlement then swaps at the strike.
- **If the liquidation lands first.** The liquidator transfers the settlement amount to the taker, receives the whole escrowed collateral, and the position closes as `liquidated`. The maker keeps nothing and owes nothing further. The premium paid at open is not returned.

The keeper does not liquidate. Its settler settles OTM and funded positions, refuses an ITM `open` position ("must be liquidated, not settled") and logs a count of `open_itm_not_fundable` positions per tick. Whether a third-party liquidator runs on a deployment is not guaranteed by the protocol. A maker that wants the swap must fund before finalization.

Funding a position held by a vault has additional vault rules; see the [vault operator guide](../quickstart/vault-operator-guide.md#funding-bought-options).

## Settlement fixing

The oracle price of each mint at expiry `E` is a time-weighted average of Pyth prices over the 30 minutes ending at `E`. It is computed off chain from Pyth Benchmarks history. The chain checks who signed the number, not how it was computed.

### Policy

The policy is `acta-pyth-benchmarks-v1`, calculation version 1, and applies to oracle type 0. It is compiled into the services and is not operator configuration.

| Parameter | Value |
| --- | --- |
| Window | `[E - 1800, E]` seconds |
| Anchor | The last observation at or before `E - 1800`, read from history starting at `E - 1860` |
| Source | Pyth Benchmarks history for the oracle's feed id; ordinary `price`, not `ema_price` |
| Feed ids | The feed id stored in the oracle account, taken from the mint's oracle source. `GET /api/v1/tokens` lists them as `oracle_feed_ids` |
| Scale | Normalized to `1e9`, integer half-up rounding |
| Confidence filter | Observations with `ceil(conf / price * 1_000_000) > 100_000` ppm (10%) are discarded |
| Other filters | Non-positive prices and observations after `E` are discarded |
| Duplicates | Identical observations at one `publish_time` are merged; different values at one `publish_time` fail the fixing |
| Maximum gap | 60 s between consecutive kept observations, from the anchor to `E - 1800`, and from the last observation to `E` |
| Calculation | Piecewise-constant TWAP: each observation's price holds until the next one; sum of `price × seconds` over the 1800 s window, divided by 1800, rounded half-up |
| Result | Must be non-zero |

If no anchor exists, a gap exceeds 60 s, or two observations conflict, no price is produced and the oracle is not updated. The fixing is never filled from live Hermes prices.

The settlement attestor fetches history in 60 s slots. A slot is fetched only after its end plus a finalization delay (60 s in the shipped configuration), so the last slot is read no earlier than `E + 60 s`. A decision for an `(oracle, expiry)` pair, once made, is stored with its policy hash and is not recomputed under a different policy.

Mints with an on-chain price route are fixed by evaluating the route at expiry with this TWAP in place of the Pyth input. The on-chain message is the same.

### Who submits and what the chain checks

1. After `E`, the oracle setter (hot wallet) computes the TWAP from Benchmarks history.
2. The settlement attestor, a separate service with its own key, computes it independently. The setter submits only if the attestor's price, observation digest and evidence match its own and both signatures verify.
3. The hot wallet submits `UpdateOraclePriceAttested`, preceded in the same transaction by an Ed25519 instruction signed by the attestor. The message binds the domain, program, global config, oracle, price, expiry, `issued_at`, `valid_until` and calculation version. The contract requires `GlobalConfig.settlement_attestor` to be the signer, the message to match exactly, `issued_at >= expiry`, a validity window of at most 300 s and `now` inside it.
4. The contract rejects a zero price, a price above its maximum, and a second update of the same oracle (`OracleAlreadyUpdated`). It does not recompute the TWAP and does not verify any Pyth account.
5. `FinalizeMarket` (hot wallet) combines the two oracle prices into `settlement_price`.

When no attestor is configured, the hot wallet publishes directly with `UpdateOraclePrice`. When one is configured, direct hot publication is rejected and only the cold authority keeps a direct path. The cold authority can also overwrite a published price with `CorrectOraclePrice` until the markets on that oracle are finalized. See [Governance and security](governance.md).

## Risk model

Every position is fully collateralized at open in its own escrow. There is no leverage, no maintenance margin, no mark-to-market, no margin call, and no early exercise. Positions open before expiry and resolve only after market finalization.

Custody is per-position. Both sides' collateral and, for a physical option, the holder's settlement deposit each sit in escrow accounts owned by the position PDA; a maker's premium balance and custody sit in the maker PDA. The protocol never holds principal risk; it custodies escrow and routes settlement. The counterparty is a specific maker, not a pool or the protocol: each position names one taker and one maker.

Cash packages carry no counterparty risk after open: each side's worst case is in escrow, and the payoff moves between the two locks at settlement.

For a single option, the writer's collateral is locked at open. An ITM payout requires the holder to fund settlement or a liquidator to supply the settlement asset. The contract provides both paths; it does not guarantee when a willing, funded liquidator will execute the latter. If a sold option expires ITM and its holder never funded, the position stays `open` after finalization; a liquidator pays the writer the settlement asset, takes the writer's collateral, and closes the position as `liquidated`. A bought option left unfunded settles as `not_exercised`. The contract creates no additional claim against a holder for an unfunded settlement leg.

Liquidation is post-finalization only: an ITM, unfunded physical position, not a price-threshold or maintenance call. It is permissionless but not automatic. The taker is paid when the liquidation transaction lands.

Backend caps are a separate risk control layered on top: platform caps (token open interest per underlying, quote notional per quote mint, market open interest) apply to everyone; maker caps (open position count, notional per underlying, deposited premium balance) apply to makers. See [Capacity limits](caps.md).

## State machine and events

Terminal states:

- RFQ: expired, cancelled, or filled.
- Position: `settled` or `liquidated`.

Events worth tracking end to end:

| Event | When |
| --- | --- |
| `QuoteUpdate` `filled` / `OrderUpdate` `confirmed` | Position opened on chain; both carry `position_pda`, and `filled` also `transaction_signature`. `filled` has no fee or net-premium fields; read the money from the position row. |
| `RfqUpdate` `closed` | Auction closed; on a fill, `winner = { type: "winner", maker_owner, price, transaction }`. Each maker quote that did not win ends with `QuoteUpdate` `lost`. |
| `ChainEvent(position_opened)` | Position opened, via chain events. |
| `PositionUpdated { position, update_type }` | Full position row; `update_type` is `created`, `funded`, `liquidated` or `settled`. Apply it only if its `revision` is newer than the stored one. |
| `MarketFinalized` | Market expired, settlement price set. |
| `ChainEvent(position_settled)` | Assets distributed. |
| `ChainEvent(position_liquidated)` | Unfunded ITM physical position liquidated. |

`RegisterMaker`, `MakerDeposit`, `MakerWithdraw`, `DepositFundsToPosition` and `WithdrawFundsFromPosition` are Solana on-chain instructions, not WebSocket messages; build and submit them as transactions signed by the relevant owner wallet. The layouts of the maker's deposit instructions are in [Sandbox](sandbox.md#on-chain-maker-instructions). The full IDL ships in `@acta-markets/ts-sdk` as `ACTA_IDL`.

## Related docs

- [Maker API](maker-api.md) / [Taker API](taker-api.md) — full WS message catalogues
- [WS common conventions](ws-common.md) — encodings, units, time hierarchy, collateral formulas
- [Capacity limits](caps.md) — cap layers and monitoring
- [Governance and security](governance.md) — authority split, permissionless settlement/liquidation
- [Sandbox / Devnet](sandbox.md) — onboarding, endpoints, program addresses
