---
name: pr-drive-post-merge-closeout-steps
description: "Complete the remaining post-merge steps of a pull request drive when the target is already merged, and decide and prove the issue-link state before you submit the PR. Use when a drive task starts or resumes after the merge, and you must decide whether to stop with zero forge writes or to close the documented closeout steps: confirm merge and issue closure, post the merge summary, and record the lesson. Also use when you open a drive PR and must decide whether the body closes its issue with a standalone 'Closes #N' or keeps it open with 'Refs #N' because the plan defers evidence, a deploy, or an operator step to after the merge; prove the link with closingIssuesReferences before you submit. Also use when a review step completes after the merge, so a prepared change has no branch to receive it, when a review that began before the merge completes after it with a defect finding and no code change, or when a fix committed locally after the merge must be proven present in the merged tree."
category: ci-cd
date: 2026-10-31
version: "1.3.0"
user-invocable: false
sharing: public
verification: execution-observed
tags: [pull-request, merge-state, review-drive, post-merge, closeout, lesson, zero-writes, resumption, execution-observed, late-fix, deleted-source-branch, content-equivalence, merged-tree-check, closing-keyword, closingIssuesReferences, refs, issue-link]
---

# Post-Merge Closeout Steps for a PR Drive

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-31 |
| **Objective** | Start a merged pull request drive at its first unfinished step, and decide between a zero-write stop and the documented closeout writes. |
| **Outcome** | Operational. A merged target with an unfinished closeout step needs the remaining writes, not a stop. |

## When to Use

- You open a drive pull request and must decide between `Closes #N` and `Refs #N`.
- The brief, the issue, and the plan disagree on whether the merge must close the issue.
- The body discusses the closing keyword, quotes it, or drops it into a code span.
- A drive task starts or resumes and the first binding read shows `state: MERGED`.
- The drive instructions name steps that run after the merge, such as a confirmation of the merge and the linked issue, a merge summary comment, or a lesson record.
- You must decide between a zero-write stop and the remaining closeout writes.
- A prior session merged the pull request, but you cannot tell which closeout steps it finished.
- The linked issue may still be open, closed as not-planned, or unlinked.
- A review that began before the merge completes after the merge with a concrete defect finding and no prepared code change.

## Verified Workflow

### Quick Reference

Pick the link state from the plan, then prove it with the API before you submit.
After the merge, bind the merge state and read the closeout evidence before you write:

```bash
# 1. Decide: a standalone line closes the issue; a Refs line keeps it open.
#    Use Closes only when the merge must complete the issue.
# 2. Prove the actual link state before you submit. totalCount 0 means no link.
gh api graphql -f query='query { repository(owner: "<owner>", name: "<repo>") {
  pullRequest(number: <number>) { closingIssuesReferences(first: 10) { totalCount } } } }' \
  --jq '.data.repository.pullRequest.closingIssuesReferences'

# 3. Bind the merge and its head.
gh pr view <number> --repo <user>/<repository> \
  --json state,mergedAt,mergeCommit,headRefOid,closingIssuesReferences

# 4. Read the linked issue state.
gh issue view <issue> --repo <user>/<repository> \
  --json state,stateReason,closedAt

# 5. Find which closeout writes already exist.
gh pr view <number> --repo <user>/<repository> --json comments \
  -q '.comments[] | "\(.createdAt) \(.author.login): \(.body[0:200])"'

# 6. With a merge commit, prove that a prepared change reached the merged tree.
#    A squash merge rewrites commits, so an ancestry test says no.
git fetch origin <default-branch>
git rev-parse <merge-commit>:<changed-path>
git rev-parse <default-branch>:<changed-path>
```

### Suggested Approach

1. **Choose the link state from the plan, not from the brief template.** Use `Closes #N` when
   the merge must complete the issue. Use `Refs #N` when the plan or a recorded decision defers
   evidence, a deploy, or an operator step to after the merge. An issue that must stay open
   needs `Refs`, and the PR body states why. When two sources disagree, follow the latest
   approved plan and the recorded decision, and say so in the PR body.
2. **Prove the result with `closingIssuesReferences`.** A body-text search is a hint, not
   proof. GitHub does not link a closing keyword inside a code span, so a backticked `Closes #N`
   in explanatory prose can make a body grep report a link the forge does not have. Confirm
   `totalCount` against the outcome you chose.
3. **Do not cite superseded approaches as current guidance.** A withdrawn review finding, an
   earlier plan revision, or a prior PR can set a precedent that a newer decision replaces.
   Read the authority record before you copy it.
4. Treat `state: MERGED` as proof of the deliverable. Do not review the code, rebase,
   push, or enable auto-merge.
5. Separate the steps of the drive task into delivery steps and closeout steps. Delivery
   steps are review, repair, checks, and merge. Closeout steps run after the merge. They
   are the merge confirmation, the linked-issue check, the merge summary, and the lesson.
6. Stop with zero forge writes only when every closeout step is already complete, or when
   the drive task lists no closeout steps. A "stop when already merged" rule governs delivery
   work. It does not cancel a closeout step that the task requires.
7. Read the evidence for each closeout step. For the issue check, require
   `state: CLOSED` with the expected `stateReason`. A merge does not always close a linked
   issue: the reference can be missing from the merge target, a closing keyword can be
   absent, or the keyword can sit in a code span and never link.
8. Write only the missing closeout items. Prefix each comment with the drive marker that the
   task defines. Do not repeat a summary comment that already exists.
9. Run the lesson step through its own workflow. It needs an isolated worktree, a duplicate
   search, and its publication path. Do not treat the post-merge comment as the lesson.
10. Report the terminal state, the merge commit, the link state before the merge, and the exact
    closeout steps you completed.
11. If a review or repair step finishes after the merge, treat the merge as a delivery boundary,
    not a stop. The source branch is usually deleted, so a local commit cannot push. Check three
    things before you call a change lost or delivered:

- Prove the merged content for every path the prepared change touches. A squash merge
  rewrites commits, so an ancestry test reports absent content as missing. Compare the
  blob at `<merge-commit>:<path>` with the branch blob. If they differ, the change needs a
  new branch and a new pull request. A local commit that holds the change is complete work.
  Keep it and report its commit identifier.
- Report local work separately from delivered work. A local commit proves nothing about
  the merged tree. A green required check at the source commit proves nothing about the
  merged tree either.
- Name a path you cannot prove. A file-mode change on an unchanged file, such as an
  executable bit, does not show in a text comparison. A whole-tree search shows absence, but
  a presence claim needs a metadata read at the merge commit.

A late review can report a finding instead of a prepared change. Do not reopen the merged
pull request, post a new verdict, or re-apply the review-state label. Leave the merged review
record as issued. Put the finding in one focused follow-up issue with its reproduction, the
affected merged commit, and acceptance criteria. Add a short link comment on the merged pull
request only when traceability needs it; a blocker comment adds no value. If the finding
contradicts the merged review, state the contradiction in the follow-up issue. The zero-write
[stop rule](pr-drive-stop-on-already-merged.md) applies when a drive reaches an already-merged
target at its first binding read; this branch applies when a review was in flight before the
merge and produced new information after the merge.

If the linked issue is open after the merge, record that finding on the pull request or look
for an authorized owner. Do not close an unrelated issue to make the state look complete.

Use the main rule when the request is ambiguous: a merged pull request whose closeout
steps are complete needs no comment. A closeout comment adds no value when no reader must
act on it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read "do not stop at a verdict" as delivery-only | Planned to stop at the merge and skip the remaining closeout steps | The task named closeout steps after the merge, so a stop left required work undone | Read the full step list and complete every step that the task names |
| Called the post-merge summary comment the lesson step | Treated one summary comment as both the merge record and the lesson | A short merge summary is not a durable, duplicate-checked lesson entry | Run the lesson workflow as a separate operation with its own delivery path |
| Tested ancestry to prove a fix was delivered | Ran `git merge-base --is-ancestor <fix-commit> <default-branch>` after the merge | A squash merge rewrites the source commits, so the test said "not delivered" for a change that was in the merged tree | Test the content at the changed paths. Compare the blob at the merge commit with the branch blob |
| Planned to push a post-merge fix | Prepared a push to the pull request source ref | The merge deletes the source branch, so no ref exists to receive the push | Hold the fix as a local commit. Offer a new branch and pull request, and report the commit identifier |
| Followed the brief template's `Closes` against an approved plan that deferred evidence | Pointed the merge at an issue whose criteria needed operator logs and a deploy | The merge would close an issue that still had open acceptance work; the plan and a recorded decision required `Refs` | Choose the link keyword from the plan, state the reason in the body, and prove it |
| Wrote an explanatory sentence with a backticked closing keyword, then grepped the body | Body grep matched, so the body text reported a closing link | GitHub does not link a keyword inside a code span; the API reported zero linked issues | Prove the link with `closingIssuesReferences`, not with prose search |

## Results & Parameters

### Configuration

Decision table for the link state:

| Situation | Body line | Proof |
| ------- | ------- | ------- |
| The merge completes every acceptance criterion | `Closes #N` on its own line | `closingIssuesReferences` contains `N` |
| The plan defers evidence, a deploy, or an operator step to after the merge | `Refs #N`, with the reason in the body | `closingIssuesReferences` is empty |
| Policy gate requires a literal `Closes #N` line | `Closes #<split issue>` plus `Refs #N` | `closingIssuesReferences` contains the split issue only |

Decision table for a merged target:

| Observation | Decision |
| ------- | ------- |
| Merged; no closeout step is named in the task | Stop with zero forge writes |
| Merged; every named closeout step is complete | Stop with zero forge writes |
| Merged; the linked issue is open or closed with an unexpected reason | Record the finding; do not close an unrelated issue |
| Merged; a named closeout step is incomplete | Complete only the missing steps |
| Merged; the merge commit is absent from the default branch | Treat delivery as unproven; re-check the forge record |
| Merged; a ready change has no local commit yet | Create the change now, in an isolated worktree at the merge commit. Then report it as local work |
| Merged; a local commit holds a change and the source branch is deleted | Compare the changed paths at the merge commit. Prove delivery or name the missing change with the local commit identifier |
| Merged; a whole-tree search shows a change is absent, but the change could be file metadata | Report the missing change with a local commit. Do not edit the shared checkout to add it |
| Merged; an in-flight review finishes with a defect finding and no prepared change | Open one focused follow-up issue; do not reopen the pull request or post a new verdict; add a short link comment only if traceability needs it |

### Expected Output

A closeout report contains:

- the chosen link keyword and the proven `closingIssuesReferences` result;
- the observed state, merge timestamp, and merge commit;
- the linked issue state and its closure reason;
- each closeout step and its evidence;
- each local-only change with its commit identifier, or the merged-tree comparison that
  proves its delivery;
- a late review finding in one focused follow-up issue, with no duplicate verdict and no
  reopened merged pull request; and
- the lesson outcome, with a pull request link or a recorded limit.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Agent session | Pull request drive that resumed after a merge | [Case notes](./pr-drive-post-merge-closeout-steps.notes.md) |
| Agent session | Drive PR that used `Refs` under an approved plan and proved it with the API | [Case notes](./pr-drive-post-merge-closeout-steps.notes.md) |
| Anonymized software setup | Independent review completed after the merge with one edge-case defect finding; the merged GO record stayed as issued, one focused follow-up issue tracked the defect, and the merged pull request received only a short link comment. | The review started while the pull request was open; the merge completed first. The review found no merge-blocking issue and reproduced the edge-case defect on the merged head. |

## References

- [Stop a PR drive when the target is already merged](pr-drive-stop-on-already-merged.md)
- [Check if already shipped before writing a plan](planning-check-already-shipped-before-planning.md)
- [Label-gated workflow re-run replays the old payload](github-auto-merge-ci-gating-merge-method.md)
- [Automation review authorization: CI boundary](automation-review-authorization-ci-boundary.md)