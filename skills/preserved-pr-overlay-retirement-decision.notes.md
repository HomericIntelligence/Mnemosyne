# Preserved PR Overlay Retirement Decision — Notes

Supporting evidence for the main skill. Source details are generalized. No
internal identifiers, paths, or issue references are stored here.

## Source of the lesson

- A closed preservation draft pull request kept three unintegrated files: one
  standalone merge module and two test files. After a rebase, the overlay was
  not part of the default branch.
- A follow-up issue asked three questions: whether the merge-readiness
  behavior was still necessary, whether it duplicated current code, and what
  tests and review made integration safe.
- The evidence package:
  - A merged change had already delivered the same merge-readiness behavior,
    including head-scoped checks, pagination, and unique paginated results.
  - A later architecture cutover removed the standalone module and made the
    new owning subsystem the sole automation owner.
  - The preserved module did not import on the current default branch because
    a helper module had moved.
  - No console entry point for the module remained.
  - The overlay's data fetch omitted pagination, and a required review
    finding on the preservation pull request flagged the omission.
- The decision: do not re-integrate the three files. Record the
  non-integration decision in one architecture decision record, add the index
  row, and keep preservation-branch deletion as a separate authorized cleanup
  after merge.

## Verification

- Evidence checks passed: the delivery commit and the deletion commit were
  found in history; the preserved path was absent; no reference to the retired
  module name remained in source or tests.
- Focused decision-record structural tests passed: 4 tests.
- Focused documentation validation tests passed: 34 tests.
- The decision change added no code and no tests. The behavior is already
  guarded by the current code and its existing tests.

## Limits

- The local knowledge checkout used for discovery reported a freshness limit:
  its local revision was not an ancestor of the upstream revision, so the
  helper could not fast-forward it. Discovery kept the validated local
  revision.
- The delivery worktree was created from the upstream default-branch tip
  resolved by the remote check before the change was written.
- Open pull requests in the knowledge repository were inspected during
  discovery. None targeted this intent or the new skill path.
