# Notes: Restricted-Role Alert View Grants and Projection

## Source context

The source was a review cycle on a partitioned raw-telemetry retention change.
The review found these defects in the initial implementation:

- The alert daemon read a base policy table for inventory drift. The restricted
  read-only role had no grant on that table. The lane error handler swallowed
  the permission failure and recorded `unknown`, so drift alerts did not fire.
- The alert lane queried the full operator status view every tick. The view
  evaluated per-object minimum and maximum samples, recursive relation-size
  totals, default-partition row counts, dry-run joins, and action totals.
- The status view compared lifecycle status with one completed state. A second
  completed state still appeared as pending and added an incomplete refusal.
- The runbook overstated maintenance-record growth for execute mode.
- A fresh watermark row used generation `0` instead of the current generation
  when the writer did not update coverage.

## Implemented decisions

- Added an inventory-drift view and moved the alert drift query behind it.
- Granted read access on the status views, drift view, and policy metadata to
  both restricted reader roles. Registered helper execution grants in the
  migration and in the separate grant-refresh script.
- Added an alert-status projection view with only the alert fields. Added an
  oldest-only helper and limited retained-size work to budgeted raw objects.
- Changed every completed-state predicate to accept both partitioned and
  legacy-dropped states.
- Added real-database tests that set each restricted role and ran the exact
  alert and drift queries, plus a behavior test for the dropped state.
- Corrected the runbook to match dry-run and execute action writes.

## Verification limits

- Focused unit and contract tests passed locally.
- The real PostgreSQL module was skipped locally because the pinned service was
  not configured. CI owns the real-database role, grant, drift, and view tests.
- The source change fixed one consumer lane and one status view. Generalize the
  rule only to recurring restricted-reader view consumers with a swallowed
  error path or an expensive shared operator view.
