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

## Persisted lifecycle anchor check (privacy-generalized)

Context: an independent round-1 issue-plan review of a component architecture
page for a durable store. The page documents a recording lifecycle from intent
through observation and reconciliation as a complete state machine and must
verify its states against the current code and tests. Repository name, issue
number, symbol names, and file paths are withheld by policy; the state sets
and the comparison result are the useful invariant.

The plan anchored the lifecycle states on a code enum from a scalar module.
The review ran three comparisons at the plan's pinned base commit:

1. Read the enum definition and list its members. The enum held six members:
   intended, applied, observed, reconciled, failed, uncertain.
2. Read the schema declaration for the durable state table (a migration) and
   list the values its check constraint permits on the state column. The
   constraint permitted exactly the same six values.
3. Inventory the other state columns in the same schema: the operation state,
   attempt state, generation state, claim state, and target observation state.
   Each column belongs to a sibling subject and a sibling document page. None
   belongs to the recording-lifecycle machine.

The enum and the stored state column are two declarations. The review accepted
the enum as the anchor only after the schema constraint matched it
member-for-member; if they differed, the documented machine would misstate the
durable state the store can hold.

## Why the persisted-state order matters

- Read the persisted constraint before you accept the enum. A code enum that
  agrees with the diagram can still disagree with the stored state column.
- Treat sibling state columns as scope boundaries. A lifecycle page that lists
  every state column in the schema claims sibling ownership.
- When the page prose must stay at module level, the three-way comparison and
  the column inventory stay in the review record, not in the page.

## Limits

The persisted-state check ran against one schema revision at a pinned base
commit. A later migration that widens or narrows the state constraint requires
the same comparison again.
