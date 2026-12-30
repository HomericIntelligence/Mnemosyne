---
name: dated-git-revision-empty-index-read
license: BSD-3-Clause
description: "Guard date-selected Git reads against the empty-revision index fallback. Use when `git rev-list --before`, `git log --before`, or another date expression selects a commit to show what a file contained at plan time, filing time, or another past date, and the checkout can have shallow, truncated, exported, or rewritten history. Require a non-empty verified commit and a coverage check; treat an empty selection as an evidence limit, not as the index copy or the current file."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - git
  - dated-revision
  - empty-revision
  - index-read
  - git-show
  - shallow-clone
  - truncated-history
  - command-substitution
  - historical-verification
  - silent-fallback
  - evidence-limit
---

# Dated Git Revision Empty Selection Reads the Index

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep a failed date-based Git revision selection from returning the index copy as a historical file snapshot. |
| **Outcome** | Successful. The fallback was reproduced in an isolated repository, and the guarded read returns an explicit "history does not cover the date" result. |

When you select a commit by date, an empty result is a query failure. If that empty value
reaches the revision position of `<rev>:<path>`, Git reads `:<path>` from the index. The
command exits with status 0 and prints the staged file. On a clean worktree the index matches
`HEAD`, so the output looks like a valid historical snapshot.

## When to Use

- You prove a time-bound claim about a file: "the file contained this section at plan time",
  "the path existed at filing time", or "the content was absent before the release".
- You select a commit with `git rev-list -1 --before=<date>`, `git log --before=<date>`, or
  another date expression and substitute the result into `git show <rev>:<path>`.
- The worktree or clone has shallow, truncated, exported, or rewritten history, so its oldest
  reachable commit can be newer than the target date.
- An empty selection printed current file content, or a "path does not exist" error, during a
  historical read.
- A plan, review, or closeout record cites "already present at that time" as proof.

## Verified Workflow

### Quick Reference

```bash
# 1. Check the history window. Compare this date with the target date.
git log --reverse --format=%cI "$ref" | head -1

# 2. Resolve the date boundary to a verified commit. Do not add a path filter here.
rev=$(git rev-list -1 --before="$date" "$ref")
test -n "$rev" || { echo "available history does not reach $date"; exit 1; }
git rev-parse --verify --quiet "${rev}^{commit}" >/dev/null \
  || { echo "invalid revision: $rev"; exit 1; }

# 3. Test the path at that commit before you read it.
if git cat-file -e "${rev}:${path}" 2>/dev/null; then
  git show "${rev}:${path}"
else
  echo "path is absent at ${rev}"
fi
```

### Suggested Approach

1. **Keep the revision selection out of the path argument.** Bind the selected commit to a
   variable. Check that it is non-empty and that it names a commit before you use it in
   `git show`, `git cat-file`, or `git diff`. Quoting does not prevent the fallback:
   `"${rev}:${path}"` with an empty `rev` is still `":${path}"`, which is the index form.
2. **Check history coverage before you interpret an empty result.** Compare the date of the
   oldest reachable commit with the target date. `git rev-parse --is-shallow-repository`
   returns `true` for a shallow clone. A `false` result does not prove complete history: an
   export, a squash, or a history rewrite can also move the oldest reachable commit after the
   target date. The oldest-commit date is the direct check.
3. **Resolve the date boundary without a path filter.** A path-filtered
   `git log --before=<date> <ref> -- <path>` can be empty for three different reasons: no
   commit touched the path before the date, the path did not exist at the date, or no reachable
   commit is older than the date. Resolve the boundary commit first, then test the path at that
   commit with `git cat-file -e` to separate these cases.
4. **Treat an empty selection as an evidence limit.** When the date is not covered, state it:
   "the oldest reachable commit is <date>, so the state at <target date> is not verifiable from
   this checkout." Base the decision on evidence that the current commit can supply, or get the
   missing commits from the owning remote. Do not use the current file, the index copy, or an
   assumption in place of the historical read.
5. **Report the commit identifier with the content.** A correct selection that equals the
   current `HEAD` proves the content at the current commit, not the content at the target
   date. A later reader needs the commit identity to check the binding.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| 1 | Read a file at a target date with `git show $(git log --format=%h -1 --before=<date> <ref> -- <path>):<path>` in a checkout whose oldest commit was newer than the date | The selection returned an empty string. Git parsed the argument as `:<path>` and read the index copy. `git show` exited 0 and printed the current file, so the output looked like valid historical evidence | Resolve the date boundary into a variable, require a non-empty commit, and guard the read before any path argument |
| 2 | Let an empty selection flow into `git show <rev>:<path>` without a guard | Git reported only `fatal: path '<path>' does not exist` for the index. That message points at a missing path, not at history that cannot reach the date | Validate the selection separately and report "no commit before <date> in available history" before the path read |

## Results & Parameters

### Configuration

```yaml
dated_read:
  coverage_probe: "git log --reverse --format=%cI <ref> | head -1"
  boundary_commit: "git rev-list -1 --before=<date> <ref>"
  commit_verify: "git rev-parse --verify --quiet <rev>^{commit}"
  path_presence: "git cat-file -e <rev>:<path>"
  content_read: "git show <rev>:<path>"
  empty_selection: "stop; record the date as not verifiable from this checkout"
```

### Expected Output

- A verified commit identifier and the file content at that commit, or one explicit finding
  that the available history does not cover the target date.
- No historical claim based on `:path` or on the content of the current worktree.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Isolated repository worktree | A task worktree with truncated history, plus a local scratch repository | The `:path` read returned the staged file with exit status 0 after an empty date selection. The scratch test showed the fallback with staged content. See [notes](dated-git-revision-empty-index-read.notes.md). |

## References

- [Git revisions](https://git-scm.com/docs/gitrevisions) — `<rev>:<path>` paths and the `:<path>` index form.
- [git-rev-list](https://git-scm.com/docs/git-rev-list) — `--before=<date>` and revision selection.
- [ambient-partial-clone-lazy-fetch-read-hazard](ambient-partial-clone-lazy-fetch-read-hazard.md) — partial-clone read hazards and shallow-store detection.
- [acceptance-check-receipt-requires-explicit-success](acceptance-check-receipt-requires-explicit-success.md) — explicit absence checks for `git show`-based digests.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — temporal premise checks and hand-off rebinds.
