---
name: post-rebase-range-diff-interdiff-triage
description: "Classify a commit that `git range-diff` marks `!` after a rebase onto an updated trunk. Use when a post-rebase content-identity audit shows `!` instead of `=`, and you must decide whether the replayed patch changed, only its hunk context shifted, the trunk already applied the same edit, or the replay drifted, before treating a review verdict as stale or restoring a line."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
license: BSD-3-Clause
tags:
  - git
  - rebase
  - range-diff
  - interdiff
  - hunk-context
  - patch-identity
  - content-audit
  - convergence
---

# Triage a `!` Commit in a Post-Rebase Range-Diff

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Audit that a multi-commit rebase onto an updated trunk preserved the reviewed change when `git range-diff` marks a commit as differing (`!`). |
| **Outcome** | The single `!` commit removed the same lines in the replay. The interdiff changed only hunk-context lines because the new trunk inserted an unrelated block next to the hunk. The correct classification was a hunk-context shift; the change was preserved. |
| **Verification** | verified-local — the range-diff and interdiff were reproduced from the old and new commit objects, the cleared patch lines were compared, and the end-state invariant was checked on the rebased head. |

## When to Use

- After `git rebase <updated-trunk>`, you audit content preservation with
  `git range-diff <old-base>..<old-head> <new-base>..<new-head>` and one or
  more commits show `!` instead of `=`.
- A `!` entry appears before a `force-with-lease` push, and you must decide
  whether a delivered review verdict is stale on the new head.
- You must determine whether the replay dropped part of the change, whether
  the trunk already made the same edit, or whether to restore a line.
- The new trunk changed the same file between the old and new base: adjacent
  edits, an inserted block, or an independent fix of the same symbol.

## Verified Workflow

### Quick Reference

```bash
# 1. Audit the old and new commit ranges against pinned bases.
git range-diff <old-base>..<old-head> <new-base>..<new-head>

# 2. Read the whole `!` block. Do not filter it to `^     [+-]` lines:
#    interdiff-changed lines start at 4-space indent; 5-space lines are
#    interdiff context (patch lines that are identical in both patches).
#    Format: <4 spaces><interdiff marker><patch line>
#      ` -<removed-line>`   unchanged patch deletion (interdiff context)
#      `- <context-line>`   hunk-context line only in the old patch (changed)
#      `+ <context-line>`   hunk-context line only in the new patch (changed)
#      `--<removed-line>`   patch deletion only in the old patch (changed body)
#      `++<added-line>`     patch addition only in the new patch (changed body)

# 3. Verify the real change on the rebased head.
git show <new-commit> -- <path>                          # replay's changed lines
git log -S'<token>' --oneline <old-base>..<new-base>     # trunk adopted the edit?
git grep -n '<token>' HEAD -- <paths>; echo "rc=$?"      # end-state invariant (rc=1: absent)
```

### Suggested Approach

1. **Check every commit's status marker.** Do not test equality with a
   negative character class over the header line (for example
   `grep -cE '^[0-9]+:.*[^=<>!]'`). Hashes and subjects contain such
   characters, so every line matches. Match the status token between the
   commit columns, or list only the `!` headers (`grep -E '^[0-9]+:.* ! '`).
2. **Read the interdiff for each `!` commit.** `git range-diff` shows a diff
   between the old patch and the replayed patch. Each inner line has a
   4-space indent, an interdiff marker (space = unchanged, `-` = only in the
   old patch, `+` = only in the new patch), and the original patch line.
   The first character of the patch line tells what kind of line changed:
   - a space is hunk context;
   - `+` or `-` is a line the commit adds or removes;
   - `@@` is a hunk header.
3. **Classify each changed interdiff line** (4-space indent plus an
   interdiff `-` or `+`):
   - **Hunk-context shift — change preserved.** Every changed line is a
     patch-context line: the character after the interdiff marker is a
     space, for example `    - <old context>` and `    + <new trunk line>`.
     The trunk changed text adjacent to the hunk, so the hunk's context
     lines differ. Every added or removed line of the commit itself is
     identical. Verify the end-state invariant on the rebased head and
     record "context shift; change preserved". Do not restore lines and do
     not re-review.
   - **Convergent drop — trunk already made the edit.** A changed line is a
     patch added or removed line (`--<line>` or `++<line>`) and the new
     base already contains the same edit, so the replay dropped the
     now-redundant hunk. Confirm the trunk already contains the edit
     (`git log -S'<token>' <old-base>..<new-base>`,
     `git show <new-base>:<path>`). Verify the end-state invariant. Do not
     restore the removed line: the trunk retired it.
   - **Real drift — the replay changed the commit.** A patch added or
     removed line changed or disappeared with no matching trunk edit. Treat
     the replayed patch as changed: inspect the changed hunk, run the
     covering tests, and re-review or re-verify the altered behavior before
     you keep a verdict or push.
4. **Verify before you classify.** Compare the old and new patch bodies and
   check the invariant on the rebased head. Do not infer convergence from a
   line that starts with `-` inside the `!` block: an unchanged patch
   deletion is interdiff context, not evidence that the trunk adopted it.
5. **Record the result.** Record which commits were `=`, which `!` entries
   were context shifts, which were convergent drops, and the invariant
   result. When the replayed patch is identical apart from context (or a
   convergent drop), a verdict bound to the old head stays valid on the new
   head.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Counted non-equal commits with `grep -cE '^[0-9]+:.*[^=<>!]'` | Required at least one character outside `=<>!` on each commit header line | Every header line contains hashes and subjects with such characters, so the count equaled the number of commits while two commits were exact copies | Match the status token between the two commit columns, not a character class over the whole line |
| Filtered the `!` block with `grep -E '^     [+-]'` to show the differing lines | Kept lines with a 5-space indent followed by `+` or `-` | That pattern selects unchanged interdiff context whose patch line is a deletion or addition, and it hides the changed interdiff lines at 4-space indent. The unchanged deletion then looked like the only difference | Read the whole `!` block. Interdiff changes are 4-space indented; 5-space lines are context shared by both patches |
| Read the unchanged `-<constant> = <value>` line as trunk-side convergence | Concluded the new base had already removed the same constant, based on one line inside the `!` block | The new base still contained the constant. The changed lines were hunk-context lines because the trunk inserted an adjacent block, and the replay still removed the constant | Check which lines the interdiff marks as changed, and confirm a convergence claim against the new base before classifying |

## Results & Parameters

- **Audit shape:** a three-commit branch; two commits `=`; one `!` commit.
- **What the interdiff changed:** two trailing hunk-context lines removed
  and two inserted lines added, because the new base inserted an unrelated
  block directly after the hunk.
- **What the interdiff preserved:** the commit's removed lines and all
  other added and removed lines; inside the interdiff they appear as
  context lines with 5-space indent.
- **Invariant check:** the retired symbols were absent on the rebased head
  (grep exit code 1), and the focused configuration, render, and validation
  suites passed on the rebased head.
- **Classification rule in one line:** changed interdiff lines that are
  patch context = hunk-context shift; changed patch added/removed lines
  explained by the new base = convergence; otherwise = drift.

### Related skills

- `agents-pr-review-forked-terminal-verdict-supersession` — step 6 proves
  a rebase kept a reviewed patch with `git range-diff`; this entry gives
  the `!` classification for that proof.
- `git-rebase-skip-duplicate-merged-commits` — commit-level duplicate work
  already on the trunk; this entry covers hunk-context shifts and single
  hunk convergence inside an otherwise unique commit.
- `shared-checkout-unstable-ref-reads` — pin the ranges to fetched SHAs;
  an ambient trunk ref can move between the rebase and the audit.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| A fleet-scheduler repository with a shared agent credential | A three-commit implementation branch rebased onto a trunk that had inserted an unrelated block next to a removed-constant hunk | verified-local; the range-diff was reproduced from the old and new commit objects; the `!` interdiff changed only hunk-context lines; the replay removed the same lines; the invariant grep held and the focused suites passed |
