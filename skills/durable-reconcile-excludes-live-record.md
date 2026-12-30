---
name: durable-reconcile-excludes-live-record
description: "Scope a durable store's crash reconciliation so it fails only records that a dead process left in flight, and never the in-flight record that the current caller holds. Use when a store converts requested or prepared records to failed on open or admission, when a live operation reports an invalid in-flight record after a reconcile pass ran in the same process, when a crashed record for one key blocks a new record with a different identity, or when a reconcile pass runs between creating a record and reading it back."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - durable-state
  - crash-recovery
  - reconcile
  - in-flight
  - restart
  - fail-closed
  - sequence-index
  - idempotency
---

# Durable Reconcile Excludes the Live Bound Record

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Let a durable store fail closed on records that a dead process left in flight, without failing the in-flight record that the live caller holds. |
| **Outcome** | Operational. Focused unit tests of the store and of the admission path confirmed that a reconcile pass scoped to earlier record indices leaves the bound record open, and that a crashed record for the same key fails in place before a new record is appended. |

A durable store that sequences records per key and marks the newest record in flight
(for example `requested` or `prepared`) usually reconciles on open. A record that is
still in flight belongs to a process that did not finish. The store records it as
`failed`, and no later caller repeats its mutation.

That rule is correct for a record that a dead process left behind. It is wrong for
the record that the live caller holds. An admission path that calls `reconcile()`
before it reads its own bound record converts that record to `failed`. The caller
then rejects its own valid work with an invalid-state reason. The store must scope
reconciliation to records that are strictly older than the caller's bound record,
or that carry a different identity.

## When to Use

- A durable store keeps per-key records with a sequence index and an in-flight state.
- An open, restart, or admission path converts in-flight records to `failed`, so a
  crashed mutation is never repeated.
- The same process creates a record and then reads it back through a path that
  reconciles first.
- A crashed in-flight record for one key blocks a new record with a different
  identity, and the caller must decide between blocking and failing the old record.
- A log or test reports an invalid in-flight record immediately after a reconcile
  pass ran in the same process that created the record.

## Verified Workflow

### Quick Reference

```python
# Reconcile only records older than the caller's bound record.
store.reconcile(repository, key, before_index=bound_record.index)

# The bound record stays in its in-flight state.
assert store.record_state(key, bound_record.index).state == "requested"
```

### Suggested Approach

1. **Bound the reconcile scope by index.** Accept the index of the record that the
   caller holds (`before_index`). Convert only records whose index is strictly less
   than that value. Keep the unscoped form for a startup or operator path that holds
   no bound record.
2. **Read the bound record before you reconcile.** Do not call an unscoped reconcile
   between creating a record and reading it back. If an admission path must reconcile
   the key, pass the index of the record that it binds.
3. **Fail a crashed same-key record in place.** When a request finds an open record
   for the key with a different identity, write that old record as `failed` and
   append the new record in the same atomic transition. Do not raise a blocking
   conflict, and do not repeat the crashed mutation.
4. **Dedupe the identical open request.** When the open record has the same identity
   as the request, return that record. A repeated observation without progress must
   not consume a second slot.
5. **Keep terminal states final.** A record that reaches `failed` or a published
   state never changes again. A caller that reads a terminal record fails closed and
   does not retry the mutation.
6. **Test both directions in one process.** Create an open record and run the scoped
   reconcile in the same process. Assert that the bound record is still open. Then
   add a crashed open record with a different identity and assert that it becomes
   `failed` while the new record is appended.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Reconcile every in-flight record from the admission path | Called the unscoped reconcile before reading the bound record | The reconciler converted the caller's own new record to `failed`; each live operation ended with an invalid-state reason | Scope reconciliation to records older than the bound record index, or run it only from a path that holds no bound record |
| Raise a conflict when a crashed record is open for the key | Returned a blocking error and waited for an operator to reconcile | The key could not make progress after a crash, and the dead record still had to be disposed | Fail the crashed record in place and append the new record in the same transition |
| Treat the crashed record as retryable after reconcile | Repeated the crashed mutation after the pass marked it `failed` | The original mutation may have reached the remote side; a repeat can duplicate the external effect | A reconciled record is `failed` and terminal; the new record starts new work |

## Results & Parameters

### Configuration

```yaml
record_states:
  inflight: [requested, prepared]
  terminal: [published, failed]
reconcile:
  scope: index_strictly_less_than_bound_index
  unscoped_callers: [startup_or_operator_without_bound_record]
conflict:
  same_identity_open_record: return_existing_record
  different_identity_open_record: fail_old_in_place_then_append_new
```

### Expected Output

- A scoped reconcile leaves the bound record in its in-flight state.
- A crashed record with a different identity becomes `failed` exactly once.
- A repeated request that matches the open record returns that record and takes no
  new slot.
- No terminal record changes state.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python automation codebase | Focused unit tests of a durable store and its admission path | An unscoped reconcile in the admission path failed the caller's bound record. A reconcile scoped to earlier indices left it open. An open record with a different identity failed in place before the new record was appended. |

## References

- [architecture-pipeline-durable-state-ac3](architecture-pipeline-durable-state-ac3.md) — durable writes before state advance and idempotent restart checks.
- [automation-issue-waves-durable-merge-checkpoint-rollout](automation-issue-waves-durable-merge-checkpoint-rollout.md) — durable repository-scoped checkpoint with compare-and-swap and crash recovery.
- [reconcile-before-retry-mutation-status-loss](reconcile-before-retry-mutation-status-loss.md) — decide whether an unobserved mutation completed before a retry.
- [testing-pipeline-crash-matrix-real-stage-durability](testing-pipeline-crash-matrix-real-stage-durability.md) — crash-matrix tests for durable pipeline state.
