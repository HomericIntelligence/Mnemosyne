# Git Branch State Triage and Recovery Notes

Supporting cases for
[`git-branch-state-triage-and-recovery.md`](git-branch-state-triage-and-recovery.md).

## Case Index

| State/case | Source | Verification | Result |
| --- | --- | --- | --- |
| Corpus branch superseded after consolidation | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-branch-state-triage-and-recovery.md) for Mnemosyne `feature/myrmidon-merge-triage` | verified-local | Three-way counts and content proved old originals were absorbed |
| Unrelated-history branch | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-branch-state-triage-and-recovery.md) for Mnemosyne `skill/debugging/fixme-todo-cleanup-v2` | verified-local | Content already on main; classified orphan/superseded |
| Diverged BF16 fix | ProjectOdyssey [issue #3088](https://github.com/HomericIntelligence/Odyssey/issues/3088), [PR #3197](https://github.com/HomericIntelligence/Odyssey/pull/3197) | verified-local | Reset to remote tip and cherry-picked intended fix |
| Squash-merge false positives | ProjectHephaestus [issue #1041](https://github.com/HomericIntelligence/Hephaestus/issues/1041), [#1282](https://github.com/HomericIntelligence/Hephaestus/issues/1282), and [#1335](https://github.com/HomericIntelligence/Hephaestus/issues/1335) | verified-local | Message/content search proved all branches subsumed |
| Selective replay after premature merge | LLM360/Inference360 [PR #460](https://github.com/LLM360/Inference360/pull/460) and [PR #462](https://github.com/LLM360/Inference360/pull/462) | verified-ci | Missing commits replayed; artifact rebuilt and exact-head review passed |
| Uncommitted follow-up on merged branch | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-branch-state-triage-and-recovery.md) for anonymized issue #907 / PR #908 | verified-local; CI pending at capture | Stash moved to fresh branch and signed commit |
| Closed PR replacement | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-branch-state-triage-and-recovery.md) for the anonymized closed-PR recovery case | verified-local | Recovered head published as replacement when reopen refused |
| Contaminated stacked child | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-branch-state-triage-and-recovery.md) for anonymized PRs #399/#400 | verified-ci | Parent rebased; child rebuilt with exact leases |
| Bulk retirement bound to fresh remote enumeration | Anonymized grouped decommission session | verified-local | Remote-only five-commit series archived before deletion; foreign mid-operation objects reported and preserved; zero-ref proof in both namespaces |
| Parallel-rewrite partial supersession in a rebase | Anonymized internal PR session | verified-local | Per-intent-unit proof found one surviving behavioral check after the resolved diff read empty; the surviving unit shipped as one minimized commit on current trunk |
| Rebase task on a PR merged before work started | Anonymized internal rebase session | verified-local | `state=MERGED`, `mergeStateStatus=UNKNOWN`, source ref deleted; path-scoped diff against the squash merge commit read empty; no rebase and no push |
| Tracking-ref tip read after a refspec-only fetch | Anonymized coordinated multi-lane delivery session | verified-local | The fetch updated `FETCH_HEAD` only; the tip statement was stale by dozens of merges until an unqualified fetch and the forge branch API rebound it |
| Closed PR replacement after head-fork deletion | Anonymized internal session | verified-local | Owner deleted the head fork; both PRs auto-closed and `gh pr reopen` returned `GraphQL: Could not open the pull request (reopenPullRequest)` even after a same-named fork was re-created, because the PRs' head binding pointed at the deleted repository identity. Recovered each head from the surviving local clone, verified tips matched the recorded `headRefOid` values, pushed to the new fork, and opened replacement PRs linking the closed ones as superseded |
| Bulk local-only branch inventory cleanup | Anonymized single-maintainer automation repository | verified-local | 137 local branches reduced to 85. 52 retired: 16 by `git branch -d` where ancestry held, 36 by backup ref plus `git branch -D`. 30 merged branches stayed undeletable because worktrees held them. 52 branches with no PR and 2 with open PRs were kept |
| Owner-mandated bulk retirement of tidy leftovers | Anonymized single-maintainer repository; delegated branch tidy with per-branch rebase failures, user-directed cleanup directive | verified-local | 222 of 439 branches deleted (217 remain). Keep set: 216 worktree-attached branches, trunk branches, and 8 open-PR heads. Zero deletion errors. Deleted-branch→SHA map written before the delete; restore path `git branch <branch> <sha>` |
| Remote bulk retirement with batched exact leases | Anonymized single-maintainer automation repository; owner-mandated cleanup with a parallel cleanup active | verified-local | Batched exact-lease pushes skipped already-gone heads, preserved a branch created afterward by active work, and backed up deleted local, remote, and orphaned tracking refs under a retired namespace with a branch-to-object map |

## Detailed Verification

The large Mnemosyne consolidation case compared skill counts at merge-base, branch, and main. The
branch grew while main intentionally shrank through consolidation; branch-only files were old
originals, not unreleased features. The destructive reset followed a preservation stash and direct
content review. The reusable rule is the three-way classification, not the repository-specific
counts.

For the Inference360 replay, the old PR merged while final remediation was active. The follow-up
started at current trunk and replayed only two missing commits, retaining concurrent trunk semantics.
The source-addressed Warden artifact was rebuilt, its digest checked, local validation reported
1,189 tests with 9 skips and 85.10% coverage, and nine exact-head checks plus an independent GO
review covered the final head before merge.

The stacked-child recovery preserved dated backup refs, rebased the parent first, rebuilt the child
on that new parent, and used explicit force-with-lease publication. Local suites and GitHub
CI/CodeQL passed. This is why the main workflow distinguishes parent-relative child verification
from trunk-relative PR verification.

The bulk-retirement case retired one group of classified-superseded fix branches and one
parallel-implementation branch whose tracked issue had already been fixed upstream as a strict
superset. Local branch deletions were complete and archived when the final remote enumeration found
a retired name still on the remote with five commits that no local ref had ever fetched; those
commits were exported as format-patches before the remote name was deleted. A new stash created
mid-operation by a parallel automation stream matched the cleanup pattern but was foreign to the
approved disposition list, so it was reported and left untouched. The reusable rule is to bind
execution to a fresh two-namespace enumeration, not the repository names.

The parallel-rewrite case carried three test commits whose hunks all conflicted with a trunk
replacement that had landed after the branch. Resolving each hunk with the trunk side produced a
zero-line diff, which first suggested full supersession. The per-unit proof separated four
intents: two assertion corrections that trunk had already pinned more strongly, one selector-list
rename that named a test trunk never had, and one positive-path ownership check that trunk had
dropped when it replaced the stale test with a negative gate. The trunk suite had no check of the
same assertion targets, and the branch test copied onto the current trunk tree passed together
with trunk's replacement tests. The branch was reset to trunk and re-proposed as one commit that
held only the surviving check and its selector entry. The reusable rule is to classify per intent
unit, not per hunk, and to treat an empty resolved diff as a signal to search for discarded
units, not as proof of obsolescence.

The refspec-fetch case came from a multi-day, multi-lane delivery drive with worktrees on several
hosts. One lane ran `git fetch origin refs/heads/main` and then read `git rev-parse origin/main`
to decide whether the trunk had advanced. The fetch updated `FETCH_HEAD` only; the tracking ref
still named a commit from the previous day, so the lane's status read "trunk unchanged" while the
forge had already merged the lane's own prerequisite pull requests (found later from the merge
order and file-level deltas of the merge commits). The corrected procedure is mechanical: run an
unqualified `git fetch origin` or a fetch with an explicit destination mapping before any read
that carries a decision, and bind every published tip claim to the forge branch API
(`gh api repos/<user>/<repo>/branches/<branch> --jq .commit.sha`) so the record cites forge
truth, not a local ref. The reusable rule is that a fetch form and the ref it refreshes are a
pair: verifying one without the other produces confident stale records.

The bulk local-only inventory case exposed a gap between an ahead count and shipped state. The
repository held 137 local branches, of which 51 carried commits ahead of trunk even though their
pull requests had already merged by squash. Only 16 branches were true ancestors of trunk, so
`git branch -d` could prove redundancy for those alone. Classifying the remainder by live pull
request state split them into 50 branches with a merged or closed PR and 52 with no pull request in
any state. The no-PR group was kept because an ahead count cannot distinguish "never landed" from
"landed outside a PR", and one of those branches may hold the only copy. Deletion ran as backup
ref plus `git branch -D` for the committed groups, giving 51 recoverable refs. A worktree-held
branch refused deletion by name and path, which kept 30 branches that the classification had
marked removable; freeing them would have required a worktree operation outside the requested
scope. Between two invocations, a parallel session created a new branch, staged workflow edits, and
The deletion changed the count invariant: the owner-mandated double-check after a delegated
branch tidy ended with a residual set the delegation could not rebase. The session computed the
keep set once, as set operations over three enumerations, rather than per-branch pull-request
triage:

1. Trunk and protected names (`main`, a release-trunk branch).
2. Worktree-held branches from `git worktree list --porcelain` (each `branch` line is a full
   ref, so the `refs/heads/` prefix was stripped first).
3. Open-pull-request heads from `gh pr list --json headRefName`.

The residual set was the difference between the full branch inventory and the keep set. Every
deleted branch fell in no keep class: no worktree held it, no open pull request named it as a
head, and it held no trunk role. Because the deletion used `git branch --delete --force`, the
recovery binding is the `<branch> <sha>` map written to durable storage before execution. The
deletion ran as one operation and every branch line printed a success marker; the after-state
enumeration confirmed that exactly the keep classes remained. Two tooling constraints surfaced
during verification: on macOS BSD userland `xargs -a` and GNU-only `grep -P` are unavailable, so
candidate lists were validated by diffing set enumerations instead of single-shot extraction.

The numeric record that reproduces the troughing invariant: 439 branches before, 222 deletions,
217 branches after, with zero retention errors from the set arithmetic.

The remote bulk-retirement case extended the owner-mandated keep-set rule to remote heads, local
heads, and orphaned non-origin remote-tracking refs. Before deletion, the pass wrote backup refs
in a dedicated retired namespace and a durable branch-to-object map. Deletion pushed small
batches, each with one exact `--force-with-lease=refs/heads/<name>:<oid>` per ref and the matching
deletion refspec. A concurrent cleanup removed many heads between setup and execution; the fresh
live enumeration skipped heads already gone or moved, and a branch created after the enumeration
by active work was reported and preserved rather than matched by pattern. Local deletion used
`git branch --delete --force` after the backup, so worktree-held branches still refused deletion.

## Provenance

- Delivery branch: `skill/branch-retirement-bulk-leases`
- Delivery base: `c0ad8155c4ae0cb84e2d1ec6de05f1f9c50f19d6` (remote default-branch head; local checkout was one unrelated commit ahead)
- Old/new version: `2.10.0` → `2.11.0`
- Delivery branch: `skill/branch-retirement-tidy-leftovers`
- Delivery base: `c5f230c50dd29bda0d3f11b8cbe6714f0b50d54c` (default branch revision, verified write mode)
- Old/new version: `2.9.0` → `2.10.0`
- Superseded main SHA-256 (v2.9.0):
  `0aa2e028faa2d9a8a85e59efa9e31a5a7d67fe8271b5d908fac5de68b1c3852b`
- Superseded notes SHA-256 (v2.9.0):
  `0f0164f421ab2f86d3a8f16b5d56ca1a927685dab4eabf375f5fa000cd4b0e6f`
- Old/new version: `2.6.0` → `2.7.0`
- Amendment base: `d33ae7500bbfe9fe029b606420bcdd1708692fb3`
- Amendment base: `7558d40d2c5c2d286e09eedd75de310ed79e4bb8`
- Old/new version: `2.4.0` → `2.5.0`
- Superseded main SHA-256 (v2.4.0):
  `2515e31050ecb7affe88e3d9b3e091ce136810f96b6724cbe27c74379e4c62a9`
- Amendment base: `188d710bc0b0bc1ba873402133fea0d79c61a300`
- Old/new version: `2.3.0` → `2.4.0`
- Superseded main SHA-256 (v2.3.0):
  `c1050972f2a4d5ebd51c55be6853341945f2d220708b5494ec297dce2c236511`
- Superseded main SHA-256 (v2.2.0):
  `9ad2da87fd8f543f492e4cc55bdb4d7ddbbf507621a9f9e69517a7bc54011e29`
- Amendment base: [`f0bdfba1`](https://github.com/HomericIntelligence/Mnemosyne/blob/f0bdfba13c2feddcbcc79d07570606574b3b3011/skills/git-branch-state-triage-and-recovery.md)
- Old/new version: `2.2.0` → `2.3.0`
- Prior superseded main SHA-256 (v2.1.0):
  `3905c17e3854940abc1637f44b305046bf8a4702f292b6a8bc51b1f4357ddd24`
- Amendment base: [`b61956fd`](https://github.com/HomericIntelligence/Mnemosyne/blob/b61956fdcafdc99cdd890be62ff1b6988c3fe306/skills/git-branch-state-triage-and-recovery.md)
- Old/new version: `2.1.0` → `2.2.0`
- Prior superseded main SHA-256:
  `6d115b78ee3f13728871ea289351e746c7933f10e2269e32cddeed02e0330b08`
- Issue #3335 base: `1ae0cb498e5250c341c2a4bf585f97e2a28060af`
- Old/new version: `1.8.0` → `2.0.0`
