# Notes: pr-review-behind-base-merge-result-verification

Supporting evidence for the main skill. Generalized from review sessions.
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

## Generated lockfile conflict-resolution audit (2026-12-30)

A dependency-update pull request had a NO-GO review because a required
dependency audit failed on one unchanged transitive package. The target branch
later merged a fix for that package. The pull request then merged the fixed
target and resolved the conflict in its generated lockfile.

Verification against the new signed merge head:

- The merge parents were the prior reviewed head and the fixed target tip. The
  merge signature was valid.
- The comparison from fixed target to merge head had the same package-version
  and dependency-edge delta as the comparison from the original base to the
  prior head. The branch updates were preserved.
- The comparison from prior head to merge head was exactly the comparison from
  original base to fixed target: the vulnerable transitive package moved to the
  fixed release. The target fix was preserved.
- The dependency manifest was byte-identical at all four revisions. No artifact
  entry changed without its package version, no extra dependency edge appeared,
  and the pull request changed no path outside the generated lockfile against
  the fixed target.
- All required checks passed on the exact merge head, the review thread count
  was zero, and the fresh terminal verdict was GO.

The session did not observe a broken merge. The semantic rule records the
shortcut that the review rejected: a green target-branch scan, a valid lockfile
shape, and a small file diff do not prove that both parents survived the
conflict resolution.

Limits: one observed dependency-only merge. The method applies to generated
lockfiles whose package and dependency graph is available in a deterministic
format. The manifest and artifact checks are part of the rule even though this
case had no differences in those sets.
