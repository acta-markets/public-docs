# Acta Web Client SDK (TypeScript)

The TS SDK wraps the taker WebSocket protocol. It covers auth, market and position queries, RFQs for packages of option legs, and sponsored transactions.

Wire messages, errors and enums are in [`../reference/taker-api.md`](../reference/taker-api.md). SDK event callbacks mirror wire message names in lowerCamelCase. TypeScript types define the payloads.

## Installation

```bash
npm install @acta-markets/ts-sdk
```

This guide covers version 0.13.1. It speaks WS protocol `1.0.0`. It targets the program deployed to devnet on 2026-12-13. Mainnet runs the earlier program until it is upgraded; use 0.12.0 there. Both networks use the same program ID. `GET /api/v1/venue` returns the authoritative `program_id`. Refer to opcodes and errors by name, not by number. Use the generated constants exported from `@acta-markets/ts-sdk`: `*_DISCRIMINATOR` for opcodes, `ACTA_CONTRACT_ERROR__*` for errors. The package README and changelog cover the vault builders.

The wire is closed. The client does not dispatch a frame that lacks a required field or carries an unknown enum value. A message whose type the SDK does not know is reported on the `unknownMessage` event. A value that may be absent is a nullable field. Wire addresses are validated when a frame is decoded. `server_now_at_ms` and `sent_at_ms` use milliseconds, and `expires_at` uses Unix seconds.

Taker-only apps should import **`@acta-markets/ts-sdk/ws`**: client, auth, RFQ and sponsored-tx signing, without instruction builders or IDL. The SDK is built on `@solana/kit`; you do not need `@solana/web3.js`. Spread economics helpers and account reads are in `@acta-markets/ts-sdk/chain`, and public reads such as the venue are in `@acta-markets/ts-sdk/http`.

---

## Quick start

### 1. Auth provider

`wallet` is a connected wallet adapter that exposes its current `publicKey` and `signMessage`. `walletPublicKeyBase58` is the account used for this client's authentication. Recreate the client when that account changes.

```typescript
import { WalletAuthProvider } from "@acta-markets/ts-sdk/ws";

const authProvider = new WalletAuthProvider({
  publicKeyBase58: walletPublicKeyBase58,
  signMessage: async (msg: Uint8Array) => await wallet.signMessage(msg), // 64-byte ed25519
});
```

Other providers: `KeypairAuthProvider` (Node, CI, bots; import from `@acta-markets/ts-sdk/ws/keypair`) and `CustomAuthProvider` (remote signer).

**Frontend wallets (Phantom, Privy).** WS auth requires `signMessage` (ed25519 over the UTF-8 challenge). For sponsored-tx signing, `verifyAndSignTakerFill(...)` checks the served transaction against the accepted quote. Then it signs with `signMessage` (no `@solana/web3.js`). It can also sign with the `signTransaction` of the wallet, which shows the transaction preview of the wallet (step 8). If a wallet does not expose `signMessage`, use `CustomAuthProvider` with a backend signer. `ActaWsClient` validates the challenge format before it calls any auth provider. Raw clients can call `validateAuthChallenge` before signing.

### 2. Connect

`onDisconnect`, `shapes`, `clientName` and `clientVersion` are required. The client sends them in `Hello` together with protocol version `1.0.0`.

```typescript
import { ActaWsClient, SHAPES_ALL } from "@acta-markets/ts-sdk/ws";

// Devnet; for mainnet use "wss://beta-api.acta.markets"
const wssEndpoint = "wss://devnet-api.acta.markets";
const ws = new ActaWsClient({
  url: wssEndpoint,
  role: "taker",
  onDisconnect: "keep_quotes",
  shapes: SHAPES_ALL,
  clientName: "my-app",
  clientVersion: "0.1.0",
});

// Register handlers and load the saved session before connecting (next step).

ws.on("connected", () => console.log("Connected"));
ws.on("error", (e) => console.error("Error:", e));
```

- `onDisconnect` is `"cancel_quotes"` or `"keep_quotes"`.
- `shapes` is `{ physical_single, collar, cash }`. `cash` is `{ type: "none" }` or `{ type: "legs", min_legs, max_legs, max_ratio }`: cash packages of `min_legs` to `max_legs` legs with every `|ratio|` at most `max_ratio` (`1 <= min_legs <= max_legs <= 4`, `1 <= max_ratio <= 4`). `SHAPES_ALL` takes everything, `SHAPES_PHYSICAL` single options only. The SDK sends it in every `Subscribe`. The server uses it for maker and vault sessions and does not use it to filter what a taker receives.
- The client appends `/taker` to the base URL from `role`.

Alternative: `ws.connectAnonymous()` and later `await ws.authenticate(authProvider)`.

### 3. Authenticate with session resume

```typescript
const sessionKey = `acta_session:${wssEndpoint}:${walletPublicKeyBase58}`;
const expiryKey = `${sessionKey}:expires_at`;

ws.on("authenticated", (sessionId, expiresAt, makerPda) => {
  // makerPda is null for a taker.
  localStorage.setItem(sessionKey, sessionId);
  localStorage.setItem(expiryKey, String(expiresAt));
});

const savedSessionId = localStorage.getItem(sessionKey);
const savedExpiresAt = Number(localStorage.getItem(expiryKey) || "0");

const sessionId = savedSessionId && Date.now() / 1000 < savedExpiresAt
  ? savedSessionId
  : undefined;

ws.connectAndAuthenticate(authProvider, { sessionId });
```

Register application handlers before calling `connectAndAuthenticate`. It tries the supplied session, then the auth provider on `session_expired`. Do not also send `ResumeAuth` or start another authentication from `connected`. `connected` means the socket is open and `Welcome` has arrived. `authenticated` means authentication and the server's connection handoff are complete.

Persist credentials per wallet and environment. Resume succeeds without a wallet popup. Fresh authentication does not restore ownership of an older credential's pending signature. See [Delivery and recovery](../reference/taker-api.md#delivery-and-recovery).

`expiresAt` is a number in Unix seconds. A saved credential with a missing or expired deadline should use fresh authentication. The deadline limits starting another resume. It does not end an already authenticated connection.

### 4. Subscribe and track positions

`subscribe(channels, mints)` takes a required mint filter. `ALL_MINTS` selects every mint.

```typescript
import { ALL_MINTS } from "@acta-markets/ts-sdk/ws";

ws.on("authenticated", () => ws.subscribe(["chain_events"], ALL_MINTS));

// A taker's own positions arrive on the session as full rows, without a subscription.
ws.on("positionUpdated", (position, updateType) => {
  // position.state.type: "open" | "funded" | "liquidated" | "settled" | "terminal_pending"
  console.log(updateType, position.pda, position.state.type, position.side.premium_atoms);
});

ws.on("chainEvent", (ev) => {
  // ev.event_type, for example "PositionSettled"
  console.log("Chain event:", ev);
});
```

The client keeps `ws.state.positions` (a `Map` keyed by position PDA). It merges `Positions` responses and `PositionUpdated` pushes. It applies a row only if its `revision` is newer than the stored revision. Thus `positionUpdated` does not fire for duplicates or old rows. `comparePositionRevision(a, b)` from `@acta-markets/ts-sdk/ws` compares two revisions `(slot, transaction_index, instruction_index)` lexicographically. Use it if you read raw `Positions` pages yourself. A change of the auth provider, or a logout, clears the cache. Each row carries `underlying_price`. This is `{ price, published_at }` with the trusted oracle price of the underlying in the quote token (`1e9`), or `null`. Use it with `side.terms` and `quantity` for the current value of a position.

A row's `side` is your side of the position: `{ terms, premium, premium_atoms, collateral }`. `state` is tagged by `type`:

- `open`.
- `funded`.
- `liquidated { settlement_price, received }`. The writer gets payment as if exercised. The holder receives nothing.
- `settled { settlement }`. `settlement` is `physical { settlement_price, is_otm, received }`, `not_exercised`, `cash` or `collar { settlement_price, zone, received }` (`zone`: `put`, `between`, `call`).
- `terminal_pending { slot, outcome }`, while the server seals a settlement that the chain already made. `outcome` is `physical { is_otm }`, `not_exercised` (an unfunded in-the-money buy), `cash`, `collar` or `liquidated`.

Subscriptions restore on reconnect.

### 5. Browse markets

```typescript
ws.on("markets", (markets) => console.log(markets));
ws.getMarkets();

// Descriptors include shapes, size_rule, decimals and oracle PDAs. Fetch before createRfq.
ws.on("marketDescriptors", (descriptors) => { /* cache these */ });
ws.getMarketDescriptors(); // tradable markets only
```

Each market and descriptor carries `shapes`. `shapes` tells what the pair allows on that market: single physical options, collars, and cash packages within `cash`. `cash` is `none`, or `min_legs..max_legs` legs and `max_ratio`. `settlement_price` is `null` until the market settles. Offer the user only packages that `shapesAdmit(market.shapes, terms)` accepts.

To list positions, pass the full filter message. `ALL_POSITIONS` selects everything:

```typescript
import { ALL_POSITIONS } from "@acta-markets/ts-sdk/ws";

ws.on("positions", (positions) => { /* PositionInfo[] */ });
ws.getPositions(ALL_POSITIONS);
// Filtered: { market_pda: { type: "only", value: marketPda }, underlying_mint: { type: "all" },
//             status: { type: "only", value: ["open"] }, min_expiry_ts: null }
```

### 6. Create RFQ

**Prerequisite:** call `getMarketDescriptors()` and wait for the `marketDescriptors` event before `createRfq`. The SDK validates `quantity` against the market's `size_rule` (`min_size <= quantity <= max_size`, `(quantity - min_size) % step === 0`). Local failures throw before send. A missing server-side rule returns `missing_size_rule_for_underlying_mint`.

`quantity` is always in underlying atoms, for every package. Convert a quote-token budget to quote atoms (`amount * 10^quote_decimals`). Then use the integer floor-and-step calculation in [Quantity and collateral by product](../reference/ws-common.md#quantity-and-collateral-by-product). Use the quote that your side locks per unit (`previewFill` below). `quoteAmountToQuantity` rounds to the nearest atom and does not apply `size_rule`. Its result is not a budget-safe RFQ quantity.

`terms` is the package that you get: a `settlement` and one to four legs `{ kind, strike, ratio }`. A positive `ratio` means that you are long the leg. Build `terms` with the constructors. Each constructor returns canonical wire `terms`. It throws on a package that the program refuses:

```typescript
import { coveredCall, buyCall, collar, putSpread, ironCondor, sell } from "@acta-markets/ts-sdk/ws";

ws.on("rfqCreated", (rfq) => console.log(rfq.rfq_id, rfq.expires_at, rfq.order_options));

ws.on("quoteReceived", (quote) => {
  // quote.terms is one of orderPackages(rfq.order_options, rfq.terms). price is signed per package unit at 1e9:
  // positive, you pay; negative, you receive. Lower is better. net_price is after the fee.
  console.log("Quote:", quote.price, quote.net_price, "from", quote.maker_owner);
});

await ws.createRfq({
  market_pda: marketPdaBase58,
  terms: coveredCall(136_000_000_000n), // write a call: { settlement: "physical", legs: [call 136 -1] }
  quantity: "1000000000", // 1 SOL in lamports; must satisfy size_rule
  timeout_seconds: 30,
  request_id: crypto.randomUUID(), // required; also the idempotency key
});
```

Other packages:

```typescript
buyCall(150_000_000_000n)                                  // buy a call
collar(130_000_000_000n, 160_000_000_000n)                 // protect underlying you hold
sell(collar(130_000_000_000n, 160_000_000_000n))           // reverse collar, holding quote
sell(putSpread(130_000_000_000n, 140_000_000_000n))        // sell a put spread for credit
sell(ironCondor(120_000_000_000n, 130_000_000_000n, 160_000_000_000n, 170_000_000_000n)) // short condor
```

Every leg strike must be a multiple of the underlying's `strike_tick` (`1e9`-scaled; read it from `TokenInfo.role`).

`createRfq` takes the `RfqRequest` message and resolves with the `RfqCreated` message. Its `rfq_id` is the id of the RFQ on the server. `request_id` only matches the reply to the request. `createRfq` rejects with `ActaWsRequestError` on a `Reply` `error`, a timeout or a disconnect. If you send the same `request_id` again, the server creates nothing new. It returns the same `RfqCreated`. If the RFQ already ended, `RfqUpdate` `closed` follows. `createRfqOnce` owns the id. If a reply is lost, it sends the request again while the RFQ can still be open. The RFQ TTL is your `timeout_seconds`. It must be within the venue range `min_rfq_timeout_seconds` .. `max_rfq_timeout_seconds` from `GET /api/v1/venue`.

For a single physical option, `order_options` is `{ type: "ladder", strikes }`. This is a strike ladder of the same kind and side. Its first strike is your strike. For every other package, it is `{ type: "exact" }`. `orderPackages(rfq.order_options, rfq.terms)` expands it into the packages that makers can quote.

### Describing a package

`describe(terms, premium)` names a package from the side that holds `terms`. It draws its P&L per unit at a fixing, premium included. `premium` is positive when paid, and negative when received. `previewFill` gives the premium split of the program and the lock of your side for a fill. It uses the rounding of the contract, and needs no server call:

```typescript
import { describe, previewFill, sell, putSpread } from "@acta-markets/ts-sdk/ws";

const terms = sell(putSpread(130_000_000_000n, 140_000_000_000n));
const view = describe(terms, -1_200_000_000n); // received 1.2 per unit
// view.name, view.maxProfit, view.maxLoss, view.breakevens, view.chart, view.pnl(S)

// Fees belong to the quote token (`getTokens()` or `/api/v1/tokens`).
const fees = quoteToken.protocol_fees;
if (fees.type !== "quote") throw new Error("quote token has no fee config");

const preview = previewFill({
  terms,
  price: quote.price,              // signed string from the quote
  quantity: 5_000_000_000n,
  fees,
  underlyingDecimals: 9,
  quoteDecimals: 6,
});
// preview.premium { grossAtoms, feeAtoms, netAtoms }, preview.collateral { asset, atoms }
```

A single option pays `min(premium_fee, volume_fee)`. A cash package or collar pays the volume fee. A cash package goes Open -> Settled. At expiry, the payoff moves between the locks of the two sides. The settled row tells what your side `received`.

### Buying options

Someone writes a package that you hold, for example `buyCall(...)` or the call side of `collar(...)` for a quote holder. A maker writes it from its Maker PDA custody. A vault writes it from its collateral leg. Only makers with enough custody receive the RFQ. If no maker can receive it, the RFQ closes at once with `reason: "no_eligible_makers"`.

```typescript
await ws.createRfq({
  market_pda: marketPdaBase58,
  terms: buyCall(150_000_000_000n),
  quantity: "1000000000",
  timeout_seconds: 30,
  request_id: crypto.randomUUID(),
});
```

Accept and sign as for a sell: `verifyAndSignTakerFill` derives your side from the terms and the signed price and refuses a fill whose terms or amounts differ. You pay the gross premium in the quote mint and become the position `holder`; the maker is the `writer`.

To exercise a bought single option, deposit the settlement amount strictly before `expiry_ts`. The amount is quote for a call, and underlying for a put. You sign and pay for this transaction yourself:

```typescript
import { fetchMarket, fetchPosition } from "@acta-markets/ts-sdk";
import { flows } from "@acta-markets/ts-sdk/chain";

const { ixs } = await flows.buildDepositFundsIxs({
  programId,
  payer: buyer.address,
  owner: buyer,
  position: (await fetchPosition(rpc, positionPda)).data,
  market: (await fetchMarket(rpc, marketPda)).data,
});
```

Until `expiry_ts`, you can take the deposit back with `flows.buildWithdrawFundsIxs` (same arguments). The position is then open again, and you can fund it again. Native SOL comes back wrapped.

To fund several bought positions of one wallet, use `flows.buildDepositFundsBatchIxs({ programId, payer, owner, items: [{ position, market }] })`. It returns `transactions` and `deposits`. Each item of `transactions` is a set of instructions for one transaction: up to nine deposits, fewer across markets. `deposits` holds each `positionPda` and `amount`. Sign the transactions together with `signAllTransactions`. Each transaction lands on its own.

Without a deposit, all collateral returns to the writer at expiry, also in the money. The position settles as `not_exercised`. A cash package needs no deposit and settles in cash. The call side of a collar can add the difference to `K2` with the same deposit flow, at any time before settlement. Then it takes the underlying, not its value. The chain can settle a position before the server seals that slot. In that period, the state is `terminal_pending { slot, outcome }`. Show it, but do not count it.

### 7. Cancel RFQ

```typescript
await ws.cancelRfq(rfqId); // resolves on Reply accepted, rejects on Reply error
// Listen for rfqUpdate with state.type "closed" and reason "taker_cancelled"
```

### 8. Accept quote and sign

`verifyAndSignTakerFill` builds the fill again from the accepted quote and the terms of the RFQ. It calls the wallet only if the served transaction matches. It checks:

- the configured program and chain, and the market PDA;
- the order ID recomputed from the quote, quantity and taker (it must equal `quote.order_id`);
- the maker's Ed25519 signature over that order ID right before the open instruction;
- the open instruction with the quoted terms, quantity, price, validity and nonce. A cash package or collar opens with the legs and payer that the program stores;
- the ATA creates. For a written call or your collar on wSOL, also a wrap of at most the collateral;
- the keeper as fee payer in slot 0, which is not the taker;
- no other signers or instructions, and a compute budget within `bounds`.

A mismatch throws `VaultIntentError` and nothing is signed.

Inputs the helper needs:

- `keeper`: the canonical `GlobalConfig.hotAuthority` address. Read it once from chain.
- `makerVault`: `await fetchMakerVault(rpc, quote.maker_owner)`. This is a decoded `Vault` when the maker of the quote is a vault PDA. It is `null` for an ordinary maker. A vault maker needs the account. Without it, the helper verifies the fill as a fill of an ordinary maker. On a buy from a vault, the helper checks `OpenPositionForVaultWriter` (or `OpenStructureForVaultWriter`) with holder byte `1`. Your wallet signs and pays from its quote ATA. The Ed25519 check of the vault delegate covers only the order id.
- `rfq`: a `TakerFillRfq`: `rfq_id`, `market_descriptor` (the descriptor's `market_descriptor`), `terms`, `quantity` and `order_options` from the RFQ, plus `underlying_decimals` and `quote_decimals` from the descriptor.
- `tables`: address lookup tables, `{}` for sponsored fills.

```typescript
import type { MarketDescriptorInfo, RfqCreatedMessage, TakerFillRfq } from "@acta-markets/ts-sdk/ws";

const fillRfq = (created: RfqCreatedMessage, descriptor: MarketDescriptorInfo, quantity: string): TakerFillRfq => ({
  rfq_id: created.rfq_id,
  market_descriptor: descriptor.market_descriptor,
  terms: created.terms,
  quantity,
  order_options: created.order_options,
  underlying_decimals: descriptor.underlying_decimals,
  quote_decimals: descriptor.quote_decimals,
});
```

```typescript
import { address, createSolanaRpc } from "@solana/kit";
import {
  fetchGlobalConfigByAddress,
  fetchMakerVault,
  findGlobalConfigPda,
} from "@acta-markets/ts-sdk/chain";
import { ActaWsRequestError, verifyAndSignTakerFill } from "@acta-markets/ts-sdk/ws";

const rpc = createSolanaRpc(rpcUrl);
const globalConfig = await fetchGlobalConfigByAddress(rpc, await findGlobalConfigPda());
const keeper = globalConfig.account.hotAuthority;

let connectionEpoch = 0;
ws.on("stateChange", () => { connectionEpoch++; });

// acceptedQuote: the QuoteReceivedMessage you accepted; descriptor: the cached
// MarketDescriptorInfo of the RFQ's market; rfqCreated: the RfqCreated frame; requestedQuantity: what you passed to createRfq.
ws.on("sponsoredTxToSign", async (id, txBase64, signatureDeadline, lastValidBlockHeight) => {
  if (id !== orderIdHex || !ws.isAuthenticated()) return;
  const epoch = connectionEpoch;
  const walletMatches = () => wallet.publicKey?.toBase58() === walletPublicKeyBase58;
  const expired = () => Date.now() / 1000 >= signatureDeadline;
  if (!walletMatches() || expired()) return;
  let signedTxBase64: string;
  try {
    signedTxBase64 = await verifyAndSignTakerFill({
      txBase64,
      quote: acceptedQuote,
      rfq: fillRfq(rfqCreated, descriptor, requestedQuantity),
      keeper,
      taker: address(walletPublicKeyBase58),
      makerVault: await fetchMakerVault(rpc, acceptedQuote.maker_owner),
      tables: {},
      bounds: { maxUnitLimit: 400_000, maxUnitPriceMicroLamports: 100_000 },
      signer: wallet,
    });
  } catch (error) {
    console.error(id, error); // do not submit; cancel the RFQ or pick another quote
    return;
  }
  if (epoch !== connectionEpoch || id !== orderIdHex || !walletMatches() || expired()) return;
  // Sends the order at most once; a lost reply is resolved with GetOrderStatus, not a resend.
  const outcome = await ws.submitOrderOnce({ orderIdHex: id, txBase64: signedTxBase64 });
  if (outcome.type === "rejected") {
    // Not forwarded: act on outcome.action (fix_request, refresh, ...), or choose another quote.
  } else if (outcome.type === "reconciled" && outcome.state.type === "expired") {
    // Never executed and never can; choose another quote.
  } else if (outcome.type === "reconciled" && outcome.state.type !== "confirmed") {
    // pending or unknown: wait for its orderUpdate confirmed / failed; never sign this order again.
  }
});

try {
  await ws.acceptQuote(rfqId, makerPubkey, orderIdHex);
} catch (err) {
  if (err instanceof ActaWsRequestError) console.error(err.kind, err.error);
}
```

`acceptQuote` resolves on `Reply` `accepted`. It rejects with `ActaWsRequestError` on a `Reply` `error`, a timeout or a disconnect. `SponsoredTxToSign` can arrive before or after the receipt. `submitOrderOnce` above applies the following rules for you. A rejected `submitSignedSponsoredTx` carries `err.delivery`. `not_forwarded` means that the client did not send this attempt. If every attempt for the order returned it, you can safely retry or choose another quote. Some results mean that the attempt was possibly sent: `unknown`, a timeout or a disconnect (`delivery` `not_applicable`, `err.kind` `timeout` or `disconnected`). Then query `GetOrderStatus` before you sign or submit anything for that RFQ. `lastValidBlockHeight` is the last block height at which the blockhash of the served transaction is valid.

`verifyAndSignTakerFill` fills signature slot 1, the taker's slot. The keeper pays fees and signs slot 0, for ordinary and vault makers alike.

`orderIdHex` is the application's selected order. If the wallet, connection or selection changes during signing, discard that result. Track the sent state before submitting and use the recovery rules below when the result is uncertain.

**Browser wallets.** To show the wallet's own transaction preview and simulation, pass `signer: { signTransaction: async (wire) => (await wallet.signTransaction(VersionedTransaction.deserialize(wire))).serialize() }`. The SDK verifies the transaction before the wallet sees it. It verifies again what the wallet returns. A wallet that reorders account keys passes. A wallet that adds or changes instructions does not pass. Never call `wallet.signTransaction` on a served transaction directly. `@solana/web3.js` is needed only for that UX path. It is the wallet adapter's own dependency, not the SDK's.

### 9. Track order status

```typescript
// Older order_version values are dropped before the event; confirmed and failed end the order.
ws.on("orderUpdate", ({ order_id, order_version, state }) => {
  switch (state.type) {
    case "accepted":
    case "submitted": // state.transaction_signature
      break;
    case "confirmed": // state.position_pda
    case "failed": // state.reason, a free-form diagnostic
      break;
  }
});

ws.on("rfqUpdate", ({ rfq_id, rfq_version, state }) => {
  // Keep the highest rfq_version per RFQ; drop older updates.
  // state.type "available": the selected order did not trade; refresh quotes.
  // state.type "closed": terminal, clean up RFQ state.
  //   state.reason: "expired" | "taker_cancelled" | "filled" | "market_expired" | "no_eligible_makers" | "server_shutdown"
  //   state.winner is { type: "none" } when there is none.
});
```

### 10. Recover an interrupted order

Persist the selected `rfq_id`, maker, `order_id`, auth session and whether `SubmitSignedSponsoredTx` was sent, scoped to the wallet and backend. Keep them across reconnect and page reload, separately from the browsing cache. Do not persist signed transaction payloads for replay.

After a successful resume of the same auth session, reconcile with `GetMyActiveRfqs`. If the same order is still `pending_signature`, repeat only that exact `AcceptQuote` to get its signing payload again. Obey the original signature deadline. If it is `enqueued`, or the transaction was already sent, query `GetOrderStatus` instead of signing or submitting again.

```typescript
ws.on("orderStatus", ({ order_id, state }) => {
  switch (state.type) {
    case "confirmed":
      console.log(order_id, "opened position", state.position_pda);
      break;
    case "pending":
      console.log(order_id, "execution pending");
      break;
    case "expired":
      console.log(order_id, "never executed and never can");
      break;
    case "unknown":
      console.log(order_id, "outcome unresolved");
      break;
  }
});
```

An `orderUpdate` `failed` ends the order: it was not forwarded, or its transaction cannot land. An uncertain keeper outcome sends no `failed`, so an order that stays `accepted` or `submitted` is resolved with `GetOrderStatus`. Only `expired` and `failed` prove nonexecution; a timeout and `unknown` do not. No `failed` authorizes signing the same order again. Do not automatically replay a trading command after losing its response. When `RfqUpdate` `available` reopens an auction, refresh the available quotes. The discarded winning quote is not an automatic retry target.

### 11. One trade in one call

`ws.tradeRfq` runs steps 6 to 9 for one trade. It does these steps:

1. It creates the RFQ.
2. It picks a quote and accepts it.
3. It verifies and signs the served transaction with `verifyAndSignTakerFill`.
4. It submits the transaction once with `submitOrderOnce`.
5. It waits for the end of the order.

Every argument is required.

```typescript
import { fetchMakerVault } from "@acta-markets/ts-sdk/chain";
import { TRADE_RFQ_TIMEOUTS, cashSecuredPut } from "@acta-markets/ts-sdk/ws";

const outcome = await ws.tradeRfq({
  market, // MarketDescriptorInfo from getMarketDescriptors
  terms: cashSecuredPut(136_000_000_000n),
  quantity: "20000000",
  timeoutSeconds: 30,
  selection: { type: "best", settleMs: 1_500, acceptable: (q) => q.valid_until > Date.now() / 1000 + 10 },
  fill: { keeper, taker, bounds, signer, makerVault: (maker) => fetchMakerVault(rpc, maker), lookupTables },
  timeouts: TRADE_RFQ_TIMEOUTS, // { quoteMs: 10_000, servedMs: 35_000, confirmMs: 75_000 }
  signal: AbortSignal.timeout(120_000),
});
```

`selection` is `best` or `pick`. With `best`, the client waits `settleMs` after the first acceptable
quote, then takes the best price. With `pick`, your callback gets the live quotes on every change
and returns `take`, `wait` or `decline`. `lookupTables(txBase64)` resolves the lookup tables that
the served transaction names (`servedLookupTableKeys`).

The outcome has three kinds:

| `type` | Meaning |
|---|---|
| `filled` | `OrderUpdate` `confirmed`: `rfq_id`, `order_id`, `position_pda`, `transaction` |
| `not_traded` | Nothing executed; `reason.type` says why (`no_acceptable_quote`, `selection_failed`, `rfq_closed`, `released`, `order_failed`, `refused`, `verification_failed`, `not_signed`, `not_served`, `no_response`, `aborted`, `expired`). `order_failed` is `OrderUpdate` `failed` |
| `unknown` | The signed transaction was submitted and neither `confirmed` nor `failed` arrived (timeout, disconnect, abort) |

`transaction` is `{ type: "reported", signature }` after `OrderUpdate` `submitted` carried the
signature. Otherwise it is `{ type: "unreported" }`. If the trade stops before submit, it sends
`CancelRfq`. After a disconnect, the cancel cannot get to the server, and the RFQ expires after
`timeoutSeconds`. A throwing `acceptable` or `pick` callback ends in `selection_failed`. `tradeRfq`
throws only when the RFQ request itself is invalid or the session is not authenticated.

Never trade an `unknown` result again. Resolve it with `reconcileTrade`, which asks `GetOrderStatus`:

```typescript
if (outcome.type === "unknown") {
  const resolved = await ws.reconcileTrade(outcome);
  // confirmed -> filled; expired -> not_traded { reason: { type: "expired" } };
  // pending or unknown -> the same unknown trade; ask again later.
}
```

`tradeRfq` keeps its state in memory. A page reload deletes this state. If you must keep it, persist
the order as in step 10.

---

## Standing orders

A standing order sells covered calls or cash-secured puts from an escrow, without a session.
Each asset has a weekly round. See [Standing orders](../reference/protocol-flow.md#standing-orders).
The calls build instructions for the wallet of the owner to sign. Send them with your usual
transaction pipeline.

```ts
import { chain } from "@acta-markets/ts-sdk";

const pair = { underlyingMint, quoteMint, underlyingTokenProgram, quoteTokenProgram };
const { order, ix } = await chain.buildCreateStandingOrderIx({
  owner,
  id: 1n,
  pair,
  terms: {
    rule: { kind: "accumulate", putStrike: 80_000_000_000n },
    minAprBps: 1_500,
    lot: 100_000_000n,
    cadenceWeeks: 1,
  },
  operator: owner.address,
  deposit: { underlying: 0n, quote: 160_000_000n },
});

// A deposit or a withdrawal moves one mint.
await chain.buildOrderTransferIx({ direction: "deposit", owner, order, underlyingMint, mint: quoteMint, tokenProgram: quoteTokenProgram, amount: 80_000_000n });

// An update replaces terms, pause flag and operator together; start from the order as it is.
const view = await chain.fetchStandingOrderView(rpc, order, pair, { quote: 6, underlying: 8 });
await chain.buildUpdateStandingOrderIx({ authority: owner, order, underlyingMint, ...chain.currentUpdate(view.order), paused: true });

// Close: name the closed position of every occupied slot, in slot order.
await chain.buildCloseStandingOrderIx({ owner, order, pair, live: view.slots.map((s) => s.position), strays: [] });
```

Rules:

- **Cadence.** The order is due in the round after its creation, then every `cadenceWeeks` (1 or
  2) rounds.
- **Lock.** From the deadline of a due round until its pooled fill, or until the lock ends, the
  order is locked. During a lock:
  - a withdrawal of the mint the order sells takes only what you deposited after the deadline;
  - close is refused;
  - deposits and the other mint are free.
- **Updates.** `paused` applies at once, but you cannot pause a locked order (`OrderLocked`). If
  the order is locked or has a position that has not expired, new terms wait and apply in the
  order's next round.
- **Instant fills.** Outside a lock, the order can be filled on its own (for example, after you
  create it or deposit). Such a fill needs the asset's minimum size.
- **Exercise.** If a position is exercised, the protocol closes the order when no position is
  live. Everything goes to the owner.

`fetchStandingOrderView` returns these items:

- the terms and `paused`;
- both escrow balances;
- the occupied position slots;
- `sale`: the side, strike and whole lots that it sells if it sells now;
- `livePremium`: the net premium of its positions that are still on chain.

`chain.findStandingOrderSchedulePda(underlyingMint)` gives the asset's schedule account;
`fetchStandingOrderSchedule` reads it. Its `current` and `next` params (`next` from round
`nextFromRound`) hold the round deadline (`weekday`, 0 = Monday, and `deadlineSecs` in the UTC
day), the maximum lock (`maxLockSecs`) and the minimum instant size (`minInstantNotional`).

## Connection management

```typescript
// Devnet; for mainnet use "wss://beta-api.acta.markets"
const wssEndpoint = "wss://devnet-api.acta.markets";
const ws = new ActaWsClient({
  url: wssEndpoint,
  role: "taker",
  onDisconnect: "keep_quotes",
  shapes: SHAPES_ALL,
  clientName: "my-app",
  clientVersion: "0.1.0",
  autoReconnect: true,
  reconnectDelay: 1000,
  maxReconnectDelay: 30000,
  reconnectJitterRatio: 0.2,
  pingInterval: 30000,
  maxPendingMessages: 100,
  pendingMessagesOverflowPolicy: "drop_oldest", // "drop_oldest" | "drop_newest" | "throw"
});

ws.on("disconnected", (code, reason) => {});
// code: a server close code (4000–4007; see ws-common.md) or one of the client's own drops:
// 4900 "pong_timeout", 4901 "auth_error".
```

Close code `4006` (`unsupported_protocol_version`) means the server did not accept the `protocolVersion` the client sent. The default is `1.0.0`; leave it unset. Close code `4007` (`vault_session_invalidated`, `ServerCloseCode.VaultSessionInvalidated`) ends a Vault session whose grant changed; authenticate it again.

**Recovery on reconnect.** The SDK reconnects and resumes authentication after network drops. A skipped unknown or invalid frame triggers the same reads, at most once every 5 seconds, with `autoReconcile` on. After `authenticated`, it restores the desired subscriptions and, with the default `autoReconcile`, requests `GetMyActiveRfqs` and `GetPositions` (all positions). Authentication alone does not mean these reads have completed.

Wait for those responses before rebuilding application state, and request `GetOrderStatus` for each unresolved order. Apply the exact-order recovery rules above. Do not clear an unresolved order because it is missing from an RFQ or position response.

Transport note: during reconnect, WebSocket control frames (`Ping`, `Pong`) may arrive before the first protocol JSON message. The client ignores control frames until `Welcome` or `Error`.

---

## Error handling

```typescript
ws.on("error", (e) => {
  if (e.type === "Generic") console.error(e.data.code, e.data.message);
  else console.error(e.type);
});

ws.on("reply", ({ request_id, result }) => {
  // result: { type: "accepted" } | { type: "subscribed" | "unsubscribed", channels }
  //       | { type: "swap_quote", ... } | { type: "swap_submitted", execution_id }
  //       | { type: "error", error: ServerError, delivery: "not_applicable" | "not_forwarded" | "unknown" }
});
```

The client can drop a frame without writing it. This occurs when the frame is in the queue before `Welcome`, waits for the rate limit when the socket drops, or goes to a socket that is not open. Such a frame is never lost silently. If the frame has a request promise, the promise rejects with `ActaWsRequestError` kind `not_sent` (action `retry`, nothing got to the server). The client emits any other frame as `notSent`:

```typescript
ws.on("notSent", (message) => {
  // message.type: the ClientMessage that never left; resend it if still wanted
});
```

`CancelRfq`, `CancelQuote` and `CancelAllQuotes` skip the rate pacer of the client. They go out before messages that wait for the rate limit.

Every query has two forms. `getMarkets()`, `getPositions(args)`, `getOrderStatus(id)` and the rest return a `request_id`; match it against `msg.request_id` on the response event. The `Async` form (`getMarketsAsync()`, `getPositionsAsync(args)`, `getMyCapsAsync()`, …) returns a promise of the whole response, all pages included, and rejects with `ActaWsRequestError`.

Error codes and `failed` order reasons: [taker-api.md](../reference/taker-api.md#errors). Common cases: [faq.md](../reference/faq.md).

---

## Other features

- **Invite gating (closed mainnet).** If `requireInvite` fires, redeem before trading via `redeemInvite(rawCode)`. Claim your own code with `claimReferralCode` and inspect stats with `getMyReferralInfo`. Errors: [taker-api.md](../reference/taker-api.md#invite-error-types).
- **Token caps.** `getTokenCaps(includeMarkets)` -> `tokenCaps` event. The flag is required and the server ignores it. The response carries `tokens`, `markets`, `quotes` and `quote_liabilities`, all always present. Schema: [taker-api.md](../reference/taker-api.md#token-caps) and [caps.md](../reference/caps.md).
- **Earn summary.** `getEarnSummary()` -> `earnSummary` event. APR range (`apr` is `{ min, max }` or `null`) and capacity per asset for landing pages.
- **Market price snapshot.** `getTokenMarketsInfo(underlyingMint)` -> `tokenMarketsInfo` returns backend `reference_price`, size rules, decimals and indicative premiums together. See [TokenMarketsInfo](../reference/taker-api.md#tokenmarketsinfo). Correlate the response with the returned request ID and the mint you requested; the response does not echo the mint. Refresh while the view is active; the Acta web app uses 30 seconds.
- **Indicative prices.** `getIndicativePrices({ market_pda, kind, side })` -> `indicativePrices` event. Single physical options only, `kind` `call` or `put`, for each taker `side`. The `price` of each strike is the median maker price (a price, or `null`). For `sell`, it is net of the protocol fee. For `buy`, it is the gross price paid. These are UI reference prices and do not bind anyone. The server refreshes them approximately every 30s.
- **Expiries.** `getExpiries({ underlying_mint, quote_mint })` takes `{ type: "all" }` or `{ type: "only", value }` for each filter.
- **APR inputs.** Use spot and indicative premium from the same `TokenMarketsInfo` response. Suppress the preview when the price is unavailable or the indicative `freshness` is not `fresh`. Clear cached metadata after a failed refresh or disconnect. Pyth credentials belong on the backend, not in browser code.
- **APR and APY helper.** `computeApyFromScaledPrices({ underlyingAmount, grossPremiumPerUnit1e9, spotPrice1e9, secondsToExpiry })` from `@acta-markets/ts-sdk/ws` returns `{ premiumNotional, collateralNotional, termYield, apr, apy }`. `spotPrice1e9` is required. For calls and puts, the helper values collateral at spot. `computeApyFromAmounts({ underlyingAmount, premiumPerUnderlying, spotPrice, secondsToExpiry })` takes human units. For the market preview, pass the `sell` side `best_price` as `grossPremiumPerUnit1e9`. The backend already removed the protocol fee from it. Do not subtract the fee a second time.
- **Fill premium.** `totalPremiumQuoteAtoms(price, quantity, underlyingDecimals, quoteDecimals)` returns the gross premium in quote atoms as a `bigint`, rounded as the contract rounds it. What you paid (fee included) or received is `premium_atoms` on the position row.
- **Nonces.** `generateNonce()` from `@acta-markets/ts-sdk/ws` returns a fresh `bigint` nonce for signed orders.
- **Program events.** `decodeActaEventsFromLogsScoped(logs, programId)` from `@acta-markets/ts-sdk` decodes only events emitted by that program.
- **Instruction builders.** Builders in `@acta-markets/ts-sdk/chain` that resolve a mint's token program need `tokenProgram` or `rpc`. With neither they throw.
- **Vault catalog.** An authenticated session subscribed to `vaults` receives two events. It receives `vaultCatalogChanged` (`{ vault_pda }`) when a vault is created, re-delegated or closed. It receives `vaultProjectionAdvanced` when the state of a vault changes. The server does not send either event again. On these events, and after every `authenticated`, list vaults again with `GET /api/v1/vaults` (or reload `/api/v1/vaults/{pda}`).

---

## Production notes

- Sponsored transactions are v0 `VersionedTransaction`s. The `signTransaction` signer requires versioned transaction support and can show the wallet's preview. A `signMessage` signer signs raw message bytes and does not guarantee a transaction preview.
- If the wallet cannot sign arbitrary bytes, WS auth does not work directly. Use a server-side signer through `CustomAuthProvider`.
- Cache `keeper` and the market descriptors. Re-read descriptors on `referenceChanged`.

---

## Support

- **Devnet:** `wss://devnet-api.acta.markets`
- **Mainnet:** `wss://beta-api.acta.markets`
- **Questions:** contact the Acta team
