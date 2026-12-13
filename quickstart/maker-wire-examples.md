# Acta Maker Wire Examples

Payloads illustrate wire shapes. Replace abbreviated signatures and past timestamps with real values. Request, session and RFQ IDs must be UUIDs. Order IDs must decode to 32 bytes. Do not send these examples unchanged as transactions.

Every frame is closed. All fields are present. A value that can be absent is a nullable field. A shape that depends on state is a tagged union. The field reference is in [`../reference/maker-api.md`](../reference/maker-api.md).

Example clock: the session starts at Unix time `1710000000`. The venue window from `Welcome` is `min_quote_validity_seconds = 60` and `settlement_buffer_seconds = 50`.

## Complete Session

### 1) Hello

```json
{
  "type": "Hello",
  "data": {
    "protocol_version": "1.0.0",
    "on_disconnect": "cancel_quotes",
    "client_name": "maker-bot",
    "client_version": "0.1.0"
  }
}
```

`protocol_version` must be exactly `1.0.0`. `on_disconnect` is `cancel_quotes` or `keep_quotes`. Any other version gets this frame, followed by a WebSocket close with code `4006`:

```json
{
  "type": "Error",
  "data": {
    "type": "Generic",
    "data": {
      "code": "unsupported_protocol_version",
      "message": "Protocol 0.9.0 is not supported; expected 1.0.0"
    }
  }
}
```

### 2) Welcome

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
      "wallet": { "per_second": 0, "burst": 0 },
      "rfqs": { "per_second": 0, "burst": 0 },
      "queries": { "per_second": 20, "burst": 40 },
      "liquidity_provider": { "per_second": 1000, "burst": 2000 }
    }
  }
}
```

### 3) AuthRequest -> AuthChallenge -> AuthSuccess


```json
{
  "type": "AuthRequest",
  "data": {
    "challenge": "Acta RFQ Authentication\n\nSign this message to authenticate your wallet.\n\nNonce: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa\nIssued At: 2024-03-09T12:00:00Z\n"
  }
}
```

Validate the complete [canonical challenge](../reference/ws-common.md#what-to-sign) before signing. Then echo it and send the `maker_owner` pubkey:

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

The server verifies the signature by `quote_signing` key.

```json
{
  "type": "AuthSuccess",
  "data": {
    "session_id": "3a5c7e9b-1d2f-4e60-8a4c-6b8d0f2a4c71",
    "expires_at": 1710086400,
    "role": {
      "type": "maker",
      "maker_pda": "HYe9CryCnQ3ZviCwoG8X7REFoSBK7HCjrhWWMpNtTah1"
    }
  }
}
```

`role.maker_pda` is the on-chain maker account PDA for this pubkey.


### 4) Snapshot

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

`shapes` lists what the pair allows on this market: single physical options, collars, and cash packages of `cash.min_legs` to `cash.max_legs` legs. In a cash package, every `|ratio|` is at most `cash.max_ratio`. For no cash packages, `cash` is `none`.

### 5) Subscribe

```json
{
  "type": "Subscribe",
  "data": {
    "request_id": "a1b2c3d4-e5f6-4890-abcd-ef1234567890",
    "shapes": {
      "physical_single": true,
      "collar": false,
      "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
    },
    "channels": [
      "rfqs"
    ],
    "underlying_mints": { "type": "all" },
    "quote_mints": { "type": "all" }
  }
}
```

`shapes` is what you quote; RFQ delivery follows it. `{ "type": "all" }` follows every mint, `{ "type": "only", "mints": [...] }` only those; `only` with no mints follows none. The `Reply` lists the channels added by this request:

```json
{
  "type": "Reply",
  "data": {
    "request_id": "a1b2c3d4-e5f6-4890-abcd-ef1234567890",
    "result": { "type": "subscribed", "channels": ["rfqs"] }
  }
}
```

### 6) RfqBroadcast

```json
{
  "type": "RfqBroadcast",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "market_descriptor": {
      "program_id": "33Ezs5eoa16QyPW8wifnyz2nCyMEcq2crqkVBNjnTE8U",
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
      "underlying_mint": "So11111111111111111111111111111111111111112",
      "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
      "expiry_ts": 1710600000
    },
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
    "quantity": "1000000000",
    "expires_at": 1710000050,
    "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
    "order_options": {
      "type": "ladder",
      "strikes": [
        "160000000000",
        "150000000000"
      ]
    },
    "deal": { "type": "regular" },
    "sent_at": 1710000000
  }
}
```

`order_options` is a strike ladder: `strikes[0]` is the requested 160, and you may also quote the same call at 150. `sent_at` is when the server sent the broadcast, in Unix seconds.

### 7) Quote -> QuoteUpdate live -> selected

`valid_until` is at least `expires_at + min_quote_validity_seconds`, here `1710000050 + 60 = 1710000110`. The quote uses `1710000120`. Its trading cutoff is `valid_until - settlement_buffer_seconds = 1710000070`. Selection at `1710000010` gives the 30-second signature deadline shown below.

```json
{
  "type": "Quote",
  "data": {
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
    "price": "-5000000000",
    "valid_until": 1710000120,
    "nonce": "42",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
  }
}
```

`price` is per package unit and scaled by 1e9. Its sign is from the side of the taker. Here the taker writes the call. Thus the taker receives, and the price is negative. The order ID is `sha256` of a 182-byte [preimage](../reference/maker-api.md#order-id-preimage) for a single physical option.

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "live",
      "rfq_version": 2,
      "is_best": true,
      "best_price": "5000000000"
    }
  }
}
```

`live` repeats on every rank change. Selection:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "selected",
      "rfq_version": 3,
      "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
      "price": "-5000000000",
      "quantity": "1000000000",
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
      "signature_deadline_at": 1710000040
    }
  }
}
```

### 8) RfqUpdate closed

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 5,
    "state": {
      "type": "closed",
      "reason": "filled",
      "winner": {
        "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
        "price": "5000000000",
        "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S"
      },
      "at": 1710000042
    }
  }
}
```

Every participant gets the same close. It ends the RFQ, not your orders: each order ends with its own `QuoteUpdate`. See [RfqUpdate](../reference/maker-api.md#rfqupdate-server---maker).

### 9) QuoteUpdate filled

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "filled",
      "rfq_version": 5,
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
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
      "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
      "price": "-5000000000",
      "quantity": "1000000000",
      "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP",
      "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
      "filled_at": 1710000042
    }
  }
}
```

The winning maker receives `RfqUpdate` `closed`, then `QuoteUpdate` `filled`, which ends the order.

`filled` is the fill fact: it carries `price` and `quantity`, with no fee or premium amount. What the maker paid or received is `side.premium_atoms` on the `PositionUpdated` row:

```json
{
  "type": "PositionUpdated",
  "data": {
    "position": {
      "revision": { "slot": 250000000, "transaction_index": 12, "instruction_index": 1 },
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
          "legs": [{"kind": "call", "strike": "160000000000", "ratio": 1}]
        },
        "premium": "5000000000",
        "premium_atoms": "5000000",
        "collateral": { "type": "quote", "atoms": "0" }
      },
      "state": { "type": "open" },
      "quantity": "1000000000",
      "created_at": 1710000042,
      "expiry_ts": 1710600000,
      "underlying_price": { "price": "151000000000", "published_at": 1710000010 }
    },
    "update_type": "created"
  }
}
```

With a premium fee of 50 bps and a volume fee of 10 bps, the gross premium is 5000000 quote atoms. The premium fee is 25000 and the volume fee is 160000. The protocol fee is the smaller one, so the taker received `5000000 - 25000 = 4975000`. The maker paid the receiver's `4975000` plus the fee, so its row reads `premium_atoms` `5000000`. Apply the row only if its `revision` is newer than the stored revision for the same `pda`. To get the amounts before the row arrives, calculate them locally. The procedure is in [Collateral, fees and settlement](../reference/maker-api.md#collateral-fees-and-settlement).

## Cash package session

A cash package RFQ carries its legs in `terms`, from the side of the taker. Here the taker sells the 100/120 call spread. `order_options` is `{ "type": "exact" }`: the quote repeats the `terms` exactly. A cash package locks and settles in the quote mint.

```json
{
  "type": "RfqBroadcast",
  "data": {
    "rfq_id": "00000000-0000-0000-0000-000000000001",
    "market_descriptor": {
      "program_id": "33Ezs5eoa16QyPW8wifnyz2nCyMEcq2crqkVBNjnTE8U",
      "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
      "underlying_mint": "So11111111111111111111111111111111111111112",
      "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
      "expiry_ts": 1800086400
    },
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "call",
          "strike": "100000000000",
          "ratio": -1
        },
        {
          "kind": "call",
          "strike": "120000000000",
          "ratio": 1
        }
      ]
    },
    "quantity": "1000000000",
    "expires_at": 1799999800,
    "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
    "order_options": { "type": "exact" },
    "deal": { "type": "regular" },
    "sent_at": 1799999770
  }
}
```

```json
{
  "type": "Quote",
  "data": {
    "rfq_id": "00000000-0000-0000-0000-000000000001",
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "call",
          "strike": "100000000000",
          "ratio": -1
        },
        {
          "kind": "call",
          "strike": "120000000000",
          "ratio": 1
        }
      ]
    },
    "price": "-5000000000",
    "valid_until": 1799999900,
    "nonce": "999",
    "order_id": "0101010101010101010101010101010101010101010101010101010101010101",
    "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
  }
}
```

The order ID is `sha256` of a 224-byte preimage. The price is negative. Thus you pay, and you hold the spread on chain. The program accepts this, because you can gain up to 20 per unit and you pay 5. The taker locks its worst case: `20000000` quote atoms for 1 SOL with 9 and 6 decimals. You lock nothing. The gross premium is `5000000`. The volume fee at 10 bps on both locks is 20000. The taker gets 4980000 net.

A cash put is a one-leg cash package, `{ "settlement": "cash", "legs": [{ "kind": "put", "strike": "150000000000", "ratio": 1 }] }` for a taker who buys it.

Cash packages go from `open` to `settled` only. A settled row carries the cash result in `state.settlement`. `side` holds your own legs, your signed `premium` and your `collateral`:

```json
{
  "type": "PositionUpdated",
  "data": {
    "position": {
      "revision": { "slot": 250900000, "transaction_index": 3, "instruction_index": 0 },
      "pda": "9xQeWvG816bUx9EPjHmaT23yvVM2ZWbrrpZb9PusVFin",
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
            { "kind": "call", "strike": "100000000000", "ratio": 1 },
            { "kind": "call", "strike": "120000000000", "ratio": -1 }
          ]
        },
        "premium": "5000000000",
        "premium_atoms": "5000000",
        "collateral": { "type": "quote", "atoms": "0" }
      },
      "state": {
        "type": "settled",
        "settlement": {
          "type": "cash",
          "settlement_price": "110000000000",
          "received": { "underlying": "0", "quote": "10000000" }
        }
      },
      "quantity": "1000000000",
      "created_at": 1799999770,
      "expiry_ts": 1800086400,
      "underlying_price": null
    },
    "update_type": "settled"
  }
}
```

A quote at a price the program would not open carries a specific reason:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "00000000-0000-0000-0000-000000000001",
    "order_id": "0101010101010101010101010101010101010101010101010101010101010101",
    "state": {
      "type": "rejected",
      "reason": "package_premium_invalid",
      "message": "the program does not open these terms at this price"
    }
  }
}
```

When the taker holds the package, you write it from Maker PDA custody.

## Additional scenarios

### QuoteUpdate refresh_requested

If the quote remains active instead of being selected, the refresh timer fires at `valid_until - settlement_buffer_seconds - quote_refresh_lead_seconds`. With a 10-second lead that is `1710000120 - 50 - 10 = 1710000060`. The minimum new validity is that time plus the 50-second buffer, the 10-second lead and one second.

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "refresh_requested",
      "rfq_version": 4,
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
      "min_valid_until": 1710000121,
      "reason": "expiring_soon"
    }
  }
}
```

This ends the order. To stay in the RFQ, sign a new quote with a fresh `nonce` and `order_id` and `valid_until >= min_valid_until`.

### Reconcile after reconnect

After authentication, restore the quote plane on `/maker`. Ask what the server holds, then replace the subscription with the desired target:

```json
{
  "type": "GetSubscriptions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000004",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "Subscriptions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000004",
    "channels": [
      "rfqs",
      "trades"
    ],
    "underlying_mints": { "type": "all" },
    "quote_mints": { "type": "all" },
    "next_cursor": null
  }
}
```

The server holds `trades`, which the client does not want. Remove it, then subscribe:

```json
{ "type": "Unsubscribe", "data": { "request_id": "a1b2c3d4-0000-4000-8000-000000000005", "channels": ["trades"] } }
```

```json
{
  "type": "Subscribe",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000006",
    "shapes": {
      "physical_single": true,
      "collar": false,
      "cash": { "type": "legs", "min_legs": 1, "max_legs": 2, "max_ratio": 1 }
    },
    "channels": [
      "rfqs"
    ],
    "underlying_mints": { "type": "all" },
    "quote_mints": { "type": "all" }
  }
}
```

Then read the open RFQs and the live quotes:

```json
{
  "type": "GetActiveRfqs",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000001",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

```json
{
  "type": "GetMyQuotes",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000002",
    "scope": {
      "type": "live"
    },
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

On `/maker/data`, read the summary. Owner pushes start after it:

```json
{
  "type": "GetMmSummary",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000003",
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

Then the strategy rebuilds its position book and settles unfinished orders. The steps are in [Delivery and recovery](../reference/maker-api.md#delivery-and-recovery).

`GetMyQuotes` with `scope.type = "live"` pages the owner set, including retained and selected quotes. History is a separate request with `scope.type = "history"`. Use `GetMmSummary` for dashboard bootstrap or recovery, not as a polling request.

### Page the position book

Use [common paging](../reference/ws-common.md#paging) for maker positions. Start with the following request:

```json
{
  "type": "GetMakerPositions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000011",
    "market_pda": { "type": "all" },
    "underlying_mint": { "type": "all" },
    "status": { "type": "all" },
    "min_expiry_ts": null,
    "limit": 200,
    "cursor": { "type": "start" }
  }
}
```

`status: { "type": "all" }` matches every status; `{ "type": "only", "value": [...] }` lists them. The response lists the newest rows first:

```json
{
  "type": "MakerPositions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000011",
    "positions": [
      {
        "revision": { "slot": 250000000, "transaction_index": 12, "instruction_index": 1 },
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
            "legs": [{"kind": "call", "strike": "160000000000", "ratio": 1}]
          },
          "premium": "5000000000",
          "premium_atoms": "5000000",
          "collateral": { "type": "quote", "atoms": "0" }
        },
        "state": { "type": "open" },
        "quantity": "1000000000",
        "created_at": 1710000042,
        "expiry_ts": 1710600000,
        "underlying_price": { "price": "151000000000", "published_at": 1710000040 }
      }
    ],
    "unrenderable": [],
    "next_cursor": null
  }
}
```

When `next_cursor` is non-null, wrap that opaque string in an `after` cursor. The following frame shows the first-page shape:

```json
{
  "type": "GetMakerPositions",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000012",
    "market_pda": { "type": "all" },
    "underlying_mint": { "type": "all" },
    "status": { "type": "all" },
    "min_expiry_ts": null,
    "limit": 200,
    "cursor": { "type": "start" }
  }
}
```

Stop when `next_cursor` is null. Keep the same filters throughout a read.

### Reconcile unfinished orders

Send `GetOrderStatus` for one unfinished order and wait for its response before the next:

```json
{
  "type": "GetOrderStatus",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000021",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a"
  }
}
```

```json
{
  "type": "OrderStatus",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000021",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": { "type": "confirmed", "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP" }
  }
}
```

`state` is `pending`, `confirmed` with `position_pda`, `expired`, or `unknown`. `expired` proves the order never executed and never can. `unknown` does not prove that the order did not execute. Keep it as an open obligation.

A rejected request comes back as a `Reply` `error`. Stop the loop at the first one and send again after `retry_after_ms`:

```json
{
  "type": "Reply",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000022",
    "result": {
      "type": "error",
      "error": {
        "type": "RateLimited",
        "data": {
          "retry_after_ms": 50
        }
      },
      "delivery": "not_applicable"
    }
  }
}
```

### GetMyTrades (paginated)

`limit` and `cursor` are required. `limit` is in `1..=200`.

```json
{
  "type": "GetMyTrades",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000031",
    "limit": 50,
    "cursor": { "type": "start" },
    "market_pda": { "type": "all" }
  }
}
```

Response:

```json
{
  "type": "MyTrades",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000031",
    "trades": [
      {
        "id": "7c2e9a41-6b3d-4f58-9e1a-0d4b6f8a2c35",
        "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
        "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
        "underlying_mint": "So11111111111111111111111111111111111111112",
        "underlying_symbol": "SOL",
        "underlying_decimals": 9,
        "quote_mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "quote_symbol": "USDC",
        "quote_decimals": 6,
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
        "taker_owner": "5DNHbugre3SXXogpZroA5SEsENdAd69AfNK5Z7ZCWr84",
        "quantity": "1000000000",
        "price": "-5000000000",
        "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S",
        "position": {
          "type": "confirmed",
          "position_pda": "75NqraLLofiLUpNQg2wUPG6CJpxcaGEZUwuNrnAgvcTP"
        },
        "confirmed_at": 1710000042
      }
    ],
    "next_cursor": null
  }
}
```

Next page (keyset pagination). `at` is the last trade's `confirmed_at` and `id` is its trade `id`:

```json
{
  "type": "GetMyTrades",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000032",
    "limit": 50,
    "cursor": {
      "type": "start"
    },
    "market_pda": {
      "type": "all"
    }
  }
}
```

### Quote history (paginated)

History uses top-level paging fields. See [common paging](../reference/ws-common.md#paging):

```json
{
  "type": "GetMyQuotes",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000041",
    "scope": {
      "type": "history"
    },
    "limit": 200,
    "cursor": {
      "type": "start"
    }
  }
}
```

The next page uses `cursor.type = "after"` with the last row's `created_at` as `at` and its `order_id` as `id`.

Normal SDK list calls collect all pages through one helper. Live quotes and catalogs are paged too. Do not use query reads as polling paths.

```json
{
  "type": "Reply",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000042",
    "result": {
      "type": "error",
      "error": {
        "type": "Generic",
        "data": {
          "code": "invalid_limit",
          "message": "limit must be within 1..=200"
        }
      },
      "delivery": "not_applicable"
    }
  }
}
```

### ReplaceQuote

```json
{
  "type": "ReplaceQuote",
  "data": {
    "replaced_order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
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
    "price": "-5500000000",
    "valid_until": 1710000120,
    "nonce": "43",
    "order_id": "b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3",
    "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
  }
}
```

On success the old order ends first, then the new order gets `live`, both at the same `rfq_version`:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": { "type": "cancelled", "rfq_version": 4, "reason": "replaced" }
  }
}
```

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3",
    "state": { "type": "live", "rfq_version": 4, "is_best": true, "best_price": "5500000000" }
  }
}
```

The server rejects this submission if it already knows the `order_id`. If you already hold that order live or selected, the order keeps its state:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "rejected",
      "reason": "duplicate_order_id",
      "message": "order_id already belongs to a known order"
    }
  }
}
```

### BatchQuotes

```json
{
  "type": "BatchQuotes",
  "data": {
    "quotes": [
      {
        "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
        "terms": {
          "settlement": "physical",
          "legs": [
            {
              "kind": "call",
              "strike": "150000000000",
              "ratio": -1
            }
          ]
        },
        "price": "-4500000000",
        "valid_until": 1710000120,
        "nonce": "44",
        "order_id": "aaaa2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
        "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
      },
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
        "price": "-5000000000",
        "valid_until": 1710000120,
        "nonce": "45",
        "order_id": "bbbb2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
        "signature": "5ACJRnXT6rB2MKNMHAmf4q2u7hDfZgGw5jTtcznzJpQtgGb6S7FutRovj21ysRN1UXQsPA7eBXxNq7EoLvsXDcLj"
      }
    ]
  }
}
```

There is no batch-level answer: each quote gets its own `QuoteUpdate`, `live` or `rejected`, exactly as if sent alone. Correlate by `order_id`.

### QuoteUpdate rejected

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "rejected",
      "reason": {
        "cap_exceeded": {
          "maker_position_cap_exceeded": {
            "current": 3,
            "limit": 3
          }
        }
      },
      "message": "Maker position cap exceeded (3/3)"
    }
  }
}
```

The server reserves capacity for every live quote. Thus the server refuses a quote beyond your balance or limits here, not at fill. `rejected` refuses this submission and carries no `rfq_version`.

### RfqSkipped

```json
{
  "type": "RfqSkipped",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "quantity": "1000000000",
    "cap_detail": {
      "maker_balance_empty": { "mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v" }
    }
  }
}
```

The caps filter runs before broadcast and does not know the premium. An empty balance in the quote mint of the RFQ gives `maker_balance_empty { mint }`.

### CheckQuote

```json
{
  "type": "CheckQuote",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000051",
    "market_pda": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi",
    "terms": {
      "settlement": "cash",
      "legs": [
        {
          "kind": "call",
          "strike": "100000000000",
          "ratio": -1
        },
        {
          "kind": "call",
          "strike": "120000000000",
          "ratio": 1
        }
      ]
    },
    "quantity": "1000000000",
    "price": "-5000000000"
  }
}
```

```json
{
  "type": "QuoteCheck",
  "data": {
    "request_id": "a1b2c3d4-0000-4000-8000-000000000051",
    "verdict": { "type": "admissible" }
  }
}
```

A refusal is `{ "type": "rejected", "cap_detail": <CapError> }`.

### Reply to CancelAllQuotes

```json
{
  "type": "Reply",
  "data": {
    "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "result": { "type": "accepted" }
  }
}
```

Sent after the server applied the cancel. Every order that it removed ends with its own `QuoteUpdate` `cancelled`, `reason` `requested`. If no such update comes, the server removed no orders. It does not only mean that the command is in a queue. Selected or executing obligations can stay.

### QuoteUpdate live (rank change)

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "live",
      "rfq_version": 3,
      "is_best": false,
      "best_price": "5500000000"
    }
  }
}
```

Another maker now has the best price. A repeat `live` is a new rank, not a new quote.



### QuoteUpdate expired

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "expired",
      "rfq_version": 4,
      "reason": "expired"
    }
  }
}
```

### CancelQuote

```json
{
  "type": "CancelQuote",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
}
```

```json
{
  "type": "Reply",
  "data": {
    "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "result": { "type": "accepted" }
  }
}
```

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": { "type": "cancelled", "rfq_version": 5, "reason": "requested" }
  }
}
```

### CancelAllQuotes

```json
{
  "type": "CancelAllQuotes",
  "data": {
    "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "market_pda": { "type": "only", "value": "4vJ9JU1bJJE96FWSJKvHsmmFADCg4gpZQff4P3bkLKi" }
  }
}
```

For every market, send `"market_pda": { "type": "all" }`.

### QuoteUpdate cancelled (server-initiated)

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": { "type": "cancelled", "rfq_version": 5, "reason": "risk_check" }
  }
}
```

The same state your own cancel produces, with the server's reason (`risk_check`, `maker_disconnected`).

### RfqUpdate locked

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 3,
    "state": {
      "type": "locked",
      "at": 1710000030
    }
  }
}
```

### RfqUpdate available

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 4,
    "state": {
      "type": "available",
      "reason": "signature_timeout",
      "at": 1710000045
    }
  }
}
```

The selected order itself ends with:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "released",
      "rfq_version": 4,
      "reason": "signature_timeout"
    }
  }
}
```

### RfqUpdate closed (expired, no fill)

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 5,
    "state": {
      "type": "closed",
      "reason": "expired",
      "winner": null,
      "at": 1710000050
    }
  }
}
```

Each of your orders still in the book ends with:

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "lost",
      "rfq_version": 5,
      "reason": "expired"
    }
  }
}
```

### RfqUpdate closed (filled, maker lost)

```json
{
  "type": "RfqUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "rfq_version": 6,
    "state": {
      "type": "closed",
      "reason": "filled",
      "winner": {
        "maker_owner": "A87ysNWAmmqQHafLSQGbYSLhtcV3BjXctR88EWuSobGP",
        "price": "5500000000",
        "transaction_signature": "ZzRPR6pWiL3B77tGitQFve4G2s431KhVgF1Z14vdHUMSqVFPuyCT2Bx4iK7ofDAj41hGHJhf9qAaYiR5qD5b25S"
      },
      "at": 1710000042
    }
  }
}
```

```json
{
  "type": "QuoteUpdate",
  "data": {
    "rfq_id": "8f3e7e6a-4f5c-4b7c-9f1d-1f2a3b4c5d6e",
    "order_id": "9d1c2a6a0c2f5e7d9b4d8d8f2a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a1a",
    "state": {
      "type": "lost",
      "rfq_version": 6,
      "reason": "filled"
    }
  }
}
```
