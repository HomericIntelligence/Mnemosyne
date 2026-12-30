# Notes: pr-drive-post-merge-closeout-steps

Supporting evidence for the main skill. Generalized; no repository, forge, or session
identifiers.

## Case record

A coordinator task instructed one full pull request drive: read the current state, classify
the failure, rebase if needed, deliver a verdict at the exact head, merge, then confirm the
merge, post one summary comment, and record a lesson.

The first binding read, before any content work, showed the target was already `MERGED`. A
previous session had merged it. All required checks had passed at the merged head. The
merge commit was recorded, and the linked issue was `CLOSED` with reason `COMPLETED`.

The review-state label at the merged head recorded the delivered verdict. The full state
read, the checks list, the merge record, and the issue record all agreed.

The drive therefore had no delivery work. It did have closeout work: the comment history
held no merge summary, and no lesson record existed. The correct response was to post the
one missing summary comment, then run the lesson workflow separately, with an isolated
worktree and a duplicate search.

## Case record, second: a fix prepared after the merge

The first case bound a drive that met the merge at its first read. The second case met the
merge in the middle of review work. A full review of a long-lived pull request found three
defects and delivered signed commits that fixed two of them. The owner then rebased the
branch, applied the gating label, and merged. While the review answered the last open
thread, a forge read showed `state: MERGED` and a deleted source branch.

Evidence that the merged tree held the fixes:

- The last two review findings were verified by content, not by an ancestry test. The
  squash merge puts the source commits outside the default branch.
- A whole-tree search over the changed paths returned zero hits for the removed artifact.
  The same search showed the build-reading names that the fix introduced.
- The one finding that did not reach the merge was a comment-only correction. The review had
  committed it locally after the merge. The source branch no longer existed, so a push had
  no ref. The local commit was kept, and the reply named it as local work outside the merge.

Attribution of the default-branch red came from the failing set, not from the merge color.
A required aggregate gate failed at the merge commit. About 28 of 32 shards failed. Most
failures were one signature: a directory created at the runner umask reaches a mode check.
Other failures were in files the merged change never touched. None of the failing signatures
was in a file the merge changed.

## Case record: pre-merge link state (amendment 1.2.0)

A drive brief carried a template that told the lane to use `Closes #N`. The issue's
approved plan, and a newer recorded decision on that issue, required `Refs #N` instead:
two acceptance criteria needed operator logs and a deploy that ran after the merge. The
drive PR used `Refs` and stated the reason in its body.

The PR body also explained the decision in prose and wrote the closing keyword inside a
code span. The author then checked the body text with an anchored `grep` for a closing
line. The grep found that sentence and suggested a closing link. The forge reported
`closingIssuesReferences.totalCount = 0` for the PR. GitHub does not link a keyword that
sits inside a code span, so the issue stayed open as the plan required.

Measurements (generalized):

- Body text with one standalone closing line: anchored `grep` count `1`.
- Body text with only a backticked mention: anchored `grep` count `0`, grep status `1`.
- The API check on the PR with the backticked mention: `totalCount` `0`.

A superseded review finding, withdrawn under a later authority reframe, had suggested
"other invocations are unsupported" as a closure branch for a related help-text defect.
The owner decision that resolved the issue instead required the behavior. The lesson:
cite the authority record, not the withdrawn finding.

## Case record: late review finding after merge (amendment 1.3.0)

An independent review started while a pull request was open. The pull request merged before
the review completed. The merged head already had an independent GO review and the review
state label. The late review reproduced one edge-case defect and found no merge-blocking
issue.

The lane did not post a duplicate verdict, reopen the pull request, or change the label.
It opened one focused follow-up issue with the reproduction, the affected merged commit, and
acceptance criteria. It added one short link comment on the merged pull request. The merged
GO record stayed as issued. The defect was real but outside the merge-blocking scope, and
the follow-up issue owned it.

Boundary: the zero-write stop rule applies when a drive finds an already-merged target at
its first binding read. This case applies when a review was already in flight before the
merge and produced new information after the merge.

## Duplicate and adjacent-rule evidence

- A sibling "stop on already merged" rule decides the zero-write stop. That rule applies when
  every closeout step is complete. It does not decide what to do when a named closeout step
  is unfinished. This entry adds that decision branch.
- A "check already shipped" rule for planning asks whether a behavior exists on the default
  branch before someone plans an implementation.
- A merge-readiness rule checks checks, approvals, and conflicts for an open pull request.
- A label-gate rule explains that a re-run replays the old label payload. It does not cover
  the post-merge steps.
- A branch-state recovery entry owns the merged-before-local-work proof: stop before a
  rebase, and compare content when commits were rewritten. This entry owns the different
  decision: a change prepared after the merge. It records where the change stands and
  reports local work as local.
- A post-merge failure-attribution entry owns the parent-commit comparison for a red default
  branch. This entry only records the classification in a closeout report.
- A review-admission rule is gated on a standalone closing line and an
  orphan check. It does not decide when a plan requires a deliberate non-closing link.
- A batch-shipping rule and an epic-sequencing rule check the PR body bytes for a policy
  gate. They treat the body as the policy input, not as proof of the forge link state.
- A resume rule uses the linked-issue API after a merge. This entry now owns the same
  check before submission, so the decision has one owner.

## Verification of this entry

- Frontmatter and section validation passed on the delivery revision.
- The main file is below the 30,000-byte editorial guideline.
- Duplicate search covered the corpus selector output and the nearest entries by intent.
- The second case applied the content-equivalence test to two fixes and caught one absent
  change. It checked the changed paths at the merge commit and the default branch, and found
  a comment-only correction that the merge did not include. The check compares documents byte
  for byte, so a comment change cannot hide a missing code change.
