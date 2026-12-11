# Notes: Discovery Candidates Seed from the Authoritative Config

Supporting evidence for `discovery-candidate-seed-from-config.md`. Counts and paths are
generalized — no private host identifiers, paths, or credentials appear in this file.

## Case: a second cluster's rows were silently skipped (PR #7291)

A laptop tunnel discovery seeded its probe with one hardcoded shared-volume record path and two
candidates for that one root. A second cluster publishes its gateway record under a different
shared-volume layout, so the probe never found its rows. Every row for the second cluster was
skipped with the same reason — "no readable record" — and no error was raised.

Evidence: the discovery output showed the first cluster's rows wired and the second cluster's
rows skipped. The record for the second cluster was republished under a different public-volume
root (a symlink to a `prod/` record, the production deployment), and the service logins could
read it through the same ssh path. No second-cluster row ever reached the registry, so that
cluster's models were unreachable from the laptop.

Fix: the probe now seeds candidates for every covered instance — the original root candidates
plus the second root's (cluster-level and `prod/`). After the fix, the discovery reported every
second-cluster row (both service logins) as wireable, and the full re-wire armed the second
cluster's forwards for all logins with its production deployment healthz.

## What the fix changed

- One hardcoded root pair in the probe body became four candidates (two per covered instance).
- The discovery output, not the probe's own exit code, is the final check: every expected
  instance must appear, and a skipped row is a defect in the probe, not an absence of data.
- The fix was verified live, not only in review: the discovery listed every second-cluster row
  before arming, and healthz confirmed the deployment through each new forward.

## Lesson recap

A hardcoded candidate list is a promise about the instance that supplied the sample. Verify it
against every covered instance — once, at design time, before the first discovery.
