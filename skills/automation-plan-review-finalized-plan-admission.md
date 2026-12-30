---
name: automation-plan-review-finalized-plan-admission
license: BSD-3-Clause
description: "Admit a durable finalized plan at plan-review admission instead of forcing a new planning epoch. Use when: (1) an item loops between planning and plan review while one stage fast-forwards on a sealed issue-body plan record and the other fails back because the plan comment journal is empty, (2) the fail-back safety cap does not stop the loop because a restart re-seed rebuilds the item payload and its counter, (3) a plan-review admission must choose between advancing a sealed accepted plan and returning to planning, or (4) an operator must stop one looping item without stopping the loop."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - automation-loop
  - plan-review
  - plan-admission
  - finalized-plan
  - ping-pong
  - fail-back-cap
  - re-seed
  - state-labels
  - state-skip
  - liveness
---

# Plan Review: Admit a Durable Finalized Plan

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-30 |
| **Objective** | Stop an unbounded planning and plan-review ping-pong when the accepted plan is sealed in the issue body and the plan comments are absent. |
| **Outcome** | Plan-review admission recognizes the durable finalized plan and advances. A missing seal, a skip label, or drift falls through to the ordinary admission path and replans. |
| **Verification** | verified-local: focused stage tests, lint, and type checks passed on the fix. |

## When to Use

- An item repeats between planning and plan review and makes no progress. The log shows the two stages alternate about once per minute for hours.
- One stage logs a fast-forward on a sealed issue-body plan record. The other stage logs that the approved canonical plan is missing at admission.
- The fail-back safety cap does not stop the loop because a restart re-seed rebuilds the item payload and its counter.
- A plan-review admission must decide between advancing a sealed accepted plan and forcing a new planning epoch.
- An operator must stop one looping item without stopping the loop.

## Verified Workflow

### Quick Reference

```text
planning stage:   issue body carries a sealed finalized plan
                  -> verify the seal and current labels -> ADVANCE

plan review:      plan comment journal has no current plan
                  -> finalized-plan payload flag set?
                     yes + current labels + valid live seal -> ADVANCE
                     no, or operator skip, or drift -> ordinary missing-plan FAIL_BACK

operator break:   apply the operator skip label to the item
                  (the planning skip check runs first and is absolute)
```

### Suggested Approach

1. Find the disagreement. A ping-pong means two stages hold different authority for the same decision. Grep the log for the item number and read the two alternating outcomes. Read the code that produces each outcome. Find which record the advancing stage trusts and which record the failing stage requires.

2. Do not rely on the fail-back cap. The cap counts fail-backs in the item payload. A restart re-seed rebuilds the payload from the issue state and resets the counter. A deterministic disagreement then loops forever across restarts.

3. Admit the durable authority in the second stage. Add one admission branch before the missing-plan outcome. Let the branch make no decision (fall through to the ordinary path) in these cases:
   - the finalized-plan payload flag is absent;
   - the current labels do not have the durable plan-go state, including an operator skip label (an operator skip always wins);
   - the authority check raises a read error;
   - the live issue body or labels drifted from the seal.

   When the authority is current, clear stale plan payload fields (plan text, plan revision, reviewed plan body, prior review) and return ADVANCE with a note that the finalized plan remains approved.

4. Reuse the advancing stage's verification. Call the same helper with the same inputs and requirements. A copy of the checks diverges when the advancing stage changes its verification, and the two stages disagree again.

5. Do not write from the admission fast-forward. It reads the issue snapshot only. It must not edit labels, comments, or state.

6. Keep the ordinary fail-closed admission path. Do not weaken or remove it. It stays the outcome for a missing seal, a failed check, or a non-current label state.

7. Break a live loop with the operator label. Apply the operator skip label to the looping item. The planning skip check runs before the planning fast-forward and is absolute. This parks the item and keeps the loop active for other items. Remove the skip after the fix is deployed.

8. Add behavior tests for the admission branch:
   - finalized-plan flag, current labels, and no plan comments -> ADVANCE, no GitHub mutations, stale plan payload cleared;
   - the same input plus an operator skip label -> ordinary missing-plan FAIL_BACK, no mutations, the skip label stays;
   - finalized-plan flag with a live body that has no valid seal -> ordinary FAIL_BACK (the plan-changed reason when the plan-go label is exclusive).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ------------- | -------------- |
| Rely on the fail-back cap | Let the per-item fail-back safety cap terminate the cycle. | The counter lives in the item payload. A restart re-seed resets it, and the deterministic cycle returns. | Fix the admission decision. The cap is not a termination guarantee across re-seeds. |
| Copy the authority checks | Repeat the advancing stage's verification code in the admission branch. | The two copies drift when the owning stage simplifies its checks. The stages disagree again. | Import and reuse the owning stage's helper with the same inputs. |
| Advance on the flag alone | Advance when the payload flag or body marker exists, without checking current labels. | An operator skip or drifted labels can advance an item that the operator parked. | Check the current label state and the live seal. Fall through when either is not current. |

## Results & Parameters

### Admission Rule

```text
advance when:
  item payload carries the finalized-plan flag
  AND the labels are the exclusive plan-go state and have no skip label
  AND the live issue is open with a valid finalize record in the body
  AND the label snapshot matches the durable state

otherwise:
  fall through to the ordinary missing-plan admission (FAIL_BACK)
```

### Configuration

- The admission fast-forward note states that the finalized plan remains approved.
- The ordinary missing-plan outcomes stay unchanged: `plan_changed` with exclusive plan-go labels, `plan_missing` otherwise.
- The operator recovery label is `state:skip`. Its check wins over the finalized-plan fast-forward.

## Related Skills

- [Automation plan-review journal bounded liveness](automation-plan-review-journal-bounded-liveness.md)
- [Forced replanning with durable journal recovery](automation-forced-replanning-journal-recovery.md)
