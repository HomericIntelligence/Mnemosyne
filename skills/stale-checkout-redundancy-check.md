---
name: stale-checkout-redundancy-check
description: "Detect that uncommitted local work already landed on the default branch through a different commit, before you commit, rebase, or re-apply it. Use when the working tree holds uncommitted changes in a checkout that lags far behind the remote, when you are about to commit or rebase long-standing local work, or when a prior pull request for the same change was closed. A stale local HEAD cannot show landed work; verify against the remote default branch and the forge record, then discard and fast-forward instead of re-applying."
category: tooling
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags:
  - git
  - stale-checkout
  - redundancy
  - duplicate-work
  - fast-forward
  - pr-status
  - supersession
---

# A Stale Checkout Hides Work That Already Landed

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Stop a re-commit of local work that the default branch already implements through a different commit. |
| **Outcome** | Successful. A redundant uncommitted overlay was identified against the remote default branch and its forge record, discarded with owner approval, and the checkout was fast-forwarded to the remote tip. |

## When to Use

- The working tree holds uncommitted changes and the checkout lags far behind the remote default branch.
- You are about to commit, rebase, or open a pull request from long-standing local work.
- A prior pull request for the same change exists or existed and might have been closed.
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

# 2. Search the remote default branch for the behavior, not for your diff.
git grep -n "<behavior-symbol-or-marker>" origin/main -- <path>

# 3. Read the forge record of the change's own earlier pull request.
gh pr list --head <branch> --state all --json number,state,title
gh pr view <N> --comments                 # a closed-as-redundant note records the landing

# 4. Redundant: discard with owner approval, then fast-forward.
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
5. **Continue when a step is unavailable.** If the forge is unreachable, run the marker grep against the fetched remote branch and report the unverified checks. Do not claim a redundancy verdict that you did not verify.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Treat local HEAD as the landing record | Reviewed the uncommitted overlay against the local default branch and planned to commit it. | The checkout was hundreds of commits behind the remote. The same behavior had already landed through a different commit that local HEAD could not show. | Fetch first, quantify staleness, and verify against the remote default branch. |
| Compare the overlay diff with the landed code | Compared the overlay hunks with the current default-branch implementation. | The two implementations had different structure, so the diff showed a large difference while the behavior was identical. | Compare behavior markers on the default branch, not diff shape. |

## Results & Parameters

### Configuration

```yaml
redundancy_check:
  staleness: git rev-list --count HEAD..origin/<default>; a large count distrusts local HEAD
  equivalence: behavior symbols or markers grepped on origin/<default>
  supersession: state and comments of the change's own earlier pull request
  redundant_action: discard with owner approval; fast-forward; clean branch and worktree
```

### Expected Output

- The overlay is discarded as redundant, or carried forward from a current base.
- The checkout is level with the remote default branch.
- No redundant commit or pull request is created.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal service repository | A stale main checkout held an uncommitted overlay that duplicated a landed fix. | See [notes](./stale-checkout-redundancy-check.notes.md). |

## References

- [merged-content-verify](merged-content-verify.md) — the completeness direction: prove your own commit reached the base.
- [duplicate-implementation-first-merge-wins](duplicate-implementation-first-merge-wins.md) — two active lanes racing one issue.
- [pr-rebase-conflict-resolution-patterns](pr-rebase-conflict-resolution-patterns.md) — conflict resolution when a sibling pull request already delivered the same intent.