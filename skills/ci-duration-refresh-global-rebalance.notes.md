# Notes: CI Duration Refresh and Global Rebalance

This file is not part of normal retrieval. It contains privacy-safe supporting evidence for [ci-duration-refresh-global-rebalance.md](ci-duration-refresh-global-rebalance.md).

## Sanitized evidence sequence

- A timing repair reduced the original over-budget shard and preserved all tests, but a later hosted run exceeded the wall budget on another shard. The second repair reduced that shard, then exposed a smaller overage elsewhere. A global candidate computed from all shards and both comparison runs passed the complete hosted matrix before merge.
- The first candidates optimized only the failing shard and its receiver. New duration weights changed start order and contention, so their estimates did not hold globally. The final candidate used a conservative overhead from the worst relevant run and gave each affected shard an explicit margin.
- Every candidate preserved test coverage, static assignments outside the intended moves, test bodies, thresholds, and integration markers. No unexecuted test received an invented duration.
- Duration refreshes retained out-of-profile measurements and run provenance. Runs that failed their wall-budget gate supplied timing data only; they were never represented as passing evidence.
- Local affected-shard evidence used the hosted worker count and toolchain. Host-only files and commands that hosted CI did not provide were isolated narrowly after the exact differences were proven. Broader isolation attempts were rejected and were not counted as green evidence.
- Auto-merge was initially enabled before complete hosted evidence existed and caused fix-forward work. The final timing change remained unmerged until every hosted shard and the aggregate gate passed.

## Decision boundaries

- Use complete failed-run manifests for measurement, not for acceptance.
- Compute candidate moves from current and comparison-run case sums, worker counts, and conservative overhead. A local pass on edited shards does not prove the matrix.
- Keep a concrete safety margin. Do not interpret a near-budget estimate as robust.
- Keep environment isolation limited to proven hosted absences. Never hide a failing product path to manufacture parity.
- Treat the complete hosted matrix as the merge gate for timing changes. Local evidence is supporting evidence only.

## Related guidance checked

- `ci-shard-partition-proof` covers exact-once node coverage, not wall-time scheduling.
- `over-budget-changed-test-integration-marker` covers per-test budget classification and run-level variance, not assignment rebalancing.
- `plan-proof-time-budget-measured-runtime` covers proof-time ceilings for validation commands, not duration-weight scheduling or merge gating for a shard matrix.
