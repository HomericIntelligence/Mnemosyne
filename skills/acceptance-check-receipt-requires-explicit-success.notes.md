# Acceptance Check Receipt Requires Explicit Success — Notes

Supporting evidence for the main entry. These notes are not part of normal retrieval.

## Source case (generalized)

A release-cut acceptance procedure defined a stop rule: the cut stops when a check prints
output. The procedure's acceptance criteria each print nothing when they pass. Six review
findings blocked the pull request. Five were real defects, and each was one instance of the
same fail-open rule. The sixth was already fixed and was proved from the files.

## Finding to fix map

| Class | Defect at head | Fix | Verification |
| --- | --- | --- | --- |
| Empty producer | An archive extract of a directory that is not committed exits non-zero; the extract produces no directory; the recursive diff reports only on stderr, so the check prints nothing and the stop rule does not fire. | Test the extracted directory after the extract and print one receipt line on stdout. | Staged repository without the directory: the guard line prints. With the directory: no output. |
| Empty stream | `git show rev:path | sha256sum` on a missing blob returns the empty-string digest instead of an absence value. | Test `git cat-file -e rev:path` first and return the schema's absence value. | Missing blob and missing revision both return `absent`; an existing blob returns its digest. |
| Partial state | The clean check reads `git diff --name-only HEAD`, so an untracked leftover file passes. | Read `git status --porcelain --untracked-files=all --no-renames`, strip the status prefix, and test each path. | Untracked file prints a dirty line; tracked modification still prints a dirty line; clean checkout prints nothing. |
| Stale binding | A row bound a digest to a document path that a later pull request deleted, and a citation named a decision-record path that no longer exists. | Re-bind the row to the current location of the guide and drop the retired citation. | `git cat-file -e` confirms the new path; the rebind runs both `git show` targets against a staged history. |

## Harness pattern that proved each branch

1. Extract each fenced shell block from the page and run `bash -n` on it.
2. Build a throwaway git repository with a base commit, a commit that adds the expected
   section, and a tag at the cut.
3. Run each changed block with the variables set to the throwaway tree.
4. Assert the exact stdout. One line for each negative case, empty output for the good case.

The harness caught its own wrong expectations. One expectation asserted the empty-stream
digest. The fixed function returned `absent`, which is the correct value.

## Pitfall: a harness can hit the same fail-open shape

A harness that reads a stream of lines into a loop misses a final line without a trailing
newline. Use an explicit terminator or compare whole output strings.

## Pitfall: an annotated tag in the harness opens an editor

A harness that runs `git tag <name>` respects a repository or user `tag.gpgSign` setting. It
then opens an interactive editor and blocks. Pass `-c tag.gpgSign=false` or `GIT_EDITOR=true`.

## Record-set receipt branch (2026-11)

A release rehearsal driver wrote a receipt from a run's step ledger. A new run
on a lane that already met the target wrote an empty `steps` map. The final
check excluded only `failed` and `running` states, so the empty map passed and
the driver reported a complete result.

The driver also recorded a step that was already done as `step-skipped`, never
as `complete`. The receipt could not adopt that row, although the step was
done.

The fix used a positive allowlist:

- at least one step must be `complete`;
- every recorded state must be `complete`;
- an empty ledger exits 1;
- a missing run directory exits 1;
- a reused step reports a partial result (exit 4) and is not adoptable.

Verification used fake executables for the release CLI and the forge CLI. The
harness covered an empty ledger, an all-reused ledger, an unknown state, and an
all-complete ledger. It asserted the exit status and the receipt text. No live
lane was touched.

Limits: the branch is proved against fakes, not a live lane. The driver still
records a done-before step only as `step-skipped`; the receipt now fails
closed, but the driver gap remains.

## Read-failure branch (2026-12)

A stage-verification review found a read helper that wrapped an external
command with the error status suppressed, then normalized missing output to an
empty tuple. The verifier required the value to be a tuple and checked that its
set was a subset of the accepted reservation. A non-zero exit with empty
stdout gave `()`, and the subset check was vacuously true, so the verification
accepted an unread result.

The review reproduced the behavior against the real helper with a fake command
runner that returned exit code 1 and empty stdout. The sibling branch-head read
returned its failure sentinel (`None`) because it validated the output against
a revision pattern. The changed-path read returned `()` because it ended with
`return paths or ()`.

The same review found the test double returned `()` when its changed-path field
was unset, so a test could not distinguish a valid empty result from a failed
read. The suggested correction was to return `None` on a non-zero exit (or
raise), reject `None` before the predicate, and make the double express the
failure value.

Limits: this branch is evidence from a review and a local reproduction of the
defect. The corrected behavior was not run in a merged change.

## Provenance

- Date: 2026-11-01
- Verification: `verified-local`. A staged shell harness ran every changed block. A strict
  documentation build and the repository documentation tests passed.
- Limits: the case comes from one repository. The rules generalize to any procedure that
  reads stdout as its pass signal.
- Added 2026-11-30: the record-set branch. A fake-executable harness proved the empty,
  reused, and unknown states. No live lane ran.
- Limits for the added branch: local fake-executable evidence only.
- Added 2026-12-30: the read-failure branch. A local fake command runner reproduced the
  fail-open read. The corrected branch is not verified in a merged change.