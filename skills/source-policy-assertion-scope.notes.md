# Source Policy Assertion Scope — Evidence Notes

## Source case

- A source-text policy test rendered a shell launch template and sliced the
  body of the recorded-removal function.
- The assertion was `assert "|| return 1" not in removal`, where `removal`
  covered the whole function body.
- A correct change added an adoption branch for an unrecorded leftover. That
  branch kept its own failure path, so it used the forbidden form for a
  different purpose.
- The removal policy did not change: the removal invocation warned and
  continued.
- Two consecutive nightly shards selected the test and failed at the
  whole-function assertion. The pull-request gate did not select that module,
  so the stale pin reached the mainline.

## Repair

- The slice starts at the removal invocation and ends at the terminal
  bookkeeping line that completes the removal.
- The scoped slice asserts that the forbidden form is absent and that the
  warning marker is present.
- The sibling cleanup assertion (the cleanup handler must exit zero) stayed.
- The product did not change. The policy was correct; the test scope was
  stale.

## Verification

- The scoped test passed in the affected shards, and the nightly run completed
  green.
- A mutant with the forbidden form in the removal step failed the scoped
  assertion.
- A change to the adoption branch did not affect the scoped assertion.
- `ruff format --check` and `ruff check` passed on the changed test file.

## Commands

```text
uv run --locked --extra dev pytest -q <node> -p no:randomly --no-cov
uv run --locked --extra dev ruff format --check <file>
uv run --locked --extra dev ruff check <file>
```

## Limits

- The exact source form is the contract in this case. A behavior harness for
  the rendered shell fragment was not available at the time.
- The evidence comes from one rendered shell template. The decision rule
  generalizes to source-text policy pins in other artifacts.
- The module is selected only by the nightly tier, so a pull-request run can
  pass while the stale pin remains. The scope repair does not fix the tier
  selection gap.

## Positive call-site pin case

- A regression test closed a coverage gap for a submission directive. It read
  the module source and asserted `source.count('"submit_job"') == 1`, that the
  helper name occurred twice, and a regular expression for one exact call.
- The test failed the intended regression mutation: a re-inlined argument list
  with the previous value.
- The test also failed three behavior-preserving changes: a keyword argument
  (`mode=args.mode`), a spacing change, and a consistent rename of the helper
  at its definition and call site.
- The helper-name count included the `def` line. An unrelated mention of the
  helper name would also fail the test.
- A replacement test monkeypatched the module-level helper, called the public
  submit function with a mode value, and captured the mode argument that the
  entry point sent. The replacement test does not depend on call spelling.

## Positive case verification

- Local execution of four mutants against the delivered script:
  - Re-inlined argument list with the wrong value: the source-text test failed.
  - Hardcoded mode value at the call site: the source-text test failed.
  - Keyword argument, spacing change, and consistent helper rename: the
    source-text test failed although behavior was identical.
- The replacement test ran locally against the delivered script and captured
  the mode value from the public entry point.
- The replacement test was run in a temporary extraction. It is evidence for
  this lesson and was not added to the source repository.

## Positive case limits

- The positive call-site evidence comes from one Python job submission script.
  The rule generalizes to positive source-text pins in other artifacts.
- The source-text test is brittle, not vacuous. It still catches the intended
  behavior change. The defect is the false failure on behavior-preserving
  changes.