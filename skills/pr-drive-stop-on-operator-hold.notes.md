# Notes: pr-drive-stop-on-operator-hold

Supporting evidence for the main skill. Generalized; no repository, forge, or
session identifiers.

## Case record

An automated coordinator dispatched one full pull request drive: review the
change at the exact head, repair findings, obtain a positive verdict, enable
auto-merge, and record a lesson after the merge. The dispatch carried generic
hard constraints, including "rebase if the branch conflicts", and an escape
clause: post one blocker comment and stop when a positive verdict is not
reachable.

The first binding read, before any review work, showed:

- the title began with an on-hold marker;
- the body warned "do not merge" and recorded an operator decision with a date:
  the default branch must keep an existing base input and its wide lineage, and
  the change under review moved the base to a new lineage;
- the body listed four conditions that must be met before revival;
- the record carried a non-approval state label from an earlier review round;
- the pull request head had moved after that last review;
- the forge reported the branch as conflicting with the default branch; and
- a tree comparison proved the structural conflict: the default branch still
  carried the held base input, and the pull request replaced it with a different
  file so that the old lineage could no longer be built.

The linked requirement issue was still open and its latest activity worked
within the held constraint. The driver verified the default-branch tree, the
head state, and the linked record, then posted one blocker comment with the
exact blocker, the structural conflict, the unmet conditions, the review and
merge state, and the revival path recorded in the hold. It performed no review
round, no rebase, no push, no label change, and no auto-merge request.

The coordinator's escape clause said to post one comment with the exact blocker
and stop. The driver did so and stopped.

About two weeks later, the owner closed the pull request without a merge. The
close comment said the default branch already carried the new lineage through
other merged changes and kept the old lineage in service. That closure confirmed
the hold was a real owner decision, not stale or foreign text, and that the stop
was correct.

## Distinction from adjacent rules

- The terminal-state stop rule handles a pull request that is already merged or
  closed at the binding read. This rule handles an open pull request that is
  held by a recorded operator decision. The open state alone does not continue
  the drive.
- The conflicting co-issued instructions rule handles two instructions in one
  turn that contradict each other. This rule handles a dispatch instruction
  against a recorded operator decision stored on the artifact record.
- The shared-token decision-hold rule asks for a missing decision and holds a
  claim. This rule handles a decision that is already recorded and forbids the
  merge.
- The planning premise rule covers a recorded owner decision that rejects a plan
  before implementation. This rule is the pull request drive and merge-state
  branch: the current branch is compared with the default branch to prove the
  structural conflict, and the drive ends with one blocker comment.

## Verification limits

The source session used a source-review boundary only. It ran no local
validation and no continuous-integration check before the stop. The evidence in
this note is the forge record read, the immutable tree comparison, and the later
closure record. No review carrier was published, so the review exchange at the
parked head stayed unstarted.
