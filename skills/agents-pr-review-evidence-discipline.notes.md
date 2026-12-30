# agents-pr-review-evidence-discipline — supporting notes

## Umask evidence face (v1.2.0 case, 2026-11-08)

### Observed sequence

A release lane reported two nodes as red on the default branch. One was a genuine
regression; the other was not. The closure note for the shared issue named the
temporary-directory path as the cause.

A later audit re-ran both nodes at one commit:

| Condition | `test_release_activate_and_status_cli` |
| --- | --- |
| Host umask `0002`, temporary directory root-owned and sticky (`1777`) | fail |
| Host umask `0002`, temporary directory owned by the runner (`700`) | fail |
| `umask 022`, root-owned sticky temporary directory | **pass** |

The continuous-integration status was green at that same commit.

### Cause

The gate rejects a selected document when it is group-writable:

```python
before.st_mode & 0o022
```

A file created under `umask 0002` has mode `0o664`, so the gate refuses it. Under
`umask 0022` the file has mode `0o644`, and the gate accepts it. The check is
correct; the ambient umask is the difference.

The direct predicate check confirms it:

```text
umask 0002 -> mode 0o664 | rejected by 0o022 gate: True
umask 0022 -> mode 0o644 | rejected by 0o022 gate: False
```

### Decision value added over v1.1.0

The earlier rules cover the default-branch tip against a PR head, and the local
check against observed continuous integration. They do not cover a local red at a
commit that continuous integration passes. The new rule 5 supplies the probe
(read the ambient value, change only it, re-run the same node) and the stop
condition (do not weaken the gate).

### Disposition

Both nodes pass at one commit under a neutral umask. The reported defect was an
environment face. The environment trap is recorded separately for the host.

## Pending hosted-run evidence face (v1.5.0 case, 2026-12-29)

### Observed sequence

A local pytest module run on a fresh copy of the default-branch head failed 3 of 378
nodes. The hosted run for that head was in progress: 41 of 50 jobs were green, 3 were
skipped, and 6 unit-test shards had stayed `in_progress` for more than 65 minutes. The
last completed hosted run was green, but at an older head.

### Cause

Two independent facts settled the question:

- The failing test file, the affected template, and the dependency lockfile had the
  same git blob SHAs at the failing head as at the branch head of the pull request
  that introduced the last change to that test file. That branch head had passed all
  32 hosted shards in its own run. Equal blobs prove the green run tested the same
  content as the failing local tree.
- The 6 pending shards had never entered the test step. Their job step list showed
  the package-install step still `in_progress`. The delay was runner provisioning,
  not test execution.

### Decision value added over v1.4.0

Rule 6 covered a local red only when CI is green at the same commit. The new material
is the content-identity binding: compare blob SHAs from the remote refs to qualify a
green run at a different commit when the failing head has no completed run. The
second addition is the diagnostic: read pending job steps to separate an
infrastructure hang from a test failure before you report anything as red.

### Disposition

The local failures were an environment face. The head was not reported as red. The
issue under review was already discharged by merged work: the replacing change had
removed the issue's test nodes from the promotion manifest and deleted the old
golden mechanism.

### Limit

The local run was not repeated in a fresh virtual environment. The blob-identity
comparison and the green run made that step unnecessary for the verdict.

## Required-gate scope evidence face (v1.6.0 case, 2026-12-30)

### Observed sequence

A focused type check on the changed production source files passed, and the focused
test suites passed with 275 tests. The pull-request body reported the type check and
the lint gate as clean. The required lint job at the exact head failed.

### Cause

The required lint job ran the repository pre-commit hook set over all files. Its
type-check hook reported one error in a new regression test: the test reached a
module attribute through the module object, but the module did not explicitly
export that attribute. The focused type check did not include the test file, so it
could not see this error.

The failed job log gave the hook name, the test file, the line, and the
`attr-defined` diagnostic. A local run of the same type-checker command on the new
test file reproduced the error. The production fix at this head was correct; the
new test line was the only red required check.

### Decision value added over v1.5.0

The earlier rules cover a local red against a green hosted run, a local red against
a green run at another commit, and pending hosted runs. They do not cover a focused
local check that is green on a narrow file set while the required gate is red on a
wider file set. The new rule supplies the probe (read the failed required job log,
then run the gate's own hook over all changed files, including tests) and the stop
condition (a required-gate failure in a test file is a blocking finding, not an
unrelated failure).

### Disposition

The exact-head review reported NO-GO with the test file and line. The production
fix met the acceptance criterion, and the earlier review threads were resolved.
The required lint job was red, so the head could not receive approval.

### Limit

The local reproduction used the type-checker command on the single test file. The
container job output supplied the full gate result.

## Read-only exact-head fix verification (v1.7.0 case, 2026-12-30)

### Observed sequence

A read-only review verified an open pull request at a stated head commit after the
author said that prior review findings were fixed. The pull request showed two
commits, and the commit message named each fix. A local working copy was not at the
reviewed head and was not modified.

### Verification

- Each claimed fix was checked against the blob at the exact head: a file ended with
  a newline, and a corrected document reference resolved to an existing file at that
  head.
- The commit-specific check records were read directly. All were completed and
  successful, including the required gate and the lint job. The lint job step list
  showed that the named hooks ran, including type check, markdown lint, and the
  end-of-file hook.
- The head tree was extracted to an isolated temporary directory. Focused tests ran
  there with the borrowed environment bound to the extracted tree, and the imported
  package path was printed and confirmed inside the tree.
- The head, open review threads, and required checks were read again before the
  verdict review was posted. Every finding thread was resolved. The pass label was
  added and the sibling label removed in one operation. No merge or auto-merge
  request was made.

### Decision value added over v1.6.0

The earlier rules cover branch-vs-tip evidence, environment faces, required-gate
scope, and reproduction of a finding before a code change. This case adds the
read-only variant: verify each claimed fix from remote head content, read
commit-scoped check records and required job steps instead of a pull-request rollup
row, execute focused tests in an extracted head tree with an import-path proof, and
read head, threads, and checks again before changing the label.

### Disposition

Amend this entry with rule 9, its quick-reference commands, the failed-attempts row,
the apply-pattern row, and this note.

### Limit

The refresh helper could not verify or update the local knowledge checkout in this
environment. Duplicate and open-pull-request discovery used the local delivery
revision and the GitHub pull-request list. One open pull request already changed
this entry, so this amendment extends that pull request.

## Pre-existing-claim base binding (v1.8.0 case, 2026-12-30)

### Observed sequence

A repaired pull request at a new review head said that one failing test
"reproduces at the pre-repair base". The claim was checked at three revisions:

| Revision | Result |
| --- | --- |
| Reviewed head | fail |
| Earlier review head (before the repair commits) | fail |
| True merge base against the target branch | pass |

### Cause

The earlier review head contained all branch commits except the repair commits.
It did not contain the target branch alone. A failure that the branch introduced
before the repair therefore failed at both heads and still passed at the merge
base. The words "pre-repair base" named the earlier review head, not the base of
the branch.

### Decision value added over v1.7.0

Rules 4 and 7 require proof for fixes and findings. The v1.6.0 rule 8 covers
required-gate scope, and the v1.7.0 rule 9 covers exact-head verification of a
claimed fix. None tells a reviewer which commit is the base of a pre-existing
claim. Rule 10 binds that claim to the merge base of the reviewed head and the
target branch. It also gives the classification: a pass at the merge base with a
fail at the head is an introduced failure.

### Disposition

The reviewer classified the failure as introduced by the branch and returned
NO-GO. The earlier review head was rejected as base evidence.

### Limit

The test ran in isolated worktrees at the two heads and at the merge base. Each
run selected its own worktree source tree. The interpreter environment was
shared across the three runs.

## New-file end-of-files hook branch (v1.9.0 case, 2026-12-30)

### Observed sequence

A review at the exact PR head saw one red required `lint` job. That job also
reported a type-check failure in a new test. Its Markdown hook log showed zero
lint errors, then reported that the pre-commit end-of-files hook modified one
new Markdown file.

### Cause

The new Markdown file had no final newline. The end-of-files hook rewrote it and
the hook run failed with `files were modified by this hook` and
`pre-commit hook(s) made changes`. A Markdown linter reports zero issues for
that condition.

### Decision value added over v1.8.0

Rule 8 named the new-test type-check branch. The second new-file branch is a
hook that modifies a file rather than a linter that reports an error. The
verdict action is the same (blocking, NO-GO), and the repair is one final
newline plus a rerun of the gate hook.

### Disposition

The review posted a blocking thread for the hook failure and kept NO-GO. The
source branch was not modified by the review.

### Limit

The full pre-commit container hook run was not repeated locally. The review
used the failed job log and the files at the exact head.
