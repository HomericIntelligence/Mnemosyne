# Notes: Verification Gate Zero-Test False Pass

Supporting evidence for
[`testing-verification-gate-zero-test-false-pass`](./testing-verification-gate-zero-test-false-pass.md).
Prior versions are in Git history.

## Case Index

| Case | Source | Verification | Disposition |
| --- | --- | --- | --- |
| Plan-named selector with no matching tests (automation lane, 2026-10) | this amendment | verified-local; command output observed, substitution applied and disclosed | Added the plan-command triage branch, the wrong-selector-versus-nonexistent-check distinction, and the disclosure rule |
| Cited passing checks that did not execute the covering tests (plan review, 2026-12) | this amendment | verified-local; check runs, job logs, and workflow conditions read only | Added run and event binding, the route-skipped marker gate and tier-excluded directory branches, variant node-ID evidence, and the replacement-route rule |

## Case Details

### Plan-named selector with no matching tests

An approved implementation plan named a verification command of the form
`pytest -k "word_a and word_b"`. The suite had about 15,000 tests; the run deselected all of them
and exited with code 5. A suite-wide search for each token found no test that carried either: the
plan referenced checks that did not exist rather than mis-selecting real ones. The invariant the
command guarded (no cited line numbers moved by the change) was then verified by diff inspection:
the only hunk replaced one line in place, so every earlier line kept its number. The delivery
record kept the original command, the exit 5 result, the token search result, and the substitute
evidence as a named gap instead of a pass.

Recovery order that worked: classify by token search first, name the invariant second, verify with
the smallest bounded alternative third, disclose fourth. Silent acceptance would have hidden the
plan defect; silent blocking would have stopped correct work whose invariant had direct evidence.

### Cited passing checks that did not execute the covering tests

An issue plan cited two passing pull-request gate checks as hosted evidence that both parameterized
variants of an affected integration fixture ran at the corrected source. The plan offered those
gates as available acceptance evidence and left a focused hosted dispatch as a conditional fallback.

A read-only audit of the cited head commit showed that neither gate executed the affected fixture:

- One check was a marker job. Its log was one echo line. Its dependency was a reusable integration
  workflow job whose `if:` condition runs only for a promotion-route pull request or a push to the
  main or production branch. On an ordinary pull request that job was skipped, and the marker job
  still concluded success.
- The other check ran the pull-request test tier. That tier's module inventory partitions only the
  root test modules, and the suite directory that held the affected module ran only through a
  separate integration workflow. The job log reported thousands of passed tests and no covering
  node.

Focused dispatches of the integration workflow had run at the merge commit, but their keywords
selected other modules. The recorded failure reproduction was a dispatch whose keyword selected
four node IDs: two adapter cases in both variants, where the current variant passed and the upgrade
variant failed in fixture setup at the stale expectation.

The reviewer asked for the plan to correct the behavior-first section and the acceptance mapping:
bind each cited check to its run event and job log, require the covering module and each named
variant node ID in the log, treat a marker job with a skipped real job and a tier job that excludes
the suite directory as not run, and make evidence from a route that executes the tests mandatory
instead of conditional. Also, an ownership list for later suffix growth in the same plan omitted
one contributing merge; the supplied list accounted for 38 of 39 entries, which showed the defect
by arithmetic before any file edit.
