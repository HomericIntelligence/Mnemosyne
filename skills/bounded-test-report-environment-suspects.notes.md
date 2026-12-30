# Supporting evidence: bounded-test-report-environment-suspects

All identifiers are generalized. Repository names, paths, issue numbers, and
local host details are withheld.

## Source observation

A focused test-runner task required one exact `pytest` command over 16 test
modules. The task prohibited file edits and other test runs, and asked for the
selected count, pass and fail counts, and every failure with source locations.

The command took more than the foreground timeout and continued as a tracked
background shell. Its completion result showed the start and end of the output
with a middle slice omitted, and named a saved full-output file. Reading that
file recovered the omitted failure blocks and source locations.

The terminal summary reported 1594 passed, 11 failed, 1 xfailed, and 1 warning.
The selected count is 1606. The failures had three observed signatures:

- Seven failures stopped in path-mode or storage-record validation while the
  ambient umask was `0002`. The failure text reported a group-writable created
  directory (`0775`) or an ignored group-writable storage record.
- One failure stopped in a port-lease check for an ephemeral port that the test
  selected before the launch.
- Three failures were previous-release compatibility checks that reported a
  missing model value or a component-identity mismatch from fixture input.

The task prohibited edits and extra tests, so the runner did not test a changed
umask, a different temporary root, an isolated port, or a baseline. It reported
all 11 failures as failures, quoted their source locations and causes, and did
not claim a regression or a pass.

## Reusable change

The source adds a decision branch for a bounded read-only test report: keep all
failures in the raw report, identify host-environment suspects from the observed
precondition fields, and do not spend the bounded command on confirmation runs.
A later authorized run can control one variable at a time.

Related entries and boundaries:

- `extract-test-failures` covers extraction and grouping of test failures.
- `run-tests` covers exact command execution and outcome counts.
- `local-test-env-guard-divergence` covers confirming an environment failure by
  rerunning under a controlled environment. That rerun is outside this task.
- `local-test-env-involuntary-ancestor` covers a rejected ancestor outside the
  operator's writable scope.
- `previous-release-test-synthesized-input` covers tracing the producer of a
  compatibility-test input before calling it a rollback break.

## Verification limit

This rule comes from one observed read-only test run. It did not run a controlled
rerun or a baseline comparison. The persisted full-output recovery, count
derivation, and failure source extraction succeeded; the environment-suspect
classification is a report label, not a confirmed root-cause verdict.
