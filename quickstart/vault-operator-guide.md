# Vault operator guide

This guide is for the key that runs an Acta vault with the Rust SDK (`acta-maker-sdk` 0.16.0, features `vault`, `chain-rpc` and `http`). Give the key its rights and start one client. Then quote, sign fills and swaps, and let the SDK run the capital cycle. The SDK does authentication and reconnects. It also does connection epochs, mint decimals, lookup tables for the trades it runs and the deposit-window clock. Read-only vault data is on the [HTTP API](../reference/http-api.md#vaults).

A vault is a share-accounted pool for one token pair. Deposits, withdrawals, equity and share price are in the **main** mint. **second** is the other token. The vault trades any Acta market whose `(underlying, quote)` is `{main, second}`, as writer or holder. It trades in every package that the pair allows: single options, collars, cash packages of up to four legs. See [Protocol flow](../reference/protocol-flow.md#packages). Each payment comes from the leg that holds its mint.

Capital moves in cycles. Every position of one cycle has the same expiry. Deposits and withdrawals wait in escrow until the cycle ends.

The runnable versions are the crate's examples: `vault_operator` (quoting, swaps and the capital cycle, `cargo run --example vault_operator --features vault,http,chain-rpc`) and `vault_capital` (the capital cycle alone).

## 1. Key and permissions

The operator key is the vault's governance key or its primary delegate. Governance sets the delegate key and its permission bits with `SetVaultDelegate` (opcode 47). The key and bits are in the vault (`primary_delegate`, `delegate_permissions`) and do not expire. Governance can change the bits of the same key in any state, `0` included (a delegate without rights). Governance can set a new key only in Idle, not in Closing, EmergencyUnwind or WithdrawOnly. A vault created before this release keeps a legacy `VaultDelegate` account that nothing reads. Its delegate has no rights until the Acta cold authority runs `MigrateAccounts` (opcode 62). This instruction copies the rights into the vault.

| Bit | Name | Needed to |
|---|---|---|
| `1` | `OPEN_AS_WRITER` | Write as taker: send an RFQ for a package the vault writes |
| `2` | `SIGN_HOLDER_QUOTES` | Quote RFQs whose taker writes (the vault holds), including the standing-order auction |
| `4` | `FUND_HOLDER` | Fund a physical option the vault holds, to exercise it |
| `8` | `REBALANCE` | Rebalance swaps; liquidate other parties' positions with the vault's capital |
| `16` | `PROCESS_CAPITAL` | Price equity, process requests, finalize the cycle (capital cycle) |
| `32` | `SET_DEPOSIT_WINDOW` | Open and close the deposit window (capital cycle) |
| `64` | `SIGN_WRITER_QUOTES` | Quote RFQs whose taker holds (a wallet or a vault buys what the vault writes). The quote signature alone commits vault collateral |
| `128` | `BUY_FROM_MAKERS` | Hold as taker: send an RFQ for a package the vault holds |

A governance key quotes only if two conditions are true. It is also the primary delegate. The bits of the vault include the quote bit.

The `capabilities` of the vault (on `/api/v1/vaults/{pda}`) limit what it can trade. The program checks them at open, for each vault on its own side:

- `1` `CAN_SELL_OPTIONS` (writer).
- `2` `CAN_BUY_OPTIONS` (holder).
- `4` `CAN_USE_SECOND_MINT_STRATEGY` (the position commits second-mint balance, and any main-to-second rebalance).
- `8` `CAN_TRADE_STRUCTURES` (any structure or collar, on top of the bit of the side).

Receiving premium into second needs no bit.

**SOL.** The operator key pays the fees of what it signs as payer: every capital-cycle transaction, swaps, funding and liquidations. Keep it funded; a key without SOL stops the capital cycle. Position opens are paid by the keeper.

## 2. Client and capital cycle

```rust
use std::sync::Arc;
use std::time::Duration;

use acta_maker_sdk::chain::ChainClient;
use acta_maker_sdk::chain::vault::WindowPolicy;
use acta_maker_sdk::ws::types::{HelloData, OnDisconnect};
use acta_maker_sdk::{
    ACTA_PROGRAM_ID, Address32, CapitalCycle, ShapeSet, VaultOperatorClient, VaultOperatorConfig,
    WS_PROTOCOL_VERSION,
};

let chain = ChainClient::new(
    &rpc_url,
    solana_pubkey::Pubkey::new_from_array(ACTA_PROGRAM_ID),
    solana_commitment_config::CommitmentConfig::confirmed(),
);
let windows = WindowPolicy {
    reopen: true,
    deposit_window: Duration::from_secs(120),
    trading_window: Duration::from_secs(600),
};
let config = VaultOperatorConfig::new(
    ShapeSet::PHYSICAL,
    url, // the API origin; the client connects to /vault
    HelloData {
        protocol_version: WS_PROTOCOL_VERSION.to_string(),
        on_disconnect: OnDisconnect::CancelQuotes,
        client_name: "vault-operator".to_string(),
        client_version: "0.1.0".to_string(),
    },
    Address32::from_base58(&vault_pda)?,
    Arc::new(operator_signer),
)
.with_managed(|managed| managed.low_latency())
.with_capital_cycle(CapitalCycle::new(chain, windows));

let client = VaultOperatorClient::spawn(config)?;
client.wait_until_ready().await?;
```

`ShapeSet` picks the RFQs you receive: `PHYSICAL` single options, `ALL` also collars and cash packages. One `/vault` session serves one vault. Two events end the first session with `vault_session_invalidated` (close `4007`): a second session for the same vault, or a change to the delegate key or bits of the vault. The server then cancels the quotes of that session. The client authenticates again under the new rights. One key can run many vaults, with one client for each. `VaultFleet` lists the vaults that the key can run (`GET /api/v1/vaults?delegate=<operator>`). It refreshes the list on every catalog change.

**The capital cycle** runs beside the session while the client runs. It runs on every vault projection change, and at least every 10 s. Each time, it reads the vault account and sends at most one step. The operator key signs and pays for the step (`PROCESS_CAPITAL` and `SET_DEPOSIT_WINDOW`, or governance):

| Vault state | Step |
|---|---|
| Idle, window open for `deposit_window` | close the deposit window |
| Idle, window closed for `trading_window`, `reopen` | open it again |
| Idle with deposit or withdrawal requests | close the window, price equity, process them |
| All of the cycle's positions closed (`processing_capital`) | price equity, process deposits, then withdrawals (3 users per transaction), finalize the cycle |
| Frozen or WithdrawOnly with requests | process what the safety mode still allows |
| Closing, after the fallback delay | finalize the shutdown ([Closing](#5-closing-and-fallback)) |

`WindowPolicy` is the only choice you make. `deposit_window` is how long deposits stay open in Idle. `trading_window` is how long the window stays closed before it opens again. This is the time that the vault has to open its first position of a cycle. A vault opens from Idle only with the window closed. With `reopen: false`, the window stays closed after it closes. The clocks start when the client first sees the window open or closed. Thus a restart starts them again.

Without the capital cycle, the vault stops between cycles. Nobody closes the window, prices equity or finalizes the cycle. This continues until someone with the rights does these steps, or until the [fallback](#5-closing-and-fallback) lets anyone do them.

The cycle does not do swaps. Equity pricing needs enough main for the queued withdrawals. Thus, rebalance second to main yourself after the last position closes. Also unstage any [two-transaction swap](#two-transaction-swaps). Equity and finalization wait for these steps.

Phases:

- `idle`: no positions. The window can be open.
- `active`: positions are open, all with the expiry of the cycle. The vault accepts requests until expiry.
- `settling`: some positions of the cycle settled.
- `processing_capital`: all positions closed.

The first open sets the cycle expiry. An open with another expiry fails with `VaultExpiryMismatch`. Opens also check the manager stake floor, capabilities and safety `normal`. The chain has no limit on open positions, no oracle drift bound on swaps and no main-liquidity floor. The operator chooses the position count, the notional and premium, the minimum output of each swap, and enough main for withdrawals. Settlement is permissionless after the market is finalized.

## 3. Quote loop

```rust
use acta_maker_sdk::ws::managed::{ManagedReceiveError, ManagedWsError};
use acta_maker_sdk::ws::types::{CancelAllQuotesMessage, ServerMessage};
use acta_maker_sdk::{AtomicNonceGenerator, Nonce, QuoteBuildError, QuoteExpiry};

static NONCE_GEN: AtomicNonceGenerator = AtomicNonceGenerator::new();

// `lifetime`: min_quote_validity_seconds from the venue plus your margin.
let venue = acta_maker_sdk::http::HttpClient::new(&url)?.venue().await?;
let mut messages = client.subscribe_messages();
let quoting = async {
    loop {
        let msg = match messages.recv().await {
            Ok(msg) => msg,
            Err(ManagedReceiveError::Gap { .. }) => continue,
            Err(_) => break,
        };
        let ServerMessage::RfqBroadcast(rfq) = msg.message() else { continue };
        let Some(price) = my_price(rfq) else { continue }; // SignedPrice, from the taker's side
        let Ok(binding) = client.bind_rfq(rfq).await else { continue };
        let valid_until = QuoteExpiry::after(lifetime).ok_or("clock")?;
        let builder = binding.quote(&venue, price, valid_until, Nonce::new(NONCE_GEN.next_u64()?));
        let quote = match client.sign_quote(&builder) {
            Ok(quote) => quote,
            Err(
                QuoteBuildError::ValidUntilAfterMarketExpiry { .. }
                | QuoteBuildError::Terms(_)
                | QuoteBuildError::PremiumRoundsToZero { .. },
            ) => continue,
            Err(error) => return Err(error.into()),
        };
        match client.quote_in_epoch(quote, msg.connection_epoch).await {
            Ok(()) | Err(ManagedWsError::NotReady) => {}
            Err(error) => return Err(error.into()),
        }
    }
    Ok::<(), Box<dyn std::error::Error>>(())
};
let result = tokio::select! {
    result = quoting => result,
    _ = tokio::signal::ctrl_c() => Ok(()),
};
client.cancel_all_quotes(CancelAllQuotesMessage::default()).await?;
client.close().await?;
```

- **Bind.** `bind_rfq` checks the market against the program and carries the market's decimals. Skip the RFQ on any error: an unknown mint is refused after one token-list refresh.
- **Price.** `SignedPrice` per package unit, from the side of the taker. If it is positive, the taker pays the vault. If it is negative, the vault pays. `maker_owner` is the vault. `sign_quote` sets it and signs with the operator key. The vault signs only the quote. If the quote wins, the taker signs the transaction.
- **Skip, do not stop**, on `ValidUntilAfterMarketExpiry`, `Terms` (a price that the program does not open) and `PremiumRoundsToZero`. These errors mean that the quote does not fit this RFQ. `NotReady` means the connection changed since the message arrived; the next RFQs come in the new epoch.
- **Validity.** The venue is the quote window (`QuoteWindow`). At signing, `valid_until` must be at least `now + min_quote_validity_seconds`. The signer refuses a quote whose selection cutoff (`valid_until − settlement_buffer_seconds`) is in the past. A selected quote binds the vault until `valid_until`.
- **Which RFQs arrive.** Both sides arrive on the `vaults` channel, within `shapes`. A side arrives only if the key holds its quote bit (`client.can_maker()` to hold, `client.can_write_buys()` to write). In Idle, any expiry arrives. In Active, only the expiry of the cycle arrives. The server does not send a buy if the last observed leg balance of the vault cannot cover its collateral.
- **Standing orders.** An RFQ with a [`standing_order` deal](../reference/maker-api.md#standing-order-deals) is a sell RFQ: quote it as holder for the whole quantity. The quote must stay valid past the end of quoting and no later than `handout_end`. The deal's `pooled` tells a round's pooled auction from the instant auction of one order. If it wins, the keeper hands it out to the standing orders, one position for each. The vault holds these positions. See the `vault_standing_order_quote` example.
- **Stop.** `OnDisconnect::CancelQuotes` cancels on a dropped connection; `cancel_all_quotes` cancels before you close. A cancel refuses only your own selected quote (`QuoteLocked`, action `reconcile`): it ends `filled` or `released`.
- **Vault to vault.** Writer and holder must be two distinct vaults, each checked for its own bits and cycle.

**Trading as taker.** `client.trade_rfq(&chain, &trade, epoch, &gate, &mut desk)` runs one trade. It does these steps:

1. It checks the bit of the side (`OPEN_AS_WRITER` to write, `BUY_FROM_MAKERS` to hold).
2. It sends the RFQ.
3. It offers each quote to your `TradeDesk::take`, and accepts the first quote that you take.
4. It verifies, signs and submits the served transaction. It reads the counterparty and lookup tables from chain.

`VaultTrade { market_pda, market, terms, quantity, rfq_timeout, window, bounds }` takes the package that the vault gets: a single option, a collar or a cash package. `TradeOutcome::Submitted` means that the signed transaction got to the keeper. `TradeError::in_flight()` returns the signed trade when a failed submit can still execute. A bought position is never liquidated.

## 4. Fills and swaps

**Who signs what.** The server sends `SponsoredTxToSign` only to the RFQ's taker. A vault that quotes (section 3) signs only its quote. This is an Ed25519 signature over the order id, under `SIGN_HOLDER_QUOTES` or `SIGN_WRITER_QUOTES`. The taker signs the transaction. The keeper pays for it and co-signs it. The operator of the vault signs a transaction only when the vault is the taker: the vault sent the RFQ and accepted a quote.

| The vault | Quote from | Transaction | Intent | Signed by |
|---|---|---|---|---|
| writes as taker (`OPEN_AS_WRITER`) | a maker | `OpenPositionForVaultWriter` / `OpenStructureForVaultWriter` | `Sale` | the vault operator |
| writes as taker (`OPEN_AS_WRITER`) | another vault | `OpenPositionBetweenVaults` / `OpenStructureBetweenVaults`, side 0 | `BetweenVaults` | the vault operator |
| holds as taker (`BUY_FROM_MAKERS`) | a maker | `OpenPositionForVaultTakerBuy` / `OpenStructureForVaultTakerBuy` | `Purchase` | the vault operator |
| holds as taker (`BUY_FROM_MAKERS`) | another vault | `OpenPositionBetweenVaults` / `OpenStructureBetweenVaults`, side 1 | `PurchaseFromVault` | the vault operator |
| holds as maker (`SIGN_HOLDER_QUOTES`) | its own quote | `OpenPositionForVaultHolder` / `OpenStructureForVaultHolder` | `Fill` | the taker wallet, which checks it |
| writes as maker (`SIGN_WRITER_QUOTES`) | its own quote | `OpenPositionForVaultWriter` / `OpenStructureForVaultWriter`, holder byte 1 | `Buy` | the buying wallet, which checks it |

Each pair names one instruction. The single and the structure share opcode 41, 42, 82 or 61. The data length tells them apart. `OpenPositionBetweenVaults` (61) ends with a side byte. The byte is `0` when the delegate of the writer vault takes the quote of the holder vault. It is `1` when the delegate of the holder vault buys.

When a vault quotes the RFQ of another vault, the operator of the taker vault signs with `BetweenVaults` or `PurchaseFromVault`. `Fill` and `Buy` are for the wallet on the other side (`chain::vault::verify_vault_open`, TS `flows.verifyVaultOpen`). A vault client refuses to sign an intent whose signer is not its operator (`ParticipantSigner`).

`trade_rfq` (section 3) runs the four taker rows end to end. To run them by hand, send `rfq_request` and `accept_quote`, then verify and sign the served transaction. The helper builds the expected instructions again from what you agreed to. It signs only if all of these match exactly: fee payer, signers, compute budget within your bounds, every account and flag, instruction data, ATA creates, the Ed25519 quote check of the maker and the order id.

```rust
use acta_maker_sdk::chain::vault::{ComputeBudgetBounds, VaultOpenIntent, served_lookup_table_keys};

const BOUNDS: ComputeBudgetBounds =
    ComputeBudgetBounds { max_unit_limit: 600_000, max_unit_price_micro_lamports: 50_000 };

// On ServerMessage::SponsoredTxToSign(to_sign) for the quote this vault accepted:
let keeper = chain.hot_authority().await?; // from chain, never from the venue
let tables = chain.address_lookup_tables(&served_lookup_table_keys(&to_sign.tx_base64)?).await?;
let signed = client.verify_and_sign_sponsored_tx(
    to_sign,
    &VaultOpenIntent::Sale { keeper, writer: &vault, maker_owner, maker_quote_signer, terms },
    &tables,
    BOUNDS,
)?;
client.submit_signed_sponsored_tx(signed).await?;
```

`terms` are the open terms the program stores, rebuilt from the accepted quote: `VaultOpenTerms::Physical(VaultTradeTerms)` for a single option, `VaultOpenTerms::Structure(VaultStructureTerms)` for a cash package or collar, with the `ChainTerms` that `Terms::open(price)` returns. `side` is `Buy` when the taker holds, `Sell` otherwise. `vault` is `VaultManager::from_vault(program_id, operator, &vault_account)`; `maker_quote_signer` is the maker's `quote_signing` key (`GET /api/v1/makers` or its Maker account).

**Swaps** (`REBALANCE`; `recovery` and `closing` modes need governance and swap only second to main). In `active` before expiry, rebalance works in either direction while the vault has an open position. In `processing_capital` before equity, rebalance works only second to main.

```rust
let quote = client.swap_quote(request.clone()).await?; // SwapQuoteData: mode, direction, amount, slippage_bps
let submit = client.verify_and_sign_swap(
    &VaultSwapIntent { vault: &vault, request: &request, quote: &quote, price_routes, min_output_floor, account },
    &tables, // the quote's lookup tables, as above
    BOUNDS,
)?;
let epoch = client.wait_until_ready().await?;
let execution_id = client.swap_submit_in_epoch(submit, epoch, &Ungated).await?;
```

A quote is exact-in: `amount` is the input in atoms of the source leg. `price_routes` is `PairPriceRoutes { main, second, staging, shards }`. It holds the decoded `PriceRoute`s of the vault, the routes of the mints that you accept as a staging mint, and the Pyth push-oracle shards that you accept. A `staging` of `&[]` refuses two-transaction swaps. `account` is the `VaultAccount` read before the request. The checker refuses a swap whose `minimum_out_amount` is below `min_output_floor`, also within the slippage. Calculate the floor from your own oracle price. On chain, only the signed `minimum_out` limits the fill. The chain does not check the traded value against an oracle. `minimum_out` `0` sets no limit. The chain refuses a `stage` that receives nothing. The checker also requires these rules for each hop:

- The hop goes through a registered venue PDA.
- The hop chains the transit accounts of the vault.
- The hop carries no signer or payer.
- The hop stays within 64 CPI accounts per hop, 128 account slots and 1,024 data bytes.

`swap_submit_in_epoch` resolves on durable queueing, not execution. On failure, `VaultRequestError::delivery()` is `NotForwarded` when that request never got to the queue. It is `Unknown` when the request possibly got there. Treat a swap as not executed only if every submit of it was `NotForwarded`. Resolve the other swaps with `client.swap_status(execution_id)`. The status is one of these:

- `pending`.
- `finalized { signature, slot, amounts }`.
- `failed { reason, transaction }`. `reason` is `{ type, message }`. `type` is one of `invalid_handoff`, `market_unavailable`, `submission_failed`, `rejected_on_chain`.
- `expired`.
- `unknown`: no resolved handoff. This does not prove that nothing executed.

Every session of the vault also gets `SwapSettled` when a swap ends. The server does not send again the pushes that a session missed during a reconnect.

```json
{
  "type": "SwapQuote",
  "data": {
    "request_id": "3b0f6a0e-8c41-4d2a-9f57-2e6c1d9a7b13",
    "vault_pda": "BrzbURisaiBieZvzBQYGyjwVSFZdsMU7TscaqcAjqKue",
    "mode": "rebalance",
    "direction": "main_to_second",
    "amount": "250000000",
    "slippage_bps": 50
  }
}
```

```json
{
  "type": "Reply",
  "data": {
    "request_id": "3b0f6a0e-8c41-4d2a-9f57-2e6c1d9a7b13",
    "result": {
      "type": "swap_quote",
      "request_id": "3b0f6a0e-8c41-4d2a-9f57-2e6c1d9a7b13",
      "execution_id": "cb35a0d8cc3025b534c2cf23fed85feaa15d982dec67bedbd58c90167b1d7c43",
      "mode": "rebalance",
      "tx_base64": "<base64 v0 VersionedTransaction>",
      "last_valid_block_height": 312456789,
      "in_amount": "250000000",
      "quoted_out_amount": "1503221",
      "minimum_out_amount": "1495705",
      "valid_until": 1710000060,
      "staging": "none"
    }
  }
}
```

```json
{
  "type": "SwapStatus",
  "data": {
    "request_id": "c1a7f3e9-2b64-4d58-8e0f-6a9b3c2d1e47",
    "execution_id": "cb35a0d8cc3025b534c2cf23fed85feaa15d982dec67bedbd58c90167b1d7c43",
    "state": {
      "type": "finalized",
      "signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
      "slot": 312456801,
      "amounts": { "amount_in": "1000000000", "amount_out": "142500000" }
    }
  }
}
```

A failed quote is a `Reply` `error` with a [WS error code](../reference/ws-common.md#ws-error-codes): `vault_swap_oracle_stale` is retryable within seconds, `vault_swap_route_unavailable` and `vault_swap_service_unavailable` later.

### Two-transaction swaps

A transaction locks at most 64 accounts. Thus the server splits some paths (USDC → hyloSOL → SY → PT) in two, and the quote carries `staging`:

- `"stage"` swaps the input into the account of the vault for an intermediate mint.
- `"unstage"` swaps the staged balance into the output leg.
- `"none"` is a one-transaction swap.

After a `stage` finalizes, send the same request again with a new `request_id`. While something is staged, every quote is the `unstage` of the whole staged amount (`in_amount` is the staged amount). Each half has its own `execution_id`, status and minimum output. `min_output_floor` does not apply to a `stage`.

While something is staged, equity, cycle finalization, final withdrawal, starting Closing, recovery, manager top-ups, fee updates and closing the vault wait. A delegate unstages into main while the vault is `normal`. From 300 s after the first stage, governance can unstage in any safety mode. The server splits only `rebalance` swaps.

### Funding bought options

A physical option the vault holds is not funded at open. To exercise it in the money, fund it before expiry (`FUND_HOLDER`) from the matching leg. For a call, fund strike × quantity in quote. For a put, fund the quantity in underlying. After finalization, anyone can liquidate an unfunded ITM position, and the vault loses the intrinsic value. Nobody can liquidate a position that the vault bought as taker from a maker or vault (82-85). That position settles as not exercised. Cash packages and collars need no funding.

`ChainClient::unfunded_positions(vault)` lists the `open` positions the vault holds, cash packages included; skip anything that is not a single physical option. `VaultManager::fund_holder_position(&VaultPositionRef { .. })` builds `FundPositionForVaultHolder`; the operator signs and pays.

### Liquidating with the vault

With `REBALANCE` (or governance), `VaultManager::liquidate_position(&position, &market)` builds `VaultLiquidatePosition` (87). After finalization, the vault pays the writer of an unfunded ITM covered call or cash-secured put of another party. Then the vault takes its collateral. The vault must be `active` or `settling`, and `normal`. The mints of the market must be the pair of the vault. The vault never liquidates its own positions, taker buys, cash packages or collars.

## 5. Closing and fallback

Governance calls `StartVaultShutdown` from safety `normal`; it is irreversible. Closing blocks new positions and share minting; withdrawals and cancellations stay open and existing positions run to settlement. After the last position closes, governance converts second to main (swap mode `closing`). `FinalizeVaultShutdown` assesses fees once and moves the vault to `withdraw_only`; it needs zero positions and only dust in second. Governance may send it at once; the capital cycle sends it after `closing_started_at + capital_fallback_delay_seconds`, which is also when anyone may. Management fees stop at `closing_started_at`; deposit refunds are public in Closing and WithdrawOnly.

**Fallback.** Each capital step needs governance or `PROCESS_CAPITAL` until `active_expiry + capital_fallback_delay_seconds`. The default delay is 43,200 s, and the range is 0–259,200 s. Acta sets it through the protocol timelock. After the delay, anyone can send the step. In Idle, the delay starts from the `created_at` of each request. The fallback does not swap. A large second balance still needs `REBALANCE` or governance before the vault can price equity.

If the operator disappears:

- No new positions or rebalances occur.
- Anyone can settle positions. Anyone can liquidate unfunded ITM physical options that the vault holds. If the vault bought them as taker, they settle as not exercised.
- After the delay, anyone can run the capital steps.
- Closing needs governance. Governance can do everything that the delegate did. It can set the bits of the delegate to `0` at once, and replace the delegate in the next Idle.

Acta cold or the guardian can freeze a vault. A frozen vault has no deposits, opens or rebalances. Settlement, funding, withdrawals and capital processing continue. Only cold can unfreeze, or start the irreversible `EmergencyUnwind`. `EmergencyUnwind` blocks funding and ends in `withdraw_only`.

## 6. Errors and logs

The capital cycle logs through `tracing`, with the vault address on every line:

| Line | Meaning |
|---|---|
| `info` `capital action sent` `action=…` | One step landed (`Step(CloseDeposits)`, `Step(ComputeEquity)`, …, `FinalizeShutdown`) |
| `warn` `capital pass failed` `error=…` | The pass failed; the next pass retries it |

Common causes of a failed pass:

- A stale Pyth price. Retry after the next update, or push your own.
- Main below the queued withdrawals. Rebalance.
- Missing `PROCESS_CAPITAL` / `SET_DEPOSIT_WINDOW`.
- No SOL on the operator key.

If no line comes while the vault waits, usually a staged swap must be unstaged. `GET /api/v1/vaults/{pda}` returns `next_capital_step`. This is the step that the state of the vault requires: `compute_equity`, `process_deposits`, `process_withdrawals`, `finalize_cycle`, `await_unstage`, `finalize_shutdown`, `unlock_manager_stake`, `close_vault`, or `none` when you choose the window.

Session and trading errors:

- `VaultRequestError::delivery()`: `NotForwarded` means the command did not reach the server; `Unknown` means it may have, so read state before resending. `ManagedWsError::is_definitely_unsent()` is the same test for quotes and cancels.
- `vault_authorization_failed`: the key lacks the bit for that side; `vault_missing_capability`: the vault lacks the capability.
- `vault_session_invalidated` (close `4007`): the delegate key or bits changed; the client authenticates again under the new ones.
- `VaultProjectionAdvanced` on `client.subscribe_projections()` means that the HTTP row of the vault changed. Then reload `/api/v1/vaults/{pda}`. Also reload it after every reconnect, because the server does not send missed notifications again.

## Prices

Its on-chain `PriceRoute` (`["price_route", mint]`) gives the price of each vault mint. Acta registers the route through the timelock. The route is a Pyth push feed. It can also multiply by one on-chain rate: the stake-pool rate of an LST, or the policy value of an Exponent PT, `(1 + apy)^−τ × min(1, backing)` in SOL. Equity, shutdown finalization, manager top-ups and recovery swaps (direct or staged) carry a price section built from these routes. In Rust this is `VaultManager::price_section`. The capital cycle builds it. A Pyth update must obey these rules:

- It matches the feed of the route.
- It is fully verified.
- It is no older than `max_age` (60 s by default), and at most 5 s in the future.
- Its confidence is at most 5% of price.
- The publish times of the two legs are within `max_skew` (10 s by default).

## Devnet differences

- **Swaps** go through a pool-backed mock router (`BtHXpaAvhaKYk9pR4vNpuMZLTR8XeXnZ4iTy2Q1NzuCz`) registered as the devnet swap venue, not Jupiter. The checked helpers verify the served venue PDA and need no setting.
- **Price routes** tolerate up to 900 s staleness and 900 s between the legs' publish times.

## TypeScript

The TS SDK has the same checked signing, without the capital cycle:

- `ActaWsClient` with `role: "vault"` and `vaultPda`. It emits `vaultAuthenticated`.
- `verifyAndSignSponsoredTx` and `verifyAndSignSwap` from `@acta-markets/ts-sdk/ws`. The vault signs as taker with intents `"sale"`, `"betweenVaults"`, `"purchase"` and `"purchaseFromVault"`. `"fill"` and `"buy"` are the checks of the wallet.
- Lookup tables from `flows.servedLookupTableKeys(txBase64)`.

A capital crank runs on `flows.nextCapitalStep` and `flows.planWithdrawals`. Builders are on `flows.VaultManagerPlanner` (`planner.trading`, `planner.structures`, `planner.swaps`). Price sections come from `resolveVaultPriceSection`.
