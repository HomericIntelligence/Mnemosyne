---
name: pr-drive-stop-on-already-merged
description: "Stop a review-and-merge or rebase drive at the binding step when the target pull request is already merged, and do not use merge-state readiness as a start signal for a terminal pull request. Check the lifecycle state again before you start after you waited for another lane. Use when a task says to review, rebase, or drive a pull request to merged, before any review round, rebase, comment, or auto-merge. Also use when the readiness field reports an unknown value, when a terminal review carrier has a submit time after the merge time and you must confirm the delivered verdict, when a long task (for example a CI-failure fix session) queued behind a concurrent writer and your final verification read reports green against a head you never bound, or when a squash merge leaves the reviewed head off the default branch and the merged scope must match the reviewed file set, or when a merge command replies that the pull request was already merged while the readiness fields stay unknown after every check passed."
category: ci-cd
date: 2026-10-31
version: "1.3.0"
user-invocable: false
tags: [pull-request, merge-state, review-drive, terminal-state, forge, zero-writes, concurrent-lane, lifecycle-recheck, squash-merge, scope-proof, deleted-source-ref, armed-merge, review-carrier]
---

# Stop a PR Drive When the Target Is Already Merged

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-31 |
| **Objective** | Bind the target pull request lifecycle state before review work. Stop with zero forge writes when the request is already delivered. |
| **Outcome** | Operational. The binding read showed a merged target with a delivered review verdict. The drive stopped before any review round, comment, or merge action. |

## When to Use

- A task says "review pull request N and drive it to merged" or gives a similar end-to-end drive instruction.
- A coordinator relaunches or hands off a pull request drive that another session may have finished.
- A queued batch of drive tasks can contain items that merged while they waited.
- The pull request carries a review-state label, such as an implementation-go marker, from an earlier round.
- A terminal review carrier is bound to the merged head, but its submit time is later than the merge time, and you must confirm the delivered verdict.
- A rebase or conflict-resolution task gives a readiness field (for example a merge-state status) as the only stated condition to continue.
- A rebase-only task requires a force-push and a status comment, and the target merge deleted the source ref.
- A squash merge makes the reviewed head no ancestor of the default branch, so a head ancestry test fails for delivered content.
- A merge command replies that the pull request was already merged, or the readiness fields stay unknown after the full check rollup is green.
- You hold a stale claim that the pull request is open, blocked, or waits for review.
- A long task was queued behind a concurrent writer who owned the same
  artifact, and your final verification read shows green against a head you
  did not bind. The artifact may have merged while you waited.
- Your first binding read happened before a long wait, so the head you
  classified is no longer the head you report.

## Verified Workflow

### Quick Reference

Bind the lifecycle state before any review, repair, or comment:

```bash
# 1. Read the artifact lifecycle state first.
gh pr view <number> --repo <user>/<repository> \
  --json state,mergedAt,mergeCommit,headRefOid,labels,headRefName,mergeStateStatus,files

# 2. For a merged state, prove the delivery with the merge commit, not the
#    reviewed head. A squash merge leaves the reviewed head off the default
#    branch.
git merge-base --is-ancestor <merge-commit-oid> <remote>/<default-branch> \
  && echo "merge commit is on the default branch"

# 3. Compare the merged scope with the reviewed scope. The first-parent diff of
#    the merge commit lists only the paths that the merge delivered.
git diff --name-only <merge-commit-oid>^1 <merge-commit-oid>

# 4. A deleted source ref cannot receive a rebase push.
git ls-remote origin "refs/heads/<pr-branch>"

# 5. A merge attempt on an already-merged target is idempotent: it exits 0
#    with an "already merged" reply. Treat that reply as delivered and prove
#    the delivery on the default branch.
```

### Suggested Approach

1. Read the pull request state, merge timestamp, merge commit, head, and state labels
   before you start the review loop. This read is part of artifact binding, not an
   extra step.
2. If the state is open, continue the normal drive: bind the diff, review, repair,
   get the review verdict, then enable auto-merge.
3. If the state is merged, prove the delivery on the target branch. Check that the
   merge commit exists and is an ancestor of the default branch. Compare the merge
   parent with the recorded base when the task records one. Compare the merge
   commit first-parent path list with the pull request file list. Note the
   review-state label as the record of the delivered verdict. If a terminal
   review carrier is bound to the merged head but its submit time is later than
   the merge time, do not treat that timing as a delivery-order defect. An armed
   auto-merge fires when the last required check clears and can complete before
   the carrier publication finishes. Confirm that the carrier's bound commit
   equals the merged head and that the exclusive GO label is present; a delivery
   note in the carrier can record the ordering.
4. Treat the lifecycle state as the start condition, not the readiness field. A terminal
   pull request often reports a non-ready, unknown readiness value, because no merge
   computation runs for it. A task that says "continue when the readiness value is not
   ready" therefore still stops here.
5. Treat a merge attempt on an already-merged target as idempotent. When the readiness
   fields stay unknown while every check is green, read the lifecycle state. A merge
   command against a target that already merged exits 0 and prints an already-merged
   reply. That reply is a delivery confirmation, not a failure. Do not retry the merge
   and do not post a blocker comment. Prove the delivery on the default branch (step 3).
6. Stop with zero forge writes. Do not publish a reviewer round, an author response,
   a status comment, or an auto-merge request. A merged target needs no blocker
   comment: the delivery is on the pull request itself. A "post the blocker and
   stop" rule applies only when the verdict is unreachable or the delivery happened
   somewhere else. Do not push to a deleted source ref: a push recreates the branch
   for content that is already on the default branch.
7. Record the session lesson and close the task through its already-complete rule.
   Do not start the review or rebase workflow on a closed artifact.

Continue useful work when a step is unavailable. If the merge commit is absent from
the target branch, treat the delivery as not proven and re-check the forge record
before any claim.

### Prove a squash merge at intake

A squash merge rewrites the reviewed commits into one new commit. The reviewed
head is then not an ancestor of the default branch, and a head ancestry test
reports delivered content as missing. Prove delivery with the forge merge
commit instead:

```bash
# The forge merge commit must be an ancestor of the default branch.
git merge-base --is-ancestor <merge-commit-oid> <remote>/<default-branch>

# The merge commit first-parent changed paths are the paths the merge delivered.
git diff --name-only <merge-commit-oid>^1 <merge-commit-oid>

# The remote reports no ref when the merge deleted the source branch.
git ls-remote origin "refs/heads/<pr-branch>"
```

Compare the changed path set with the pull request file list from
`gh pr view --json files`. Equal sets prove that the reviewed scope landed. Do
not compare the reviewed head tree with the merge commit tree: that diff also
contains default-branch movement between the branch base and the merge time.
When the sets differ, report the missing or extra paths against the merge
commit and take direction before you write. When the remote reports no source
ref, do not push to it.

### Terminal review carrier after the merge

A terminal review carrier can have a submit time later than the merge time.
An armed auto-merge fires when the last required check clears and does not wait
for the remaining carrier publication. Do not read that timing as proof that
the verdict followed the merge.

Confirm the delivery from the carrier binding and the state label:

1. The carrier's bound commit equals the merged head.
2. The exclusive GO label is present on the pull request.
3. A delivery note in the carrier states that the review completed at the exact
   head before the merge, when the carrier has one.

When those conditions hold, continue the zero-write stop and report the carrier
timing with its explanation. Do not reopen the pull request, run a new review
round, or post a comment about the order.

### Re-bind after a wait

A binding taken before a long wait is stale the moment the branch moves. In
one observed session a lane waited about four hours while a second agent
drove the same artifact, read green checks against a head it never bound, and
was ready to report the work done. A single `state,mergedAt` read then showed
the artifact merged 17 minutes earlier, by the concurrent lane.

So run the binding read again before you start after any wait, not only at
the start:

1. Read `state,mergedAt,mergeCommit,headRefOid,labels` again.
2. If the state changed, discard the earlier classification and failing-node
   list: they describe a head that no longer exists.
3. Prove the delivery on the target branch (ancestry check above) and stop
   with zero forge writes.
4. Report the delivered state: the merge timestamp, the merge commit, who
   merged it, and that the final green read was produced by the concurrent
   lane's repairs, not by your patch.

Treat a green verification read that follows a long wait as a possibly
stale-signal read until step 1 confirms the state. A long wait means the
artifact can change state.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Prepare the delivery worktree from the recorded local revision | Used the stale local checkout revision as the start point | The revision was not on the remote, so the worktree helper could not resolve it | Base the delivery worktree on the live default-branch tip; probe the remote read-only first |
| Tested ancestry of the reviewed head after a squash merge | Ran `git merge-base --is-ancestor <reviewed-head> <remote>/<default-branch>` | The squash merge rewrites the reviewed commits, so the test reported delivered content as missing | Use the forge merge commit object for the ancestry test; a failed head ancestry test after a squash merge is expected |
| Compared the reviewed head tree with the merge commit tree for the delivered scope | Ran `git diff --stat <reviewed-head> <merge-commit>` | The diff also included default-branch movement, so its path list included many paths outside the reviewed scope | Compare the merge commit first-parent path list (`git diff --name-only <merge>^1 <merge>`) with the pull request file list |
| Flag a post-merge terminal review carrier | Treated a review carrier whose submit time was later than the merge time as proof that the verdict followed the merge | An armed auto-merge fires on the last required check and does not wait for the terminal carrier publication | Compare the carrier's bound commit with the merged head and confirm the exclusive GO label; record the carrier timing in the report and stop |
| Poll merge readiness after a green check rollup | Waited on `mergeable` and `mergeStateStatus`, which stayed `UNKNOWN` in two reads after every check had passed | The merge had landed asynchronously and the readiness computation had not caught up; readiness is not the lifecycle state | Read `state,mergedAt,mergeCommit`; attempt the merge; treat an exit-0 already-merged reply as delivered and prove the content on the default branch |

## Results & Parameters

### Configuration

Decision table for the binding read:

| Observation | Decision |
| ------- | ------- |
| State is open | Continue the drive from the binding step |
| State is merged and the readiness field is not ready (for example unknown) | Stop; the readiness field is not a start signal for a terminal pull request |
| State is merged; merge commit is an ancestor of the default branch | Stop; zero forge writes; record the lesson |
| State is merged; a squash merge leaves the reviewed head off the default branch | Stop; use the forge merge commit for the ancestry proof; zero forge writes |
| State is merged; merge commit first-parent paths equal the pull request file set | Stop; zero forge writes; record the lesson |
| State is merged; a reviewed path is absent from the merge commit | Report the missing path against the merge commit and take direction before any write |
| State is merged; the source ref is deleted | Do not push or recreate the ref; the content is on the default branch |
| State is merged; the terminal review carrier submit time is after the merge time | Confirm the carrier is bound to the merged head and the exclusive GO label is present; continue the stop. Carrier timing alone is not a delivery-order defect |
| State is merged; merge commit is absent from the default branch | Treat delivery as unproven; re-check the forge record |
| Every check is green and the readiness fields are unknown | Read the lifecycle state; attempt the merge; an exit-0 already-merged reply is a delivery confirmation |
| A merge command replies that the pull request was already merged | Delivery is done; do not retry and do not post a blocker comment; prove the delivery on the default branch |
| State is closed without a merge | Report the terminal state and follow the task rule for delivered or stopped work |
| A verification read after a wait shows green against an unbound head | Re-read the lifecycle state before any report; the green belongs to the lane that drove the artifact |

### Expected Output

A stop report contains:

- the observed state, merge timestamp, and merge commit;
- the ancestry proof for the merge commit on the default branch;
- the merge commit first-parent path set compared with the pull request file set;
- the source ref state, when the task asks for a push;
- the review-state label that records the delivered verdict;
- the terminal review carrier binding and timing, when the carrier submit time is
  after the merge time;
- the merge command reply, when a merge attempt found that the target already merged;
- the reason the readiness field did not apply, when the task used that field as its
  start condition; and
- the lesson step that closes the task.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Agent session | Review-and-merge drive task | [Case notes](./pr-drive-stop-on-already-merged.notes.md) |
| Agent session | Rebase-only drive on a squash-merged target with a deleted source ref | [Case notes](./pr-drive-stop-on-already-merged.notes.md) |

## References

- [Post-merge closeout steps for a PR drive](pr-drive-post-merge-closeout-steps.md)
- [Rebase a stale automation pull request onto refactored main](rebase-stale-automation-pr-onto-refactored-main.md)
- [Check if already shipped before writing a plan](planning-check-already-shipped-before-planning.md)
- [Verify PR ready for merge](verify-pr-ready.md)
- [Stale plan already resolved](stale-plan-already-resolved.md)
