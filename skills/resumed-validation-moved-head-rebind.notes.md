# resumed-validation-moved-head-rebind — supporting notes

These notes hold the evidence for
[`resumed-validation-moved-head-rebind.md`](./resumed-validation-moved-head-rebind.md).
They are not part of normal retrieval.

## Source sequence

1. An integration task produced a bounded exact-head report. The report named
   the commit list, commit signature and sign-off checks, a diff-scope check
   against an owned-path list, selected test results, a regression set, and
   repo-wide format, lint, and type gates. The worktree was clean at exit.
2. A later continuation request said to continue interrupted work. The earlier
   report was complete, but the live worktree read showed a new head one commit
   past the reported head. Another step had added the commit during the gap.
3. The new commit changed one line in one configuration data file. The diff
   contained no code paths.
4. The resumed validation classified the delta, ran the test file that consumes
   the changed configuration file, re-ran the selected integration test set at
   the live head, and re-ran the repo-wide format, lint, and type gates at the
   live head. All checks passed and the worktree remained clean.
5. The resumed report named the live head, listed all commits from the original
   base, and bound each result to the live head. The original test evidence for
   unchanged source stayed valid because the delta did not touch those paths.

## Decision support

| Question | Evidence |
| --- | --- |
| Is the prior report still current? | No: the live head differed from the reported head. |
| Must the new commit be reverted to match the old report? | No: the new commit was additive and outside the prior task's write scope. |
| Must all prior tests run again? | Not by source change alone. The delta touched one configuration file. The consumer test and cheap gates ran again; the selected suite was re-run because it was fast enough to bind to the live head. |
| What proves the resumed state? | Live head, clean worktree, commit list, and per-check results bound to the live head. |

## Verification level

verified-local: the resume read, delta classification, path-specific consumer
test, selected test set, and repo-wide gates all ran in one session. The counts
were successful and the worktree was clean at the end.
