# Path-Independent Published Tree — notes

Privacy-safe supporting evidence for `path-independent-published-tree`.

## Pattern

A published archive tree carries a publication test that scans every file for
private literals (a storage root, a username, a home directory, a project
name). A branch touches the tree and its first per-head CI run fails on a
violation that predated the branch. The fix is the smallest one that makes the
tree pass without loosening the guard:

- Replace the private literal with a placeholder of the same kind of value.
- Guard tests that need optional local evidence with a skip guard keyed on the
  placeholder's existence.
- Keep the non-evidence assertions reachable.
- Do not weaken the check, drop the tests, or merge with the violation
  outstanding.

## Evidence details (privacy-safe)

- Repeated scan fragments found in a published test file: a shared-storage
  mount root and a username. The scan failure was surfaced by a single
  publication test, not by the tests themselves.
- The same file had an `importorskip` guard for an optional package. A second
  import failure was handled by leaving the import optional and keeping the
  test runnable; the optional-evidence path needed a separate skip guard.
- The same class of problem appeared in a sister file: an optional snapshot
  path in a module-level constant and a helper that constructed paths from
  it. Both files were fixed in the same commit and the publication check was
  re-run at the pushed head.
- The fix did not touch the publication test or the workflow. The check's
  scope was unchanged.

## Verification limits

- The check was verified locally and at the pushed head. No remote run
  confirmed the result at a later date in this session.
