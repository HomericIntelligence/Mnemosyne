---
name: scoped-dirty-checkout-cleanup
description: "Scope and authorize cleanup of a dirty checkout or worktree before any deletion. Use when a user asks to clean up a checkout or worktree that mixes tracked edits, untracked scratch files, ignored build artifacts, or a foreign worktree owned by another session, particularly at a merge tail."
category: tooling
date: 2026-12-10
version: "1.0.0"
user-invocable: false
tags: [checkout, worktree, cleanup, scope-gate, untracked-scratch, tracked-work, deletion, merge-tail]
---

# Scope and Authorize Dirty Checkout or Worktree Cleanup

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-10 |
| **Objective** | Let an agent finish a requested cleanup of a checkout or worktree without destroying tracked work or a foreign worktree. |
| **Outcome** | Operational. The cleanup deletes only the exact untracked paths the owner authorized, and reports what was kept. |

## When to Use

- A user asks to clean up a dirty checkout or worktree.
- The tree mixes tracked edits and untracked scratch files, ignored build artifacts, or both.
- The task is a merge tail: a pull request is merged and the agent is checking the branch, worktree, or scratch state.
- A suggested plan or instruction jumps straight to `git clean -fd`, `git checkout --`, `git stash`, or `git worktree remove` with no scope decision.

## Verified Workflow

### Quick Reference

```bash
# 1. Inventory the tree before any delete.
git status --short
git status --porcelain
git status --porcelain --ignored
git ls-files --others --exclude-standard

# 2. Dry-run the exact untracked paths the owner authorized. No -d flag unless
#    the owner authorized directory deletion.
git clean -n -- <untracked-pathspecs>
git clean -f -- <untracked-pathspecs>

# 3. After the delete, report what was deleted and what was kept.
git status --short
```

### Suggested Approach

1. Bind the target first. Confirm the pull request state, the head the agent checked, and the branch tip this worktree is on — before any cleanup.
2. Inventory the tree. Run the status commands in the Quick Reference. Do not infer ownership from cleanliness alone.
3. If the tree mixes tracked edits and untracked files, ask the owner to scope the cleanup BEFORE any delete. Offer the realistic choices, for example: delete only the untracked scratch files; delete everything including tracked edits; archive the scratch files but keep the tracked edits.
4. Delete only the exact untracked paths the owner authorized. Pass each pathspec to `git clean -f -- <pathspecs>`. Never use `git clean -fd` when a plain `-f` suffices. Never use `git checkout --`, `git restore`, `git stash`, or `git stash drop` to force the tree clean. Never use `git worktree remove` on a worktree you did not create.
5. After the delete, verify the tree and report two things: the files you deleted, by name or pattern, and the files you kept, including the tracked edits and any ignored artifacts that remain.
6. At a merge tail, bind the merged pull request. Record the forge-delivered merge commit from the forge record — not from the headRefOid — and ignore the state of any pre-existing or foreign worktree you did not create. Inspect it (`git status --porcelain`, `ls-files --others --exclude-standard`), and report the state. Do not delete or remove it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Blanket `git clean -fd` to make a tree clean | Deleted untracked scratch files without asking, against a tree that also held tracked edits | The blanket command cannot tell authorized scratch files from paths the owner wanted kept | Ask the owner to scope the deletion first; delete exact pathspecs only |
| `git checkout --` / `git stash` to force the tree in place | Discarded or hid tracked edits | Forces work away without the owner's say, and can hide or lose the real deliverable | Never use these to satisfy a cleanup request |
| `git worktree remove` on a merged-PR worktree the agent did not create | Removed or marked for removal a worktree owned by another session or the owner's own harness | A merged PR does not authorize removal of a pre-existing or foreign worktree | Inspect the worktree instead; report the state and leave it |
| Reporting "tree is clean" without inspecting a detached worktree | Claimed cleanliness based on `git status`, ignoring `ls-files --others` and the reflog | The detached HEAD hid that another session moved the worktree and changed its deliverable | Inspect with the porcelain and others-files commands; report the detached state |
| N/A | No recorded failure beyond the above | N/A | N/A |

## Results & Parameters

### Configuration

Decision table for a cleanup request:

| Observation | Decision |
| ------- | ------- |
| Tree mixes tracked edits and untracked files | Ask the owner to scope the delete before any deletion |
| Owner authorizes scratch-only deletion | Dry-run, then `git clean -f -- <exact-untracked-pathspecs>` |
| Tracked edits present and the owner did not authorize discard | Keep them; report their paths and state |
| Merge tail: pre-existing or foreign worktree | Inspect with porcelain / ls-files; leave it; report the state and that the agent did not delete it |
| Branch deletion (merged PR) | Remove the branch only if you own it and the recorded head matches the local branch tip |
| Scratch untracked deletions are refused or the delete target is uncertain | Stop; report the uncertainty |

### Expected Output

- A scope decision (or an explicit scope question) before any deletion.
- A dry-run plan, then exactly the authorized deletions — no widening past the authorized paths.
- A report of the files deleted and the work that was kept.
- At a merge tail, the merge record and the worktree disposition.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Agent session (comet repository) | Main checkout and a pre-existing detached worktree at a merge tail | [Case notes](./scoped-dirty-checkout-cleanup.notes.md) |

## References

- [Reconcile foreign untracked work before a cleanliness gate](delegated-cleanup-precondition-recovery.md)
- [Admission checks leave untracked files alone](automation-clean-checkout-intermediate-artifacts.md)
- [Stop a PR drive at the already-merged state](pr-drive-stop-on-already-merged.md)
- [Worktree phantom directories block a validated commit](worktree-phantom-dirs-block-validated-commit.md)
