---
name: delegated-cleanup-precondition-recovery
description: "Recover a dependency-locked delegated cleanup run that stops on a precondition: a target tree dirty with other sessions' untracked files, a target checkout whose local trunk diverges by a unique commit, a dependency checkout that is locally modified or diverged, or a clean dependency checkout detached on the remote tip. Use when the delegation exits nonzero with a working-tree cleanliness error, a pull failure, or an unknown cleanup state after a checkout switch."
category: tooling
date: 2026-11-02
version: "1.2.0"
user-invocable: false
tags:
  - delegation
  - cleanup
  - git
  - worktree
  - precondition
  - retry
  - untracked
  - dependency
  - diverged-trunk
  - rescue-branch
---

# Delegated Cleanup Precondition Recovery

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-02 |
| **Objective** | Complete a delegated cleanup after a precondition refusal, without deleting or overwriting other sessions' work. |
| **Outcome** | Successful. Reconciliation plus one retry completed the delegation and preserved every other session's work, including a target trunk recovered from a unique local commit and a dependency checkout repaired in place after a clean detached state. |

## When to Use

- The delegation exits nonzero with a precondition error such as a message that
  the working tree has uncommitted changes, while `git status` shows only
  untracked directories that other agent sessions created.
- The delegation switches a shared target checkout to its trunk, then fails
  at the pull step because the local trunk has a unique commit and diverged
  from its remote. The target repository owns the worktrees to clean, so a
  fresh clone cannot replace the target checkout.
- The delegation's dependency checkout is locally modified, or its branch
  diverged from its remote, so an in-place update would discard local work.
- The delegation's dependency checkout resolves clean but is detached on the
  remote tip, or sits on a default branch that is behind its remote, so the
  contract's fast-forward step cannot target the default branch.
- The delegation contract requires the delegated exit status to be propagated
  as-is, so a precondition must be fixed at its source, not interpreted away.

## Verified Workflow

### Quick Reference

```bash
# Case 1: only untracked temp directories from other sessions.
# Reconcile visibility, not ownership:
printf '<temp-dir-1/>\n<temp-dir-2/>\n' >> .git/info/exclude
git pull --ff-only                  # fast-forward the trunk when it is only behind
git status --porcelain=v1 -b        # success: only the branch line prints

# Case 2: dependency checkout dirty or diverged. Preserve it; clone fresh:
git clone <canonical-upstream-url> <primary-project>/.worktrees/<dependency>-<purpose>
# verify origin URL, clean status, and any contract-required revision before delegation

# Case 3: dependency checkout clean but detached / stale default branch.
# Repair in place; do not clone fresh:
git checkout <default-branch>
git merge --ff-only origin/<default-branch>
git status --porcelain=v1 -b        # success: only the branch line prints
# then re-verify origin identity and the contract-required revision before delegation

# Case 4: target checkout trunk diverged by a unique local commit.
# Inspect unique commits, save them on a rescue branch, then move the local
# trunk to the remote tip only on a clean checkout.
git log --oneline origin/<default-branch>..<default-branch>
git branch <rescue-branch> <default-branch>
git checkout -B <default-branch> origin/<default-branch>
git status --porcelain=v1 -b
# rerun delegation, then restore any original detached or branch position
```

### Suggested Approach

1. Read the refusal before you change anything. A precondition refusal is a
   known-failed status, not an unknown one: nothing ran, so there is no effect
   surface to probe. Reconcile the named precondition; do not re-run first.
2. Untracked is not abandoned. In a checkout with concurrent agent sessions,
   untracked directories can hold another session's active scratch state. Never
   delete or stash them to satisfy a cleanliness gate. Append the exact observed
   paths to the clone-local exclude file instead. This changes no tracked file
   and no shared configuration, and any session can revert it in one edit.
3. Fast-forward a trunk that is only behind. A cleanup tool classifies branches
   against the trunk; a stale trunk can misclassify merged work as unlanded.
   Use fast-forward only. Never merge or rebase the trunk to "catch up".
4. Recover a diverged target trunk without loss. A cleanup tool can switch the
   target checkout to its trunk and fail at the pull when the local trunk has a
   unique commit and is behind its remote. The failure can leave the checkout
   switched and remote-tracking refs pruned even when no cleanup item ran.
   Inspect the unique commits and the cleanup counts before a retry. Do not
   merge or rebase the trunk and do not discard the unique commit. Save it on a
   rescue branch, move the local trunk to the remote default branch on the
   clean checkout, re-verify cleanliness, then retry. If the checkout started
   detached or on another branch, restore that position after cleanup. A fresh
   clone cannot replace the target checkout because it does not own its
   worktrees.
5. Repair a clean detached checkout in place. When the dependency checkout is
   clean, its HEAD is at the remote tip, and the default branch is merely stale
   or detached, do not clone fresh and do not stop. Check out the default
   branch, fast-forward it, then re-verify the origin identity, the cleanliness
   gate, and the contract-required revision before the delegation. The fresh
   clone path is for a dirty or diverged checkout; a clean checkout carries no
   work to preserve.
6. Preserve an unusable dependency checkout. If it is locally modified or
   diverged, do not pull, rebase, or reset it. Prepare a separate clean clone of
   the canonical upstream under the primary project's ignored worktrees
   directory, validate its origin, cleanliness, and any contract-required
   revision, and pass that path to the delegation helper. Remove the scaffolding
   clone afterwards only when it holds no unique work.
7. Retry once, then stop. After reconciliation, re-run the delegation at most
   one time and propagate its exit status as the terminal status. A nonzero
   result after a reconciled retry means cleanup is incomplete: report it with
   the delegated output, do not loop.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| First delegation run on an unreconciled tree | Invoked the helper directly while the target tree held foreign untracked temp directories and a stale trunk | The tool refused with a working-tree cleanliness error and ran nothing | A precondition error is a known failure. Reconcile tree and dependency state first, then retry once |
| Fresh clone for a clean detached dependency checkout | Treated a clean, current, detached dependency checkout as unusable and cloned fresh | The checkout was clean and on the remote tip; the clone discarded the standing checkout's identity and spent a network fetch to reach the same revision | A clean detached checkout is a repairable precondition. Repair in place, then re-verify, then delegate |
| Diverged local trunk left unchanged before retry | Ran a delegated tidy while the target checkout's local trunk held one unique commit and was behind its remote | The tool fetched and switched to the trunk, then the pull step exited 128 before cleanup; it reported an unknown cleanup state | Inspect unique commits and cleanup counts, save the unique commit on a rescue branch, move the local trunk to the remote tip, then retry and restore the original checkout position |

## Results & Parameters

### Configuration

- Reconciliation gate: `git status --porcelain=v1 -b` prints only the branch line.
- Retry budget: one. One reconciliation, at most one re-invocation.
- Exclusion scope: only the exact paths observed as foreign untracked entries.
  Append them; do not add broad patterns that can swallow later files.
- Clean-detached repair gate: the checkout is clean, HEAD equals the
  `origin/<default-branch>` tip, and the contract-required revision is an
  ancestor of the checked-out commit.
- Diverged-target gate: clean worktree; every unique trunk commit saved on a
  rescue branch; local trunk equals `origin/<default-branch>`; original branch
  or detached position recorded for restoration after cleanup.

### Expected Output

- Before the retry: clean status, and either a dependency clone or a
  repaired checkout that passes its identity, cleanliness, and revision checks.
- After the retry: the delegation reports the merged worktrees and branches it
  removed, keeps dirty, unlanded, or unverifiable worktrees, and completes
  without branch failures.
- A recovered diverged target checkout is clean, its local trunk tracks the
  remote tip, its unique commit remains on a rescue branch, and its original
  checkout position is restored after cleanup.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A multi-session primary checkout of a production automation project | The delegated cleanup refused on foreign untracked temp directories and a diverged toolchain dependency; one reconciled retry removed the merged feature worktree and branch and preserved every dirty or unlanded worktree | See [notes](./delegated-cleanup-precondition-recovery.notes.md). |
| A delegated branch-tidy run prepared against a standing automation checkout after a default-branch advance left that checkout clean with a stale default branch and detached HEAD | The clean detached checkout was repaired in place; the delegation completed without branch failures | See [notes](./delegated-cleanup-precondition-recovery.notes.md). |
| A shared primary checkout with worktrees | A delegated tidy switched to a diverged local trunk and failed at pull; the unique commit was saved on a rescue branch, the trunk moved to the remote tip, the retry completed, and the detached checkout was restored | See [notes](./delegated-cleanup-precondition-recovery.notes.md). |

## References

- [Reconcile before retry after mutation status loss](reconcile-before-retry-mutation-status-loss.md) —
  the unknown-terminal-status case; this entry covers known precondition
  refusals where nothing ran.
- [Runbook step chain contract validation](runbook-step-chain-contract-validation.md) —
  the same clone-local exclude technique in a detached worktree.
- [Broad ignore patterns swallow new files](tooling-gitignore-broad-pattern-swallows-new-files.md) —
  why the exclusion lists exact observed paths instead of broad patterns.
