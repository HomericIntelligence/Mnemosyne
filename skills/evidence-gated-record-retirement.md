---
name: evidence-gated-record-retirement
description: "Retire a NO-GO, gap, or hold record only after the named live evidence run passes, and record the run's command, environment, revision, date, and artifact location. Use when merged work remains open for a live lifecycle check, when a sweep SKIP or refusal must not clear the record, or when a docs closeout removes an obsolete record and updates linked summaries."
category: testing
date: 2026-12-21
version: "1.0.0"
user-invocable: false
tags: [evidence-gate, live-evidence, record-retirement, no-go, skip, sweep, provenance, docs-closeout]
---

# Evidence-Gated Record Retirement

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-21 |
| **Objective** | Remove a NO-GO, gap, or hold record only after the named live evidence proves the behavior, and keep a traceable record of the proof. |
| **Outcome** | Operational. A single-case non-production evidence run passed with the required mode marker and positive verdict. A docs-only closeout replaced the hold record, updated every linked summary, and passed the strict docs build. |

A hold record is a contract, not an obstacle. Keep it until the run that the record names gives positive evidence. A refusal or skipped case reaches a boundary; it does not prove the lifecycle.

## When to Use

- Merged work remains open only for a live lifecycle or acceptance evidence run.
- A record states that a NO-GO, gap, or hold stays until a named run passes.
- A case can report SKIP or a closed refusal instead of the lifecycle PASS.
- You must remove or replace the hold record and name the evidence in docs or on the issue.

## Verified Workflow

### Quick Reference

```bash
# Run the exact single-case command from a clean default-branch worktree.
<evidence-command> --artifact-dir=<new-empty-dir> --only=<case-id> <required-flags>

# Accept the evidence only when both the mode marker and the case PASS line exist.
grep -Fx '<MODE_MARKER>=1' <artifact-dir>/run.log
grep -E '^PASS[[:space:]]+<case-id>([[:space:]]|$)' <artifact-dir>/run.log

# On SKIP, a refusal, FAIL, timeout, or a missing line: stop and change no record.
```

### Suggested Approach

1. **Bind the gate from the latest plan or evidence section.** Name the exact command, the allowed target (for example, a non-production lane), the required mode markers, the positive verdict line and lifecycle detail, and the record that must stay intact. Re-read the latest plan revision; an earlier plan or comment can name a different gate.
2. **Prepare isolated inputs.** Use a clean worktree at the current default-branch commit and a new empty artifact directory outside it. Clear inherited scheduler-allocation and ambient configuration variables before the run. Use the published client and a live served subject named by the gate. Do not run on production when the gate names a non-production target, and check account or identity constraints before the run.
3. **Run exactly the single-case command.** Do not widen the selector, substitute a fixture path, or replace the run with a weaker check. Pass the explicit mutate, binding, and lane flags that the gate names.
4. **Classify the raw output, not the summary alone.**
   - **PASS:** the required mode marker appears, the bound case line is `PASS` with the expected outcome detail, and the summary has zero failures and zero required binding skips.
   - **SKIP or refusal:** the lifecycle was not proven. The run can report success for unrelated rows, or report a skip without a failure; neither proves the bound case. Stop, report the refusal text and artifact path, and change no record.
   - **FAIL, timeout, missing marker, or missing case line:** there is no proof. Stop and report the evidence gap.
5. **On PASS, do only the closeout.**
   - Search every linked page for the hold wording and related state: the hold record, record table, closing note, gap list, summary row, and summary paragraph. Remove or replace every stale statement in the same change.
   - Add a dated PASS record that names the exact command, lane or environment, subject client or revision, date, artifact directory, and key output lines. Update linked rows and paragraphs to point to that record.
   - Run the repository's strict docs validation. Commit with the required signature and sign-off. Push the branch without tags, open a PR with the closing keyword and an evidence block, and post the required result comment on the issue. Do not merge, add a milestone, tag, or force-push unless the task requires it.
6. **Verify the delivered state.** Read back the PR URL, body end, milestone and merge state, and issue comment. Leave the worktree intact until the merge or owner decision, then follow repository cleanup rules.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ---------------- |
| Fixture-only lifecycle proof | A post-merge audit accepted a case that drained an unowned fixture as lifecycle proof while its binding setup was absent. | The case never created and drained a real owned registration, so it proved a boundary or fixture path only. | Retire a hold record only on a real target run with an admitted setup and a terminal outcome. |
| Read the exit status or a SKIP row as a pass | Treated a zero exit or a skipped bound case as proof that the lifecycle worked. | A skipped or refused case did not execute the lifecycle; an exit status alone does not name which case passed. | Require the mode marker plus the bound `PASS` line; stop on SKIP or refusal. |
| Remove only the final NO-GO sentence | Deleted one visible statement and left the same status in a table, gap list, matrix row, or explanatory paragraph. | Readers see contradictory status, and a strict docs pass or review can fail on the stale claim. | Search all related phrases and pages, then update or remove every live mention together. |

## Results & Parameters

### Configuration

```yaml
evidence_gate:
  worktree: clean isolated checkout at current default-branch commit
  artifact_dir: new empty directory outside the checkout
  target: non-production lane or environment named by the gate
  selector: single case id only
  required_marker: "<MODE_MARKER>=1"
  required_verdict: "PASS <case-id>"
  stop_on: [SKIP, refusal, FAIL, timeout, missing-marker, missing-verdict]
record_retirement:
  required_fields: [command, lane, subject_version, date, artifact_dir, key_output]
  linked_surfaces: [hold_record, record_table, gap_list, summary_row, summary_paragraph]
  stale_terms: ["NO-GO", "not proven", "still open", "gap"]
```

### Expected Output

- An accepted run prints the mode marker and the bound `PASS` line, with zero failures, zero skips, and zero required binding skips.
- No live page keeps the stale hold statement; the dated PASS record carries the command, target, subject version, date, artifact directory, and key output.
- Strict docs validation passes. The PR links the issue closure, includes the evidence block, and the result comment records the outcome.
- On SKIP or failure, no record, PR, or docs change occurs; the report gives the refusal or failure and the artifact path.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private inference-service deployment | Single-case non-production lifecycle evidence and docs-only record retirement, 2026-12-21 | Generalized details in [notes](evidence-gated-record-retirement.notes.md). |

## References

- [Live CLI Sweep Invariants](live-cli-sweep-invariants.md) — sweep invariants, SKIP classification, and post-run reading.
- [Acceptance Check Receipt Requires Explicit Success](acceptance-check-receipt-requires-explicit-success.md) — skipped or reused records are not success.
- [Gate Pass With Warning Is Not Confirmation](gate-pass-with-warning-is-not-confirmation.md) — a pass line is not a result.
- [Agent Shell Inherits Scheduler Allocation](agent-shell-inherits-scheduler-allocation.md) — clear inherited allocation variables before a launch.
- [Documentation Claim Drift Liveness and Provenance Gate](doc-claim-drift-liveness-and-provenance-gate.md) — repair live documentation claims behind green structure gates.
