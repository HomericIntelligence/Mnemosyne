# Notes: Issue Review — Verify a Universal Invariant Claim and Its Cited Test

Privacy-safe supporting evidence for [issue-review-universal-invariant-claim.md](issue-review-universal-invariant-claim.md).
This file is not part of normal retrieval. Details are generalized.

## Source session

An independent issue-plan review, round 1 in a bounded plan exchange (2026-10). The plan was a
tests-only residual plan: it said the reported production defect had already merged and that only
behavior tests remained. Its evidence block claimed that every deployment context on shared
storage declared an infrastructure group allow list, and it cited a named invariant test as
coverage that existed at the base. It also stated that the target test module ran in the
pull-request profile inventory.

## Observed evidence

- The configuration directory held seven contexts matched by the invariant test's glob. Six
  declared the allow-list field; one sibling registered before the field was introduced declared
  none. The plan named the six declaring files.
- The cited invariant test globbed the same pattern and asserted the allow-list on every match.
  With the sibling lacking the field, the assertion failed for that file.
- The newest completed scheduled (nightly) run of the default branch had failed with many
  failures, including that exact invariant test and its assertion message naming the sibling.
- The target test module was listed in the scheduled tier list, not the fast pull-request tier
  list, so the green fast gate had never selected it.
- The review published a round-1 NO-GO with two required accuracy findings (false universal
  claim plus stale green coverage; false merge-gate tier claim) and one non-blocking
  line-citation nit. The plan's mechanism evidence (merged change ancestry, cited source lines,
  validators) was verified independently at the base.

## Decision boundary

- Required finding: the plan itself states a false universal claim, or cites a named test as
  existing green coverage while the newest scheduled run fails on that test.
- Residual risk only: a red scheduled run on surfaces the plan does not claim and the issue does
  not require.
- Non-blocking: a line-number drift where the symbol and the claim remain unambiguous.
- A module in the scheduled tier cannot be described as covered by the pull-request gate; state
  the merge-gate coverage limit.

## Limits

- Repository names, file names, group identifiers, run identifiers, comment identifiers, and
  failure counts from the source session are withheld. Reads are read-only; no test or
  implementation run is claimed. Treat the glob enumeration, tier-inventory read, and
  newest-scheduled-run check as general.
