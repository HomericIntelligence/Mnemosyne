# verification-gate-authoritative-fresh-evidence — supporting notes

These notes hold supporting evidence for
[verification-gate-authoritative-fresh-evidence.md](./verification-gate-authoritative-fresh-evidence.md).
They are not part of normal retrieval.

## Source case (generalized)

A terminal verification gate checked that a stage result matched an external
record. The stage reservation came from a caller-supplied field that defaulted
to an empty set. The changed-path reader ran an external CLI with
`check=False`, parsed stdout, and returned an empty tuple when the command
failed. The CLI requested at most one hundred items and could omit later items.
The reconciler also re-read the command record, discarded that result, and
verified the stage result from the earlier read. The test double returned an
empty tuple for an unset changed-path field, so no test could model a failed
read.

## Observed failure modes

- A command return code of one with empty stdout produced `()` instead of a
  failure sentinel. A subset check against the reservation then passed.
- The item count could be shorter than the reported changed-file total when the
  external CLI capped the listing.
- The accepted reservation came from a caller-supplied default-empty field, not
  from the finalized plan file scope used by the normal implementation path.
- A re-read validated the record identity, then the code verified the stage
  result from the discarded earlier read.
- The fake returned `()` for an unset field and returned no branch head when no
  open record existed, so it could not express a failed read or an existing
  branch with a missing child record.

## Remediation verified locally

- The changed-path reader checked the return code, parsed the file list and the
  reported total, and returned `None` on a nonzero exit, malformed shape,
  missing field, or count mismatch.
- The coordinator derived the reservation from the admitted finalized plan
  scope and bound that scope to the stage attempt. Documentation named the plan
  scope as the provenance.
- The reconciler verified the stage result from the fresh read result.
- The test double returned `None` for an unset field, allowed explicit empty
  lists, and could express an existing branch with no open record.
- Focused fleet, stage, query, and fake tests passed: 263 passed.
- Fast test selection passed: 4034 passed, 6 skipped, 1 expected failure.
- A broad stage run passed 1332 tests and had two unrelated source-preparation
  timeout failures in planning tests that the change did not touch.
- Formatting, lint, and type checks on the changed files passed.
