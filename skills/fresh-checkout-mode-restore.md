---
name: fresh-checkout-mode-restore
description: "Restore committed file modes after a fresh checkout or worktree, before a mode-sensitive check. Use when a fresh clone, worktree, or checkout leaves tracked files group-writable (e.g. 0o664 instead of 0o644) and a mode-sensitive test or hook refuses the file; when the working tree has no edits; or when an environmental mode mismatch is misread as a defect in the code."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [git, checkout, worktree, file-modes, umask, mode-sensitive-tests, environment-face]
---

# Fresh Checkout File-Mode Restore

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Run a mode-sensitive test or hook against a file whose committed mode the checkout changed. |
| **Outcome** | A fresh checkout left tracked files group-writable (0o664) where the committed mode was 0o644. The gate refused them. A restore from the committed mode fixed the tree without any code change; the same gate then passed. |

A checkout does not record file modes the way a commit does. On a fresh `git clone` or
`git worktree add`, the on-disk mode of every tracked file is the checkout
default — usually the umask, not the committed mode — so a repository that commits
0o644 or 0o755 files can come up group-writable. A mode-sensitive check then
refuses the file for a reason that has nothing to do with the code.

## When to Use

- You run a mode-sensitive check (a hook, a test, or a validation step) right after a fresh clone, worktree, or checkout, and it fails for a permission-style reason.
- No edit touched the file in question, and `git diff` is clean for it.
- The checkout was made on a shared mount or under a permissive umask (for example 0o002), which leaves 0o664 or 0o775.
- You are deciding whether a mode failure is a code defect or a face of the environment.

## Verified Workflow

### Quick Reference

```bash
# Compare committed modes to on-disk modes.
git ls-files -s | awk '{print $1, $4}'
stat -c '%a' -- path/to/file

# Restore committed modes from git metadata. Do not set modes by hand.
git ls-files -s | awk '$1=="100755" {print $4}' | xargs chmod 755
git ls-files -s | awk '$1=="100644" {print $4}' | xargs chmod 644

# Re-run the mode-sensitive check; record the command and the pass.
```

### Suggested Approach

1. Confirm the failure is environmental. Check that no edit touched the file and compare the committed mode to the on-disk mode. A mismatch with an unedited file is the signature of a checkout artifact, not a defect.
2. Restore committed modes from git metadata with the two sweeps above. Do not set modes from a directory default, and do not `chmod -R` a whole tree.
3. Re-run the mode-sensitive check and record the command and the result. A pass after restore settles the classification: the gate was right about the tree, and the tree was the cause.
4. If the check still fails after a correct restore, treat it as a real defect. Do not narrow the gate to pass, and do not re-order the restore until you understand why the check failed.
5. Leave tracked content untouched. The restore changes file modes only. Never use a restore to hide a mode that a caller genuinely needs.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Mode-sensitive checks before restoring | Ran the hooks and tests on a fresh worktree before comparing modes. | The gate refused group-writable files (0o664) where the committed mode was 0o644. | Compare committed modes to disk first; a mismatch on an unedited file is a checkout artifact. Restore from git metadata before the first mode-sensitive run. |

## Results & Parameters

### Configuration

```bash
# Detection: one committed-mode entry per tracked file.
git ls-files -s | awk '$1 == "100755" || $1 == "100644" {print $1, $4}'

# Restore: committed 0o644/0o755, only for tracked files, no content change.
git ls-files -s | awk '$1=="100755" {print $4}' | xargs chmod 755
git ls-files -s | awk '$1=="100644" {print $4}' | xargs chmod 644
```

### Expected Output

- `git ls-files -s` shows the committed modes.
- `stat -c '%a' -- <file>` matches each committed mode.
- The mode-sensitive check passes with no content change.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Fresh worktree on a shared mount | Workspace with `umask 002` | New worktree's tracked files came up 0o664/0o775. Mode-sensitive hooks failed. After the committed-mode restore, the hooks and tests passed on the same tree. |

## References

- [verify-worktree-base-before-building.md](./verify-worktree-base-before-building.md) — base the worktree on the target branch before building.
- [borrowed-python-env-runs-wrong-worktree.md](./borrowed-python-env-runs-wrong-worktree.md) — verify the borrowed environment against the worktree.
- [agents-pr-review-evidence-discipline.md](./agents-pr-review-evidence-discipline.md) — classify an environment face against a defect before remediating.
