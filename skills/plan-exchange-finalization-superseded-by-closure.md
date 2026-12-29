---
name: plan-exchange-finalization-superseded-by-closure
description: "Decide whether to finalize an issue-plan review exchange after the issue was closed out of band. Use when a terminal GO exchange still reports a pending finalize step, when the issue was later closed as not planned or out of scope, or when a resumed session must re-verify exchange state after its local receipts expired."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - planning
  - issue-plan
  - review-exchange
  - finalization
  - issue-closure
  - not-planned
  - out-of-scope
  - triage
  - resume
  - stale-state
  - read-only
  - operator-decision
---

# Plan Exchange Finalization Superseded by Closure

## Overview

| Field | Value |
| ------- | -------- |
| **Date** | 2026-12-29 |
| **Objective** | Stop a pending plan-exchange finalization when the issue was closed out of band as not planned, so the closure record stays intact and no body replacement or comment deletion occurs. |
| **Outcome** | Operational. A resumed session reconstructed the exchange state from live forge comments, found a terminal GO verdict with a pending finalize step, and also found a later triage closure as not planned. It made no body write and deleted no comment, and reported the superseded exchange state. |

## When to Use

- A plan review exchange reached a terminal GO (state carrier phase complete, verdict GO, next action finalize), and the finalize step has not run yet.
- The issue was closed out of band after the GO review, for example with state reason not planned from triage, as a duplicate, or by an out-of-scope policy decision.
- A resumed or continuation session must decide whether to run the finalize step after its temporary workspace and local receipts expired.
- The exchange carrier's recorded next action disagrees with the live issue state.

Do not use this skill for a NO-GO exchange; that returns to the author response. Do not use it for an open issue; continue the normal finalization.

## Verified Workflow

### Quick Reference

```bash
# 1. Read live issue state, closure time, and the closure comment.
gh issue view <number> --repo <owner>/<repo> \
  --json state,stateReason,closedAt,comments \
  --jq '{state, stateReason, closedAt,
         closure: (.comments[-1] | {author: .author.login, createdAt, head: .body[0:160]})}'

# 2. Reconstruct the exchange state from the review comment carrier.
#    With an installed exchange helper: fresh canonical snapshot, then inspect.
#    Without it: read the carrier state record and its next action from the
#    review comment body.

# 3. Apply the rule.
#    terminal GO + pending finalize + issue closed as not planned = superseded.
#    Make no write. Report the superseded exchange state for operator direction.
```

### Suggested Approach

1. **Reconstruct state from the live forge, not from memory or local files.** A prior session's saved receipts and temporary working files can expire. Start with a fresh issue read. The exchange state is durable in the carrier that the review comment holds: phase, verdict, round, requirements digest, and next action.

2. **Read the live issue state as a separate input.** The exchange carrier stores the exchange state only. It does not record later issue state changes. Read `state`, `stateReason`, `closedAt`, and the closure comment. A carrier next action of finalize does not prove that the issue still wants a finalized plan.

3. **Set the superseded condition when all three items hold:**
   - the exchange state is terminal with verdict GO and next action finalize, and the issue body has no finalization marker;
   - the issue is closed with a closure reason that rejects the work, for example state reason not planned;
   - the closure time and its rationale come after the review publication.

4. **Compare the closure rationale with the reviewed plan.** A plan that says the work is already satisfied and recommends closure can still meet a later closure as not planned under an out-of-scope policy. A closure as not planned is a decision against the work. Finalization turns the reviewed plan into the implementation entry point. A rejected issue has no implementation entry.

5. **Stop before the finalization write.** Do not replace the issue body. Do not delete the plan or review comments. Do not reopen the issue. The finalization contract can permit an open or closed issue; that permission is not a reason to overwrite a closure decision. Only an explicit operator request can authorize a body rewrite or comment removal for the rejected issue.

6. **Report the superseded exchange.** Give the plan and review comment identities, the state digest, the GO round and requirements digest, and the closure actor, time, and rationale. State clearly that the pending finalize step did not run and that no forge write occurred.

7. **Handle other closures with an operator check.** A closure as completed after the reviewed work landed, or a closure whose rationale agrees with the plan, is not a rejection. Report the state and ask whether finalization is still useful. Do not infer consent to a body write from the earlier GO review.

8. **Record helper limits honestly.** If the installed skill set does not include the exchange helper scripts, use read-only forge reads for the report. Do not substitute a source checkout or a cached older install as the installed helper for a write operation. Record the capability gap for any helper-dependent transition.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Reconstruct state from the earlier session's working files | Read the saved receipts in the temporary workspace from the prior session | The temporary workspace was gone when the resumed session started; the path did not exist | Treat the live forge carriers as the durable state. Reconstruct with a fresh read and do not depend on temporary local receipts across sessions |

## Results & Parameters

### Configuration

```yaml
superseded_condition:
  exchange_phase: complete
  verdict: GO
  carrier_next_action: finalize
  issue_state: CLOSED
  closure_state_reason: [NOT_PLANNED]
  closure_after_review: true
forbidden_writes_on_superseded:
  - issue_body_replacement
  - plan_comment_delete
  - review_comment_delete
  - issue_reopen
required_report:
  - plan_comment_identity
  - review_comment_identity
  - exchange_state_digest
  - requirements_digest
  - closure_actor_time_rationale
  - no_write_statement
```

### Expected Output

- The live exchange state and its pending next action.
- The live issue state, state reason, closure time, and closure rationale.
- The superseded verdict with the three checks that establish it.
- An explicit statement that no issue body write and no comment deletion occurred.
- A request for operator direction if finalization or cleanup is still wanted.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Planning-exchange issue pipeline | Terminal GO review followed by an out-of-scope triage closure before finalization | Live read-only verification at resume; the body kept its original requirements and no finalization marker; no forge write was made |

## References

- [documentation-github-issue-final-report-live-body.md](./documentation-github-issue-final-report-live-body.md) — the finalization handoff that this skill stops for a rejected issue.
- [merged-delivery-resume-audit.md](./merged-delivery-resume-audit.md) — resume after a terminal state: read live state and repair only the missing delta.
- [stale-plan-already-resolved.md](./stale-plan-already-resolved.md) — re-verify a durable approval state against live state before acting on it.
- [github-issue-stale-plan-comment-cleanup.md](./github-issue-stale-plan-comment-cleanup.md) — close a superseded issue with rationale; do not edit sealed review payloads.
