---
name: recorded-decisions-age-revalidate-before-execution
description: "A recorded or approved decision is a point-in-time snapshot. Re-verify its premises against live state before you execute a terminal or hard-to-reverse operation; if a premise is stale, surface the new evidence and re-confirm before acting. Use when: (1) you are about to execute an owner-approved or issue-recorded deregistration, cancellation, teardown, or deletion, (2) the decision reached you through an earlier summary, comment, or question, (3) live state contradicts the premise the decision assumed."
category: tooling
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags: [decision-execution, stale-premises, terminal-operation, revalidation, owner-decision, irreversible-operations, live-state, confirmation]
---

# Recorded Decisions Age: Re-verify Before Execution

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Execute a recorded decision against the world state it assumed, not against a drifted state. |
| **Outcome** | Operational. An owner decision to deregister a stuck slot was recorded while the slot's replacement was still queued. A live re-verification before execution showed the replacement had already been placed on a free node and served soundly for hours; deregistration would have terminated a healthy donation. The new evidence was surfaced, the decision-maker re-confirmed on the corrected framing, and the decision changed to keep the slot. The crash was avoided by re-verification, not by the authority of the record. |

## When to Use

- You are about to execute a terminal or hard-to-reverse operation — deregistration, cancellation, teardown, deletion, forced update — on the strength of a recorded or approved decision.
- The decision's premise was recorded earlier (an issue comment, a runbook, an interview question, a summary) and time has passed since.
- You are composing a question, summary, or report that another person will decide on — your framing is also a snapshot.

Do not use this entry for: decisions whose premise you read from live state in the same action (already fresh); read-only operations; operations whose tool already enforces an expiry guard on the authorization.

## Verified Workflow

### Quick Reference

```bash
# 1. Decompose the decision: what must be true in the live world for the
#    authorized operation to be correct? Write each premise down.
# 2. Re-read every premise from the live system, never from the record.
<live read for premise 1>
<live read for premise 2>
# 3. All premises hold -> execute on the record's authority.
#    Any premise stale -> stop; surface the new evidence; re-confirm.
# 4. Record the outcome against the decision: which world state was acted on.
```

### Suggested Approach

1. Decompose the decision into its premises before you trust its authority: the conditions that must hold in the live world for the authorized operation to be correct (the target is still stuck; no replacement runs; the resource is still harmful).
2. Re-read each premise from the live system. The record is a claim about a past moment; the operation acts on the present.
3. If every premise holds, execute — the record's authority is then sufficient, and no second guessing is needed.
4. If any premise is stale, do not execute, and do not quietly execute a "safer" variant either. A decision made on a stale framing is a different decision. Surface the new evidence next to the original decision and let the decision-maker re-confirm on the corrected framing.
5. Apply the same rule to your own outputs: a question, summary, or report you present for a decision is a snapshot. Re-verify the live state you summarize before you present it for a decision, or the decision-maker inherits your stale framing.
6. Record the outcome — executed, or re-confirmed — against the decision record, so the next reader knows which world state the operation acted on.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Execute the recorded operation on the record's authority alone | An owner decision to deregister a stuck slot was on file; the executor prepared to run it exactly as recorded | The decision's premise — the replacement was still queued — had silently expired: the replacement had been placed on a free node and served soundly for hours. Execution would have terminated a healthy production slot | A recorded decision authorizes an operation against the world state it described. When the world has moved, the authority no longer matches the operation; re-verification is the bridge |
| Frame the decision question from the stale summary | The question put to the decision-maker was worded from an earlier written status update, not from live state | The question's premise was stale, and the answer was given on that stale framing; only the executor's live re-verification before execution caught the drift | Both sides age: the questioner must re-verify what it summarizes for a decision, and the executor must re-verify what it is about to do |

## Results & Parameters

### Configuration

No runtime configuration. The copyable decision rows:

```text
decision record                  -> snapshot of the authorization moment
operation class                  -> terminal or irreversible -> re-verification mandatory
every premise holds              -> execute on the record's authority
any premise stale                -> stop; surface the new evidence; re-confirm
your own framing for a decision  -> also a snapshot; re-verify before presenting
outcome                          -> record which world state was acted on
```

### Expected Output

- The operation acts on the world state the decision intended.
- A stale authorization becomes a re-confirmation, never a silent execution.
- The decision record shows which world state was acted on, or that the decision was re-taken.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-model inference platform | Donation-slot recovery decision, December 2026 | A deregistration decision was recorded while the slot's replacement was queued. A live re-verification before execution found the replacement placed and serving soundly; the decision-maker re-confirmed on the corrected framing and the slot was kept. See [notes](recorded-decisions-age-revalidate-before-execution.notes.md). |

## References

- [Backup before state mutation](backup-before-state-mutation.md) — the complementary safety practice: a verified snapshot before a mutation. This entry decides whether the mutation should run at all.
- [Controller allocation is not serving capacity](controller-allocation-is-not-serving-capacity.md) — binds capacity claims to current endpoint identity and time; this entry binds a recorded decision to current world state before an irreversible operation.