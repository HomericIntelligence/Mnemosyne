---
name: verify-worktree-base-before-building
description: "Base a new Git worktree on the target branch, not on the ambient HEAD, and verify that base before building. Use when adding a worktree for a branch or pull request that targets one branch while the repository checkout sits on another branch or on an older promotion or release branch."
category: tooling
date: 2026-12-11
version: "1.0.0"
user-invocable: false
tags: [git, worktree, branch, base-commit, pull-request]
---

# Verify the Worktree Base Before Building

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-11 |
| **Objective** | Start worktree work from the branch you plan to merge into, so you never build on a stale or wrong base. |
| **Outcome** | Operational. A worktree created from a promotion commit started hundreds of commits behind the target. The target had already reworked the same files, so the work had to be reset and redone. |

## When to Use

- You create a worktree with `git worktree add <path> -b <branch>` for a branch or pull request that targets a known branch, such as the default branch.
- The checkout you branch from sits on a different branch, such as a promotion, release, or hotfix branch, or on a detached HEAD.
- The target branch has moved forward since that checkout's HEAD, and the files you plan to change may already be different there.

## Verified Workflow

### Quick Reference

```bash
# Base the worktree on the target branch, not on the ambient HEAD.
git fetch origin <target>
git worktree add <path> -b <branch> origin/<target>

# If the worktree already exists, check whether the base is behind the target.
git rev-list --left-right --count origin/<target>...<branch>   # prints "<behind> <ahead>"
```

### Suggested Approach

- `git worktree add <path> -b <branch>` branches from the current HEAD of the checkout, not from the branch you plan to merge into. If that HEAD is an older promotion or release commit, the new worktree starts far behind the target.
- A worktree created from a shared checkout inherits whatever that checkout sits on. Check the checkout's branch before you create the worktree.
- Before you invest in a change, compare the relevant files against the target. The fix may already exist there in a different form, and your change can become a duplicate or a conflict.
- If you find the base is wrong, reset the branch onto the target and reapply only the change that is still needed. Keep the original work on a backup branch until the replacement is merged.
- A base that is behind is not always fatal. Read the direction of the gap with `git rev-list --left-right --count`. `0 <ahead>` means the branch only adds commits. `<behind> <ahead>` means it diverged and needs a rebase or reset.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Branch from the ambient HEAD | Created a worktree with `-b` from a checkout that sat on a promotion commit, then built the change on it. | The base was hundreds of commits behind the target, and the target had already reworked the same files. The work had to be reset onto the target and redone. | Base the worktree on `origin/<target>` explicitly and verify the base before building. |

## Results & Parameters

### Configuration

```bash
git fetch origin main
git worktree add "$HOME/.worktrees/knowledge-<slug>" -b skill/<slug> origin/main
```

### Expected Output

- The new worktree's HEAD equals the target branch tip.
- `git rev-list --left-right --count origin/<target>...<branch>` prints `0 <ahead>`, so the branch is not behind.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A repository that uses promotion branches | Worktree for a pull request targeting the default branch | The checkout sat on a promotion commit. The worktree started hundreds of commits behind the target, and the target had already changed the files. The work was reset onto the target and redone. |

## References

- [Git worktree documentation](https://git-scm.com/docs/git-worktree)