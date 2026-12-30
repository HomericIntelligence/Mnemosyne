# Notes: pr-review-behind-base-merge-result-verification

Supporting evidence for the main skill. Generalized from one review session.
Repository names, pull-request identifiers, field names, and file paths are
omitted under the privacy rules.

## Evidence chronology (2026-11-01)

1. Round 1 reviewed a pull request whose branch was behind its target. The
   review verified the branch delta against the branch base: code, tests, and
   documentation agreed. The verdict was a pass.
2. A correction review re-examined the same head against the current target.
   The target had advanced past the branch base and removed a configuration
   field. The branch still passed that field, and the strict loader of the
   target raised during construction of the merged configuration. A second
   defect surfaced in the same merged tree: the branch added a test module that
   no merged inventory row covered.
3. The pass verdict was withdrawn and replaced with a fail verdict that cited
   the merged-tree evidence.
4. Round 2, later the same day, reviewed a different behind-base pull request
   with the merge-result procedure: a detached worktree at the bound target
   commit, a real merge of the bound head, and focused checks against the
   merged tree (configuration loading and inventory enumeration). The merge was
   clean, the checks passed, and the terminal pass verdict cited both lenses.

## Why the rule generalizes

- A branch validates itself against the base that it was cut from. Only the
  merge result composes the branch with the target advance, so only the merge
  result can exhibit base-drift failures.
- The failing contracts are computed behavior: a strict loader fails during
  execution, and an inventory check counts merged files. File reads at the
  endpoints cannot produce either result.
- The materialization is cheap and disposable: one worktree, one merge, and a
  bounded check set. The verdict quality gain is large relative to the cost.

## Limits

- The evidence comes from one Python codebase with strict configuration models
  and registry-based test inventories. The method applies wherever merged
  behavior is computed; the concrete check set is project-specific.
- A clean merge result is not a substitute for the target repository's own
  required checks. It is reviewer-side evidence about the composed tree.
  Merge gates stay governed by repository policy.
- Forge mergeability is a signal, not behavior evidence. Use it to decide
  whether to materialize a merge; do not read it as a verdict.

## Read-only forge audit after target-side remediation (2026-12-30)

A dependency-update pull request changed only workflow action pins. Its prior
exact head failed a required repository-wide dependency audit because the
target lockfile was not changed by the pull request. The contribution did not
introduce the failing dependency. A separate target-side change updated the
lockfile. The pull request author then merged the fixed target into the pull
request, which created a merge head with the prior reviewed head as the first
parent and the fixed target tip as the second parent.

The review was read-only. It did not create a worktree or change repository
state. Verification against the exact merge head found:

- The forge reported a valid signature and the expected parent order.
- The comparison from the fixed target parent to the merge head changed only
  five workflow files with 14 one-line action pin and version-comment updates.
  Both upstream tags resolved to the pinned commits.
- The comparison from the prior reviewed head to the merge head contained only
  target-side commits and paths. No reviewed workflow path changed.
- The merged lockfile blob identifier equaled the identifier at the fixed
  target parent and at the current target. It selected the remediated
  dependency version.
- All 24 check runs attached to the exact merge head completed with success,
  including the dependency audit and required aggregate gate.
- Review threads were zero. The exact-head verdict changed from NO-GO to GO.
  No merge was performed.

Disposition: this amended the canonical skill with a read-only forge branch.
The branch binds the contribution to the fixed target parent, binds the target
advance to the prior head, compares affected blob identifiers, and requires
fresh exact-head required checks before clearing a prior target-side NO-GO.

Limit: the source review did not run a local merge-tree command or local test
suite. The verdict used the forge comparisons, blob identity, exact-head hosted
checks, and thread state. Evidence level: `verified-ci`.

## Base-refresh merge commit audit (2026-11-30)

A reviewed branch was refreshed by an author-created merge of a five-commit
target advance. The prior reviewed head and the target tip were the merge
parents. Verification against the pushed merge head:

- `git merge-tree --write-tree <prior-head> <target>` reproduced the committed
  merge tree exactly.
- The first-parent diff contained 13 paths. Every path was byte-identical to
  the target, and `git diff <prior-head>..HEAD` touched only those target-side
  paths.
- Every path outside that target-side set was byte-identical between the prior
  reviewed head and the merge head.
- The full non-cluster suite passed 3,047 tests with 19 skips, and exact-head
  CI passed all nine jobs.
- A fresh independent review returned GO for the new head.

This branch audits an already-pushed refresh. It differs from the reviewer-side
materialization above, which creates a disposable merge worktree before a
verdict.
