# Notes: CI Gate Removal Preserve Test Cadence

Supporting evidence for
[ci-gate-removal-preserve-test-cadence.md](ci-gate-removal-preserve-test-cadence.md).
Identifiers are generalized. No internal paths, hostnames, or account details
are recorded.

## Measured case

A repository with an explicit test-tier inventory: a pull-request list and a
nightly list that together partition every root test module, plus a promotion
profile that selects the complete inventory. The pull-request workflow runs
only the pull-request profile. The nightly workflow runs only on its schedule
and on the default branch.

The change deleted a wrapper validation gate whose command table ran selected
pytest modules, a shell syntax check on deployment scripts, a pinned linter
call, and one diagnostic node with a process-wide 180-second timeout and a
one-case JUnit XML proof.

### Review round 1 result

The round-1 reviewer found that four modules in the gate command table were
listed in the nightly tier only:

- one module for a governance-rule suite,
- one complete deployed-artifact suite,
- one node in a scheduler integration module,
- one node in a deployment-context coexistence module (the timed diagnostic).

The pull-request profile selected none of them, so the gate was their only
per-pull-request runner. The review returned NO-GO with one required major
finding: the change record claimed that all affected modules keep their
checks, and it named only the linter and shell syntax losses. The finding
offered two closure options: correct the record with the four modules, the
lost deadline, and the lost proof artifact; or keep per-pull-request execution
for the four modules.

### Chronology of the closure

1. The author first corrected the record only (closure option 1): it named the
   four modules, the 180-second deadline, the one-case JUnit proof, and the
   loss of per-pull-request execution, and it dropped the false claim.
2. The owner then chose restoration (closure option 2). The branch moved the
   four modules from the nightly list to the pull-request list, added the
   timeout plugin to the development dependencies, put a 180-second timeout
   mark on the timed diagnostic, added a self-test that asserts the mark and
   its argument, and replaced an inverted tier expectation with a parametrized
   test over the four modules through the inventory loader and profile
   selector.
3. The default branch had already moved one of the four modules to the
   pull-request list in its own change. After the branch merged the default
   branch, the branch-versus-base diff moved three modules and kept the fourth.
   The record was corrected to describe that delta.
4. An independent round-2 review confirmed the closure and returned GO. The
   artifact merged after green hosted checks.

### Measurements

Measured locally at the change head, with the locked development environment:

| Selection | Result | Pytest wall time |
| --- | --- | --- |
| Governance-rule module plus two single nodes | 125 passed | 55.2 s |
| Complete deployed-artifact module | 38 passed, 2 failed | 20.0 s |

The two failures were pre-existing on the host: a reviewed file mode on a
deployment script differed on the host checkout, and a pristine baseline
worktree failed the same two tests. Hosted shards passed them.

## Diagnostic cues

- The changed-path selector classified the gate as path-selected. The tier
  runner selects by profile, so the swap changes the trigger too: a moved
  module runs on every pull request, and only the promotion profile still
  runs it on the nightly side.
- The gate command table is the complete list of modules the gate ran. A
  module absent from the table did not contribute to the lost per-PR coverage.
- The timer wrapper in the old gate was process-wide around one node. The
  test-level mark enforces the same call-phase bound for that node; setup or
  teardown hangs fall outside it. Name that narrowing if it matters.
- The tier runner moved the module list entries cleanly because the inventory
  enforces disjoint lists and a full partition of root modules; a broken move
  fails the loader before any shard runs.
- The hosted test job already produced and uploaded a shard JUnit file when it
  ran the tier runner with a JUnit path. The dedicated one-case proof artifact
  was a gate-only construct and did not return.

## Limits

- Single measured case. The wall-time cost of the move was measured on one
  host for one module set.
- The record-only closure was reviewed and accepted in a later round, but the
  owner chose to restore execution before delivery; the record-only path was
  not delivered alone.
