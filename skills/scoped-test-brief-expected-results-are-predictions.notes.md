# Notes: Scoped Test Brief Expected Results Are Predictions

Privacy-safe supporting evidence for
[scoped-test-brief-expected-results-are-predictions](scoped-test-brief-expected-results-are-predictions.md).
Project names, paths, and model identifiers are generalized.

## Source session shape

- Task: a read-only sub-agent brief that named one exact test command with 7
  node IDs, and stated the expected RED pattern: five failures for the
  legacy-preferring behavior, five passes for the characterization cases.
- The production implementation was intentionally unchanged (TDD RED phase).
  The brief forbade edits, staging, commits, and a wider suite.

## Interpreter substitution sequence

1. The literal command failed at start: the shell default interpreter reported
   no test runner installed.
2. A second interpreter on the host had the runner but failed plugin import on
   a missing third-party dependency.
3. The project documentation and repository layout identified the project
   virtual environment in the main checkout, with an editable install that
   resolved the package to the main checkout source.
4. Binding: runner interpreter from the main checkout virtual environment plus
   an explicit `PYTHONPATH` pointing at the worktree source. Verified with the
   one-line import check: the package file resolved inside the worktree under
   test.
5. The report disclosed the substitution and the binding before the results.

## Expansion and deviation evidence

- 7 named node IDs collected as 10 items after parameter expansion
  (two tests were parametrized with 2 and 3 cases).
- Prediction: 5 failures, 5 passes. Result: 6 failures, 4 passes.
- Deviation A (predicted pass, failed): an unrefreshed-record
  characterization case failed on an extra warning note emitted for a different
  model than the record under test. Classified as fixture-data: the assertion
  compared the full note tuple, and the note came from a sibling model's
  imageless cookbook in the shared fixture.
- Deviation B (predicted pass, failed): a render-authority characterization
  case failed because the launch script named the cookbook-resolved weights
  path, not the pool artifact path. Classified as code mechanism: read-only
  inspection showed the engine argument is built from the resolved recipe
  record, and the same code path exists in the main checkout, so it was not an
  environment artifact.
- One predicted-fail parametrized case actually passed (a broken-symlink
  variant); the report said so instead of merging it into the predicted-fail
  group.

## Report shape that worked

- Opening line: collected count, pass/fail counts, exit code, duration.
- Passed list: exact node IDs.
- Failed list: exact node IDs, each with assertion line and mechanism.
- Separate section: "discrepancies with the predicted pattern", naming the two
  deviation cases and stating that the stated expectations did not hold.
- Closing environment note: interpreter substitution and import-binding proof.