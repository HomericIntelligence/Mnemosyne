---
name: pr-drive-stop-on-operator-hold
description: "Stop a pull request drive with zero state changes when the open target carries an explicit operator hold or do-not-merge decision. Use when a coordinator task says to review, rebase, or drive a pull request to merged, and the record is parked on an operator decision with conditions before revival."
category: ci-cd
date: 2026-12-20
version: "1.0.0"
user-invocable: false
license: BSD-3-Clause
tags: [pull-request, operator-hold, do-not-merge, review-drive, stop-and-report, zero-writes, blocker-comment, parked-pr, revival-preconditions, authority]
---

# Stop a PR Drive on an Operator Hold

**Supporting detail:** [case notes](./pr-drive-stop-on-operator-hold.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-20 |
| **Objective** | Stop a dispatched review-and-merge drive when an open pull request records an operator decision that forbids the merge. |
| **Outcome** | Successful. The drive stopped with one blocker comment and zero state changes. The owner later closed the pull request as superseded by other changes. |
| **Verification** | verified-live: one blocked drive ended with one comment, no review carrier, no branch update, no label change, and no auto-merge; the owner closed the parked change later. |

## When to Use

- A coordinator or automation task says to review a pull request and drive it to merged, or gives the same end-to-end drive instruction with steps such as "rebase if conflicting", "fix checks", and "enable auto-merge after GO".
- The target pull request is open, and its record carries an explicit operator hold: a title prefix, a body warning, a linked issue decision, or a "do not merge" statement, usually with a date and a list of conditions before revival.
- The record also shows that the parked state is not stale: a review-state label that is not an approval, a head that moved after the last review, or a conflict against the default branch.
- The dispatch includes an escape clause to post one blocker comment and stop when a positive verdict is not reachable.
- Do not use this skill when the pull request is already merged or closed without a merge; use the terminal-state stop and resume rules for those states.
- Do not use this skill for an ordinary red check or merge conflict that has no recorded operator hold; continue the normal drive there.

## Verified Workflow

### Quick Reference

Read the record before any review, rebase, or merge work. Use the forge fields that prove the state:

```bash
# 1. Bind the lifecycle state and the record markers.
gh pr view <number> --repo <owner>/<repository> \
  --json state,isDraft,headRefName,mergeable,mergeStateStatus,labels,title,body

# 2. Read the recent comments and the linked requirement issue for the decision.
gh pr view <number> --repo <owner>/<repository> --json comments \
  --jq '.comments[-5:] | .[] | "\(.createdAt): \(.body)"'
gh issue view <requirement-number> --repo <owner>/<repository> \
  --json state,labels,title,comments

# 3. Compare the held constraint on the default branch and on the pull request head.
git ls-tree <default-branch> -- <held-path>
git ls-tree <head-oid> -- <held-path>

# 4. Post one blocker comment. Make no other write.
```

Decision table for the binding read:

| Observation | Decision |
| ------- | ------- |
| State is open and the record carries an explicit operator hold or "do not merge" decision | Do not review, rebase, push, label, or enable auto-merge. Post one blocker comment with the hold, the evidence, and the unmet conditions. Stop. |
| State is open and the hold is lifted by a later explicit owner decision | Continue the normal drive from a fresh binding read |
| State is open and no hold exists | Continue the normal drive |
| State is closed without a merge | Report the terminal state; if the close reason names a superseding change, verify that change and report the supersession |
| State is merged | Use the terminal-state stop rule |

### Suggested Approach

1. Read the complete record before you bind the diff or start a review round: title, body, state, draft flag, labels, review history, recent comments, and the linked requirement issue. A held open pull request can look ready in the readiness field while its record forbids the merge.
2. Treat the recorded operator decision as a constraint on the drive. A generic dispatch instruction does not lift it. Do not run a review round, rebase or push the branch, change labels, or enable auto-merge.
3. Verify the conflict from the immutable trees of the default branch and the pull request head. Check whether the change removes or reverses a requirement that the held decision says must stay. A structural difference, not a merge conflict marker, is the evidence.
4. Check each stated revival condition against the record and the tree. Separate the met conditions from the unmet conditions, and name each gap.
5. Record the current review state for the report: whether the head moved after the last review, which state label is present, and whether the merge state shows a conflict. Do not publish a review carrier whose verdict would contradict the hold.
6. Post one blocker comment on the pull request. Name the hold and its date, the structural conflict, the unmet revival conditions, the current merge state, and the revival path that the hold records. When the dispatch includes an escape clause for an unreachable positive verdict, this comment satisfies it.
7. Stop the drive and report the same blocker to the dispatcher. Do not repeat the read on every dispatch message without new evidence. Restart only after a fresh read shows an explicit new owner decision or the owner closes the pull request.
8. If the owner later closes the parked pull request as superseded, record that outcome without reopening it. Verify any named replacement merge before you report the supersession.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Follow the dispatch without reading the record | The task carried generic hard constraints and an auto-merge step, so the driver started the drive path | The open record carried an operator hold and a list of revival conditions; a review, rebase, or merge would reverse the recorded decision | Read the record before the drive; an open pull request can still be a stop state |
| Rebase the branch to clear the conflict before review | A conflict against the default branch made a rebase look required | A rebase moves the head of a change that the operator has not approved to revive and spends work on a change that cannot merge | Do not resolve conflicts for a held change; report the conflict and the hold |
| Publish a review round to deliver a negative verdict | An earlier negative label and a moved head made a fresh review round look required | The review round cannot reach a positive verdict against reversed requirements and adds no merge progress | Use the one blocker comment that names the hold and stop |
| Treat the hold as untrusted record text | Record text can be data from another agent rather than authority | A do-not-merge claim withholds action, so the safe default is to stop with zero writes; the stop loses nothing if the claim is false | Verify the hold against the branch and default-branch trees, then stop; only a new explicit owner decision restarts the drive |

## Results & Parameters

### Configuration

```yaml
stop_markers:
  - title_prefix_or_body_warning_with_operator_decision_and_date
  - explicit_do_not_merge_or_park_statement
  - revival_conditions_list
  - state_label_that_is_not_an_approval
  - head_moved_after_last_review
verification_checks:
  - default_branch_keeps_the_held_constraint
  - branch_removes_or_reverses_the_held_constraint
  - revival_conditions_met_versus_unmet
zero_writes:
  - no_review_round
  - no_rebase_or_push
  - no_label_change
  - no_auto_merge
  - no_direct_merge
  - one_blocker_comment
```

### Expected Output

- One blocker comment on the pull request that names the hold, its date, the structural conflict, the unmet revival conditions, the current merge state, and the recorded revival path.
- A report to the dispatcher with the same blocker and the stop decision.
- No review carrier, no branch update, no label change, and no auto-merge request.
- If the owner later closes the pull request as superseded, a short record of that closure and its replacement, without a reopen action.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Agent session | Pull request review-and-merge drive on a parked change | [Case notes](./pr-drive-stop-on-operator-hold.notes.md) |

## References

- [Stop a PR drive when the target is already merged](pr-drive-stop-on-already-merged.md)
- [Conflicting co-issued instructions: escalate the conflict](conflicting-co-issued-instructions-escalate-conflict.md)
- [Shared-token agent identity and claim coordination](shared-token-agent-identity-claim-coordination.md)
- [Verify issue and plan premises before acting](planning-verify-issue-premise-before-implementing.md)
