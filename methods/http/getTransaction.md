# getTransaction

Returns a confirmed transaction and its status metadata. Look up by signature or use the proposed transaction-ID form with an exact landing slot. The transaction body is `EncodedTransaction` in the form selected
by `encoding`, and `meta` is the same `UiTransactionStatusMeta` that appears
inside `getBlock`.

## Lookup by signature

A signature the node cannot find — never submitted, dropped before
confirmation, or older than the node's history — produces a `null` result with
no error object. The same is true for a transaction that exists but has not
reached the requested commitment. Clients MUST NOT treat `null` as a protocol
failure; it is the normal negative answer, and polling for a freshly submitted
signature will see `null` until the transaction is confirmed.

The optional `config.slot` member constrains signature lookup to one slot, as in [draft 0011](https://github.com/solana-rpc/specs/pull/12). An absence from that slot returns `null`.

The one "no history" case that *is* an error is a node running without
transaction history enabled at all: that fails every call with
`TransactionHistoryNotAvailable` (-32011).

## Commitment

Only `confirmed` and `finalized` are accepted; `processed` is rejected with
`InvalidParams` (-32602), message "Method does not support commitment below
`confirmed`". The default is `finalized`. Under `confirmed`, a transaction in
an unrooted but confirmed slot is returned and its `blockTime` may be filled
in from the live bank; under `finalized`, only rooted transactions are
returned.

## Result members

- `slot` — the slot containing the transaction.
- `transaction` — the transaction body, encoded per `encoding` (`json`
  default, `jsonParsed`, `base58`, `base64`, or the deprecated bare-base58
  `binary`). The `accounts` form never appears here; it exists only for
  `getBlock`.
- `meta` — status metadata, or `null` for very old transactions stored without
  it. Members are variously nulled or omitted when unavailable — see the
  `UiTransactionStatusMeta` schema. Unlike `getBlock`, rewards are never
  suppressed here: there is no `rewards` config flag.
- `version` — present only when `maxSupportedTransactionVersion` was set.
- `blockTime` — always serialized, `null` when the node cannot determine it.
- `transactionIndex` — the transaction's position within its block; omitted by
  nodes and storage backends that do not record it.

## Transaction version gating

Identical to `getBlock`. `maxSupportedTransactionVersion` is the highest
version the caller can decode; a transaction above it fails the request with
`UnsupportedTransactionVersion` (-32015). Omitting the parameter means only
legacy transactions are acceptable — a v0 transaction then errors rather than
returning — and also suppresses `version` in the response.

## Config-object compatibility

As with `getBlock`, the signature form’s second parameter may be a bare encoding string instead
of an object; the reference implementation accepts it for backwards
compatibility, and new clients MUST send the object form. Unknown members of
the config object are ignored by the reference implementation.

## Lookup by transaction ID

[Proposal 0065](../../proposals/0065-slot-based-transaction-lookup.md) adds an ID form that requires the exact landing slot in the keyed `config.slot` member. The slot constraint bounds the lookup to one block. There is no positional slot argument.

Parameters:

1. `signature` or `transactionId` (required). The form of the value selects the lookup (R2).
2. `config`: optional for a signature, as today. Required for an ID. In the ID form it has these members:
   - `slot` (required): an unsigned 64-bit integer, as defined by draft 0011.
   - `commitment` (`confirmed` or `finalized`), `encoding` and `maxSupportedTransactionVersion`, as in the signature form.

Result: the `getTransaction` result shape, or `null`.

- **R6.** In the ID form, `config.slot` is mandatory. The request MUST fail with `InvalidParams` (-32602) when `config` is omitted, when `config` is a bare encoding string, when `slot` is omitted or `null`, or when `slot` is negative, fractional, a string or out of range. The server MUST NOT apply a default slot and MUST NOT fall back to a wider search. Superbank treats a `null` slot as omission in the signature form. In the ID form, omission is an error, so `null` is an error too.
- **R7.** The server MUST answer from the block at `config.slot` only. If a transaction landed in slot S, a request with any slot other than S MUST NOT return that transaction. Tests observe this rule through responses, not through storage layout.
- **R8.** The outcomes of the ID form are:

  | Condition | Response |
  | --- | --- |
  | The block at `slot` is available at the commitment and contains the ID. | The transaction. |
  | The block at `slot` is available at the commitment and does not contain the ID. | `null` |
  | The block at `slot` is not available. | The error that `getBlock` returns for the same slot and commitment: `SlotSkipped` (-32007), `LongTermStorageSlotSkipped` (-32009), `BlockCleanedUp` (-32001), `BlockNotAvailable` (-32004), `BlockStatusNotAvailableYet` (-32014) or `TransactionHistoryNotAvailable` (-32011). |
  | A storage or backend read fails. | An error. A failed read MUST NOT become `null`. |

  For the ID form, `null` means the available block does not contain the ID. An unclassified block read failure is an error. The signature form keeps its existing outcomes, including draft 0011 semantics when the optional `config.slot` is used.
- **R9.** The ID form uses the commitment rules of the signature form. It accepts `confirmed` and `finalized`. The default is `finalized`. `processed` is `InvalidParams`. Under `confirmed`, an unrooted block is served only when it is an ancestor of the confirmed bank, as in `getBlock`. A slot on an abandoned fork below the root gives `SlotSkipped`, as in `getBlock`.
- **R10.** The ID form reuses the `getTransaction` result, encodings and version gating. `result.slot` equals `config.slot`. `transactionIndex` is present when the server records it. For the same transaction and the same `encoding` and `maxSupportedTransactionVersion`, the ID form and the signature form return the same body.
- **R11.** `getTransactionStatuses` and the ID form of `getTransaction` MUST reject unknown config members with `InvalidParams`. A future optional member then fails loudly on a server that does not support it, rather than being silently ignored. The signature form keeps its current handling: Agave ignores unknown members, and Superbank rejects them.

## Finding a landing slot

| Source | Slot field | What the method page guarantees | Pinned Agave behavior | Other implementations |
| --- | --- | --- | --- | --- |
| [`getSignatureStatuses`](./getSignatureStatuses.md) | `value[i].slot` | The transaction's slot. | The landing slot from the status cache, on the fork of the selected bank ([source](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc.rs#L1752-L1787)). | Superbank: finalized storage unless its head cache is enabled. |
| [`getTransaction`](./getTransaction.md) | `slot` | The slot containing the transaction. | Same. | Superbank: served. |
| [`getSignaturesForAddress`](./getSignaturesForAddress.md) | entry `slot` | The slot that produced the transaction. Entries are ordered by slot, then position, newest first. | Same. | Superbank: served. |
| [`getBlock`](./getBlock.md) | the requested slot | `transactionDetails: signatures` lists signatures in block order. | Same. | Superbank: served. |
| [`logsSubscribe`](../websocket/logsSubscribe.md) | `context.slot` | No landing-slot guarantee. The shared context schema says only "the slot at which the state was read". | The [logs branch](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc_subscriptions.rs#L1053-L1070) reads the [per-bank log collector](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/runtime/src/bank.rs#L1578) of the bank in `context.slot`, so it is the executing bank. At `processed`, that bank can be on a fork that is later abandoned. | Richat: [sets the source message slot](../../implementations/richat.md). |
| [`signatureSubscribe`](../websocket/signatureSubscribe.md) | `context.slot` | No landing-slot guarantee. The value has no slot. | `context.slot` is the commitment bank where the server first sees the status. The [lookup accepts any ancestor](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/runtime/src/bank.rs#L5493-L5503), so this slot is at or above the landing slot. A `receivedSignature` notification carries the [slot of receipt](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc_subscriptions.rs#L863-L885), before landing. | Richat: partial support. |
| `sendTransaction` ([draft](https://github.com/solana-rpc/specs/pull/67)) | none | Returns a signature. | Same. | — |
| `getTransaction` `config.slot` ([draft 0011](https://github.com/solana-rpc/specs/pull/12)) | input | Pending. An optional exact signature-and-slot constraint. This proposal makes it mandatory for the ID form. | Ignored as an unknown member. | Superbank: implemented for the signature form. |
| `getTransactionsForAddress` ([draft 0013](https://github.com/solana-rpc/specs/pull/14)) | item `slot`, `transactionIndex` | Pending. | Not served. | Superbank extension. |
| `transactionSubscribe` ([draft 0063](https://github.com/solana-rpc/specs/pull/110)) | `value.slot` | Pending. Required in each notification. | Not served. | Richat. |
| `blockSubscribe` ([draft 0057](https://github.com/solana-rpc/specs/pull/54)) | block slot | Pending. | Served when enabled. | — |

**R1.** Clients SHOULD persist a slot only from a field that a current method page defines as the transaction's slot: `getSignatureStatuses`, `getTransaction` or `getSignaturesForAddress`. Clients SHOULD treat `logsSubscribe` `context.slot` as observed behavior until a method page states it. Clients MUST NOT persist `signatureSubscribe` `context.slot` as a landing slot. They confirm the slot with `getSignatureStatuses` first.

2. **Saved-slot lookup.** Call `getTransaction` with the ID and the saved slot in `config.slot`. A result is the transaction. `null` means the saved slot is wrong. An error means the slot cannot be read (R8).
3. **Address history or streaming supplies the slot.** Take the slot from `getSignaturesForAddress`, `getTransaction` or `getSignatureStatuses` (R1). Call the ID form of `getTransaction` with the ID that the client already holds.

## Transaction ID and legacy compatibility

**R2.** The ID wire format remains open (D2). The server MUST distinguish IDs from legacy signatures without relying on raw byte length. The examples assume a disjoint wire form. If the final encoding overlaps valid signatures, the request needs an explicit discriminator. A value that is neither a valid signature nor a valid ID MUST fail with `InvalidParams` (-32602). `getTransactionStatuses` accepts IDs only. A signature or malformed ID in its list MUST fail the request with `InvalidParams`.

Both methods use the [shared transaction ID candidate](../../proposals/0065-slot-based-transaction-lookup.md#transaction-id).

For an ordinary recent blockhash, a blockhash-to-slot index could locate the reference slot and help bound the search to a later validity range on the relevant fork. The resolved reference slot also gives downstream storage systems a coarse ordering key. An index can group transactions that reference the same block and order those groups by reference slot on the relevant fork. Validity ranges can overlap, so reference order can differ from landing order. Use the landing slot and position within the block when exact transaction order is needed. Validate the bounds across forks and skipped slots. For durable-nonce transactions, define how lookup handles the nonce value carried in the message’s `recent_blockhash` field. Its validity follows different rules and may require a separate lookup strategy.

A sender that keeps a durable submission log could attempt a later lookup even if it never polled status. A blockhash-to-slot index might bound that lookup without a global message-hash index. The required index coverage, scan bounds, and performance remain unverified. An implementation that supports `getTransactionsForAddress` might also provide a landing slot when the client knows a relevant address and can identify the transaction in its history. That query may cost more than a recent status lookup.

Both halves together have the same raw length as a legacy signature. An RPC call must distinguish the ID through a disjoint wire representation or an explicit discriminator. Raw byte length alone cannot select the lookup. See D2, D6 and D16.

- **R13.** Calls by signature keep their current contracts. This covers the signature form of `getTransaction`, with or without the optional `config.slot` of draft 0011. It also covers `getSignatureStatuses`, `getSignaturesForAddress`, `signatureSubscribe`, `logsSubscribe` and `sendTransaction`. A caller with no ID uses these signature workflows. So does a caller with an ID but no slot, when the transaction is outside the recent window.
- **R14.** A server serves `getTransactionStatuses` and the ID form of `getTransaction` together, or neither. A server that serves the ID form MUST also serve `getTransactionStatuses`. A server that serves `getTransactionStatuses` and `getTransaction` MUST recognize the ID form. If it keeps no transaction history, it answers the ID form with `TransactionHistoryNotAvailable` (-32011), not with a signature parse error. A client detects support with `getTransactionStatuses`. `MethodNotFound` (-32601) means that the server supports neither, and the client falls back to signature workflows. Clients MUST NOT send the ID form to a server that has not shown support. With the disjoint ID representation used in E14, an old server answers with `InvalidParams` because it parses the ID as a signature. A new server uses the same code for a bad request, so that answer cannot show support or its absence.
- This draft adopts the either-form first parameter of the sRFC outline in the [Transaction ID discussion](https://github.com/solana-foundation/solana-improvement-documents/discussions/763) for `getTransaction` only. Pinned [Agave](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc.rs#L4279-L4291) and [Superbank v0.6.0-rc1](https://github.com/solana-rpc/superbank/blob/0a77db6fb01191c771994b71e1d7b6ed8500aeca/crates/superbank-rpc/src/handlers/transactions.rs#L286-L296) both reject an ID as a malformed signature there, so a misrouted call fails loudly. That holds only while an ID cannot parse as a 64-byte signature (R2). A 64-byte base58 ID would parse on an old server, and the server would return a silent `null`.
- `getSignatureStatuses` keeps signatures only. Superbank returns `null` for a malformed signature there, so an ID would fail silently. IDs go to `getTransactionStatuses` instead.

The ID form returns at most one transaction and has no pagination. On one fork, the status cache rejects repeated messages while their blockhash is valid, and an executed durable nonce advances. A single slot is therefore expected to have at most one executed transaction for an ID. Address history keeps its descending slot and descending block-position order, with signature cursors resuming within a slot. An ID alone carries no cursor position (D10, D12, D13).

## Open decisions

| ID | Question | Options | Lean of this draft | Owner |
| --- | --- | --- | --- | --- |
| D1 | Which hash function, input and domain separation define the ID? | SHA-256 or BLAKE3, with or without a domain prefix. | None. The ID stays opaque. | Upstream SIMD |
| D2 | How is the ID encoded, and how is it distinguished from a legacy signature? | A disjoint wire representation or an explicit discriminator. | Open. Length alone cannot distinguish the 64-byte candidate. R2, R14 and E14 depend on the chosen representation. The examples use lowercase hex as a placeholder only. | Upstream sRFC |
| D8 | What outcomes apply to the signature form with `config.slot`? | Keep the existing signature-form contract, including draft 0011 semantics. | Preserve legacy behavior. The R8 outcomes apply to the ID form only. | This repo |
| D9 | Should a bounded lookup hint become an alternative to the required landing slot? | An explicit range or a blockhash hint with a defined bound. | Keep the landing slot required in the keyed `config.slot` field. Consider optional slot only if the working group rejects the mandatory slot. Any fallback must specify a bound and how clients request it. | This repo |
| D10 | What if a slot holds the same ID more than once? | Not expected under current deduplication. A future block rule could allow an unexecuted duplicate. | Return the executed occurrence. | This repo |
| D11 | How do the other legacy methods migrate? | Additive ID members in a later proposal or a new capability flag. | Preserve signature lookup and existing notification contracts, including `signatureSubscribe`. | sRFC and this repo |
| D12 | Is a batch historical lookup needed? | A list of ID and slot pairs, each bounded to its slot. | Not in the MVP. | This repo |
| D13 | How would address history page by ID? | Position cursors of slot and transaction index, as in draft 0013. Or an ID cursor that needs a position lookup. | Keep signature and slot cursors. | This repo |
| D16 | What lookup bounds and coverage can a provider offer for the 64-byte candidate? | Use the message’s `recent_blockhash` to find the reference slot and bound the search on the relevant fork. | The candidate uses the message field so the sender can construct it before landing. Durable nonce behavior, forks, skipped slots, index coverage and performance remain open. D2 covers signature disambiguation. | This repo and upstream sRFC |

## Examples

IDs are illustrative lowercase hexadecimal placeholders. All values are synthetic. Examples E5 and E15 return the same transaction body.

### E5. Saved-slot historical lookup by ID
```json
{"jsonrpc": "2.0", "id": 5, "method": "getTransaction", "params": ["6dc39419fdd300318129027821a18c48a167cbadf49fcde9b77d4c014b932832", {"slot": 4211, "encoding": "base64", "maxSupportedTransactionVersion": 0}]}
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "slot": 4211,
    "blockTime": 1765000000,
    "version": "legacy",
    "transactionIndex": 3,
    "transaction": [
      "Ad93LUWCtNFQAJF5lTVPmmQZYgjhS2881yW+eZ+VVXdcjnevtKSjcXGlW2jod3f4LB3JZaBKO5zGZhdfbRnCm6gBAAEDdL/4QYS2CWMdqrFPZLNujpYLXoTivLq4XQPaqxMXMjRIxYK3XrJtO4EYZ2EXklJQyUD1whZn050q+bpMEjp6FQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAVRJ/SnFAw0PQKwfpv88vuJ2ow+k9glf62HVR8MpobfUBAgIAAQwCAAAAkNADAAAAAAA=",
      "base64"
    ],
    "meta": {
      "err": null,
      "status": {"Ok": null},
      "fee": 5000,
      "preBalances": [10000000, 1000000, 1],
      "postBalances": [9745000, 1250000, 1],
      "innerInstructions": [],
      "logMessages": [
        "Program 11111111111111111111111111111111 invoke [1]",
        "Program 11111111111111111111111111111111 success"
      ],
      "preTokenBalances": [],
      "postTokenBalances": [],
      "rewards": [],
      "loadedAddresses": {"writable": [], "readonly": []},
      "computeUnitsConsumed": 150
    }
  }
}
```

The transaction is a synthetic legacy transfer of 250,000 lamports from `8rk5B5HaaDCNDwPkzDnUWXNCvYV4qgwMGsQWcDMN3Upb` to `5u52x7SoapYDqaTm3FEm2WFJ8Pcex3AMS8dsUwEsjfqE`.

### E6. Wrong slot: the block is available and does not contain the ID
```json
{"jsonrpc": "2.0", "id": 6, "method": "getTransaction", "params": ["6dc39419fdd300318129027821a18c48a167cbadf49fcde9b77d4c014b932832", {"slot": 4212}]}
```

```json
{"jsonrpc": "2.0", "id": 6, "result": null}
```

The server reads slot 4212 only. It does not search slot 4211 or any other slot.

### E7. Saved slot from an abandoned fork
The client saved the `processed` slot from [the first status poll](getTransactionStatuses.md#e1-sender-knows-the-id-not-the-slot-first-poll-at-processed). After the root passed slot 4985, the slot is not on the chain.

```json
{"jsonrpc": "2.0", "id": 7, "method": "getTransaction", "params": ["2067a5c70262a9eca65e33fd5d2f8978059b89cb2545f71bededbd45b038b8cc", {"slot": 4985}]}
```

```json
{"jsonrpc": "2.0", "id": 7, "error": {"code": -32007, "message": "Slot 4985 was skipped, or missing due to ledger jump to recent snapshot"}}
```

### E8. Stale saved slot below the node's retention
```json
{"jsonrpc": "2.0", "id": 8, "method": "getTransaction", "params": ["5af91948095da10c2b5e6bd3d068847c438abc2e211bfd4bcc9ae633d409e8d1", {"slot": 1200}]}
```

```json
{"jsonrpc": "2.0", "id": 8, "error": {"code": -32001, "message": "Block 1200 cleaned up, does not exist on node. First available block: 3000"}}
```

The node cannot answer for slot 1200. This is not "not found".

### E9. Confirmed slot looked up at `finalized` before the root reaches it
```json
{"jsonrpc": "2.0", "id": 9, "method": "getTransaction", "params": ["2067a5c70262a9eca65e33fd5d2f8978059b89cb2545f71bededbd45b038b8cc", {"slot": 4987, "commitment": "finalized"}]}
```

```json
{"jsonrpc": "2.0", "id": 9, "error": {"code": -32004, "message": "Block not available for slot 4987"}}
```

### E10. Missing slot
```json
{"jsonrpc": "2.0", "id": 10, "method": "getTransaction", "params": ["6dc39419fdd300318129027821a18c48a167cbadf49fcde9b77d4c014b932832", {"encoding": "base64", "maxSupportedTransactionVersion": 0}]}
```

```json
{"jsonrpc": "2.0", "id": 10, "error": {"code": -32602, "message": "Invalid params: `config.slot` is required when the first parameter is a transaction ID."}}
```

The server performs no lookup. It does not search all slots.

### E11. Address history supplies the slot
```json
{"jsonrpc": "2.0", "id": 11, "method": "getSignaturesForAddress", "params": ["5u52x7SoapYDqaTm3FEm2WFJ8Pcex3AMS8dsUwEsjfqE", {"limit": 1, "commitment": "finalized"}]}
```

```json
{
  "jsonrpc": "2.0",
  "id": 11,
  "result": [
    {
      "signature": "5U8enskZct6c6QFTWu6UapWuX5yqcmbf5ZHUFihr1RF6ftdEb89rVCHeJK3LQANcqVW5qve63scSvWXphRYnCMks",
      "slot": 4211,
      "err": null,
      "memo": null,
      "blockTime": 1765000000,
      "confirmationStatus": "finalized",
      "transactionIndex": 3
    }
  ]
}
```

The client holds ID C for this transaction, so it makes the call in E5 with slot 4211.

### E12. A log notification carries the executing slot
This is observed behavior, not a current guarantee (R1). The subscription uses `confirmed`.

```json
{
  "jsonrpc": "2.0",
  "method": "logsNotification",
  "params": {
    "result": {
      "context": {"slot": 4987},
      "value": {
        "signature": "w5R445osK4aCPQAqfxKbLDwGB7NnZSKtCuTfiGp2AgcThHiYDLgeaHBSRE5L4RU3sHxzsnYTXzp7AA5LsMUkFVn",
        "err": null,
        "logs": [
          "Program 11111111111111111111111111111111 invoke [1]",
          "Program 11111111111111111111111111111111 success"
        ]
      }
    },
    "subscription": 7
  }
}
```

### E14. New client, old server: the ID form without a support check
```json
{"jsonrpc": "2.0", "id": 14, "method": "getTransaction", "params": ["2067a5c70262a9eca65e33fd5d2f8978059b89cb2545f71bededbd45b038b8cc", {"slot": 4987, "commitment": "confirmed"}]}
```

```json
{"jsonrpc": "2.0", "id": 14, "error": {"code": -32602, "message": "Invalid param: Invalid"}}
```

Pinned Agave ignores `slot` and rejects the ID as a signature. Superbank v0.6.0-rc1 also returns -32602, with the message "Invalid params: signature is not valid base58". Neither server returns `null`. A new server uses the same code for a bad request, so the client checks support first (R14).

### E15. Old client: `getTransaction` by signature, with no slot
```json
{"jsonrpc": "2.0", "id": 15, "method": "getTransaction", "params": ["5U8enskZct6c6QFTWu6UapWuX5yqcmbf5ZHUFihr1RF6ftdEb89rVCHeJK3LQANcqVW5qve63scSvWXphRYnCMks", {"encoding": "base64", "maxSupportedTransactionVersion": 0}]}
```

```json
{
  "jsonrpc": "2.0",
  "id": 15,
  "result": {
    "slot": 4211,
    "blockTime": 1765000000,
    "version": "legacy",
    "transactionIndex": 3,
    "transaction": [
      "Ad93LUWCtNFQAJF5lTVPmmQZYgjhS2881yW+eZ+VVXdcjnevtKSjcXGlW2jod3f4LB3JZaBKO5zGZhdfbRnCm6gBAAEDdL/4QYS2CWMdqrFPZLNujpYLXoTivLq4XQPaqxMXMjRIxYK3XrJtO4EYZ2EXklJQyUD1whZn050q+bpMEjp6FQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAVRJ/SnFAw0PQKwfpv88vuJ2ow+k9glf62HVR8MpobfUBAgIAAQwCAAAAkNADAAAAAAA=",
      "base64"
    ],
    "meta": {
      "err": null,
      "status": {"Ok": null},
      "fee": 5000,
      "preBalances": [10000000, 1000000, 1],
      "postBalances": [9745000, 1250000, 1],
      "innerInstructions": [],
      "logMessages": [
        "Program 11111111111111111111111111111111 invoke [1]",
        "Program 11111111111111111111111111111111 success"
      ],
      "preTokenBalances": [],
      "postTokenBalances": [],
      "rewards": [],
      "loadedAddresses": {"writable": [], "readonly": []},
      "computeUnitsConsumed": 150
    }
  }
}
```

The signature form needs no slot, as today (R13). The body equals E5 (R10).

## Acceptance cases

The cases marked informative record current behavior and do not gate conformance.

| Test | Scenario | Given | When | Then | Covers |
| --- | --- | --- | --- | --- | --- |
| A9 | Malformed first parameter | A short string, a wrong-length string, a string that is neither a signature nor an ID | `getTransaction` with `config.slot` | `InvalidParams`, never `null` | R2 |
| A13 | Saved-slot lookup | C with signature X finalized in slot S | `getTransaction(C, S)` | The transaction. `slot` is S. The body equals the signature form for X with the same `encoding` and `maxSupportedTransactionVersion`. | R7, R10 |
| A14 | Wrong slot | Slot S+1 holds a block without C. | `getTransaction(C, S+1)` | `null` | R7, R8 |
| A15 | One-slot bound | C landed in slot S. | `config.slot` S-1, S+1, S+432000 | No response contains C. | R7 |
| A16 | Skipped or abandoned slot | Slot S is skipped, or on an abandoned fork below the root. | `getTransaction(C, S)` | `SlotSkipped` (-32007), or `LongTermStorageSlotSkipped` (-32009), the same as `getBlock(S)` | R8, R9 |
| A17 | Stale slot | S is below the first available block. | `getTransaction(D, S)` | `BlockCleanedUp` (-32001), the same as `getBlock(S)` | R8 |
| A18 | Slot above the commitment | S is above the root. | `getTransaction(A, S)` at `finalized` | `BlockNotAvailable` (-32004), the same as `getBlock(S)` | R8, R9 |
| A19 | Missing slot | Params `[C]`, `[C, {}]` and `[C, {"encoding": "base64"}]` | `getTransaction` | `InvalidParams`. No storage read occurs. | R6 |
| A20 | Bare encoding string | Params `[C, "base64"]` | `getTransaction` | `InvalidParams` | R6 |
| A21 | Invalid slot | `config.slot` is `null`, -1, 1.5, `"4211"` or 2^64. | `getTransaction` with ID C | `InvalidParams` | R6 |
| A22 | `processed` | `{"slot": S, "commitment": "processed"}` | `getTransaction` with ID C | `InvalidParams` | R9 |
| A23 | Version gating | A v0 transaction in slot S, no `maxSupportedTransactionVersion` | ID form for slot S | `UnsupportedTransactionVersion` (-32015) | R10 |
| A24 | Unknown config member | `{"slotHint": 1}` added to a valid config | `getTransactionStatuses`, and the ID form | `InvalidParams` | R11 |
| A25 | Backend failure | The read of slot S fails. | `getTransaction(C, S)` | An error, never `null` | R8 |
| A26 | Address history supplies the slot | `getSignaturesForAddress` returns signature X in slot S for the transaction with ID C. | `getTransaction(C, S)` | The transaction. `transaction.signatures[0]` is X. | R1 |
| A28 | Reverse pairing | The server serves `getTransactionStatuses` and `getTransaction`. | `getTransaction(C, S)` | Never a signature parse error. A server without history answers `TransactionHistoryNotAvailable` (-32011). | R14 |
| A30 | ID form on an old server | An ID with `config.slot` | `getTransaction` on a server without the ID form | Informative: pinned Agave and Superbank v0.6.0-rc1 return `InvalidParams`, never `null`. | R14 |
| A31 | Signature form unchanged | The existing `getTransaction` examples and conformance corpus, with and without the draft 0011 `slot` | `getTransaction` by signature | Responses are unchanged against the baseline. | R13 |
| A32 | Other legacy methods unchanged | The existing method examples and conformance corpus | `getSignatureStatuses`, `getSignaturesForAddress`, `signatureSubscribe`, `logsSubscribe` | Responses are unchanged against the baseline. | R13 |
| A33 | Log notification slot | A `logsSubscribe` subscription at `confirmed` when A lands | Compare `context.slot` with the `getSignatureStatuses` slot | Informative: equal on pinned Agave. Record the result per implementation. | R1 |
| A34 | Signature notification slot | A `signatureSubscribe` subscription created after A landed | Compare `context.slot` with the landing slot | Informative: `context.slot` is at or above the landing slot. | R1 |

## Security considerations

The ID form reads one block and may compute IDs for every message in it. Apply the same rate limits as for `getBlock`. An invalid or omitted slot fails before storage access.

## Implementation notes

- [**Agave**](../../implementations/agave.md): baseline signature implementation. It does not recognize the ID form. See the pinned [request handler](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/rpc/src/rpc.rs#L4279-L4291).
- [**Superbank**](../../implementations/superbank.md) does not recognize the ID form:
  - Accepts only `encoding`, `commitment`, `maxSupportedTransactionVersion`,
    plus the `slot` hint for signature lookups. It treats a null slot as omission and rejects any other config member with -32602. Agave ignores unknown fields and does not apply the slot hint in the pinned implementation.
  - Rejects the all-ones signature
    (`1111111111111111111111111111111111111111111111111111111111111111`) as an
    invalid signature rather than looking it up.
  - Rejects `processed` with -32602 (and a `requestedCommitment` member in
    the error `data`, which Agave does not send). Builds compiled with the
    `grpc-head-cache` feature and running with the head cache enabled accept
    `processed` as a vendor extension beyond this spec.
  - Supports transaction v1 (SIMD-0385) when the request sends
    `maxSupportedTransactionVersion: 1`; JSON encodings then report
    `version: 1` and expose `message.transactionConfig`.
