---
number: 0066
title: Recent transaction status lookup by transaction ID
authors: [Triton One]
status: draft
created: 2026-12-11
reference-implementations: []
---

# Recent transaction status lookup by transaction ID

## Summary

Add [getTransactionStatuses](../methods/http/getTransactionStatuses.md) to retrieve recent execution statuses and landing slots for the [transaction ID defined in proposal 0065](0065-slot-based-transaction-lookup.md#transaction-id).

## Motivation

A sender knows the ID at submission and can poll for its landing slot. Saving that slot allows a later one-block lookup with `getTransaction`. If status expires before the sender polls, it may need a legacy signature lookup or address history to recover the slot.

## Specification

Providers define their recent retention window. Tip-only implementations are valid. Return `null` for an ID only when the provider can establish coverage and the ID is absent within it. The draft proposes `InvalidParams` (-32602) for an explicitly requested slot or scope the provider cannot cover. The exact coverage contract, scope parameter, behavior on an ID-only miss with unknown coverage, and batch versus per-item errors remain open.

## Return-type impact

The proposed `RpcResponse` carries coverage and one status entry or `null` per ID, in request order. The coverage representation is provisional.

## Compatibility

Providers MUST offer both methods together. A provider that offers either capability MUST support both recent status lookup and the transaction-ID form of `getTransaction`. Clients use `getTransactionStatuses` to detect support. On `MethodNotFound` (-32601), they fall back to signature workflows.

## Reference implementation

None yet.

## Security considerations

Requests accept at most 256 IDs. Providers can bound work to their recent window. Historical status indexing is optional.
