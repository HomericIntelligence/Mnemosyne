# Notes: design document state machine consistency review

Supporting evidence for `documentation-state-machine-consistency-review.md`.
Main-file rules stay in the main file; this file holds generalized session
evidence.

## Composed-machine brief mismatch (privacy-generalized)

Context: a parent component-index plan required a complete lifecycle state
machine and composed four child sub-component pages. The issue text named a
stop-to-retired transition and stated that the code verified it. A child
lifecycle plan recorded the claim as a candidate mismatch, and the child plan
review verified the mismatch against the code.

Verification at the base commit:

- The lifecycle literal held five states, including a stopped state and a
  retired state.
- The only assignment that writes the retired state was one retire command
  branch.
- One target-domain guard rejected every lifecycle mutation on retired,
  draining, and stopped domains before the mutation dispatch.
- Therefore retire was reachable only from the states before the stop, and the
  stopped state was terminal.
- Other matches for the retired literal were reads or filters, and one belonged
  to an unrelated component.

Planning outcome: the parent plan required the composed machine to exclude the
stop-to-retired transition, to carry an in-page correction note, and to report
the mismatch in the PR description per the issue how-to. The correction note
had to stay at module level.

## Check sequence for a brief-prescribed transition

1. Find every assignment of the target state literal; confirm the sole write
   path.
2. Find the guard that evaluates the source states for that operation.
3. Confirm the child machine and any review verdict for the same mismatch.
4. Draw only the reachable transition and record the correction note.
