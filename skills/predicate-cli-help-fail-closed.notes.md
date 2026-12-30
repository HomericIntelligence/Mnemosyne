# Notes: predicate-cli-help-fail-closed

## Source observation (2026-12-30)

A pull-request policy workflow exempts a bot author from two human checks when the
author login matches a trusted set. The workflow calls a Python helper from a shell
`if` condition and treats exit 0 as a match.

The first helper revision returned 0 for `--help` and `-h` after it printed the
module docstring. That follows the common console-script convention. A review found
that an argument equal to either flag would exit 0 and skip the human checks. The
repair returned exit code 2 for both flags and added subprocess tests that assert
exit 2, including the `--help <value>` case.

## Evidence

- Focused subprocess tests: 24 passed in the repaired change's test module.
- Direct CLI checks on the repaired helper:
  - `--help` -> 2; `-h` -> 2; `--help <value>` -> 2
  - each trusted identity form -> 0 (argument and stdin)
  - human value -> 1; empty stdin -> 1
- The three workflow gate sites invoke the helper. No literal identity comparison
  remains in the run scripts.

## Limits

- The focused tests ran locally in a worktree at the repaired head. The live
  required-check gate was observed at that head after the queued jobs completed.
- These notes do not record repository, organization, person, or issue identifiers.
