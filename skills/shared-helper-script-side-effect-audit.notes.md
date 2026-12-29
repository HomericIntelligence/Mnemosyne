# Notes: shared helper script side-effect audit

Supporting evidence for `shared-helper-script-side-effect-audit.md`. Main-file rules stay in the main file; this file holds the session-grade detail.

## Verified context (privacy-generalized)

Source session: a bounded batch worker ran a plan-and-review exchange on issue records. The worker authority allowed local writes in its own scratch directory and writes to prepared artifact comments only. Forge labels, issue state, and coordinator records were outside its authority.

The environment's shared bin directory held a helper that looked like a report validator for the worker's batch file. The worker executed it to check its report before the final message.

## Helper behavior pattern (from source inspection after the run)

1. Resolve the report path for the batch name.
2. Create a per-batch verify directory under the coordinator state tree.
3. Read the report and iterate its entries.
4. For each entry with a successful verdict outcome, run a forge label add call and remove lower-rank state labels.
5. Save a coordinator ledger file with batch, verdict, and label state.

## Observed side effect

The worker report was an object with a list field. The helper iterated the object keys, then stopped with a type error on the first entry before any label call.

- Created: one empty directory under the coordinator verify tree.
- Written state: none.
- Forge calls: none.

The result stayed safe because of the report shape mismatch, not because the helper was read-only. A report in the helper shape would have added labels and saved a ledger file from a worker run.

## Interface mismatch for coordinator follow-up

The helper expected the report file to be a bare list of entries. Worker reports used an object wrapper with a batch identifier and an entries list. Sibling batches used both shapes, so the helper crashed on the object shape before its first entry.

## Related corpus entries checked

- `coordinator-owned-terminal-review-lanes`: coordinator owns terminal lane launches. It does not cover helper script side-effect audits.
- `automation-agent-tool-scopes-least-privilege`: configures CLI tool availability policy. It does not cover executing shared helper scripts.
- `cross-lane-issue-closure-ownership`: ownership of issue closure across lanes. It does not cover helper script side effects.
