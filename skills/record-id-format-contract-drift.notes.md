# Notes: record-id-format-contract-drift

Supporting evidence for the main entry. All names, hosts, paths, job identifiers, and counts are generalized. Example ID values are synthetic.

## Source case shape

- A platform service published an endpoint record for a long-running operator process. It stored the scheduler step number taken from its own process environment (a bare number).
- A reconciliation component read live steps from a scheduler query that returns dotted step IDs (`<job>.<step>`), and compared recorded against observed IDs with exact string equality.
- The two forms never matched. Every pass reported the same false "tracked but not running" style mismatch. The mismatch survived a slot switch and a job restart because the format gap was structural, not stateful.
- Second-order damage: because no operator step was ever observed, the duplicate-detection and handover-tolerance logic never saw an operator row and stayed blind. A noisy report hid a detection gap.
- The record field had exactly one non-test consumer, verified by a whole-repository survey. That made reader-side normalization safe.
- The writer's value came from an environment variable the platform does not control. Changing the writer would have altered a published record shape (a cross-release concern) and still not fixed already-published records.

## Fix shape (generalized)

- Reader-side trailing-component match, scoped by the parent job ID.
- Bare "42" matches "1234.42". Dotted "1234.42" vs "1234.86" does not match; both-dotted requires full equality. Bare "42" vs "142" does not match; the near-miss guard is an explicit test case, not an afterthought.
- None handling stays exact on both sides.
- Behavior-first tests used the real production shapes on both sides, not agreeing synthetic fixtures.

## Verification limits

- The fix was verified by focused tests and a read-only simulation against the production record shapes.
- Live report convergence was left to the next deployment and was not observed in-session.