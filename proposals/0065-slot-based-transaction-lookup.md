---
number: 0065
title: Slot-based transaction lookup by transaction ID
authors: [Triton One]
status: draft
created: 2026-12-10
reference-implementations: []
---

# Slot-based transaction lookup by transaction ID

## Summary

Extend [getTransaction](../methods/http/getTransaction.md) to fetch a transaction by ID and landing slot. [Proposal 0066](0066-recent-transaction-statuses.md) defines how clients discover that slot from recent status.

## Motivation

A sender can compute the ID before landing and save the landing slot when it learns it. Together they allow a later lookup in one block. A message hash alone carries no ordering information. Resolving the recent blockhash to its reference slot lets downstream storage and indexes group transactions approximately by time. Exact ledger order requires the landing slot and the transaction’s position in the block.

## Specification

The ID form requires the landing slot in `config.slot`. The provider MUST search only that block. The signature form preserves existing behavior, including the optional slot constraint proposed in [draft 0011](https://github.com/solana-rpc/specs/pull/12).

### Transaction ID

The shared read-layer candidate is an opaque 64-byte value: `recent_blockhash || message_hash`. Concatenate the transaction message’s 32-byte recent blockhash and its 32-byte message hash, without a separator. Both inputs are available to the sender before landing. The upstream message hash and its encoding, the RPC wire representation, and durable nonce handling remain open. The wire form must distinguish IDs from legacy signatures through disjoint representations or an explicit discriminator.

## Return-type impact

The ID form returns the existing transaction result, or `null` when the block is readable and the ID is absent. If the block cannot be read, return the applicable block error.

## Compatibility

Providers MUST offer both methods together. A provider that offers either capability MUST support both recent status lookup and the transaction-ID form of `getTransaction`. Clients check support through `getTransactionStatuses`. Consensus, legacy signature lookup, and `signatureSubscribe` keep their existing contracts.

## Reference implementation

None yet.

## Security considerations

The required landing slot bounds each ID lookup to one block. A blockhash-to-slot index could help a client recover coordinates for an ordinary recent blockhash. Its coverage, fork and skip behavior, lookup bounds, and performance remain open.
