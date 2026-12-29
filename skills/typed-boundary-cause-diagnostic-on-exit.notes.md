# Notes: typed-boundary-cause-diagnostic-on-exit

Supporting evidence for the main entry. Privacy screened: no repository,
organization, issue, path, or credential identifiers.

## Source session evidence

- A CI script catches `ValueError`, `OSError`, `KeyError`, `TypeError`, and
  `subprocess.SubprocessError` at one entry point. Before the change it printed
  one fixed sentence and returned `1`. Every distinct cause produced identical
  output, so a failing job could not be attributed.
- The change adds `as error` and one stderr line with `type(error).__name__` and
  `error`. The first line, the exit code, and every output file are unchanged.
- Four workflow consumers of the script read exit codes and `--output` artifact
  files. None parse the sentence. The extra line cannot break a parser.
- Before the change, a structured record field was rejected. The record
  validation fails closed on unknown keys, so an additive field would have
  created a new failure. Diagnostics stayed on stderr.
- Verification: a missing input printed
  `Why: FileNotFoundError: [Errno 2] No such file or directory: '...'` and
  exited `1`. The focused suite passed 45 tests. Lint and format checks were
  clean. The required CI check had not run at review time, so the review gave a
  verdict without a gate label.

## Review-verification addition (v1.1.0)

- A review of the change ran the boundary entry point with two distinct failing
  inputs. A missing input printed
  `Why: FileNotFoundError: [Errno 2] No such file or directory: '...'` and
  exited `1`. A malformed JSON input printed
  `Why: JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)`
  and exited `1`. The first line was byte-identical in both runs.
- The focused suite passed 45 tests, but a search of the test file found no call
  to the boundary entry point. All tests called inner functions. The suite
  result is the same before and after the change, so it is not evidence for the
  new handler line.
- One probe shows that the cause line prints. Two probes with distinct causes
  show that the reasons are distinguishable. The reviewer used both probes and
  did not treat the passing suite as proof.

## Why the main entry is separate from two related entries

- `preserve-primary-failure-diagnostics.md` keeps the primary failure evidence
  when a follow-up probe also fails, and it keeps the result blocked. Its
  decision is about a causal chain of two failures. The other order matters
  there: capture the initial failure before the probe runs. This entry has one
  failure and no probe.
- `parse-boundary-error-context-safe-access.md` keeps a typed error from
  becoming a bare `KeyError` inside the error path. Its decision is safe mapping
  access before the completeness proof. This entry keeps the message stable and
  exposes the exception class; it does not change how the error is built.
- A reader who asks "why did this boundary fail?" can act on both entries. Each
  entry gives a different ordering of work. Do not merge them without a distinct
  trigger for each branch.

## Corpus entries inspected for duplication

- `preserve-primary-failure-diagnostics` — different trigger (probe failure).
- `parse-boundary-error-context-safe-access` — different trigger (strict index in
  the error path).
- `python-logging-and-silent-error-patterns` — documents silent `ValueError`
  swallowing. It recommends propagation, not a bounded cause line.
- `logging-subprocess-context-tracking`, `bash-stderr-jq-separation`,
  `tooling-cli-batch-terminal-outcome-contracts` — handle stream separation and
  terminal outcomes, not a fixed-sentence cause line.
- `agents-pr-review-evidence-discipline` — covers PR-head evidence, evidence
  tags, and proof for a new regression test. This entry owns the probe that
  verifies the diagnostic line at the boundary entry point.
- `testing-non-vacuous-regression-guards-behavior-unchanged` — covers guards
  for logic that does not change. This entry covers a new diagnostic output
  that no existing test executes.
- `verify-pr-ready` — covers gate evidence, not boundary diagnostics.