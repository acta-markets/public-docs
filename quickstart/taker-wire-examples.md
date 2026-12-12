# Acta Taker Wire Examples

Payloads illustrate wire shapes. Replace abbreviated IDs, addresses, signatures and past timestamps with real values. Request, session and RFQ IDs must be UUIDs, and order IDs must decode to 32 bytes. These examples are not transactions to send unchanged. The 5 SOL size may exceed a deployment's `max_size`; read `size_rule` first.

Concrete JSON for a full taker session and the common branch scenarios. Message shapes and field semantics are in [`../reference/taker-api.md`](../reference/taker-api.md). The narrative walkthrough is in [`taker-quickstart.md`](taker-quickstart.md).

Pubkeys and mints are base58. `order_id` is 64 hex characters, with an optional `0x`. Amounts are `u64` [decimal strings](../reference/ws-common.md#numbers). Prices and strikes are `1e9`-scaled. `quantity` is in underlying atoms. Premiums and collateral are quote atoms. Timestamps are Unix seconds unless the field name ends in `_ms`. Placeholders such as `MarketPdaBase58` stand in for real base58 values.

Every frame carries all its fields. A value that may be absent is a nullable field, and state-dependent shapes are tagged unions.

## Complete Session (happy path, covered call)

### 1) Hello (client -> server)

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

Any `protocol_version` other than `1.0.0` gets an `Error` with `unsupported_protocol_version`, then close code `4006`.

### 2) Welcome (server -> client)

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

### 3) StartAuth, AuthRequest, AuthChallenge, AuthSuccess

Taker auth is lazy; you may defer it until the first authenticated action. Start the fresh-sign flow with your wallet pubkey:

```json
{ "type": "StartAuth", "data": { "pubkey": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84" } }
```

The server replies with a challenge. The taker challenge includes a `Wallet:` line (the maker challenge does not):

```json
{
  "type": "AuthRequest",
  "data": {
    "challenge": "Acta RFQ Authentication\n\nSign this message to authenticate your wallet.\n\nWallet: 5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84\nNonce: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\nIssued At: 2024-03-09T12:00:00Z\n"
  }
}
```

Validate the complete [canonical challenge](../reference/ws-common.md#what-to-sign), including the expected wallet, before signing. Sign its original UTF-8 bytes, base58-encode the 64-byte signature and echo it back:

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

The signature is verified directly against `pubkey`. On success:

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

For takers `expires_at` is a number and `role` is `{ "type": "taker" }`. Persist `session_id` and `expires_at` for `ResumeAuth`.

### 4) Snapshot (server -> client)

Sent automatically after `AuthSuccess`. `markets` lists the active markets in the `MarketInfo` shape. `shapes` lists what the pair allows on the market: `physical_single`, `collar`, and cash packages of `cash.min_legs` to `cash.max_legs` legs. In a cash package, every `|ratio|` is at most `cash.max_ratio`. For no cash packages, `cash` is `none`. `settlement` is `{ "type": "pending" }` until the market settles, then `{ "type": "fixed", "price" }`. Fetch full descriptors (step 5) before creating an RFQ.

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

### 5) GetMarketDescriptors, MarketDescriptors

Full descriptors carry `size_rule`, decimals and oracle PDAs, which you need to validate `quantity` and render prices. Call this before `RfqRequest`.

```json
{
  "type": "GetMarketDescriptors",
  "data": {
    "request_id": "2c7e4a91-5d3b-4f60-9a8e-1b4c6d2f7e05",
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
  "type": "MarketDescriptors",
  "data": {
    "request_id": "2c7e4a91-5d3b-4f60-9a8e-1b4c6d2f7e05",
    "markets": [
      {
        "shapes": {
          "physical_single": true,
          "collar": false,
          "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
        },
        "market_descriptor": {
          "program_id": "33Ezs5eoa16QyPW8wifnyz2nCyMEcq2crqkVBNjnTE8U",
          "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
          "underlying_mint": "So11111111111111111111111111111111111111112",
          "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
          "expiry_ts": 1710600000
        },
        "underlying_oracle_pda": "7m2mo7rVtdYwu6VnX4UMiu24we992YxKdLof75R5i7ny",
        "quote_oracle_pda": "BEKw2p8eGFfNSV7KBVCPsxdrcqgT4FrVdtHRbL3PU4z6",
        "underlying_decimals": 9,
        "quote_decimals": 6,
        "size_rule": {
          "min_size": "1000000000",
          "max_size": "100000000000",
          "step": "1000000000"
        },
        "underlying_symbol": "SOL",
        "quote_symbol": "USDC"
      }
    ],
    "next_cursor": null
  }
}
```

`program_id` is the same on devnet and mainnet. `GET /api/v1/venue` returns the authoritative `program_id`.

### 6) Subscribe, Reply

Every field is required. `underlying_mints` and `quote_mints` are `{ "type": "all" }` or `{ "type": "only", "mints": [...] }`. `shapes` is required; the server does not use it to filter what a taker receives. A taker tracks position outcomes through `PositionUpdated`, which arrives on the session without a subscription. Subscribe to `chain_events` for chain-level settlement events, and optionally to `trades`, `stats` and `markets`. `rfqs` is a maker channel: a taker's own RFQ, quote and order events arrive on the session.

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

```json
{
  "type": "Reply",
  "data": {
    "request_id": "4e9a2b17-8c6d-4f31-a5e0-7d3b1c9f2a64",
    "result": { "type": "subscribed", "channels": ["chain_events", "trades"] }
  }
}
```

### 7) RfqRequest, Reply, RfqCreated

`terms` is the package you get: here you write a covered call, `call 136 -1` physical; `+1` would buy it. `quantity` is underlying atoms for every package. Here: 5 SOL.

```json
{
  "type": "RfqRequest",
  "data": {
    "request_id": "7a4c4b3e-2f1d-4c55-9a51-4f0d0e2b6a42",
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
    "timeout_seconds": 30
  }
}
```

```json
{ "type": "Reply", "data": { "request_id": "7a4c4b3e-2f1d-4c55-9a51-4f0d0e2b6a42", "result": { "type": "accepted" } } }
```

```json
{
  "type": "RfqCreated",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 1,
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
    "request_id": "7a4c4b3e-2f1d-4c55-9a51-4f0d0e2b6a42",
    "expires_at": 1710000030,
    "created_at": 1710000000,
    "order_options": {
      "type": "ladder",
      "strikes": [
        "136000000000"
      ]
    }
  }
}
```

`Reply` `accepted` comes first, then `RfqCreated`. `rfq_id` is the id of the RFQ on the server. `request_id` only matches the reply to the request. If you send the same `request_id` again, you get the same `RfqCreated`. If the RFQ already ended, `RfqUpdate` `closed` follows. `order_options` is what makers can quote. For a single physical option it is `{ "type": "ladder", "strikes" }`. This is a strike ladder of the same kind and side. Its first strike is the requested strike. Here it holds one strike.

### 8) QuoteReceived (streamed, 0..N)

Each quote is firm and hash-bound through `order_id`. `net_price` is a display estimate of what you receive per unit after the protocol fee. Two makers respond:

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
    "valid_until": 1710000330,
    "nonce": "42",
    "order_id": "1111111111111111111111111111111111111111111111111111111111111111",
    "net_price": "-49750000"
  }
}
```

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
    "maker_owner": "AoDXzkRcHufMfAApMTghyRq3GPsLpYFVBSCdwKVTXsZf",
    "price": "-51000000",
    "valid_until": 1710000335,
    "nonce": "7",
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222",
    "net_price": "-50745000"
  }
}
```

You pick the winner by `order_id` (here maker B: `-51000000` is the lowest price, so you receive the most). Show `net_price`; use `price` and `order_id` for the accept.

### 9) AcceptQuote, Reply, SponsoredTxToSign

```json
{
  "type": "AcceptQuote",
  "data": {
    "request_id": "0c9e1d52-6c0b-4f7e-b1a9-7d8f3c2e5a10",
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "maker_owner": "AoDXzkRcHufMfAApMTghyRq3GPsLpYFVBSCdwKVTXsZf",
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222"
  }
}
```

```json
{ "type": "Reply", "data": { "request_id": "0c9e1d52-6c0b-4f7e-b1a9-7d8f3c2e5a10", "result": { "type": "accepted" } } }
```

```json
{
  "type": "SponsoredTxToSign",
  "data": {
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222",
    "tx_base64": "AQABAg... (base64 v0 VersionedTransaction) ...",
    "last_valid_block_height": 312456789,
    "signature_deadline_at": 1710000030
  }
}
```

The receipt and the lifecycle push (`SponsoredTxToSign` here, `OrderUpdate` `accepted` in step 10) can arrive in either order. Verify the transaction against the accepted quote, sign it and return it before `signature_deadline_at`. The keeper is the fee payer in signature slot 0. The taker fills signature slot 1. See [Sponsored transaction: raw signing](taker-quickstart.md#sponsored-transaction-raw-signing) for the byte-level layout.

### 10) SubmitSignedSponsoredTx, Reply, OrderUpdate

```json
{
  "type": "SubmitSignedSponsoredTx",
  "data": {
    "request_id": "5f2b8a61-3d4e-4b7c-8e9f-1a2b3c4d5e6f",
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222",
    "tx_base64": "AQABAg... (same tx, taker slot now filled) ..."
  }
}
```

```json
{ "type": "Reply", "data": { "request_id": "5f2b8a61-3d4e-4b7c-8e9f-1a2b3c4d5e6f", "result": { "type": "accepted" } } }
```

Then one `OrderUpdate` per step of the order, ranked by `order_version`:

```json
{ "type": "OrderUpdate", "data": { "order_id": "2222222222222222222222222222222222222222222222222222222222222222", "order_version": 1, "state": { "type": "accepted" } } }
```

```json
{
  "type": "OrderUpdate",
  "data": {
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222",
    "order_version": 2,
    "state": { "type": "submitted", "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S" }
  }
}
```

```json
{
  "type": "OrderUpdate",
  "data": {
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222",
    "order_version": 4,
    "state": { "type": "confirmed", "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP" }
  }
}
```

`transaction_signature` arrives on `submitted` and is not repeated on `confirmed`.

### 11) RfqUpdate closed (server -> client)

Terminal RFQ event; it follows `OrderUpdate` `confirmed` on a fill. Drop per-RFQ state here. `winner` is always present and `null` when there is none.

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 2,
    "state": {
      "type": "closed",
      "reason": "filled",
      "winner": {
        "maker_owner": "AoDXzkRcHufMfAApMTghyRq3GPsLpYFVBSCdwKVTXsZf",
        "price": "51000000",
        "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S"
      },
      "at": 1710000012
    }
  }
}
```

### 12) PositionUpdated (server -> client)

After the position is projected, the session receives the full row. No subscription is needed. Apply a row only if its `revision` is newer than the stored one for that `pda`. `side.premium_atoms` is what you received in quote atoms (negative) after the protocol fee: `5 * 0.051 USDC = 255000`, minus a 0.5% fee, gives `253725`.

```json
{
  "type": "PositionUpdated",
  "data": {
    "position": {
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
          "settlement": "physical",
          "legs": [{"kind": "call", "strike": "136000000000", "ratio": -1}]
        },
        "premium": "-51000000",
        "premium_atoms": "-253725",
        "collateral": { "type": "underlying", "atoms": "5000000000" }
      },
      "state": { "type": "open" },
      "quantity": "5000000000",
      "created_at": 1710000012,
      "expiry_ts": 1710600000,
      "underlying_price": { "price": "151000000000", "published_at": 1710000010 }
    },
    "update_type": "created"
  }
}
```

---

## Cash package session

A put spread on a market whose `shapes` allow two-leg cash packages. The strikes are multiples of the underlying's `strike_tick`. The taker sells the 130/140 put spread on 5 SOL, `put 130 +1, put 140 -1`. Its worst case is 10 per unit. Thus it locks 50 USDC.

### RfqRequest

```json
{
  "type": "RfqRequest",
  "data": {
    "request_id": "a1b2c3d4-0001-4a5b-8c6d-7e8f90a1b2c3",
    "market_pda": "eg6NM4W7K9YrVpaEbSozA3tkLzrXAkcCf5XUjXGn7BJ",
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

### RfqCreated

`order_options` is `{ "type": "exact" }`: makers quote exactly the requested pair.

```json
{
  "type": "RfqCreated",
  "data": {
    "rfq_id": "b2c3d4e5-0002-4b6c-9d7e-8f90a1b2c3d4",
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
    "request_id": "a1b2c3d4-0001-4a5b-8c6d-7e8f90a1b2c3",
    "expires_at": 1710000030,
    "created_at": 1710000000,
    "order_options": { "type": "exact" }
  }
}
```

### QuoteReceived

The price `-1.2` is negative. The taker receives 1.2 per unit. The maker pays and holds the spread on chain. A cash package pays the volume fee: 10 bps on the 10-per-unit notional. Thus `net_price` is `-1.19`.

```json
{
  "type": "QuoteReceived",
  "data": {
    "rfq_id": "b2c3d4e5-0002-4b6c-9d7e-8f90a1b2c3d4",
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
    "valid_until": 1710000330,
    "nonce": "11",
    "order_id": "3333333333333333333333333333333333333333333333333333333333333333",
    "net_price": "-1190000000"
  }
}
```

Gross premium is `6000000` quote atoms. The volume fee of 10 bps on the `50000000` notional is `50000`, so you receive `5950000`. Read the fee bps from the quote token's `protocol_fees` in `GET /api/v1/tokens`. Accept, sign and submit as in steps 9 and 10.

### Settled position

At settlement price `133` the intrinsic value is `7`. The maker receives `35000000` and the taker the remaining `15000000` of the `50000000` collateral.

```json
{
  "type": "PositionUpdated",
  "data": {
    "position": {
      "revision": { "slot": 312999000, "transaction_index": 3, "instruction_index": 1 },
      "pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP",
      "market_pda": "eg6NM4W7K9YrVpaEbSozA3tkLzrXAkcCf5XUjXGn7BJ",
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
    },
    "update_type": "settled"
  }
}
```

### Cash put

A cash put is a one-leg cash package of a put. Here the taker writes it, `put 136 -1` cash, and locks 136 per unit.

```json
{
  "type": "RfqRequest",
  "data": {
    "request_id": "c3d4e5f6-0003-4c7d-8e8f-90a1b2c3d4e5",
    "market_pda": "eg6NM4W7K9YrVpaEbSozA3tkLzrXAkcCf5XUjXGn7BJ",
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "put",
          "strike": "136000000000",
          "ratio": -1
        }
      ]
    },
    "quantity": "5000000000",
    "timeout_seconds": 30
  }
}
```

### Package rejections

A leg strike off the underlying's `strike_tick`:

```json
{
  "type": "Reply",
  "data": {
    "request_id": "a1b2c3d4-0001-4a5b-8c6d-7e8f90a1b2c3",
    "result": {
      "type": "error",
      "error": {
        "type": "Generic",
        "data": {
          "code": "invalid_strikes",
          "message": "every strike must be a multiple of the strike tick 500000000"
        }
      },
      "delivery": "not_applicable"
    }
  }
}
```

A package the pair does not allow fails with `package_not_allowed`. Legs the program cannot open, such as unbounded calls or a constant payoff, fail to parse: the server answers `parse_error`. A vault session without the delegate permission for its side (`OPEN_AS_WRITER` to write, `BUY_FROM_MAKERS` to hold) fails with `vault_authorization_failed`.

---

## Additional scenarios

### Session resume (skip the wallet signature)

```json
{ "type": "ResumeAuth", "data": { "session_id": "6d1f0c2a-9b7e-4a35-8c41-2e5f7a9b0d13" } }
```

A valid session returns `AuthSuccess` (as in step 3, without `AuthRequest` or signing). An invalid or expired session returns `AuthError`:

```json
{ "type": "AuthError", "data": { "reason": "session_expired", "message": "session expired" } }
```

### Cancel an RFQ

```json
{ "type": "CancelRfq", "data": { "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e", "request_id": "b3d5f7a9-1c2e-4f40-8b6d-9e0a2c4e6f81" } }
```

```json
{ "type": "Reply", "data": { "request_id": "b3d5f7a9-1c2e-4f40-8b6d-9e0a2c4e6f81", "result": { "type": "accepted" } } }
```

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 2,
    "state": {
      "type": "closed",
      "reason": "taker_cancelled",
      "winner": null,
      "at": 1710000020
    }
  }
}
```

### Blockhash expiry, reopen and reconcile

The keeper may retry retryable submission failures within five attempts. Exhaustion does not guarantee either message below. An uncertain keeper failure leaves the order queued; reconcile with `GetOrderStatus`. A failure observation can look like:

```json
{
  "type": "OrderUpdate",
  "data": {
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222",
    "order_version": 3,
    "state": { "type": "failed", "reason": { "type": "not_submitted", "message": "blockhash_expired_before_send" } }
  }
}
```

Only a locally proven-unforwarded failure may reopen an eligible RFQ with `reason: "tx_failed"`:

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 3,
    "state": {
      "type": "available",
      "reason": "tx_failed",
      "at": 1710000015
    }
  }
}
```

Refresh the reopened RFQ and select a currently available quote. Rollback discards the winning quote; do not replay its old `order_id`. `available.reason` is an enum: `signature_timeout`, `tx_failed`, `tx_build_failed`. The `failed` `reason` is `{ type, message }`: branch on `type`, show `message`, and do not re-accept.

Reconcile by `order_version`: accepted is `1`, submitted `2`, failed `3`, confirmed `4`. Drop an update only if its version is lower than the version that you hold. `confirmed` and `failed` both end the order.

### Submission failure with delivery

A failed `SubmitSignedSponsoredTx` says whether this request could have been handed off. `not_forwarded` means this request was not sent. `unknown` means it may have been.

```json
{
  "type": "Reply",
  "data": {
    "request_id": "5f2b8a61-3d4e-4b7c-8e9f-1a2b3c4d5e6f",
    "result": {
      "type": "error",
      "error": {
        "type": "RateLimited",
        "data": { "retry_after_ms": 250 }
      },
      "delivery": "not_forwarded"
    }
  }
}
```

Treat the order as not executed only if every submission you made returned `not_forwarded`. Otherwise call `GetOrderStatus` first.

### RFQ expired with no fill

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "9a4f8f7b-5a6d-4c8d-8a2e-2a3b4c5d6e7f",
    "rfq_version": 1,
    "state": {
      "type": "closed",
      "reason": "expired",
      "winner": null,
      "at": 1710000060
    }
  }
}
```

`reason` is `expired`, `taker_cancelled`, `filled`, `market_expired`, `no_eligible_makers` or `server_shutdown`. `no_eligible_makers` means that no maker could receive the RFQ. No maker subscribed, or the server skipped every maker for caps or custody. Thus the server closes the RFQ at once, not at its timeout. `server_shutdown` means that a graceful server stop closed the RFQ before its order got to the keeper.

### Invite gating (closed mainnet only)

After `AuthSuccess`, an unregistered taker receives (unit variant, no `data`):

```json
{ "type": "RequireInvite" }
```

Redeem before trading:

```json
{ "type": "RedeemInvite", "data": { "request_id": "c8e2a4f6-3b5d-4a71-9c0e-5f7a9b1d3e26", "code": "abc123" } }
```

```json
{
  "type": "InviteRedeemed",
  "data": { "request_id": "c8e2a4f6-3b5d-4a71-9c0e-5f7a9b1d3e26", "referral_code": "MYCODE" }
}
```

An `RfqRequest` before redemption fails with a typed `InviteRequired` error in a `Reply` `error` that carries its `request_id`. Devnet is open and needs no invite.

### Size-rule violation (Reply error)

`quantity` must satisfy `min_size <= quantity <= max_size` and `(quantity - min_size) % step == 0`:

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

### Reconcile after reconnect

Subscriptions and in-flight state are not replayed. Re-authenticate, resubscribe, then query:

```json
{
  "type": "GetMyActiveRfqs",
  "data": {
    "request_id": "d2f4a6c8-7e9b-4b13-8d5f-0a2c4e6a8b37",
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
    "request_id": "e5a7c9e1-2b4d-4c68-9f1a-3c5e7a9b1d48",
    "order_id": "2222222222222222222222222222222222222222222222222222222222222222"
  }
}
```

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
            "settlement": "physical",
            "legs": [{"kind": "call", "strike": "136000000000", "ratio": -1}]
          },
          "premium": "-51000000",
          "premium_atoms": "-253725",
          "collateral": { "type": "underlying", "atoms": "5000000000" }
        },
        "state": { "type": "open" },
        "quantity": "5000000000",
        "created_at": 1710000012,
        "expiry_ts": 1710600000,
        "underlying_price": { "price": "151000000000", "published_at": 1710000010 }
      }
    ],
    "next_cursor": null
  }
}
```

Merge each row into your position store by `pda`. Keep the row only if its `revision` is newer than the stored row.

---

## Related

- [Taker API reference](../reference/taker-api.md): message catalogue and error variants
- [Taker quickstart](taker-quickstart.md): narrative walkthrough and raw sponsored-tx signing
- [WS common conventions](../reference/ws-common.md): units, envelopes, timeouts

## Recovery after reconnect

After `AuthSuccess`, reconcile `GetMyActiveRfqs`, `GetPositions` and `GetOrderStatus`. Only a successful resume of the same credential transfers ownership of an unfinished signature. For the same pending order whose signature was not sent, repeat the exact `AcceptQuote` to retrieve the signing payload. For a submitted or enqueued order, query status without replaying trading commands.

`OrderStatus` carries `{ request_id, order_id, state }`, with `state` equal to `{ "type": "pending" }`, `{ "type": "confirmed", "position_pda": "..." }`, `{ "type": "expired" }` (never executed and never can) or `{ "type": "unknown" }`. It has no `order_version`; versions apply to lifecycle pushes. `unknown`, missing positions and timeouts leave the outcome unresolved. See [Delivery and recovery](../reference/taker-api.md#delivery-and-recovery).
