# Notes: post-rebase range-diff interdiff triage

## Evidence timeline

- Source session: 2026-11-01 (a multi-commit implementation branch rebased onto an
  updated trunk before a force-with-lease push).
- Reproduction and correction: 2026-12-29. The old commit objects were fetched
  through the hosting API as patches, replayed onto the old base in an isolated
  scratch repository, and compared with the rebased chain with
  `git range-diff`.

## Anonymized observed interdiff

Format: `<4 spaces><interdiff marker><patch line>`. The commit removed two
constants and some tests. The new trunk had inserted an unrelated block
directly after the hunk.

```text
1:  <old> ! 1:  <new> feat(...): ...
    @@ <path>: <line above hunk>
      <unchanged context line>
     -<CONSTANT_A> = <value>
      
    - 
    - def <next def in the old base>:
    + # <first line of the unrelated block inserted by the new base>
    + # <second line of the inserted block>
2:  <old> = 2:  <new> test(...): ...
3:  <old> = 3:  <new> docs(...): ...
```

Interpretation of the printed lines:

- `     -<CONSTANT_A> = <value>` has a 5-space indent. It is interdiff context:
  the patch line `-<CONSTANT_A> = <value>` is present in both patches. The
  constant was removed before and after the rebase.
- `    - <blank>` and `    - def <next def...>` are interdiff removals of
  patch-context lines (the character after the interdiff `-` is a space).
- `    + # <...>` lines are interdiff additions of patch-context lines (the
  character after the interdiff `+` is a space).
- The two other commits are `=` (identical patches).

The earlier session diagnosis said "one line differs: `<CONSTANT_A>` removed
on the trunk already". The reproduction showed that diagnosis was wrong: the
trunk still contained `<CONSTANT_A>`, and the changed lines were hunk-context
lines only. See the Failed Attempts row "Read the unchanged
`-<constant> = <value>` line as trunk-side convergence".

## Reproduction commands (generic)

```bash
# Reconstruct the old commits from the hosting API patches, in order.
git worktree add --detach /tmp/rd-old <old-base>
cd /tmp/rd-old
git am <old-commit-1>.patch <old-commit-2>.patch <old-commit-3>.patch
OLD_HEAD=$(git rev-parse HEAD)

# Compare the old and new ranges in one object store.
git range-diff <old-base>.."$OLD_HEAD" <new-base>..<new-head>
```

## End-state invariant checked on the rebased head

- `git grep -n '<retired-symbol>' HEAD -- <paths>` returned no match.
- The focused configuration, render, and validation suites passed on the
  rebased head.

## Limits

- The convergence branch (`--<line>`/`++<line>` interdiff changes explained by
  a trunk-side edit) follows from the same interdiff grammar. The executed
  case in this note is the hunk-context shift branch. Do not cite this note as
  an executed convergence case.
