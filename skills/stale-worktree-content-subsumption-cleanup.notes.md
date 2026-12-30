# Notes: Stale Worktree and Branch Cleanup by Content Subsumption

Generalized evidence. No repository, host, or session identifiers are included.

## Measured case

A knowledge-corpus repository accumulated roughly 135 linked worktrees and about 50 local
branches after many isolated learning sessions. Most branches were one- or two-commit skill
amendments cut from an older main. The task was to rebase each against the current default
branch and either open a pull request or remove the branch when main already held its content.

## Decision evidence

- Ancestry was useless as a subsumption test. Squash-merged work lands under a new SHA, so
  almost every branch read unmerged while its content was already on main.
- Zero-diff on touched files classified a large fraction as subsumed immediately.
- For the rest, a non-frontmatter added-line comparison against main separated pure version,
  date, description, and tag churn from substantive content. Reading the unmatched lines
  confirmed that the content was already on main, often reworded, for nearly all of them.
- Three branches carried genuinely new sections. `git merge-tree` predicted clean replay for
  one and conflicts for two. The two conflicting branches were resolved additively: main's
  evolved file was kept and only the new section was inserted, with a minor version bump.
- All three resulting pull requests passed full CI and were mergeable.

## Ordering and guard-rail evidence

- Another session created new worktrees during the audit. The removal set was bound to the
  analyzed inventory, and fresh registrations were left untouched.
- Running `git worktree prune` before collecting branch names lost the pruned worktrees'
  branches from the delete list. Collecting the names first fixed it.
- One removal carried a regenerable virtual environment as an untracked directory. It was the
  only worktree that needed forced removal.

## Verification

- Every removal was checked against main before deletion; no genuinely new content was deleted.
- The three opened pull requests each show a clean, mergeable check rollup.
