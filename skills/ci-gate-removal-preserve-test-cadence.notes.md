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

## Second measured case (container-image scan job)

A private repository whose pull-request workflow carried a per-pull-request
job that built a container image and reported its build timing, plus a scan
step over the built image. The change deleted that whole job because it was
redundant with another gate. The removed job ran no pytest modules, so the
tier-cadence audit found no lost pre-pull-request test execution; the removal
was different in kind, not in degree.

The deletion was paired with a fix to a known dependency vulnerability
inside the image's bundled package tree: the vulnerable package was pinned at
the fixed version in the image definition, the attribution notice was updated
for the pinned version, and the fix was documented alongside the image.

### Review round 1 result

An independent reviewer returned GO with one finding: the PR body and the
docs had not stated that the removed job was the only CI scan of the image.
The residual posture was local verification only. The author updated the PR
body and the docs to state that explicitly. That was the only required fix;
the scan loss was then named in the record.

### Chronology of the closure

1. The PR removed the job, its wrapper script, and three test files whose
   only subject was the removed job: two wrapper-script test files and one
   file of step-level regression tests for the removed job's scan-adjacent
   step. Tests of surviving modules and steps were kept.
2. Review round 1 found that the docs and PR body had not stated the residual
   posture. The fix named the loss in the PR body and in the docs, including
   that no CI scan of the image remained.
3. Re-run hosted checks were green on the corrected head, and the change was
   enqueued through the merge queue rather than merged directly.

### Why this case is distinct

The first case is a cadence problem: modules that lost per-pull-request
execution through the gate are re-tiered or named. This case is a posture
problem: a removed check carried a security scan of an artifact that no other
check carried, so the loss must be named in the PR body itself and the body
must not claim redundancy. The record-only closure of the first case does not
cover the second case — same intent, different decision branch.

## Limits

- Single measured case. The wall-time cost of the move was measured on one
  host for one module set.
- The record-only closure was reviewed and accepted in a later round, but the
  owner chose to restore execution before delivery; the record-only path was
  not delivered alone.
- The second case is one measured repository and one removed check. The shape
  of the deletion and the review finding generalize, but the missing-scan
  audit is not itself an automated check; it remains a human audit against the
  workflow file's job list.
