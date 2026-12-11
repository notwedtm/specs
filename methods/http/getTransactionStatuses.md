# getTransactionStatuses

Returns recent execution statuses and landing slots for transaction IDs. See [proposal 0066](../../proposals/0066-recent-transaction-statuses.md) and its [shared transaction ID](../../proposals/0065-slot-based-transaction-lookup.md#transaction-id). This page describes the proposed contract. The coverage representation and transaction-ID wire format are open.

## Parameters

1. `transactionIds` (required): an array of up to 256 IDs.
2. `config` (optional): `commitment` (`processed`, `confirmed` or `finalized`) and `minContextSlot`.

The illustrative result is an `RpcResponse`. Its `value` has `coverage` (`firstSlot` and `lastSlot`) and `statuses`, with one entry or `null` for each requested ID on a successful lookup. The exact coverage and error representation remain open.

- **R3.** The implementation defines its recent status retention. A tip-only provider is allowed. A 150-slot window is an example and sets no minimum. The method does not search the full ledger or require a historical status index. The draft has no `searchTransactionHistory` member. R11 rejects that member.
- **R4.** A status miss is `null` only for a scope the provider can establish it covered and in which the ID is absent. An ordinary absent ID does not produce `InvalidParams`. The proposed `InvalidParams` (-32602) coverage error applies when a requested slot or lookup scope cannot be covered. That distinction holds even for a provider with a full ledger. The exact coverage contract, how a client would request a slot or scope, the error semantics of a hash-only request with no requested slot, and whether a coverage error is request-wide or per item remain open (D5, D14, D15). Unknown coverage must never be silently reported as absence. The current parameter list adds no slot or scope member. The examples illustrate a contiguous range with `lastSlot` at the selected bank and complete results for executed transactions in that range, including failed and durable-nonce transactions.
- **R5.** Each non-null entry has the same shape as a `getSignatureStatuses` entry, so clients can reuse their parsers. `slot` is the landing slot on the fork of the selected bank. The default commitment is `confirmed`. `minContextSlot` behaves as in `getSignatureStatuses`. It sets a lower bound on the context bank and does not request status lookup coverage at that slot. A failed check returns `MinContextSlotNotReached` (-32016). Entries follow request order, and a duplicate ID produces a duplicate entry. More than 256 IDs is `InvalidParams`.

## Status lookup with a saved submission slot

**Sender knows the ID before landing.** Check support (R14). Save the submission slot and poll `getTransactionStatuses`. If the provider establishes coverage from the submission slot through the commitment bank, an absent ID means it has not landed on that fork in the covered interval. For an ordinary recent blockhash, the client can also check expiration. Durable nonces need separate validity checks. If coverage no longer reaches the submission slot, try a signature lookup if the signature is available. Save the ID and landing slot once its status is finalized.

**Delayed lookup with no saved slot.** A provider with short retention may have lost the status before the client asks. An in-window miss cannot establish absence outside the window. Use the signature form of `getTransaction` or a supported signature history lookup when the signature is available. A provider that offers `getTransactionsForAddress` may supply the landing slot if the client knows an address and can identify the transaction. A possible retrospective lookup using a durable submission log is described in the read-layer candidate. The ID form of `getTransaction` still requires `config.slot`.

A `processed` landing slot is a hint. The fork can be abandoned and the same message can land in a different slot while its blockhash remains valid. A `confirmed` slot can change if optimistic confirmation fails. A `finalized` landing slot can be saved for later lookup. Clients can also recheck a confirmed slot using [the ID form of getTransaction](getTransaction.md) at `finalized`.

## Support and validation

Providers MUST offer this method and the ID form of [getTransaction](getTransaction.md) together. A client that receives `MethodNotFound` (-32601) falls back to signature workflows. See R14 in the lookup method for support detection.

The server rejects unknown config fields, signatures, and malformed IDs with `InvalidParams` (-32602). Successful batches preserve input order and duplicate IDs.

## Open decisions

| ID | Question | Options | Lean of this draft | Owner |
| --- | --- | --- | --- | --- |
| D3 | What are the result member names? | `coverage`, `firstSlot` and `lastSlot`, or names set by the sRFC. | Placeholders. The method names `getTransactionStatuses` and `getTransaction` are set by this draft. | This repo and sRFC |
| D4 | What is the default commitment of `getTransactionStatuses`? | `confirmed` (R5) or `processed` for parity with `getSignatureStatuses`. | `confirmed`, because callers persist the slot. | This repo |
| D5 | How does a provider describe the scope it searched? | A contiguous range in the result, or a coverage description that can represent incomplete ranges. | Retention is implementation-defined, including tip-only providers. The 150-slot example is illustrative. The examples use a contiguous range in `value`. The representation and completeness contract remain open. | This repo |
| D6 | How do servers cover durable-nonce transactions? | An extra RPC-only status-cache insert, as for signatures. Or exclude them and narrow R4. Draft [SIMD-0723](https://github.com/solana-foundation/solana-improvement-documents/pull/723) would remove durable nonces. | Cover them. | This repo and implementers |
| D7 | Can the server say "expired" for one ID? | Leave it to the client (MVP). Or take the transaction's blockhash or last valid block height per ID and return a reason. | Client-side in the MVP. | This repo |
| D14 | How does status lookup report a scope the provider cannot cover? | A coverage error for an explicitly requested slot or scope. A separate rule for a hash-only request with no requested scope. | Consider `InvalidParams` (-32602) for an explicit unsupported scope. Preserve `null` for established coverage with an absent ID. The request shape and unscoped error semantics are open. | This repo |
| D15 | How do scope and coverage errors apply to batches? | A common scope and request-wide error, or per-item scope and outcomes. | Open. Keep ordering and duplicates in successful batches. An unknown-coverage item cannot be reported as an ordinary miss. | This repo |

## Examples

IDs are illustrative lowercase hexadecimal placeholders. All values are synthetic. Examples that return a coverage range use the provisional response shape.

### E1. Sender knows the ID, not the slot: first poll at `processed`
```json
{"jsonrpc": "2.0", "id": 1, "method": "getTransactionStatuses", "params": [["2067a5c70262a9eca65e33fd5d2f8978059b89cb2545f71bededbd45b038b8cc", "915252720be8113573188205a0716797470ac253affd9650fda3746df014c1dd"], {"commitment": "processed"}]}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "context": {"slot": 4986},
    "value": {
      "coverage": {"firstSlot": 4676, "lastSlot": 4986},
      "statuses": [
        {"slot": 4985, "confirmations": 0, "err": null, "status": {"Ok": null}, "confirmationStatus": "processed"},
        null
      ]
    }
  }
}
```

Slot 4985 is a hint only. B is `null`. Coverage starts at slot 4676, below slot 4984 where B was sent, and B's blockhash is still valid. B has therefore not landed yet.

### E2. The same IDs later, at the default `confirmed`
```json
{"jsonrpc": "2.0", "id": 2, "method": "getTransactionStatuses", "params": [["2067a5c70262a9eca65e33fd5d2f8978059b89cb2545f71bededbd45b038b8cc", "915252720be8113573188205a0716797470ac253affd9650fda3746df014c1dd"]]}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "context": {"slot": 5000},
    "value": {
      "coverage": {"firstSlot": 4690, "lastSlot": 5000},
      "statuses": [
        {"slot": 4987, "confirmations": 13, "err": null, "status": {"Ok": null}, "confirmationStatus": "confirmed"},
        null
      ]
    }
  }
}
```

The fork that held slot 4985 was abandoned, and A landed again in slot 4987.

### E3. Hash-only lookup with no requested scope
```json
{"jsonrpc": "2.0", "id": 3, "method": "getTransactionStatuses", "params": [["6dc39419fdd300318129027821a18c48a167cbadf49fcde9b77d4c014b932832", "5af91948095da10c2b5e6bd3d068847c438abc2e211bfd4bcc9ae633d409e8d1"]]}
```

```json
{"jsonrpc": "2.0", "id": 3, "result": {"context": {"slot": 5000}, "value": {"coverage": {"firstSlot": 4690, "lastSlot": 5000}, "statuses": [null, null]}}}
```

C and D landed before slot 4690. This example illustrates one possible interpretation of an unscoped request, in which the provider searches its reported recent window and can establish absence within it. It establishes nothing about earlier slots. The final hash-only response and error semantics are open (D14, D15). If a client explicitly requests a scope covering those landing slots and the provider cannot cover it, the proposed outcome is `InvalidParams`. The request shape is open. A client with a saved slot or a signature can use [getTransaction](getTransaction.md#examples).

### E4. `getTransactionStatuses` rejects a history search
```json
{"jsonrpc": "2.0", "id": 4, "method": "getTransactionStatuses", "params": [["6dc39419fdd300318129027821a18c48a167cbadf49fcde9b77d4c014b932832"], {"searchTransactionHistory": true}]}
```

```json
{"jsonrpc": "2.0", "id": 4, "error": {"code": -32602, "message": "Invalid params: unknown field `searchTransactionHistory`, expected `commitment` or `minContextSlot`."}}
```

### E13. New client, old server: support check
```json
{"jsonrpc": "2.0", "id": 13, "method": "getTransactionStatuses", "params": [["2067a5c70262a9eca65e33fd5d2f8978059b89cb2545f71bededbd45b038b8cc"]]}
```

```json
{"jsonrpc": "2.0", "id": 13, "error": {"code": -32601, "message": "Method not found"}}
```

The client treats this as "unsupported" (R14). It does not send the ID form of `getTransaction` to this server. It uses [signature-based transaction lookup](getTransaction.md#lookup-by-signature) or the signature-status workflow in E16.

### E16. Old client: `getSignatureStatuses` unchanged
```json
{"jsonrpc": "2.0", "id": 16, "method": "getSignatureStatuses", "params": [["w5R445osK4aCPQAqfxKbLDwGB7NnZSKtCuTfiGp2AgcThHiYDLgeaHBSRE5L4RU3sHxzsnYTXzp7AA5LsMUkFVn"], {"searchTransactionHistory": true}]}
```

```json
{"jsonrpc": "2.0", "id": 16, "result": {"context": {"slot": 5040}, "value": [{"slot": 4987, "confirmations": null, "err": null, "status": {"Ok": null}, "confirmationStatus": "finalized"}]}}
```

## Acceptance cases

| Test | Scenario | Given | When | Then | Covers |
| --- | --- | --- | --- | --- | --- |
| A1 | Sender knows the ID, not the slot | A landed in slot S on the confirmed fork, inside coverage. | `getTransactionStatuses([A])` | Entry `slot` is S. `confirmationStatus` is `confirmed` or `finalized`. It equals the `getSignatureStatuses` slot for A's signature. | R4, R5 |
| A2 | Absent in established coverage | The provider can cover the lookup scope and B is absent within it. | `getTransactionStatuses([B])` | `null` with no error for the covered miss. The illustrated range ends at `context.slot`. | R4 |
| A3 | Landed before coverage | C landed in slot S below the provider’s recent window. | `getTransactionStatuses([C])` with no requested slot | The request does not search history. Response and error behavior for the hash-only call remain open. If the client requests scope including S and the provider cannot cover it, the draft proposes `InvalidParams`. Request and batch semantics remain open. | R3, R4, D14, D15 |
| A4 | Durable-nonce transaction | Nonce transaction N landed inside coverage. | `getTransactionStatuses([N])` | Entry `slot` is N's landing slot. | R4 |
| A5 | Failed transaction | F landed with an error inside coverage. | `getTransactionStatuses([F])` | Entry with non-null `err` and `status.Err`. | R4, R5 |
| A6 | Batch order and duplicates | A and B as above | `getTransactionStatuses([A, B, A])` | Three entries in request order. Entries 1 and 3 are equal. | R5 |
| A7 | Batch limit | 257 IDs | `getTransactionStatuses` | `InvalidParams` | R5 |
| A8 | Malformed value in the status call | A base58 signature, a short string, a wrong-length string | `getTransactionStatuses` | `InvalidParams`, never `null` | R2 |
| A10 | History flag | `{"searchTransactionHistory": true}` | `getTransactionStatuses` | `InvalidParams` | R3, R11 |
| A11 | Fork switch | A processed in S1 on a fork that is abandoned, then landed in S2 | `getTransactionStatuses` at `processed`, then at `confirmed` | First S1 with `processed`, then S2 with `confirmed`. S1 is never reported at `confirmed`. | R5, R12 |
| A12 | `minContextSlot` | `minContextSlot` above the selected bank | `getTransactionStatuses` | `MinContextSlotNotReached` (-32016) | R5 |
| A24 | Unknown config member | `{"slotHint": 1}` added to a valid config | `getTransactionStatuses`, and the ID form | `InvalidParams` | R11 |
| A27 | Support pairing | The server accepts the ID form. | `getTransactionStatuses` | Any answer except `MethodNotFound` | R14 |
| A29 | New client, old server | The server lacks `getTransactionStatuses`. | `getTransactionStatuses` | `MethodNotFound` (-32601). The client does not use the ID form and falls back to signature methods. | R14 |
| A32 | Other legacy methods unchanged | The existing method examples and conformance corpus | `getSignatureStatuses`, `getSignaturesForAddress`, `signatureSubscribe`, `logsSubscribe` | Responses are unchanged against the baseline. | R13 |

## Security considerations

The 256-ID limit and recent window bound the work. This method exposes no transaction data beyond the existing RPC surface.

## Implementation notes

- [**Agave**](../../implementations/agave.md) does not serve this method. Its status cache holds 300 roots by default. It uses a message-hash slice and excludes durable-nonce transactions from message-hash insertion. See the pinned [status cache](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/runtime/src/status_cache.rs#L21) and [status insertion](https://github.com/anza-xyz/agave/blob/6dd9d38771e46103b9680357a855804165612602/runtime/src/bank.rs#L3650-L3684).
- [**Superbank**](../../implementations/superbank.md) and [**Cloudbreak**](../../implementations/cloudbreak.md) do not serve this method. Superbank would need ID lookup over its recent window.
