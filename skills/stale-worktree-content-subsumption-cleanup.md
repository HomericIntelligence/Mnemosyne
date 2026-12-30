---
name: stale-worktree-content-subsumption-cleanup
description: "Decide PR-or-remove for a backlog of stale worktrees and local branches by content subsumption against origin/main instead of ancestry, PR state, or patch-id alone. Use when squash or rebase merges and later rewording make those checks fail or absent, when main evolved the same files, and when a keep-worthy stale branch conflicts on rebase."
category: tooling
date: 2026-12-30
version: "1.0.0"
license: BSD-3-Clause
verification: verified-live
user-invocable: false
tags: [git, worktree, branch, stale, cleanup, subsumption, squash-merge, rebase-conflict, additive-resolution, bulk-audit, pr-or-remove]
---

# Stale Worktree and Branch Cleanup by Content Subsumption

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Remove stale worktrees and local branches whose content is already on main, and rebase and open a pull request only for the branches that carry genuinely new content. |
| **Outcome** | Operational. A subsumption check that is safe under squash merges and later rewording, plus an additive conflict-resolution rule that preserves main's evolved content. |

`git worktree-parallel-execution-lifecycle` covers allocation, inventory, and the
destructive-action guards for bulk cleanup. This entry covers the per-branch decision that
precedes it: is the branch's content already on main, and if not, how to land the new part.

## When to Use

- Many stale worktrees or local branches accumulated, and each needs a PR-or-remove decision.
- Branches were squash- or rebase-merged, so `git branch --merged`, `git cherry`, and patch-id
  all fail to show the work landed; or there is no open PR to consult.
- Main evolved the same files after the branch was cut, so a rebased branch conflicts and a
  plain diff against main shows both the branch's new content and main's newer content.
- Some branches have only version, date, description, or tag churn left after the substantive
  content already landed reworded on main.

## Verified Workflow

### Quick Reference

Classify by touched-file content, not ancestry. Subsumed means remove; genuinely-new means
rebase and PR with additive conflict resolution.

```bash
git fetch origin main
base=$(git merge-base <head> origin/main)
# 1. Subsumed when every touched file is byte-identical to main:
git diff --name-only "$base"..<head> | while read -r f; do
  git diff --quiet origin/main <head> -- "$f" || echo "differs: $f"
done
# 2. Simulate the rebase read-only to see conflict-vs-clean before mutating:
git merge-tree origin/main <head> | grep -E '^CONFLICT'
# 3. For conflicting branches, compare added lines that are not version/date/description/tags
#    churn against main. All of them already in main (often reworded) means subsumed.
git diff -U0 "$base"..<head> -- <file>
# 4. Remove subsumed worktrees and their local branches; keep new-content branches for a PR.
git worktree remove <path> && git branch -D <branch>
```

### Suggested Approach

1. Fetch and snapshot the inventory. Other sessions can add or remove worktrees while a bulk
   audit runs, so re-snapshot before acting and skip any worktree or branch that was not in the
   analyzed set; a fresh registration belongs to another session.
2. Zero-diff means subsumed. For each branch, list the files it touches and diff each against
   main. If every touched file is identical to main, the branch adds nothing and can be removed
   with its worktree. This is the only fully mechanical subsumption signal.
3. `git merge-tree` simulates a rebase read-only. For the remaining branches, run
   `git merge-tree origin/main <head>` to learn whether the rebase would conflict before any
   mutation. Most stale branches conflict because main moved the same files; the simulation
   tells you which keep-worthy branches need resolution and which replay cleanly.
4. Judge subsumption by substantive content, not by line identity. For a conflicting branch,
   compare the added lines against main while excluding frontmatter and version-table churn
   (`version:`, `date:`, `description:`, `tags:` and the overview `| Version |`, `| Date |`
   rows). Main frequently rewrites a section after merging it, so the branch's exact lines
   differ even though its content already landed. A branch is subsumed when all of its
   substantive added content is already present on main, reworded or not. Read the actual
   unmatched lines before deciding; do not delete on a ratio alone.
5. Resolve keep-worthy conflicts additively. For a branch with genuinely new content, rebase
   onto main and resolve each conflict by keeping main's evolved file and inserting only the
   branch's new additions. Do not take main's side wholesale, which discards the new work, and
   do not take the branch's side, which reverts main's newer content. Bump the version to the
   next minor and record in the commit message that the resolution was additive. Skip commits
   whose content is already on main (`git rebase --onto origin/main <last-subsumed-sha>`), and
   force-push only with `--force-with-lease` for an already-pushed branch.
6. Collect branch names before pruning. `git worktree prune` drops registrations whose
   directories are gone, so branch collection after pruning misses the pruned worktrees'
   branches. Gather the branch list first, then prune, then delete the subsumed local branches.
7. Delete local branches after content is proven on main. A subsumed branch's commits need not
   be ancestors of main to delete safely; use `git branch -D` after the content check, and leave
   remote branches alone unless they are also confirmed subsumed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| `git merge-base --is-ancestor` as the subsumption test | Checked whether each stale branch tip was an ancestor of main | Nearly every branch read unmerged even though its content was already on main through a squash merge | Use touched-file content, not ancestry, for the decision |
| Line-count hit ratio alone for subsumption | Treated a branch as subsumed when most added lines matched main | Main had reworded the merged section, so genuine new content scored low while pure churn scored high | Exclude frontmatter churn and read the unmatched lines before deleting |
| Taking main's side for every rebase conflict | Resolved stale-branch conflicts wholesale to main's version | Discarded the branch's genuinely new section | Resolve additively: keep main's evolved file and insert only the new additions |
| Collecting branch names after pruning | Ran `git worktree prune` before listing branches to delete | Pruned worktrees' branches never made the delete list and had to be re-derived | Collect branch names before pruning |

## Results & Parameters

### Configuration

- Subsumed: every touched file identical to main, or all substantive added content already on
  main. Remove the worktree and the local branch.
- Keep-worthy: at least one substantive addition that is not on main. Rebase and open a PR with
  additive conflict resolution.
- Guard rails: skip fresh registrations from other sessions; delete local branches only after
  the content check; leave remote branches unless they are also subsumed.

### Expected Output

One disposition per branch: `removed-subsumed`, `rebased-and-PR`, or `left-for-open-PR`. Record
each PR URL, each removed worktree path, and each deleted branch name.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Mnemosyne corpus cleanup | ~135 stale worktrees and ~50 local branches triaged by content subsumption | Three PRs opened with additive conflict resolution; the rest removed after the content check | Case notes: [stale-worktree-content-subsumption-cleanup.notes.md](stale-worktree-content-subsumption-cleanup.notes.md) |

## References

- [Git worktree parallel execution lifecycle](git-worktree-parallel-execution-lifecycle.md)
- [Git rebase skip duplicate merged commits](git-rebase-skip-duplicate-merged-commits.md)
