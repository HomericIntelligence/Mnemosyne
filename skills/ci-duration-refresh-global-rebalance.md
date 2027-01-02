---
name: ci-duration-refresh-global-rebalance
description: "Rebalance a CI test matrix after a duration-weight refresh changes execution order and moves a wall-time budget failure to another shard. Use when shard assignments or measured durations change, when one timing repair creates a new over-budget shard, when a failed run supplies timing evidence, or when a timing-only PR is approaching merge without a complete hosted result."
category: ci-cd
date: 2027-01-02
version: "1.0.0"
user-invocable: false
tags: [test-sharding, duration-weights, wall-clock-budget, scheduling, merge-gating, evidence-provenance, timing-variance]
---

# Rebalance CI Shard Durations Without Moving the Timeout

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2027-01-02 |
| **Objective** | Keep every shard below its wall-time budget after duration weights or static assignments change, while preserving exact test coverage and preventing a premature merge. |
| **Outcome** | Successful. A local reassignment fixed the first over-budget shard and exposed another. A later reassignment computed from all shards passed the complete hosted matrix before merge. |

A duration file is scheduling input, not only a measurement report. New weights can change which modules start together and how much contention each worker sees. A good case-time estimate for one shard can therefore fail after the same weights reorder another shard.

The repair must include the whole scheduling decision: assignments, duration provenance, exact test coverage, environment parity, and the final hosted gate. Local evidence for only the edited shards is not enough to merge the change.

## When to Use

- A duration-weight refresh or a static shard assignment changes execution order.
- A shard exceeds its wall-time budget after tests pass, or a repair moves the overage to a different shard.
- A failed hosted run provides complete JUnit and execution-manifest timings that can guide a rebalance without becoming passing evidence.
- A local estimate or affected-shard run passes, but other shards still need hosted proof.
- A timing-only pull request is about to enable auto-merge before the complete matrix finishes.

For partition correctness alone, use the shard-partition proof. For per-test budget classification, use the changed-test integration-marker rule. This entry covers scheduling cost across shards, not those decisions.

## Verified Workflow

### Quick Reference

```text
1. Preserve the test set, exceptions, thresholds, and test bodies.
2. Read every shard in the current and comparison runs.
3. Compute candidate assignments with conservative wall-time margins for all affected shards.
4. Refresh duration evidence from complete runs, including failed runs, without calling them green.
5. Run the affected shards locally with the same runner and environment.
6. Merge only after every hosted shard, the selection union, and the aggregate gate pass with one duration digest.
```

Use this conservative estimate to compare candidates:

```text
estimated_wall = max(case_sum / worker_count, longest_case) + conservative_overhead
```

Set `conservative_overhead` from the largest relevant observed value, not the average. Require the estimate to remain below the wall budget with an explicit safety margin on every affected shard.

### Suggested Approach

1. **Freeze the test contract.** Keep node coverage, profile-specific assignments outside the intended moves, test bodies, thresholds, and integration markers unchanged. Do not raise a budget, suppress a test, or add a marker only to hide a scheduling problem.
2. **Diagnose the whole matrix.** For each shard, record JUnit wall time, case-time sum, worker count, longest case, and this estimate of runner overhead:
   `wall - max(case_sum / workers, longest_case)`.
   Compare current and prior runs. Duration order can change contention even when assignments stay fixed. New modules and changed test counts also change the case sum.
3. **Evaluate candidates globally.** Move the fewest modules needed to give every affected shard a conservative margin. Include the receiving shards and the currently green shards that could receive work. Do not undo an earlier successful move without arithmetic that supports the reversal. If the smallest candidate misses the margin, add another move instead of accepting a fragile pass.
4. **Preserve honest duration evidence.** Refresh weights from complete JUnit and execution manifests. Record the source run, source revision, retained run and revision, and selection digests. Keep retained out-of-profile measurements and never invent durations for unexecuted tests. A failed run can supply timings, but it remains a failed run.
5. **Validate only the affected shards locally.** Use the same runner, worker count, toolchain, and environment boundaries as hosted CI. Require every selected test to pass and each JUnit wall to remain below the planned margin. Check `selected == observed`, unique node IDs, and the duration digest. Keep host-only input isolation narrow and prove that it reproduces hosted inputs without changing assertions or hiding product behavior.
6. **Gate merge on the complete hosted matrix.** Require all shards below the wall budget, all test outcomes, one duration digest across selection records, exact-once selection union, and the aggregate gate. Local affected-shard success is early evidence only. If any hosted shard fails, diagnose the new global state instead of merging and repairing after the fact.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Move work only out of the currently failing shard | Used case-time arithmetic for that shard and treated the next weight refresh as a reporting update | New execution order increased contention and moved the overage to a receiving shard | Evaluate every shard whenever durations or assignments change |
| Revert a successful earlier move without a global calculation | Tried to simplify the reassignment by returning to the previous assignment | The earlier failure returned while another shard approached its ceiling | Preserve successful moves unless the full-matrix calculation supports a different assignment |
| Accept a small estimated margin | Chose the fewest module moves even though the conservative model was close to the limit | Timing variance crossed the limit on the next run | Add another move until the conservative margin is explicit |
| Use a failed run as passing evidence | Refreshed duration rows from a run with a wall-budget failure and described the new data as green | The measurements were valid, but the run had not passed | Keep failed-run timings as evidence only; final acceptance requires a later green run |
| Merge after affected shards pass locally | Enabled auto-merge before every hosted shard completed | The unexamined shard failed, requiring another fix-forward change | Enable auto-merge only after the complete hosted matrix and aggregate gate pass |
| Broaden environment isolation until the run passes | Hid additional host state without proving that hosted CI lacked it | The resulting run no longer tested the product's real contract | Isolate only proven host-only inputs and leave every assertion and product path unchanged |

## Results & Parameters

### Configuration

```yaml
case_sum: measured_seconds_per_shard
worker_count: hosted_worker_count
longest_case: measured_seconds
conservative_overhead: max_relevant_observed_overhead
estimated_wall: max(case_sum / worker_count, longest_case) + conservative_overhead
target: wall_budget - explicit_safety_margin
```

Required evidence for each candidate:

- assignment and test-coverage diffs;
- current and comparison-run timings;
- source and retained run provenance;
- selected and observed node IDs, counts, and digests;
- affected-shard JUnit results and wall times;
- hosted results for every shard and the aggregate gate.

### Expected Output

- Every affected shard has a conservative wall-time margin before the local run.
- Local affected-shard runs preserve exact coverage and stay below that margin.
- Every hosted shard stays below the wall budget with one duration digest and exact-once selection union.
- The aggregate changed-test or partition gate passes, and only then does auto-merge start.
- A failed timing run remains classified as failed evidence, never as a passing run.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An isolated CI validation pipeline | Timing-only shard reassignments and duration refreshes | A first reassignment fixed one shard and exposed another; a later global reassignment passed every hosted shard before merge. See [notes](ci-duration-refresh-global-rebalance.notes.md). |

## References

- [Prove that parallel test shards partition the collected set](ci-shard-partition-proof.md)
- [Over-budget changed tests: integration marker triage](over-budget-changed-test-integration-marker.md)
- [Notes](ci-duration-refresh-global-rebalance.notes.md) for sanitized evidence and decision boundaries
