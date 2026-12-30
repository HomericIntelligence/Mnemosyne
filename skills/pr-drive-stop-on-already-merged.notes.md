# Notes: pr-drive-stop-on-already-merged

Supporting evidence for the main skill. Generalized; no repository, forge, or
session identifiers.

## Case record

A coordinator task instructed one full pull request drive: review the request,
fix every required finding, get the review verdict at the exact head, then enable
auto-merge, and record a lesson after the merge.

The first binding read, before any review work, showed:

- the pull request state was `MERGED`, with a merge timestamp from the same day;
- the forge returned a merge commit object identifier;
- the request carried the review GO state label, so a verdict was already
  delivered at the merged head; and
- a local ancestry check proved the merge commit was an ancestor of the default
  branch, and the merge parent matched the recorded base commit of the task.

The drive therefore had no open artifact. The correct response was to stop with
zero forge writes: no reviewer round, no author response, no status comment, and
no auto-merge request. The remaining task step was the lesson record, then the
session close per the already-complete rule.

## Distinction from adjacent rules

- A "check already shipped" rule for planning work asks whether a behavior
  already exists on the default branch before someone plans an implementation.
  This lesson asks about the lifecycle state of the review artifact itself.
- A merge-readiness rule checks checks, approvals, and conflicts for an open
  pull request before a merge. This lesson runs earlier and handles the terminal
  case, where no merge action is possible.
- A stale-premise rule re-checks a defect on the current default branch before a
  fix. This lesson re-checks the delivery state of the assigned artifact before
  any review write.

## Delivery-worktree evidence

The knowledge checkout was on a non-default branch, and its freshness could not
be refreshed through the normal resolver. The remote was reachable through a
read-only probe. The delivery worktree was therefore created directly from the
live default-branch tip object identifier. A first attempt that used the stale
local revision as the start point failed, because the helper could not resolve
that revision on the remote.

## Verification of this entry

- Frontmatter and section validation passed on the delivery revision.
- The main file is below the 30,000-byte editorial guideline.
- Duplicate search covered the corpus selector output and the nearest entries by
  intent; none decides the terminal-merged case for a drive task.
- Amendment v1.3.0 also added the post-merge terminal review carrier branch.
  Duplicate search found no entry that decides it: the ordering rule for an
  armed merge explains the cause on the author side, and this entry now decides
  how a merged-target drive reads the carrier timing.

## Re-bind after a wait

A CI-failure fix session classified 8 red checks on one promotion pull
request and found a second session driving the same artifact from the same
prompt. It stayed read-only and watched the default-branch tip and the
published-review count until both held unchanged for 25 minutes. That window
closed three times; on the third a push landed 1 minute later, and a fourth
push followed after a further 12-minute window.

On the final verification read the check rollup showed 161 successes and 0
failures, and the pull request carried the implementation-go label. Before
reporting the work done, a lifecycle re-read showed the pull request `MERGED`
17 minutes earlier, by the concurrent lane, and the run history showed green
against a head the waiting session never bound.

Disposition: the waiting session reported the delivered state instead of
claiming completion. The rule now requires the binding read again before any
work starts after a wait, and treats a post-wait green read as a possibly
stale signal until the lifecycle state confirms it.

## Readiness field on a terminal pull request

A rebase task instructed the session to read the lifecycle state and the merge
readiness at the start, and to stop only when the readiness value was ready. The
task also required a force-push and a status comment after the rebase.

The binding read showed the pull request `MERGED` and the readiness value
`UNKNOWN`. The readiness value did not match the stated stop condition, so a
literal reading of the task would have started a rebase. The merge commit was
already an ancestor of the default branch, and the local branch named for the
rebase held an old base commit that did not contain the pull request change.

Disposition: the session did not rebase, did not push, and did not comment. A
rebase would have dropped the change, because the default branch already had it.
The session restored the isolated checkout to the default-branch tip and deleted
its own unneeded local branch. It reported the merged state, the merge commit,
the ancestry proof, and the reason the readiness value did not apply.

General rule: the lifecycle state decides. A readiness field is a merge
computation for an open pull request. A terminal pull request can report a
non-ready or unknown readiness value at any time, and that value is not a signal
to start repair work.

## Squash-merged target at the start of a rebase-only drive

A rebase-only task said that its pull request conflicts with the default branch
and required a force-push and one status comment. The first binding read showed
the pull request `MERGED`. The forge reported a merge commit, the reviewed head,
the source branch name, and the implementation-go label.

The merge was a squash. The reviewed head was not an ancestor of the default
branch (`git merge-base --is-ancestor <reviewed-head> <default-branch>` exited
non-zero), while the forge merge commit was an ancestor. The merge commit
first-parent path list had five paths and matched the pull request file list
exactly. The remote reported no source ref. A diff between the reviewed head
tree and the merge commit tree listed 25 paths because it included
default-branch movement; that diff is not a scope proof.

Disposition: the session did not rebase, did not push, and did not comment. A
push would have recreated the deleted source ref for content already on the
default branch. The label stayed as delivered. The session recorded this lesson
and closed the task through its already-complete rule.

General rule: a squash merge makes a head ancestry test fail for content that
landed. Prove delivery with the forge merge commit, compare the merge commit
first-parent path list with the pull request file set, and treat a surviving
difference as new evidence.

## Post-merge terminal review carrier

A later drive session found a merged target whose terminal review carrier was
bound to the exact merged head, but its submit time was a few minutes after the
merge time. The carrier had a delivery note: the review completed at the exact
head before the merge notification arrived, a squash auto-merge was armed, the
merge completed when the last required gate passed, and the exclusive GO label
and zero open threads predated the merge.

The binding read showed the merge commit on the default branch, the GO label on
the pull request, the carrier's bound commit equal to the merged head, and the
linked issue closed. The session reported the carrier timing with its
explanation, then stopped with zero forge writes.

General rule: a review carrier submit time after the merge time is not proof
that the verdict followed the merge. An armed auto-merge fires on the last
required check and does not wait for the carrier publication. Read the carrier
binding and the exclusive state label, and record the delivery note when one
exists.

## Idempotent merge reply on a target that already merged

A delivery session drove a review-and-merge task after the review workflow had
opened the pull request. All checks on the head, including the required-checks
gate, were `COMPLETED` with conclusion `SUCCESS`. The merge contract for that
repository was the required check rollup, with no label gate and no approving
review object.

1. The readiness read (`mergeable` and `mergeStateStatus`) returned `UNKNOWN`
   in two reads five seconds apart, while the check rollup was green.
2. The merge command for the pull request answered with an already-merged
   reply and exit status 0. The pull request had merged asynchronously; the
   readiness fields were recomputing around a merge that had already landed.
3. The session did not retry the merge and did not post a blocker comment. It
   refreshed the local delivery checkout and proved the delivered content on
   the default branch by version, byte size, and rule text.

General rules:

- The readiness fields are not the lifecycle state. When they stay `UNKNOWN`
  after every check passed, read `state,mergedAt,mergeCommit`.
- A merge attempt on an already-merged target is idempotent. An exit-0
  already-merged reply is a delivery confirmation, not a failure.
- Prove the delivery on the default branch, by content or by the merge commit
  ancestry proof, before you report completion.
