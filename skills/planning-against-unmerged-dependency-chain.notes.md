# Notes: planning against an unmerged dependency chain

Supporting evidence for `planning-against-unmerged-dependency-chain.md`. Main-file rules stay in the main file; this file holds the supporting detail for the documentation-deliverable branch.

## Documentation-deliverable case (privacy-generalized)

Source session: one delegated planning session for a documentation-wave issue in a private repository. The issue named a canonical architecture template inside a new per-component documentation directory and required the new page to follow that template. One acceptance criterion required an "architecture structural test" to pass.

### Observed sequence

1. **Base verification of the named template.** The template path did not exist at the recorded base commit. The component documentation directory did not exist either. The default branch also lacked both paths. The template and the navigation skeleton were deliverables of an earlier skeleton issue that carried a planning NO-GO state and sat behind the issue's declared wave blocker (an open component issue in the same epic).
2. **Inventory of the named validation.** No test, CI job, or workflow in the repository at the base matched the architecture structural test name or behavior. The repository's plan contract forbids naming a validation command that is not found in the repository.
3. **Baseline of the real validation.** The strict documentation build command was located in the documentation CI workflow and executed in a detached worktree at the base: exit 0 (PASS). The build reported one pre-existing informational message that an unrelated page was absent from the navigation; that message was recorded as pre-existing context.
4. **Plan content.** The plan recorded: the template and structural-test absence at the base; the producer issue, its state, and the wave blocker; the start condition (implement after the skeleton lands, or stack on it with a recorded base update); the four section names that the issue body itself lists; the real validation command located from CI with its baseline result; the absence statement for the named structural test with the conditional run-if-landed instruction and the PR-description record; and the base commit as the recorded worktree start.
5. **Publication and stop.** The plan was published through the issue-exchange helper flow (fresh snapshot, prepare, byte-identical re-prepare, single create, readback verification) and stopped for the reviewer role. Implementation did not start.

### Verification limits

- Single-session evidence; planning only. No implementation ran, so the post-landing verification path is a plan instruction, not an observed run.
- The named structural test can appear in the skeleton work. The plan requires a new inventory at the implementation base.
- The public plan contract requires that plans name only validation commands that exist in the repository; the strict build command cited above was the repository's own CI command.

## Related supporting skills

- `planning-unmerged-parent-contract-compile-smoke-gate` — when the unmerged parent carries an approved plan to consume as a contract.
- `plan-verification-commands-are-dry-run-before-approval` — dry-run rules for the commands the plan names.
- `documentation-state-machine-consistency-review` — reviewing state machines on documentation pages once the template exists.
