# Notes: dated-git-revision-empty-index-read

Supporting evidence for the main entry. All identifiers are generalized; repository
names, paths, and session identities stay out of the durable record.

## Session evidence

An implementation dispatch checked a reviewed plan that had been written on an earlier
date. The task was to verify whether named files already carried the requested change at
plan time.

1. The task worktree had a truncated commit history. Its oldest reachable commit was
   newer than the plan date.
2. A date-filtered log with a path filter was run inside a command substitution in the
   revision position of a `git show <rev>:<path>` read:
   `git show $(git log --format=%h -1 --before=<date> <ref> -- <path>):<path>`.
   No commit in the available history was older than the date, so the substitution
   produced an empty string.
3. Git parsed the argument as `:<path>` and read the index copy. The command exited 0
   and printed the current file content. The output looked like a valid historical
   snapshot and supported an initial "already present at plan time" reading.
4. A separate, unfiltered date selection, `git rev-list -1 --before=<date> <ref>`,
   printed an empty value (`rev=[]` in the captured command output). Using that empty
   value for a path absent from the index produced
   `fatal: path '<path>' does not exist`, which points at a missing file rather than at
   history that does not reach the date.
5. A later oldest-commit date check showed that the available history started after the
   plan date. The historical state was therefore not verifiable from that checkout, and
   the evidence record was corrected to cite only current-tree facts.

## Reproduction in an isolated repository

A scratch repository was created with one commit whose git dates were set after the
query date, then a modified, staged file:

| Command | Result |
| --- | --- |
| `git show :<path>` | printed the staged content, exit status 0 |
| `rev=$(git log --format=%h -1 --before=<earlier-date> HEAD -- <path>)` | `rev` is empty |
| `git show $rev:<path>` | printed the staged content, exit status 0 |

This proved two points: an empty date selection resolves to the index form, and the
fallback succeeds without a warning.

## Decision record

- Resolve the date boundary commit without a path filter, store it in a variable, and
  verify that it is non-empty and a commit before any `<rev>:<path>` read.
- Check the oldest reachable commit date against the target date before you interpret
  an empty selection. A false `is-shallow-repository` answer does not prove complete
  history because an export, a squash, or a rewrite can also truncate the oldest
  reachable commit.
- Test path presence at the resolved commit with `git cat-file -e`; do not infer absence
  from an empty path-filtered date log.
- On an uncovered date, report the evidence limit and bind any decision to current-tree
  evidence or to commits fetched from the owning remote.
- Include the selected commit identifier with historical content so a reader can check
  the binding.

## Boundary

This entry covers date-selected historical reads and the `:path` index form. For
partial-clone fetch hazards and shallow-store detection, see
[ambient-partial-clone-lazy-fetch-read-hazard](ambient-partial-clone-lazy-fetch-read-hazard.md).
For explicit absence checks in digest computations, see
[acceptance-check-receipt-requires-explicit-success](acceptance-check-receipt-requires-explicit-success.md).
For the planning workflow that uses these historical checks, see
[planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md).
