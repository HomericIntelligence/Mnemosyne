# Notes — runtime-group-rebind-after-reinit

## Verification evidence

Two checks ran on the host before the fix was shipped:

- `git apply --check` on the merged patch stack overlay (the full stack on
  the pinned upstream source, resolution and anchors verified).
- `py_compile` on the changed files, plus the engine-side focused unit lane —
  345 passed, 3 skipped.

The sibling unit tests that cover the new rebind cannot run on the host
(the host lacks the runtime-source dependency set); they run in the
in-image CI lane. The live cross-node restore proof was not completed in
this turn; the rebind covers the crash signature found in a failed restore.

## Source details and caveats

- The crash signature is one diagnostic of this defect class, not a
  requirement. Any post-rebuild failure that names a group or handle as
  unusable is a candidate for the same branch.
- The rebind must cover the CPU arms of each cache layer separately from the
  device arms; a check on one arm alone does not cover the other.
- Storage linkers and the linked storage backends keep their launch-time
  references; they are re-created on the next cold boot and are out of the
  minimal fix scope.

## Boundaries

- Out of scope: launch-time-only paths with no rebuild (the failure mode is
  a stale reference, not a bad allocation).
- Out of scope: filesystem artifacts surviving a supervised restart
  (see the companion lesson on stale-worker-state guards).
