---
name: mid-drive-peer-completion-audit
description: "Reconcile live forge state against a stale snapshot while driving an issue-to-merge queue that parallel lanes also work. Use when: (1) your queue map or status snapshot is minutes-to-hours old and the repository moves under you, (2) a peer lane can complete a review round or merge on your PR while you wait, (3) you must decide between redoing and auditing-plus-finishing leftover bookkeeping, (4) more than one review process can race on one PR, (5) a plan decision table can make a merged PR partial so the issue must stay open, (6) a single-PR directive carries a mergeability premise captured at issuance (conflicting state, red checks) and a peer may have delivered the whole task before you start, (7) an assigned review round targets an artifact that was already merged, (8) a peer session reports a PR number and its blocking state (a missing owner-applied label, red checks) and the artifact may already be closed-unmerged because another change superseded it, or (9) an automation loop fails at worktree creation with writer_transition or writer_receipt on a PR-bound item while a peer lane moves the branch, or finishes with push landed after ownership failure; treated as published and skips PR review, or (10) your assigned worktree starts dirty with a prior attempt's edits and a peer commits and pushes them mid-session, so a later restore drops only your own delta."
category: tooling
date: 2026-10-31
version: "1.6.0"
license: BSD-3-Clause
user-invocable: false
tags: [parallel-lanes, stale-snapshot, peer-completion, adopt-pr, refs-vs-closes, partial-scope, label-hygiene, review-race, immutable-artifact, lane-record, rebase-audit, force-push-timeline, zero-delta, peer-report, closed-unmerged, supersession, automation-loop, branch-contention, published-without-review, dirty-baseline-absorption, restore-drops-own-delta]
---

# Mid-Drive Peer-Completion Audit

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-25 |
| **Objective** | Drive an issue-to-merge queue to completion in a repository that parallel lanes share, without redoing delivered work, losing leftover bookkeeping, or forcing wrong closure state. |
| **Outcome** | Operational. A three-issue queue completed with every PR merged. Peers completed exchange rounds or merges on all three PRs mid-drive. Each takeover was audited against the live forge instead of redone; the one bookkeeping step peers skipped (the issue-label swap, on two of three issues) was finished after the audit; one issue was correctly kept open as partial scope per its plan decision table. A later single-PR pickup verified a peer's complete delivery of its directive (zero-delta takeover) and stopped without a second mutation. For concurrent peer-loop contention, a loop can fail at worktree creation with `writer_transition` or `writer_receipt` after a peer moves the PR branch, or finish after `push landed after ownership failure; treated as published` and skip PR review; bind the live PR head and finish the missing review or audit instead of relaunching or declaring completion. |

## When to Use

- You drive a serial or small-concurrency issue queue and other lanes work the same queue or adjacent queues in the same repository.
- Your orders or status snapshot came from a coordinator minutes to hours ago; treat it as stale the moment you receive it.
- A directive for one PR (a rebase, a check repair, or a report task) carries a forge-state premise captured at issuance, such as "conflicting against the default branch" or "checks are red".
- You hold a durable approval label delivered at an older head, and the head may have moved after delivery.
- Review exchanges on your PRs run as background processes that peers or earlier sessions can also start.
- An approved plan contains a decision table that can make a merged PR partial (the issue must not auto-close).
- You must label, merge, clean up, or report against artifacts whose state you did not verify in the last few minutes.
- You are assigned a review round on a specific artifact, and the artifact may have merged before you started.
- A peer session reports a PR number and its blocking state (a missing owner-applied label, red checks), and the artifact may already be closed-unmerged because another change superseded it.
- An automation loop fails on an open-PR item with `worktree job failed: worktree creation failed: writer_transition` (or `writer_receipt`), `3 consecutive git failures (cap 2)`, and `finished failed (git_error)`, while another agent wave is active.
- A loop finish summary says `push landed after ownership failure; treated as published (head=<sha>)` and exits without a PR review stage.
- A peer wave pushes to the PR branch, changes review labels, closes the issue, or merges the PR while your drive runs.
- Your assigned worktree starts dirty with a prior attempt's edits, and a peer lane commits and pushes them mid-session.

## Verified Workflow

### Quick Reference

```bash
# Fresh read before EVERY mutation. A coordinator snapshot decays within hours.
gh pr view <PR> --json state,mergedAt,mergeCommit,headRefOid,labels,reviews
gh issue view <N> --json state,labels

# Peer completed your exchange? Compare heads before you conclude:
gh api repos/<user>/<repo>/compare/<your-head>...<merge-commit> \
  --jq '{ahead: .ahead_by, behind: .behind_by, files: [.files[].filename]}'

# Find every PR that references the issue, all states, not only open:
gh pr list --state all --search "<issue-number> in:body,title" \
  --json number,state,mergedAt,mergeCommit,headRefName

# A peer reported a PR number? Read closure fields before any mutation:
gh pr view <PR> --json state,closedAt,mergedAt,mergeable,labels
gh api repos/<user>/<repo>/issues/<PR>/timeline \
  --jq '.[] | select(.event == "closed" or .event == "referenced") | {event, created_at}'

# Closed-unmerged: find the replacement and verify the delivery chain.
gh pr view <replacement-pr> --json state,mergedAt,mergeCommit
gh issue view <issue> --json state,closedAt

# Directive premise says a PR needs a rebase? Test the premise at the live head first:
git fetch origin main <pr-branch>
[ "$(git merge-base origin/main <pr-branch>)" = "$(git rev-parse origin/main)" ] \
  && echo "branch is already based on the current default head"

# Did a peer force-push the head after the approval label?
gh api graphql -f query='{ repository(owner:"<user>", name:"<repo>") { pullRequest(number: <N>) {
  timelineItems(itemTypes:[HEAD_REF_FORCE_PUSHED_EVENT, LABELED_EVENT], first: 50) {
    nodes { __typename
            ... on HeadRefForcePushedEvent { createdAt }
            ... on LabeledEvent { createdAt label { name } } } } } } }'

# Peer wave moved a PR-bound loop lane? Bind the live PR head and peer commits:
gh pr view <PR> --json state,headRefOid,labels,mergeStateStatus,reviews,comments
git log --oneline <known-head>..<live-head> --format='%h %an %ad %s'

# Loop finished "push landed after ownership failure; treated as published"?
# Confirm the PR exists at the logged head, then check whether review ran:
gh pr view <PR> --json headRefOid,reviews,labels,statusCheckRollup

# Tree dirty at start and clean now? Find the peer commit in your window:
git reflog --date=iso -6
git show HEAD:<path> | diff - <scratch>/saved-<path>   # isolate the delta you still hold
```

Rule: **redo never; audit, then finish the leftovers.** When a peer delivered or advanced the artifact, your remaining work is the delta between the delivered state and your contract — usually a few bookkeeping steps, not the implementation. When the delta is empty, the audit ends in a takeover report and a stop, not in a repeat mutation.

Rule: **an assigned review of a merged artifact ends as a read-only report.** Do not publish a review carrier, a label, or a verdict for an artifact that is no longer open. The reviewer-side delta is the report, not a rerun.

Rule: **a closed-unmerged artifact is superseded, not blocked.** Its close comment and timeline name the change that replaced it. Verify that the replacement merged, that the tracked issue closed, and that the delivered file or test exists on the default branch. Then report the supersession and stop. Do not reopen, rebase, or re-push the dead branch, and do not act on a label request for it.

Rule: **a loop terminal state is a claim about the loop, not the PR contract.** When a peer wave is active, bind the live PR head and issue state. Finish a missing review after a published push, and audit peer delivery before any relaunch.

Rule: **a peer commit can absorb your dirty baseline.** Save your own delta before any restore; audit HEAD against your saved artifact.

### Suggested Approach

1. **Re-read before every mutation.** Before a label swap, a merge, a review round, or a cleanup delete, take a fresh read of the PR and the issue. In one measured drive, a snapshot one hour old was wrong on all three queue items: one PR had advanced by a repair commit, one PR was already merged, one PR existed from a prior session the directive did not know about.
2. **Audit a peer completion instead of redoing it.** When a peer completes your review round or merge: bind the merged head and your head; compare content (`git compare` or file lists at both trees); verify forge coherence (merge commit reachable from the default branch, review carrier bound to the exact head, milestone, labels). Then enumerate the exchange's post-GO steps and check each one. In the measured drive, the issue-label swap was the step peers skipped on two of three issues — cheap to finish, invisible if you do not look. When one actor produced review and merge in the same round, record the reviewer-independence gap in the report; do not rerun the exchange to manufacture independence after merge. When you regenerate published diff or digest evidence, first match the publisher's documented command flags: a mismatch under different flags is a flags mismatch, not a content mismatch, and must not be reported as tamper evidence.
3. **Leave duplicate reviewers to the publication guard.** More than one review process can target one PR: yours, a prior session's, a peer lane's. Do not kill processes you cannot attribute — a killed foreign reviewer can still be mid-delivery. Delivery-on-exact-head guards withhold publication once the artifact is immutable (merged), and reviewers read from their own snapshots, so branch and worktree cleanup is safe while they run. Checking that a running reviewer reads from its own snapshot directory, not your worktree, is the precondition for cleanup.
4. **Keep a partial-scope issue open on purpose.** When the plan's decision table makes the merged PR partial, the PR body references the issue (`Refs`), and closure is wrong even though a review GO exists. Retain the plan-state label (the remaining scope is the same approved plan), post a lane-record comment naming the decision-table row that landed, what shipped, and what remains, and escalate the disposition (continue the same plan versus re-plan) to the coordinator. Do not switch the body to `Closes` to make a board row look finished — the forced close loses approved remaining scope and misreports the release.
5. **Clean up only with bound evidence.** After a squash merge, the lane branch's commits are not ancestors of the default branch; branch deletion is justified by merge evidence (merge commit, PR state), and worktree removal is justified by rule 3's snapshot check — never by branch name or a zero-ahead count.
6. **Test a task premise, then stop on a zero-delta takeover.** A single-task directive can arrive after a peer lane delivered it without a claim post. Verify the premise at the live forge before the first mutation: a rebase task is already done when `git merge-base <default> <head>` equals the default-branch head, and the PR timeline shows the peer's force-pushes after the approval-label timestamp. The forge mergeability field and a directive premise can each be stale; merge-base equality is the authority for "already based on the current default head". A rebased PR has no merge commit, so merge-base equality — not a compare against a merge commit — is the content-binding probe. Then audit the peer's handover comment (old head, new head, conflict resolutions, check claims) against the live forge: checks at the new head, the label retained, mergeable state, auto-merge state. If every contract step is delivered, including the report, the delta is empty: do not re-run the mutation to produce deliverables. A second rebase changes the head again, invalidates the peer's green checks, and duplicates the report. Report the takeover evidence (old head, new head, checks, label coverage) to your coordinator and stop. State in the record that an approval label delivered at the old head does not cover the new head, even while the label stays on the PR.
7. **Recheck the artifact state after strict evidence collection, and stop when the review target is no longer open.** A reviewer directive carries a target captured at issuance; a peer can merge the artifact between your target resolution and your evidence collection. Two signals prove the change: the strict collector reports that the artifact is not open, and a fresh forge read shows a merged state with a merge timestamp and a merge commit. When they occur, do not publish a review carrier. Most review protocols bind a carrier to an open artifact, so the carrier cannot exist, and any state label depends on a carrier that was never published. Do not score a partial review to imitate a verdict. The source has not changed: read-only inspection of the exact head tree is still valid evidence, so audit the merged content against the bound head and report it with an explicit no-score note, then stop. Also compare the published terminal carrier history: if the artifact already has a delivered terminal carrier at your exact head, a new carrier for the same head would duplicate a reviewer round.
8. **Treat a peer-reported PR number as a claim about state, and read the closure fields.** A peer session that asks for a mutation on a PR number can carry a premise that was true when the peer wrote it. Read `state`, `closedAt`, `mergedAt`, and `mergeable` together. `mergeable: MERGEABLE` does not prove `state: OPEN`. When the artifact is closed-unmerged, the premise is not "blocked"; it is superseded. Find the replacement in the close comment or the timeline, and verify that it merged, that the tracked issue closed, and that the delivered artifact is on the default branch. Report the supersession and stop, and name the replacement in the message to the peer so it can end its own branch. When an owner applies a gated label to a closed artifact, the label cannot unblock or merge anything: it can start `pull_request_target` workflows, and a check there can fail. Report that failure as noise on a closed artifact, not as a regression in the change.
9. **Reconcile a peer move on a PR-bound automation lane before relaunch or closure.** When an explicit-scope loop runs while a peer wave also pushes to its PR branches:
   - `worktree job failed: worktree creation failed: writer_transition` (or `writer_receipt`) while preparing the adopted worktree, followed by `3 consecutive git failures (cap 2)` and `finished failed (git_error)`, is branch or receipt contention, not proof that work was lost. Read the live PR head and compare it with the last known head. Inspect the preserved worktree and peer commits. If the peer already pushed, reviewed, or merged the PR, audit the delivery and finish only leftover bookkeeping. If the peer pushed a new head without review, continue the PR-bound review at that head. Do not relaunch the same item into the same contention without this read.
   - `push landed after ownership failure; treated as published (head=<sha>)` means the commit reached origin, but the loop treated the push as terminal and skipped PR review. Confirm the PR exists at the logged head, check its reviews and labels, and run or request the missing PR review. Continue the review and merge path. A loop finish is not a review verdict or a merge.
   - Re-read issue and linked PR state before every action. A peer wave can close or skip issues, merge PRs, or flip review labels while your list is stale. Record peer closures. Do not reopen them without an owner decision.
10. **Re-baseline when a peer absorbs the worktree's dirty baseline.** An assigned checkout can start with a prior attempt's uncommitted edits; a peer lane can commit and push them mid-session, moving the head inside your window. Detect it with `git reflog --date=iso` (a `commit:` entry in your window), `git show HEAD:<path>` equal to the start baseline, and a live forge head ahead of the recorded head. Save your own delta outside the worktree before any restore, reset, or checkout: after the peer commit, `git checkout -- <path>` keeps the peer baseline and deletes only your delta. Diff `HEAD` against your saved validated artifact to isolate your delta. If the peer resolved the threads and posted the round report, do not reopen a thread or push a commit for a residual tied to a resolved finding: finish only safe unclaimed bookkeeping (for example, remove a leftover closing-keyword token from a PR body), and name the residual for the fresh review. If the publication is incomplete, continue at the live head.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Act on a received status snapshot | Proceeded to author-response steps from a directive's state summary | The PR had already advanced one head and changed review state during the gap between snapshot and action | Fresh-read the forge immediately before each mutation; the snapshot is a hint, never state |
| Trust the merge to complete the exchange contract | Assumed a merged PR implies all post-GO steps ran | The issue-label swap had never executed on two of three merged items | On any takeover or adoption, enumerate the pipeline's post-GO steps and verify each one — merges complete code, not bookkeeping |
| Rely on the dispatch-time keyword rule alone | The partial-fix keyword rule (`Refs`, not `Closes`) was applied in the PR body, with no follow-up bookkeeping | The issue kept its full-scope plan state with no record of what remained; a later lane could not tell deliberate openness from abandonment | The keyword is half the rule; the issue-side record (lane-record comment, retained plan label, escalated disposition) is the other half |
| Act on a directive's mergeability premise | Accepted "this PR is conflicting and cannot merge" as current state and prepared the assigned rebase | The premise was minutes stale: a peer worker had already rebased onto the then-current default head, force-pushed twice, repaired the branch-caused check failures, and posted the required handover report; a redo would have changed the head again and duplicated the report | A directive premise is a claim, not state: prove it with merge-base equality plus the force-push timeline; when the audit delta is empty, verify the handover, report, and stop |
| Prepare a review carrier from the target-resolution result | Treated the open state from target resolution as current and continued into strict evidence collection | A peer merged the artifact about six minutes later; the strict collector rejected it as not open, and the publication and state-label helpers also refuse a merged artifact, so the prepared round could not be delivered | Recheck the artifact state at collection time; when it is merged, deliver a read-only audit report and stop instead of a carrier |
| Verify a peer-reported PR by mergeability and checks | Read `mergeable` and the check list for a PR number that a peer reported as blocked on a label, and surfaced the unblock command to the owner | The read omitted `state`, `closedAt`, and `mergedAt`; the artifact had closed-unmerged four days earlier because another change superseded it, so the blocking premise was false and the label could not unblock it | Read the closure fields with `mergeable`; `MERGEABLE` does not prove `OPEN`, and a closed-unmerged artifact is superseded, so find the replacement before you surface an unblock action |
| Relaunch at `writer_transition` or `writer_receipt` on an existing PR | Treated the worktree creation failure as an item failure and prepared a relaunch | A peer wave had pushed to the PR branch during the run, so the adopted worktree creation failed three times; the peer head carried the new commits | Read the live PR head and peer commits before relaunch; audit peer delivery or continue the PR-bound review at the new head |
| Treat a loop finish as completed delivery | Read `push landed after ownership failure; treated as published` as publication plus completion | The loop exited after implementation and skipped the PR review stage; the PR had no review verdict | Loop finish is not review or merge completion; confirm the PR at the logged head and run or request the missing review |
| Act on an issue list captured before a peer wave | Used the earlier open-issue snapshot while a peer wave merged PRs and closed obsolete issues | The live open set differed from the snapshot, and some tracked items were already closed or merged | Re-read issue and linked PR state before every action; record peer closures and do not reopen without an owner decision |
| Prepare per-finding commits by resetting the file to HEAD | Ran `git checkout -- <path>` to rebuild a clean baseline after a peer push | HEAD now held the peer commit with the pre-existing edits, so the restore silently discarded the session's own edit | Save your own delta before any restore; audit HEAD against your saved artifact after a head move in your window |

## Results & Parameters

### Configuration

```yaml
fresh_read_before: [label-swap, merge, review-round, cleanup-delete]
takeover_audit:
  - head-content-comparison          # your head vs the peer's merged head
  - forge-coherence                  # merge on default, exact-head carrier, labels
  - post-go-step-checklist           # label swap, auto-merge arm, closure keyword
  - independence-gap-record          # one-actor review+merge rounds go in the report
  - evidence-flag-reproduction       # match the publisher's documented flags before calling a digest mismatch
duplicate_reviewers: leave-to-publication-guard   # never kill unattributed processes
partial_closure:
  pr_body: "Refs #N (per the plan decision table)"
  issue: stays open; plan-state label retained; lane-record comment required
  disposition: escalate to the queue coordinator
cleanup_preconditions:
  branch_delete: merge commit bound and PR state MERGED
  worktree_remove: no live review process reads the worktree (check snapshot dirs)
directive_premise_check:          # at pickup, before the first mutation
  - merge-base-equality           # branch base == current default head proves "already rebased"
  - force-push-timeline           # head force-pushes vs the approval-label timestamp
  - handover-verification         # peer report claims vs live checks, labels, mergeable state
zero_delta_takeover: no second mutation; report old head, new head, checks, label coverage; stop
approval_label_coverage: binds to the exact delivery head; a rebase voids coverage while the label remains
review_target_state_check:            # at evidence collection, before a carrier is prepared
  detect: [collector-reports-not-open, forge-read-shows-merged-with-merge-commit]
  on_detect: report-only-audit-of-the-exact-head-tree; no carrier, no label, no score
  duplicate_guard: skip the round when a delivered terminal carrier already binds your exact head
peer_report_check:                    # before any mutation on a peer-reported PR number
  read: [state, closedAt, mergedAt, mergeable, labels]
  mergeable_does_not_imply: open
  closed_unmerged: superseded; find the replacement in the close comment or the timeline
  verify_replacement: [merged, tracked-issue-closed, delivered-artifact-on-default]
  on_verified: report supersession; name the replacement to the peer; stop
  forbidden: [reopen, rebase, re-push, act-on-label-request]
  gated_label_on_closed: no unblock; may start pull_request_target runs whose failures are noise
peer_branch_contention:
  loop_signatures:
    - "worktree creation failed: writer_transition"
    - "worktree creation failed: writer_receipt"
    - "push landed after ownership failure; treated as published"
  on_worktree_writer_failure:
    - read-live-pr-head
    - compare-peer-commits
    - inspect-preserved-worktree
    - audit-peer-delivery-or-continue-pr-bound-review
  on_published_without_review:
    - confirm-pr-at-logged-head
    - check-reviews-and-labels
    - run-or-request-missing-pr-review
  peer_closed_issue: record-closure; do-not-reopen-without-owner-decision
```

### Expected Output

- Zero re-implemented work and zero competing PRs for an intent a peer delivered.
- Every merged item's post-GO checklist verified or finished, with readbacks.
- A directive with a false premise ends as a verified zero-delta takeover report, not as a second mutation.
- Reviewer-independence gaps recorded where a peer round collapsed review and merge into one actor.
- Partial-scope issues stay open with a lane-record comment and an escalated disposition.
- Lane branches and worktrees removed only against merge and snapshot evidence.
- An assigned review of an already-merged artifact ends as a read-only audit report with an explicit no-score note.
- A peer-reported PR whose premise was closed-unmerged ends as a verified supersession report, not as a label, a rebase, or a re-push.
- A loop worktree `writer_transition` or `writer_receipt` failure on a peer-moved PR branch ends with a live-head audit or a review at the peer head, not a blind relaunch.
- A loop finish with `push landed after ownership failure; treated as published` ends with the missing PR review run or requested, not with an assumption of review or merge completion.
- A peer commit that absorbs a dirty prior-attempt baseline ends with a saved-delta audit, finished unclaimed bookkeeping, and any residual named for fresh review.

## Verified On

List the projects in which you tested this skill:

| Project | Context | Details |
| --------- | --------- | --------- |
| Large shared monorepo under a many-lane release wave | Serial drive of a three-issue queue, 2026-10-25; peers completed rounds or merges on all three items | Measured pass detail in [mid-drive-peer-completion-audit.notes.md](mid-drive-peer-completion-audit.notes.md) |
| Large shared monorepo under many-lane operation | Single-PR rebase-directive pickup, 2026-10-31; a peer had delivered the full contract about 30 minutes earlier | Zero-delta takeover detail in [mid-drive-peer-completion-audit.notes.md](mid-drive-peer-completion-audit.notes.md) |
| Repository with a bounded review-exchange protocol | Assigned round-1 review, 2026-11-01; a peer merged the artifact about six minutes after target resolution | Merged-artifact stop detail in [mid-drive-peer-completion-audit.notes.md](mid-drive-peer-completion-audit.notes.md) |
| Isolated delivery repository under parallel sessions | Peer reported a PR blocked on an owner-applied label, 2026-12-01; the PR had closed-unmerged four days earlier because another change superseded it | Supersession chain detail in [mid-drive-peer-completion-audit.notes.md](mid-drive-peer-completion-audit.notes.md) |
| Large shared repository under concurrent peer wave | Explicit-scope automation loop over PR-bound items, 2026-12-18 to 2026-12-21; a peer wave pushed to the same PR branches and closed issues mid-run | Peer-loop branch contention detail in [mid-drive-peer-completion-audit.notes.md](mid-drive-peer-completion-audit.notes.md) |
| Shared repository with a bounded review-round workflow | Review-round worktree, 2026-11-01; a peer committed and pushed the worktree's pre-existing edits mid-session | Dirty-baseline detail in [mid-drive-peer-completion-audit.notes.md](mid-drive-peer-completion-audit.notes.md) |

## References

- [ambient-partial-clone-lazy-fetch-read-hazard.md](ambient-partial-clone-lazy-fetch-read-hazard.md) — ambient read pricing while you audit: a partial checkout turns read-heavy commands into silent network I/O; keep bulk reads on an explicitly acquired immutable source.
- [shared-repo-interruption-yield-to-peer-pr.md](shared-repo-interruption-yield-to-peer-pr.md) — the resume-after-interruption sibling: inventory peer deliveries before redoing prepared work. This skill covers the active-drive case: the peer advances your artifact while you work.
- [stale-plan-already-resolved.md](stale-plan-already-resolved.md) — the premise-still-reproduces sibling for defect and plan artifacts; this skill adds the peer-completion branch of the same stale-premise family.
- [hephaestus-interrupted-implementation-lane-recovery.md](hephaestus-interrupted-implementation-lane-recovery.md) — salvage when a lane stopped before first publication.
- [hephaestus-automation-loop-branch-sync-drive-green.md](hephaestus-automation-loop-branch-sync-drive-green.md) — PR-bound loop recovery and drive-green invocation guidance; this skill adds the concurrent peer-branch contention signatures.
- [parallel-agent-swarm-dispatch-patterns.md](parallel-agent-swarm-dispatch-patterns.md) — dispatch-time keyword rule (`Refs` for partial fixes); this skill adds the issue-side bookkeeping that must follow the merge.
- [github-pr-review-record-void-repair.md](github-pr-review-record-void-repair.md) — repair of an already-published review carrier; the publication guard that withholds post-merge delivery is the safe side of the same boundary.
