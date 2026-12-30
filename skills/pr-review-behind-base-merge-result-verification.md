---
name: pr-review-behind-base-merge-result-verification
description: "Verify the merge result of a pull request that is behind its target before a terminal verdict. Use when the branch delta passes on its own base, the target advanced past the branch base, the branch already contains a target-refresh merge commit, or the review must bind integrated behavior such as strict configuration loading, registries, or test inventories. Also use for a read-only review of a base-refresh merge head when local worktree materialization is not used, or when a prior NO-GO came only from a target-side required gate that the refresh now fixes."
category: tooling
date: 2026-11-01
version: "1.2.0"
user-invocable: false
verification: verified-live
tags: [pr-review, merge-result, stale-branch, base-drift, base-refresh, merge-tree, byte-identity, worktree, read-only-review, forge-api, target-side-blocker, strict-loader, registry, terminal-verdict]
---

# PR Review Behind Base: Verify the Merge Result

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-01 |
| **Objective** | Bind the integrated behavior of a pull request that is behind its target: verify a real merge result before a terminal verdict. |
| **Outcome** | Successful. Branch-internal verification passed while the merged tree failed a strict contract. Merge-result verification found the defects, and a later review confirmed a clean merge result for a pass verdict. |

## When to Use

- A pull request is behind its target branch, and the review must publish a terminal verdict, such as an approve, gate, or merge decision.
- The branch delta is internally consistent: its code, tests, and documentation agree at the branch base.
- The target advanced past the branch base with changes that touch the same surface: removed or renamed fields, moved modules, changed registries, or changed inventories.
- The behavior under review is computed, not stored: a loader, a registry, or an inventory check derives it from the merged tree.
- A prior NO-GO came only from a required target-side check that failed on an unchanged path, and a target-side change now repairs that condition.
- The review is read-only and cannot create a local worktree or merge commit. Verify the pushed base-refresh merge through forge records instead.

Do not use this skill to classify the scope of a behind-base branch. Use the
contribution-scope rule in the references for that decision. Do not use it to
select a diff lens; use the two-dot and three-dot rule.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind both revisions and the true diff lens.
git rev-parse <target-oid> <head-oid>
git merge-base <target-oid> <head-oid>     # MB: what the branch really builds on
git diff "$MB...<head-oid>" --stat         # branch contribution

# 2. Read the target advance for interactions with the branch surface.
git log --oneline "$MB..<target-oid>"
git diff "$MB..<target-oid>" --stat -- <branch-paths>

# 3. Materialize the merge result in an isolated worktree.
git worktree add --detach <merge-path> <target-oid>
git -C <merge-path> merge --no-ff --no-edit <head-oid>

# 4. Verify the merged tree, then discard the worktree.
git -C <merge-path> status --short         # conflicts are findings
# run the focused contract checks against <merge-path>
git worktree remove <merge-path>
```

### Base-Refresh Merge Commit Audit

Use this branch when the branch already contains an author-created merge commit
that brings the target into the reviewed branch.

1. Bind the merge commit's parents: the prior reviewed head and the new target
   tip.
2. Prove the merge result is reproducible from those parents:
   `git merge-tree --write-tree <prior-head> <target>` must equal
   `git rev-parse HEAD^{tree}`. A different tree means manual conflict
   resolution; switch to `pr-rebase-conflict-resolution-patterns`.
3. Prove the merge changed only target-side content.
   `git diff --name-status <prior-head>..HEAD` must list only paths added or
   changed by the target advance, and each listed path must match the target
   blob exactly: `git diff --quiet <target>..HEAD -- <path>`.
4. Prove the reviewed delta is unchanged. Every path outside the target-side
   set must be byte-identical between `<prior-head>` and `HEAD`;
   `git diff <prior-head>..HEAD -- <reviewed-path>` must be empty.
5. Re-run the whole applicable call path on the new head: focused tests, the
   full applicable suite, exact-head CI, and a fresh independent review. A
   clean merge and green CI do not prove the reviewed delta survived.
6. Treat any difference in the merge tree, a target-side file, or a reviewed
   file as a finding. Do not accept the refresh from file counts, a
   conflict-free status, or a green run alone.

### Read-Only Base-Refresh Verification

Use this branch when the review cannot create a local worktree or must not change repository state. Use forge records for the exact merge head and its parents.

```bash
# Bind the head, its parent order, and its signature state.
gh api repos/<owner>/<repo>/commits/<merge-head> \
  --jq '{parents: [.parents[].sha], verified: .commit.verification.verified}'
# Show the contribution against the fixed target parent.
gh api repos/<owner>/<repo>/compare/<target-parent>...<merge-head> --jq '.files[].filename'
# Show the target advance against the prior reviewed head.
gh api repos/<owner>/<repo>/compare/<prior-head>...<merge-head> --jq '.files[].filename'
# Read the blob identity of an affected path at a selected revision.
gh api repos/<owner>/<repo>/contents/<path>?ref=<revision> --jq .sha
```

1. Bind the exact merge head and its two parents. The first parent must be the prior reviewed head. The second parent must be the fixed target tip. Confirm the required signature state and verify that the forge records a normal merge ancestry.
2. Read the comparison from the second parent to the merge head. The file set and hunks must contain only the intended pull request contribution. An extra path or hunk is a finding. This comparison proves that the refresh did not add target files or rewrite the contribution.
3. Read the comparison from the first parent to the merge head. Each changed path must belong to the target advance. Reviewed paths must be absent from this comparison, which proves that the refresh kept them unchanged. If a reviewed path appears, inspect it and treat an unintended change as a finding.
4. Compare the forge blob identifier of each affected path at the merge head with its identifier at the matching parent. A target-side path must equal the target parent. A reviewed path that changed must equal the expected reviewed result. When a target-side dependency remediation caused a prior failure, confirm that the remediated lockfile at the merge head equals the target parent lockfile.
5. Read the check runs attached to the exact merge head. The current required checks and aggregate gate must be complete with success. Do not use a run from the prior head or from the target to clear a gate for the merge head.
6. Confirm that no review thread is unresolved. Clear a prior target-side NO-GO only when the merge head keeps the target remediation unchanged, the reviewed contribution is unchanged, all required checks are green, and no findings remain. Keep the prior verdict when any of those facts is absent.

### Suggested Approach

1. **Bind the revisions.** Record the exact target commit and head commit. A
   branch behind its target can still hold a green branch-internal state. The
   behind count alone does not predict behavior.
2. **Read the target advance before the merge.** The range from the merge base
   to the target tells you which interactions to verify: fields that the target
   removed, modules that it moved, registries and inventories that it changed.
3. **Materialize the real merge result.** Merge the bound head into the bound
   target in a detached, isolated worktree. Keep the shared checkout clean. A
   conflict is a finding with a location, not a reason to stop the review.
4. **Verify merged artifacts, not branch artifacts.** Run the checks that
   compute behavior from the merged tree: import and load the merged
   configuration code, enumerate the merged registries and inventories, and run
   the focused tests that cover the changed surface. Reading the same files at
   both endpoints does not execute the merged code.
5. **Give the verdict from both lenses.** Branch-internal evidence plus a
   failing merged tree is a fail verdict. Cite the merged artifact and the
   failing line. A clean merge result with branch-internal evidence supports
   the pass verdict. Record both lenses in the review.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Verify the branch delta only | Checked the branch code, tests, and documentation against the branch base, and issued a pass verdict | The target had removed a configuration field that the branch still passed. The strict loader rejected the merged configuration, and the failure appeared only in the merged tree | Branch-internal consistency does not exercise composed behavior. Verify the merge result before a terminal verdict |
| Read both endpoint trees to predict integration | Compared the branch files and the target files at the two endpoints | Tree comparison does not run the merged code. The loader failure needed execution to appear | Run the focused checks against the merged tree |
| Compare the branch inventory against the branch registry | Checked the new test module against the registry as it exists on the branch | The target advanced the inventory contract, so the merged tree held a module that no merged registry row covered | Enumerate registries and inventories from the merged tree |
| Accept a clean base-refresh merge on file counts | Saw a conflict-free merge, a plausible change count, and green CI | A clean merge can still rewrite or drop reviewed content; neither counts nor CI prove that every reviewed path kept its blob | Reproduce the merge tree and byte-compare both the target-side and reviewed path sets before the verdict |
| Read the merge commit raw file list as the pull request contribution | Used the commit record as the diff for a merge head | The commit record compares with the first parent and includes target-side changes brought in by the merge | Compare the fixed target parent with the merge head for the contribution, and compare the prior head with the merge head for target-side changes |
| Keep a prior NO-GO because the original pull request diff had no lockfile change | Treated an unchanged failing target path as a permanent property of the contribution | A required audit can fail on target content. A fixed target refresh can carry the remediation into the pull request | Re-bind the merge head and fixed target parent. Clear the prior blocker only when the remediation is unchanged and exact-head checks pass |

## Results & Parameters

### Configuration

```yaml
merge_materialization:
  worktree: detached and isolated     # never the shared checkout
  direction: merge the head into the bound target with --no-ff
  lifetime: disposable                # remove after the verdict; it holds no unique state
verify_against_merged_tree:
  - strict configuration loaders     # loaders that reject unknown fields
  - module, command, and tier registries
  - test inventories
  - imports and entry points of merged code
  - focused tests that cover the changed surface
verdict_rule: branch-internal evidence and merge-result evidence must both support the verdict
read_only_base_refresh:
  parents: first = prior reviewed head; second = fixed target tip
  contribution_diff: fixed-target-parent...merge-head
  target_advance_diff: prior-head...merge-head
  blob_identity: compare affected paths at merge head with the matching parent
  gate_evidence: required checks attached to the merge head
  clear_prior_nogo: only when target remediation is unchanged and no findings remain
```

### Expected Output

- The merge either completes or names the conflicting paths.
- Each focused check passes on the merged tree, or the failure names the merged artifact.
- The review cites the merge-base diff for the contribution and the merged-tree checks for integration.
- In a read-only review, forge comparisons show only intended contribution paths, affected target paths match the fixed parent, reviewed paths are unchanged, and exact-head required checks pass.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| private repository | Terminal reviews of behind-base pull requests | General pattern only. Do not record internal identifiers. See [notes](pr-review-behind-base-merge-result-verification.notes.md). |
| private review-driven repository | An already-pushed base-refresh merge: 13 target-side paths byte-identical to the target, every reviewed path unchanged, merge tree reproduced, 3,047-test suite and nine-job exact-head CI green, fresh GO | [notes](pr-review-behind-base-merge-result-verification.notes.md) |
| private read-only review repository | Action-pin-only dependency PR: target lockfile audit caused the prior NO-GO. The fixed-target merge kept the intended diff, matched the remediated lockfile blob to the fixed target, passed all exact-head checks, and had zero threads | [notes](pr-review-behind-base-merge-result-verification.notes.md) |

## References

- [PR Review Behind Its Base: Contribution and Scope](pr-review-behind-base-contribution-scope.md)
- [PR Review: Two-Dot and Three-Dot Diffs](pr-review-two-dot-vs-three-dot-diff.md)
- [Verify PR Ready for Merge](verify-pr-ready.md)
- [CI Merge-Preview Script Count Drift](ci-merge-preview-script-count-drift.md)
