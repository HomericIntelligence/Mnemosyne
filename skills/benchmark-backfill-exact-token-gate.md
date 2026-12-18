---
name: benchmark-backfill-exact-token-gate
description: "Backfill missing benchmark archive runs when a strict exact-token gate compares server token usage with the request. Use when: (1) rerun requests copied from older repair records fail the current exact-token validator at the servable context boundary, (2) a serving runtime returns fewer completion tokens than requested while archived point names use canonical counts, (3) a downstream archive health gate reads persisted per-request passed flags, or (4) partial points must be classified against a verified maximum before you plan rerun jobs."
category: tooling
date: 2026-12-18
version: "1.0.0"
user-invocable: false
tags:
  - benchmark
  - archive
  - backfill
  - exact-token
  - validation-gate
  - repair
  - sibling-evidence
  - persisted-flags
---

# Backfill Benchmark Archive Runs Under an Exact-Token Gate

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Restore missing runs in a validated benchmark archive without weakening the exact-token gate or rewriting historical validity flags. |
| **Outcome** | Operational. Rerun manifests that copied historical request counts produced completed runs whose persisted per-request health flag was false, so the archive gate skipped them as inert. Deriving the request counts from passing-sibling server usage and quarantining the inert ingests restored archivable backfills. |

## When to Use

- An archive validates each run with an exact-token gate: server-reported usage (prompt, completion, and total tokens) must equal the request token counts, and the stream must finish at the requested length.
- A downstream archive health gate trusts the persisted per-request passed flag (or stream health record) in the result payload.
- You plan rerun or repair jobs for partial points with missing runs, and historical repair manifests used request counts that a previous, less strict validator accepted.
- A serving runtime at the servable context boundary serves fewer completion tokens than requested, while the archive point name records the canonical planned counts.
- Partial points exist in the archive staging tree and you must decide which of them are real data gaps.

## Verified Workflow

### Quick Reference

```text
1. Classify partial points against the verified maximum before you schedule reruns.
   Points above the verified maximum are boundary-probe artifacts, not gaps.
2. Set the rerun request counts to the recorded server usage of an existing
   passing sibling for the same configuration and workload shape. Require all
   passing siblings to agree.
3. Keep the canonical destination and point name. The name identifies the
   archived point; it does not have to equal the literal request.
4. Check the persisted per-request passed flag that the archive gate reads.
   A runner-level relaxed qualification flag does not prove archivable data.
5. Quarantine failed results and completed results with false persisted flags.
   Resubmit corrected requests. Never force flags or rewrite old passed results.
```

### Suggested Approach

1. Build the gap list from the completeness rule. A point is complete when all required run slots exist. For each partial point, compare its level or coordinate with the verified maximum for that configuration (for example the maximum found by a completed search or qualification pass). Treat points above the verified maximum as artifacts of rejected probes. Do not fill them.
2. Find a passing sibling result for the same configuration and workload shape. Use a persisted per-request passed flag of true as the selection criterion. Extract the server-reported usage counts from its recorded response stream. If more than one passing sibling exists, require identical usage counts. Stop and investigate when they differ.
3. Write the rerun manifest with input and output token counts equal to those recorded usage counts. Keep the canonical destination name, the run-slot suffix, and the campaign seed and repetition conventions.
4. Move any unhealthy result that already occupies a target slot to a recorded quarantine path. Assert that its persisted passed flag is false first. The ingest tool can refuse to overwrite an existing slot, so the quarantine move must precede the rerun.
5. Run the rerun jobs. After each job, inspect the persisted result payload: the per-request stream passed flag must be true, the server usage must equal the request counts, and the stream must end at the requested length. Do not rely on a runner-level completion or relaxed qualification status alone. An in-memory wrapper can mark a result as accepted for ingestion without changing the persisted stream flag that the archive gate reads.
6. When a persisted result still has a false stream flag, treat the ingest as inert. Quarantine it with a recorded move and resubmit with corrected request counts. Keep historical passed results and their flags unchanged: their flag is the validity state of their run time, and an edit falsifies evidence.
7. Apply the archive completeness prune only after the corrected runs land: keep points with all required runs, drop partial points and extra runs beyond the required count.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Reuse historical repair request counts | Copied input and output token counts from older repair manifests that passed a previous validator | The current gate requires request counts equal to recorded server usage. At the servable boundary the runtime served fewer completion tokens than requested. Each new run persisted with a false stream passed flag, and the archive gate skipped it. | Derive rerun request counts from the recorded usage of a passing sibling, not from the canonical plan values. |
| Trust the runner relaxed qualification flag | Used a runner wrapper that marks completed results as qualified during ingestion | The relaxed flag was not persisted in the result payload. The archive gate reads the persisted stream passed flag, so the ingested runs were inert and never archived. | Verify the persisted per-request flag that the downstream gate consumes. |
| Fill every partial point | Planned rerun jobs for all partial points found during the conformance prune | Most partial points sat at levels above the verified maximum of the configuration. They were products of rejected boundary probes. | Compare partial points with the verified maximum before you plan rerun jobs. |

## Results & Parameters

### Configuration

```yaml
gap_scope: at_or_below_verified_maximum
rerun_request_tokens: unanimous_recorded_server_usage_of_passing_sibling
point_and_destination_name: canonical_planned_name
health_evidence: persisted_per_request_passed_flag
inert_result_action: quarantine_and_resubmit
gate_policy: never_force_flags_and_never_rewrite_passed_history
```

### Expected Output

- Rerun results persist with a true per-request passed flag and server usage equal to the request token counts.
- Quarantine moves for unhealthy and inert results are recorded with source and target paths.
- Points above the verified maximum stay excluded from the archive.
- The completeness prune keeps only points with all required runs.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A private benchmark repair campaign | Backfill of missing boundary runs after the exact-token validator became strict | Generalized identifiers; details in [notes.md](benchmark-backfill-exact-token-gate.notes.md). |

## References

- [slurm-batch-job-result-verification.md](slurm-batch-job-result-verification.md)
- [external-request-boundary-invariants.md](external-request-boundary-invariants.md)
