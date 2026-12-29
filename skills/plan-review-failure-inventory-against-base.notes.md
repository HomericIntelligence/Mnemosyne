# Notes: Plan Review — Failure Inventory Against the Bound Base

Supporting evidence for `plan-review-failure-inventory-against-base.md`. The main skill holds the
rules; this note keeps the generalized incident shape.

## Incident shape

An independent reviewer assessed an issue plan that was a verification-and-closeout plan on
already-delivered behavior. The plan bound a base commit equal to the default-branch head, named
one in-scope stale contract test as the only diff, gated on four named test nodes, and routed a set
of out-of-scope failures derived from a diff between a pre-merge hosted run and a post-merge hosted
run.

What the review measured at the bound base:

- The run window contained several commits, not only the blamed merge.
- The newest hosted run on the default branch had a head that was an ancestor of the base, and its
  failed set was larger than the plan's window diff.
- A detached-worktree run of the affected module at the base failed one more out-of-scope test than
  the plan's residue statement named; that test entered the hosted set between the plan's newer
  cited run and the newest run.
- One routed anomaly was already resolved at the base by a later alignment commit that was an
  ancestor of the base, and it was absent from the newest run's failed set.
- One attribution was window-level only: a different window commit changed the exact function under
  the routed test.
- The plan's numeral "four more new failures" contradicted the five tests listed in the same
  paragraph; the measured set diff showed five out-of-scope failures beside the in-scope one.

## Outcome

Round 1 published one minor required finding on the residue and anomaly accounting. The diff, the
gate, and the closeout sequence were verified separately and were not the finding. The author
corrected the residue statement and routed list in the plan, and round 2 reached GO.

## Evidence limits

The local module run, the hosted job-log fetches, and the ancestry checks were read-only reviewer
evidence at one bound base commit. Exact node names, run identifiers, and commit identifiers stay
in the source repository's own records and are omitted here.
