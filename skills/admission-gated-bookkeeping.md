---
name: admission-gated-bookkeeping
description: "Keep durable bookkeeping aligned when a producer sends periodic records through a separately throttled or gated consumer. Use when a write request advances a timestamp before the consumer accepts it; accepted memory-only records advance a shared clock; rejected changes do not retry; changed data stops periodic durable heartbeats after an initial burst; or a callback contract must report admission without breaking older callers."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - admission
  - bookkeeping
  - heartbeat
  - rate-limit
  - throttle
  - pending-change
  - callback-contract
  - late-binding
  - durable-state
  - regression-test
---

# Admission-Gated Bookkeeping

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent independent producer and consumer gates from moving durable bookkeeping before the durable effect occurs. |
| **Outcome** | Successful in an isolated pipeline review. The old bookkeeping suppressed all durable heartbeats after a short change burst. The repaired bookkeeping kept the change pending and emitted the same heartbeat schedule as the control case. |

A producer can decide that a record is due while a downstream consumer separately decides whether to write it. The consumer can also accept a smaller memory-only record instead of a durable record. Bookkeeping must follow the actual durable effect, not the request.

## When to Use

- A periodic producer requests records from a consumer that can reject, delay, or downgrade the write.
- The producer and consumer keep separate timestamps for the same durable interval.
- A write request or a memory-only acceptance advances the durable timestamp.
- A changed record is rejected once, but no later tick sends the pending change.
- A changed burst followed by stable input stops durable heartbeats while stable input from the start keeps them.
- A callback that previously returned no value must now report admission without a breaking change to existing callers.

## Verified Workflow

### Quick Reference

Use the consumer result to commit durable bookkeeping.

```python
# WRONG: the timestamp follows the request, not the durable effect.
durable = changed_or_interval_due()
if durable:
    producer.last_durable_at = now
producer.record(item, durable=durable)

# RIGHT: commit durable bookkeeping only after a durable write is accepted.
durable = changed_or_interval_due()
accepted = producer.record(item, durable=durable)
if durable and accepted:
    producer.last_durable_at = now
    producer.last_durable_item = encoded_item
```

### Suggested Approach

1. **Map both gates.** Write down which component selects a candidate, which component admits it, and which component performs the durable effect. Record the separate results for rejection, memory-only acceptance, and durable acceptance.
2. **Return an explicit admission result.** Make the consumer report whether it completed the durable effect. A request sent to the consumer is not proof of admission.
3. **Commit bookkeeping after admission.** Advance the durable timestamp and the last durable value only when a durable write succeeds. Do not advance either value on a request, a failed attempt, or a memory-only acceptance.
4. **Keep a rejected change pending.** If the record differs from the last durable value and the consumer rejects the durable request, keep that difference pending. The next eligible tick must offer the same change again.
5. **Separate memory-only data from durable bookkeeping.** A bounded memory ring or another non-durable path can accept every tick. That acceptance must not reset the durable interval or replace the last durable value.
6. **Preserve older callback contracts at the boundary.** When a shared callback previously returned no value, keep that contract for existing callers. Give the producer that needs admission a small adapter that returns the new result. Do not change unrelated callbacks only to carry the result.
7. **Keep host accessors late-bound.** Resolve a replaceable host callback at each call. Do not replace a late-bound wrapper with a bound method if the host or a test can replace that accessor later. The wrapper must forward the admission result.
8. **Test stabilization after a burst.** Use a deterministic clock and a fixed interval. Run a control case with no changes. Run a second case with changes through part of the first interval, then stable input through several later intervals. Assert the same durable tick schedule for both cases.
9. **Prove the test catches the old defect.** Restore only the old bookkeeping method in a temporary mutation probe. The stabilization test must fail for the change-burst case. Remove the probe. Do not commit it.

A safe result keeps one authority for each durable decision. If two components must keep state, advance the state of each component only after the same accepted durable effect.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Advance the producer clock on a request | Set the last durable time before calling the throttled consumer | The consumer could reject the request while the producer already treated the durable write as complete. A changed record then looked older than its real durable timestamp. | Advance the producer clock only after the consumer confirms the durable effect. |
| Advance the consumer clock on every accepted record | Counted a memory-only acceptance as an admitted change and reset the consumer interval | The producer later requested a durable heartbeat at the old cadence. The consumer rejected it because its clock had moved. Each side then advanced on different events and stayed out of phase. | Separate memory-only acceptance from durable acceptance in the consumer contract. |
| Treat a rejected request as completed | Cleared the changed marker when the producer sent the request | When admission failed, no retry offered the changed data. A stable value after the burst lost its pending durable update. | Keep the change pending until a durable write succeeds. |
| Change state exactly at the interval boundary in the test | Changed the value at the same tick that the periodic heartbeat was due | The changed write arrived on the heartbeat tick, so the test passed with the broken two-clock bookkeeping. It never tested a value that became stable before the boundary. | Stop changes before the first boundary and run the stable case through several later boundaries. |
| Bind a replaceable callback once | Replaced a late-bound callback wrapper with a direct bound method to carry the result | The cached holder kept the old host accessor. A replaced test or host seam was ignored on later ticks. | Keep late binding and forward admission through the wrapper. |

## Results & Parameters

### State Contract

| Producer input | Consumer result | Durable timestamp | Pending value | Next action |
| -------------- | --------------- | ----------------- | ------------- | ----------- |
| Changed and interval due | Durable accepted | Advance to `now` | Clear to the new value | Continue normal ticks |
| Changed and interval due | Rejected | Do not advance | Keep the changed value | Retry on the next eligible tick |
| Changed and interval due | Memory-only accepted | Do not advance | Keep the changed value | Offer the durable write on the next eligible tick |
| Unchanged and interval due | Durable accepted | Advance to `now` | Keep the current value | Emit the liveness heartbeat |
| Unchanged and interval not due | No durable request | Do not advance | Keep the current value | Record only in memory when configured |

### Expected Output

With a fixed interval and stable input after a short change burst:

```text
control durable ticks:      0, 30, 60, 90, 120
change-burst durable ticks: 0, 30, 60, 90, 120
```

The schedules must agree. With the old bookkeeping, the change-burst case emitted only tick `0` while the control case emitted all five ticks.

### Completion Checks

- The consumer result is true only after the durable effect completes.
- No rejected change is cleared.
- A memory-only path cannot advance the durable interval.
- Existing no-return callbacks keep their contract.
- Host callback replacement on a later tick works.
- The stabilization test fails when the old bookkeeping is restored.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Isolated pipeline review | Periodic snapshot producer with separate producer and consumer interval gates | [Supporting notes](./admission-gated-bookkeeping.notes.md) record the generalized reproduction, the control and change-burst schedules, and the mutation result. |

## References

- [Parallel Decision Paths Need State-Update Parity](parallel-decision-path-state-parity.md) — shared bookkeeping must run on every decision path that needs it.
- [Automation Pipeline Observability and Dry-Run Safety](automation-pipeline-observability-and-dryrun.md) — observability records and phase boundaries in automation pipelines.
- [Testing Non-Vacuous Regression Guards](testing-non-vacuous-regression-guards-behavior-unchanged.md) — use a mutation check to prove that a regression guard detects the old behavior.
- [PR Review Evidence Discipline](agents-pr-review-evidence-discipline.md) — reproduce a finding and record the failing and passing observations.
- [Concurrency-Safe Bounded Lifecycle for Diagnostic Event Logs](automation-event-log-retention-concurrency-safe-bounded-lifecycle.md) — lifecycle and bounded-growth concerns for diagnostic records.
