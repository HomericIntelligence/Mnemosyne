---
name: stale-checkout-redundancy-check
description: "Detect that local work already landed on the default branch through a different commit, before you commit, rebase, reopen a closed pull request, or re-apply it. Use when the working tree holds uncommitted changes in a checkout that lags far behind the remote, when you are about to commit or rebase long-standing local work, when a prior pull request for the same change was closed or a closed pull request is reopened, or when a reopened pull request reports a merge conflict after the default branch moved. A stale local HEAD cannot show landed work; verify against the remote default branch and the forge record, then discard and fast-forward instead of re-applying."
category: tooling
date: 2026-12-30
version: "1.1.0"
user-invocable: false
tags:
  - git
  - stale-checkout
  - redundancy
  - duplicate-work
  - fast-forward
  - pr-status
  - supersession
  - pull-request-reopen
  - merge-conflict
  - moved-base
---

# A Stale Checkout Hides Work That Already Landed

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a re-commit of local work that the default branch already implements through a different commit. |
| **Outcome** | Successful. A redundant uncommitted overlay was identified against the remote default branch and its forge record, discarded with owner approval, and the checkout was fast-forwarded to the remote tip. In a second case, a closed revert pull request was reopened into a conflicting state after the default branch had moved and already held the same revert; the branch diff against the touched files was empty, and the pull request was closed again as redundant. |

## When to Use

- The working tree holds uncommitted changes and the checkout lags far behind the remote default branch.
- You are about to commit, rebase, reopen, or open a pull request from long-standing local work.
- A prior pull request for the same change exists or existed and might have been closed.
- A closed pull request is reopened, or is about to be reopened, and the default branch moved since its branch base.
- A reopened pull request reports a merge conflict, and you must decide whether to rebase it.
- You are tempted to read local HEAD as the record of what has landed.

Do not use this skill for:

- Proving that your own commit reached the base after a merge. That is the completeness direction; use [merged-content-verify](merged-content-verify.md).
- Racing two active lanes for one issue. That is supersession; use [duplicate-implementation-first-merge-wins](duplicate-implementation-first-merge-wins.md).
- Resolving a rebase conflict after you already decided to rebase. Use [pr-rebase-conflict-resolution-patterns](pr-rebase-conflict-resolution-patterns.md).

## Verified Workflow

### Quick Reference

```bash
# 1. Measure staleness before you trust the local state.
git fetch origin
git rev-list --count HEAD..origin/main    # commits the checkout misses

# 2. For a closed pull-request branch, compare its changed files with the moved base.
git diff --stat origin/main HEAD -- <changed-files>   # empty: the change already landed
# Do not rebase an empty replay; close the pull request as redundant.

# 3. Search the remote default branch for the behavior, not for your diff.
git grep -n "<behavior-symbol-or-marker>" origin/main -- <path>

# 4. Read the forge record of the change's own earlier pull request.
gh pr list --head <branch> --state all --json number,state,title
gh pr view <N> --comments                 # a closed-as-redundant note records the landing

# 5. Redundant: discard with owner approval, then fast-forward.
git status --porcelain                    # confirm the overlay scope first
git merge --ff-only origin/main
```

### Suggested Approach

1. **Fetch before you judge.** A checkout behind the remote cannot show you work that already landed. `git rev-list --count HEAD..origin/<default>` quantifies the blind spot. A large count means local HEAD is not evidence of what landed.
2. **Verify substance, not diff shape.** The landed implementation can use a different structure, module, or log line. Grep the remote default branch for symbols, markers, or strings that only the behavior produces. A diff between the overlay and the landed code can show a large difference while the behavior is identical; the marker grep shows equivalence.
3. **Read the forge record before you re-derive.** The closed pull request for the same change is the primary record. Its state and the owner's comments often name the landing commit and the redundancy verdict. A note that a rebase against current main "leaves no source change" proves the overlay is dead weight.
4. **Decide by branch:**
   - Behavior is on the default branch under a different commit: the overlay is redundant. Discard it only with owner approval, because the discard destroys uncommitted work. Then fast-forward the checkout and clean up the closed branch and its worktree per the repository rules, matching the worktree head against the head recorded in the pull request review first.
   - Behavior is absent: commit and open the pull request from a current base.
   - Behavior is present but materially narrower: this is not a redundancy case. Carry the delta as a follow-up change.
5. **Treat a reopen as a write against the current default branch.** Fetch and check the default branch before you reopen a closed pull request. A reopened pull request that reports a merge conflict proves the default branch moved past the branch base. Do not treat the conflict as a routine rebase task. Compare the changed files with the moved default branch first: `git diff --stat origin/<default> HEAD -- <changed-files>`. When that diff is empty, the change already landed and the pull request is redundant. Keep it closed. A rebase would produce an empty patch, and a force-push of the old base can drop commits that landed after the branch base.
6. **Continue when a step is unavailable.** If the forge is unreachable, run the marker grep against the fetched remote branch and report the unverified checks. Do not claim a redundancy verdict that you did not verify.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Treat local HEAD as the landing record | Reviewed the uncommitted overlay against the local default branch and planned to commit it. | The checkout was hundreds of commits behind the remote. The same behavior had already landed through a different commit that local HEAD could not show. | Fetch first, quantify staleness, and verify against the remote default branch. |
| Compare the overlay diff with the landed code | Compared the overlay hunks with the current default-branch implementation. | The two implementations had different structure, so the diff showed a large difference while the behavior was identical. | Compare behavior markers on the default branch, not diff shape. |
| Reopen a closed pull request without a fetch | Reopened a closed revert pull request. The forge reported its state as CONFLICTING. | The default branch had moved 25 commits and already held the identical revert from another pull request. The branch diff against the moved default branch on the touched files was empty. A rebase would have produced an empty patch, and a force-push of the old base could have dropped the 25 commits that landed after the branch base. | Fetch and compare the changed files before a reopen. Treat CONFLICTING after a reopen as a moved-base signal and test for an equivalent landed change before a rebase. |

## Results & Parameters

### Configuration

```yaml
redundancy_check:
  staleness: git rev-list --count HEAD..origin/<default>; a large count distrusts local HEAD
  equivalence: behavior symbols or markers grepped on origin/<default>
  reopened_branch: git diff --stat origin/<default> HEAD -- <changed-files>; empty means the change already landed
  supersession: state and comments of the change's own earlier pull request
  redundant_action: discard with owner approval; fast-forward; clean branch and worktree
```

### Expected Output

- The overlay is discarded as redundant, or carried forward from a current base.
- The checkout is level with the remote default branch.
- A reopened pull request whose changed files already match the moved default branch is closed as redundant; no rebase or force-push occurs.
- No redundant commit or pull request is created.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal service repository | A stale main checkout held an uncommitted overlay that duplicated a landed fix. | See [notes](./stale-checkout-redundancy-check.notes.md). |
| An internal service repository | A closed revert pull request was reopened after the default branch moved and an identical revert merged under another commit. | See [notes](./stale-checkout-redundancy-check.notes.md). |

## References

- [merged-content-verify](merged-content-verify.md) — the completeness direction: prove your own commit reached the base.
- [stale-base-upstream-landing-recheck](stale-base-upstream-landing-recheck.md) — re-verify upstream before implementation and again before a push.
- [duplicate-implementation-first-merge-wins](duplicate-implementation-first-merge-wins.md) — two active lanes racing one issue.
- [pr-rebase-conflict-resolution-patterns](pr-rebase-conflict-resolution-patterns.md) — conflict resolution when a sibling pull request already delivered the same intent.
