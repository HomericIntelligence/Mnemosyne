---
name: verify-worktree-base-before-building
description: "Base a new Git worktree on the target branch, not on the ambient HEAD, and verify that base before building. Use when adding a worktree for a branch or pull request that targets one branch while the repository checkout sits on another branch or on an older promotion or release branch, or when target text read from the primary checkout does not match the worktree."
category: tooling
date: 2026-12-18
version: "1.1.0"
user-invocable: false
tags: [git, worktree, branch, base-commit, pull-request, edit-anchor, stale-content]
---

# Verify the Worktree Base Before Building

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Start worktree work from the branch you plan to merge into, and anchor reads and edits on the worktree base. |
| **Outcome** | Operational. A worktree created from a promotion commit started hundreds of commits behind the target. The target had already reworked the same files, so the work had to be reset and redone. In a later change, the primary checkout sat on another branch and its target text did not match the worktree base, so the first exact-match edit failed until the target files were re-read from the worktree. |

## When to Use

- You create a worktree with `git worktree add <path> -b <branch>` for a branch or pull request that targets a known branch, such as the default branch.
- The checkout you branch from sits on a different branch, such as a promotion, release, or hotfix branch, or on a detached HEAD.
- The target branch has moved forward since that checkout's HEAD, and the files you plan to change may already be different there.
- The primary checkout sits on another branch, and you read or copied target text, line numbers, or configuration values from that checkout before the worktree existed.
- An exact-match edit in the worktree fails, or the worktree file has different content from the file that you inspected in the primary checkout.

## Verified Workflow

### Quick Reference

```bash
# Base the worktree on the target branch, not on the ambient HEAD.
git fetch origin <target>
git worktree add <path> -b <branch> origin/<target>

# If the worktree already exists, check whether the base is behind the target.
git rev-list --left-right --count origin/<target>...<branch>   # prints "<behind> <ahead>"

# Read and anchor edits on the worktree base, not on the primary checkout.
git -C <worktree> grep -n "<symbol>" -- <path>
diff <primary-checkout>/<path> <worktree>/<path>
```

### Suggested Approach

- `git worktree add <path> -b <branch>` branches from the current HEAD of the checkout, not from the branch you plan to merge into. If that HEAD is an older promotion or release commit, the new worktree starts far behind the target.
- A worktree created from a shared checkout inherits whatever that checkout sits on. Check the checkout's branch before you create the worktree.
- Before you invest in a change, compare the relevant files against the target. The fix may already exist there in a different form, and your change can become a duplicate or a conflict.
- If you find the base is wrong, reset the branch onto the target and reapply only the change that is still needed. Keep the original work on a backup branch until the replacement is merged.
- A base that is behind is not always fatal. Read the direction of the gap with `git rev-list --left-right --count`. `0 <ahead>` means the branch only adds commits. `<behind> <ahead>` means it diverged and needs a rebase or reset.
- Read target files from the worktree after you create it. When the primary checkout sits on another branch, its working tree is that branch's revision. Line numbers, configuration values, and test assertions can differ from the worktree base. Planning notes and quoted text from the primary checkout are stale at the new base.
- Copy edit anchors from the worktree file. Select a stable symbol and include sufficient neighboring context to match one site. If an exact-match edit fails, treat the failure as a content mismatch: inspect the worktree file and compare it with the primary checkout, then re-anchor the edit. Do not adjust the old text by guesswork.
- Re-derive test expectations from the worktree test file. Imports, expected-error details, and assertions can differ between the primary checkout's branch and the target commit.
- If the worktree borrows the primary checkout's Python environment for tests, verify that the package imports from the worktree source. See [borrowed-python-env-runs-wrong-worktree.md](./borrowed-python-env-runs-wrong-worktree.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Branch from the ambient HEAD | Created a worktree with `-b` from a checkout that sat on a promotion commit, then built the change on it. | The base was hundreds of commits behind the target, and the target had already reworked the same files. The work had to be reset onto the target and redone. | Base the worktree on `origin/<target>` explicitly and verify the base before building. |
| Edit with the primary checkout's text | Copied exact source text and line numbers from the primary checkout into a new worktree based on the target branch. | The primary checkout sat on another branch. The worktree base had a different line position, different configuration values in a target recipe, and different test assertions, so the exact-match edit found no text to replace. | Re-read the target files from the worktree before the first edit. Anchor by symbol and compare the two trees when the content differs. |

## Results & Parameters

### Configuration

```bash
git fetch origin main
git worktree add "$HOME/.worktrees/knowledge-<slug>" -b skill/<slug> origin/main
```

### Expected Output

- The new worktree's HEAD equals the target branch tip.
- `git rev-list --left-right --count origin/<target>...<branch>` prints `0 <ahead>`, so the branch is not behind.
- Each edit anchor comes from the worktree base, not from the primary checkout's branch.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A repository that uses promotion branches | Worktree for a pull request targeting the default branch | The checkout sat on a promotion commit. The worktree started hundreds of commits behind the target, and the target had already changed the files. The work was reset onto the target and redone. |
| A repository whose primary checkout was on another branch | Worktree created from the default-branch commit for a configuration and validation change | The first edit used text from the primary checkout and failed to match. Re-reading the files from the worktree resolved the difference. See [notes.md](./verify-worktree-base-before-building.notes.md). |

## References

- [Git worktree documentation](https://git-scm.com/docs/git-worktree)
- [borrowed-python-env-runs-wrong-worktree.md](./borrowed-python-env-runs-wrong-worktree.md): the test-environment branch when a worktree borrows another checkout's interpreter.