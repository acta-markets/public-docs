# Sandbox / Devnet Guide

## Endpoints

| Service | Devnet | Mainnet |
|---------|--------|---------|
| Maker quote WebSocket | `wss://devnet-api.acta.markets/maker` | `wss://beta-api.acta.markets/maker` |
| Maker data WebSocket | `wss://devnet-api.acta.markets/maker/data` | `wss://beta-api.acta.markets/maker/data` |
| Taker WebSocket | `wss://devnet-api.acta.markets/taker` | `wss://beta-api.acta.markets/taker` |
| HTTP API | `https://devnet-api.acta.markets` | `https://beta-api.acta.markets` |
| Solana cluster | Devnet (`https://api.devnet.solana.com`) | Mainnet-beta (`https://api.mainnet-beta.solana.com`) |

Both environments use the same message envelope and encodings. See [WS common conventions](ws-common.md). The getting-started steps below use **Devnet**, which has free test tokens. Mainnet uses real SOL/USDC and live markets. The registration flow and the protocol are the same in both environments. See [Differences from production](#differences-from-production).

## Getting started

### 1. Generate keypairs

Two Ed25519 keypairs are required:

```bash
# Maker owner wallet (on-chain transactions)
solana-keygen new -o maker-owner.json

# Quote signing key (signs order_id values)
solana-keygen new -o quote-signing.json
```

`quote_signing` can be the same key as `maker_owner`. For production-like testing, use a separate key.

### 2. Request maker registration

Maker registration is admin-gated. Send these values to the Acta team:

- `maker_owner` pubkey (base58)
- `quote_signing` pubkey (base58)

An Acta admin then executes the `RegisterMaker` on-chain instruction. This instruction creates a maker PDA.

### 3. Get test tokens

You need devnet SOL for transaction fees and devnet USDC for premium and collateral.

**Acta devnet faucet:**

The venue funds a new devnet wallet with SOL, USDC-Dev and test assets. A taker wallet gets them at its first sign-in. A `maker_owner` wallet gets them when it first opens its quote session on `/maker`. You can connect (step 5) before you deposit (step 4) to get these funds. Later, the faucet tops up a wallet when a balance is low and the wallet signs in or opens a quote session again. The faucet has per-IP and daily limits.

If the faucet does not fund your wallet, use the public faucets below.

**Devnet SOL (public faucet):**

1. Open the Solana faucet: https://faucet.solana.com/
2. Select Devnet.
3. Paste your wallet address.
4. Request an airdrop.

Fund the `maker_owner` wallet. It signs and pays for every maker transaction. The `quote_signing` key signs only the auth challenge and `order_id` values, off-chain. It never signs or pays for a transaction, so it needs no SOL.

You can also use the CLI:

```bash
solana airdrop 2 --url devnet
```

**Devnet USDC (public faucet):**

1. Open the SPL Token Faucet: https://spl-token-faucet.com/?token-name=USDC-Dev
2. Connect your wallet.
3. Select USDC-Dev.
4. Mint tokens to your address.

These are devnet tokens with no real value.

If you cannot claim tokens, contact the Acta team.

### 4. Deposit premium

1. Make sure that `maker_owner` has an associated token account (ATA) for the quote mint.
2. Make sure that the maker PDA has an ATA for the quote mint.
3. Send the `MakerDeposit` on-chain instruction. It moves the quote token (devnet USDC) into the maker PDA. The `maker_owner` wallet signs this transaction.

The layout is under [On-chain maker instructions](#on-chain-maker-instructions).

### 5. Connect

Connect to these endpoints:

```
wss://devnet-api.acta.markets/maker
wss://devnet-api.acta.markets/maker/data
```

Authentication uses the same Ed25519 challenge-response as production.

## What's available on devnet

| Feature | Details |
|---------|---------|
| Markets | Created by the Acta team. Read the live list with [`GetTokenMarketsInfo`](taker-api.md#tokenmarketsinfo) or HTTP [`/api/v1/tokens`](http-api.md#get-apiv1tokens). Each market row lists the `shapes` it accepts: single options, collars and cash packages |
| Rate limits | Same as production. See [Rate limits and admission](ws-common.md#rate-limits-and-admission) |
| Caps | Test values; may differ from production |
| Indicative pricing | Supported |
| Sponsored tx signing | Supported |
| Oracle | Backend reads its configured Pyth/Hermes feeds; settlement publication writes Acta oracle accounts. Oracle readiness is checked independently of Solana cluster selection |
| HTTP API | Public read endpoints available under `/api/v1` (`/venue`, `/tokens`, `/markets`, `/prices`, `/earn-summary`, `/makers`, `/vaults`, `/depositors`, `/seasons`, `/stats`; see [HTTP API](http-api.md)); participant RFQs/orders require an authenticated session |

## Differences from production

| Aspect | Devnet | Production |
|--------|--------|------------|
| Token mints | Devnet test mints (contact team) | Mainnet SPL tokens |
| Oracle feeds | Backend-configured feed IDs and oracle mapping | Backend-configured feed IDs and oracle mapping |
| Settlement | Same logic, test tokens | Real assets |
| Markets | Created on request | Dynamic |
| SOL | Free via airdrop | Real SOL required |

> The devnet program build differs from production in two vault paths: vault swaps go through a
> mock router instead of Jupiter, and vault Pyth checks allow older and less aligned prices. See
> [Vault operator guide: devnet differences](../quickstart/vault-operator-guide.md#devnet-differences).
> Everything else differs only externally: mints, oracles, and environment config.

Browsers obtain current reference prices from the selected backend through [`GetTokenMarketsInfo`](taker-api.md#tokenmarketsinfo). They do not need Pyth credentials. Solana devnet selection does not itself choose a different Hermes endpoint or guarantee feed freshness.

## Program addresses

| Address | Value |
|---------|-------|
| Program ID | `33Ezs5eoa16QyPW8wifnyz2nCyMEcq2crqkVBNjnTE8U` (the same on devnet and mainnet) |

### PDA derivation

| PDA | Seeds |
|-----|-------|
| Maker account | `["maker", maker_owner_pubkey]` |
| Position | `["position", order_id]` |

`GET /api/v1/venue` returns `program_id`, which is authoritative. PDA derivation follows on-chain program logic. See the [Maker API reference](maker-api.md) and [Maker quickstart](../quickstart/maker-quickstart.md).

## On-chain maker instructions

The instruction data starts with a one-byte discriminant. Integers are little-endian. The full IDL ships in `@acta-markets/ts-sdk` as `ACTA_IDL`.

Install `@acta-markets/ts-sdk@0.12.0` and import the IDL from the package root:

```typescript
import { ACTA_IDL } from "@acta-markets/ts-sdk";
```

The package also contains the JSON file at `node_modules/@acta-markets/ts-sdk/dist/idl/acta_contract.json`. Raw clients can read that file without using the TypeScript builders.

Builders: `buildMakerDepositIx` and `buildDepositFundsToPositionIx` from `@acta-markets/ts-sdk/chain`, or `ChainClient::maker_deposit`, `ChainClient::fund_position` and `ChainClient::withdraw_position_funds` (`chain::build_withdraw_position_funds_ixs`, `acta-maker-sdk` 0.15.0) in the Rust SDK (`chain-rpc` feature). For a position holder, `flows.buildDepositFundsIxs`, `flows.buildDepositFundsBatchIxs` and `flows.buildWithdrawFundsIxs` from `@acta-markets/ts-sdk/chain` also create the token accounts and wrap native SOL.

### `MakerDeposit`

Moves quote tokens from the owner's wallet to the maker PDA's custody account. Fills debit this balance.

Data, 9 bytes: discriminant `4`, then `amount` as `u64`. `amount` must not be `0`.

| # | Account | Writable | Signer | Rule |
|---|---|---|---|---|
| 0 | `maker_owner` | no | yes | The registered owner |
| 1 | `maker_pda` | no | no | `["maker", maker_owner]` |
| 2 | `maker_owner_premium_ata` | yes | no | Source token account owned by `maker_owner` |
| 3 | `maker_custody_ata` | yes | no | The maker PDA's ATA for the same mint. It must already exist |
| 4 | `token_program` | no | no | The mint's token program |

### `DepositFundsToPosition`

Funds the settlement leg of an `open` covered call or cash-secured put, or tops up an `open` collar; the position becomes `funded`. Cash packages and vault-held positions are rejected. The signer is the position `holder`: the maker owner of a sold position, or the buyer of a bought one. The buyer of a single option deposits strictly before `expiry_ts`; a maker has no deadline while the position is `open`. A collar holder can top up until the market is finalized.

Data, 1 byte: discriminant `9`. There are no arguments: the program computes the amount. A covered call takes `scaled_quote_amount(strike, quantity)` of the quote mint, a cash-secured put takes `quantity` of the underlying mint, and a collar takes its top-up, `scaled_quote_amount(K2 - K1, quantity)`, of the quote mint.

| # | Account | Writable | Signer | Rule |
|---|---|---|---|---|
| 0 | `holder` | no | yes | The position's holder |
| 1 | `holder_maker_pda` | no | no | `["maker", holder]` for a sold position; not read for a bought one (the SDK passes the System Program) |
| 2 | `position_pda` | yes | no | `["position", order_id]` |
| 3 | `market_pda` | no | no | The position's market |
| 4 | `holder_funding_ata` | yes | no | Source token account owned by `holder`, for the settlement mint |
| 5 | `pos_settlement_ata` | yes | no | The position PDA's ATA for the settlement mint. It must already exist |
| 6 | `settlement_token_program` | no | no | The settlement mint's token program |

The program emits `TakerBuyFunded` for a bought position and `DepositFundsToPosition` for a sold one.

### `WithdrawFundsFromPosition`

Returns the deposit of a `funded` covered call, cash-secured put or collar to its holder strictly before `expiry_ts`; the position is `open` again and can be funded again. Vault-held positions are rejected.

Data, 1 byte: discriminant `81`. The accounts are those of `DepositFundsToPosition`; `holder_funding_ata` receives the deposit. The program emits `PositionUnfunded` with `holder`, `market_pda`, `position_pda`, `amount` and `is_taker_buy`.

Program events are written to the transaction log, which the runtime cuts at 10 KB. Put only these instructions and their token-account setup in a funding transaction; `flows.buildDepositFundsBatchIxs` fills each transaction up to its size limit (nine deposits on one market, fewer across markets).

## Support

Contact the Acta team for:

- Devnet access and maker registration
- Test token mints and faucet
- Market creation requests
- Integration support
