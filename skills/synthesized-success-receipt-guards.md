---
name: synthesized-success-receipt-guards
description: "Review or implement a change that turns a failed mutating job into a success receipt from a post-failure read-only probe. Use when a stage synthesizes a published or success state, when a probe proves a side effect landed, when a retry or refresh is pending, or when the terminal failure must stay unchanged."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - receipt-synthesis
  - read-only-probe
  - fail-closed
  - mutation-recovery
  - full-sha
  - retry-gate
  - terminal-preservation
  - receipt-validation
  - stage-state
---

# Synthesized Success Receipt Guards

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Let a stage convert a failed mutating job into a success receipt only when a read-only probe proves that the effect landed, without other failure behavior changes. |
| **Outcome** | Successful. An independent source review and 25 focused unit tests verified the read-only probe, the full-SHA match gate, the pending-retry refusal, the receipt validation, and the preserved terminal path. No live fault injection was observed. |

A failed stage job can report a terminal failure after the mutating effect already exists at
the target. A post-failure read-only probe can prove the landed state. The change then
synthesizes a success receipt. The recovery path is safe only when it proves the landed state,
refuses other cases, and keeps the current terminal behavior for each refused case.

## When to Use

- A stage reports a terminal failure although the mutating effect, for example a push, already
  exists at the target.
- A change adds a post-failure probe that can synthesize a success or published receipt.
- A review must verify a new failure-to-success path for one stage or job.
- A probe result is absent or unreadable, and you must decide which failure stays terminal.
- A retry or refresh is pending when the job fails.
- A change keeps the old terminal cause in the non-synthesis branch.

## Verified Workflow

### Quick Reference

| Condition | Required outcome |
| --- | --- |
| Probe cannot run, or a read fails | No synthesis. Keep the previous terminal failure. |
| Probe confirms the target is absent, or the two heads differ | No synthesis. Keep the previous terminal failure. |
| Probe reports equal full 40-hex local and remote heads, and no retry or refresh is pending | Synthesize one success receipt from the exact proved facts. |
| A retry or refresh is pending | No synthesis. Keep the previous terminal failure. |
| Non-synthesis branch | Keep the previous terminal condition and cause. |
| Interruption or cancellation occurs in the probe | Propagate it. Do not turn it into a probe result. |

### Suggested Approach

1. **Verify that the probe is read-only.** Read the local head with `git rev-parse HEAD`. Read
   the remote head with `git ls-remote --refs <remote> <ref>`. The remote read must not update
   local refs or fetch objects. Reject a probe that writes, fetches, or changes local state.
2. **Make the probe fail closed, and keep absence separate from a read failure.** Return an
   unavailable result when a read fails, times out, or returns a malformed value. Keep a
   confirmed absent target as a separate negative fact. Both cases must skip synthesis. Do not
   map a failed read to "absent".
3. **Require exact full-identity agreement.** Synthesize only when the local head and the remote
   head are both full 40-hex commit identifiers and are equal. Reject a short identifier, a
   prefix, a missing head, or unequal heads.
4. **Refuse synthesis while a retry or refresh is pending.** A pending retry or refresh shows
   that the job was on a retry path. Never replace that state with a synthesized success receipt.
5. **Run the synthesized receipt through the same closed-facts validator as a genuine receipt.**
   The receipt must have the exact expected key set, an accepted success state, a non-null
   full-SHA head, an observed head equal to the head, a pushed flag consistent with the state,
   and a null refresh phase. Use the existing receipt validator and the same success predicate.
   Do not bypass either one.
6. **Keep the previous terminal behavior in the fallback branch.** Use the same condition and
   the same terminal cause as before the change. When synthesis is not possible, let the
   original failed result flow through unchanged. Add one regression test for each branch:
   landed match, confirmed absent, head mismatch, probe unavailable, and pending retry or
   refresh.
7. **Let cancellation propagate.** Re-raise interruption exceptions from the probe. Do not
   catch them in the broad probe error handler. Keep the probe failure result as data; never
   silently replace it with success.
8. **Test the instrumented stage through its result contract.** Unit-test the probe for matching
   heads, absent remote target, head mismatch, and failed read. Unit-test the stage for each
   synthesis and terminal branch, and assert that terminal branches cause no external mutation.
   When a stage step returns a union of result types, compare the whole value with the expected
   outcome object or narrow the type before you read an attribute in a new test. An attribute
   assertion on the union fails the type check even when the runtime test passes.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Map a failed remote read to an absent target | A failed read and a confirmed absent target both produced a "not found" style result | An unreadable target then satisfied a negative classification, so a later comparison could use incomplete facts | Return an unavailable probe result for a read failure; keep confirmed absence as a separate negative fact; both skip synthesis |
| Synthesize success without checking a pending retry or refresh | The landed-head probe matched while a retry record existed | A synthesized receipt would erase the pending retry and route onward with stale content | Refuse synthesis whenever a retry or refresh is pending |
| Accept a prefix or short head as proof | A shortened identifier matched the local head | A prefix cannot prove the exact landed object | Require equal full 40-hex local and remote heads |
| Build the receipt by hand and skip the existing validator | A hand-built receipt passed the stage branch but had fields outside the closed-facts contract | A later validator or consumer rejects an inconsistent receipt, or routes it as an unexpected state | Run the synthesized receipt through the same closed-facts validator and success predicate as a genuine receipt |
| Assert an attribute on a union-typed stage result in a new test | A new test read one attribute from a union return value | The type check failed on the union member types even though the focused runtime test passed | Compare the whole result with the expected outcome object, or narrow the type first; run the type check on changed test files |

## Results & Parameters

### Configuration

```text
Probe reads:            local head with git rev-parse HEAD; remote head with git ls-remote --refs
Identity match rule:    both heads are full 40-hex SHAs and are equal
Synthesis blockers:     probe unavailable, confirmed absent, head mismatch, pending retry or refresh
Synthesized receipt:    exact key set; success state; head full SHA; observed head equals head;
                        pushed flag agrees with state; refresh phase is null
Validation rule:        same closed-facts validator and success predicate as a genuine receipt
Fallback rule:          identical previous terminal condition and terminal cause
Cancellation rule:      interruption propagates from the probe
Required tests:         landed match, confirmed absent, mismatch, probe unavailable, pending retry or refresh
```

### Expected Output

- The stage logs one info line for the synthesized success with the proved head, and one
  warning when an ownership failure does not land and the terminal path stays active.
- The stage advances along its normal success route only after the receipt passes the same
  validator that a genuine success receipt must pass.
- Each refused branch records the previous terminal cause and performs zero external mutations.
- The probe reads no repository state that it changes.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private automation pipeline | Independent review of a stage change for a landed mutating job with a read-only probe | Verified the read-only probe, full-SHA match gate, pending-retry refusal, receipt validation, and preserved terminal branch; 25 focused tests passed at the reviewed head. See [notes](../skills/synthesized-success-receipt-guards.notes.md). |

## References

- [Reconcile Before Retry After Mutation Status Loss](reconcile-before-retry-mutation-status-loss.md) — operator-level reconciliation of an unobserved mutation; this entry covers the stage receipt synthesis guards.
- [Code Review Before Merge Workflow](code-review-before-merge-workflow.md) — review evidence and finding discipline for the changed behavior.
