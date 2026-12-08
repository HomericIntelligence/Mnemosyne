---
name: live-evaluator-smoke-evidence
description: "Prove that a live endpoint-backed evaluator completes generation and grading without treating a tiny benchmark as model-quality evidence. Use when smoke-testing an evaluator through a multi-model inference gateway, selecting real dataset slices and request limits, checking response and artifact completeness, or reporting a smoke run without credentials and internal endpoint details."
category: evaluation
date: 2026-12-08
version: "1.1.0"
user-invocable: false
tags: [evaluation, smoke-test, live-gateway, dataset-slice, artifact-validation, truncation, retry, redaction]
---

# Live Evaluator Smoke Evidence

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-08 |
| **Objective** | Exercise the real generation and grading path with small real-data slices, bounded external calls, and artifact-level assertions. |
| **Outcome** | Operational. A live run across three public task types completed every requested generation and grade. One request used its second and final attempt. All outputs had the intended terminal finish, and retained artifacts contained no credential or endpoint-address value. The tiny scores were not used as model-quality measurements. |

## When to Use

- Focused tests pass for an evaluator change, and you need live evidence before a full benchmark.
- The evaluator calls a shared multi-model inference gateway and writes generation, grade, and score artifacts.
- You must select an available model and keep endpoint and credential values out of commands and generated files.
- A validation step picks a target from a served list (a model, a slot, a route from a live catalog), and the list order is not a liveness signal: the first row is not the only served row, and not every row is served.
- A small run must detect empty, truncated, missing, or ungraded outputs while it limits concurrency and attempts.
- A tiny score is available, but the evidence supports only a pipeline-mechanism claim.

Do not use this skill to compare model quality or serving performance. Use a representative benchmark with suitable sample sizes and measurement controls for those claims.

## Verified Workflow

### Quick Reference

| Decision | Rule | False evidence it prevents |
| -------- | ---- | -------------------------- |
| Source | Run the exact candidate revision in an isolated runtime. | A result from an older installed package or another checkout. |
| Data | Materialize a small slice from each real dataset. Make its configured row count equal the actual slice length, and retain the real input schema and grader. | A hand-built fixture that misses the real producer, parser, or grader contract. |
| Model and route | Filter the live catalog to the rows the gateway reports live (its own per-row state and live-replica count, never the row order) and select the first one, preferring a low-cost model. Preflight the intended route. If no row is reported live, stop the check. | A static model name, or a check that fires at a row that is first in the list but not served. |
| Secrets | Pass endpoint and credential values through environment variables. Store only their variable names in generated configuration. | Secrets in command arguments, configs, logs, or retained artifacts. |
| Work limits | Start with two rows per task, request concurrency `2`, grading parallelism `2`, and at most `2` total attempts per request. | An accidental full benchmark or unbounded external calls. |
| Response gate | Require nonempty output and the intended terminal finish. For a short-answer smoke, require a normal stop and fail on truncation. | Exit zero with empty or truncated generations. |
| Completion gate | For each task, require `input rows = generation rows = grade rows`, a parseable score artifact, and no failure sidecar. | A successful process exit with partial pipeline output. |
| Retry evidence | Record the attempt used by every request. A second-attempt success exercises recovery; a run with only first attempts does not. | A claim that retry behavior ran when no retry occurred. |
| Report | Report mechanism, row counts, attempts, and coverage limits. Do not report tiny scores as benchmark-quality accuracy. | A statistically unsupported model-quality claim. |

### Suggested Approach

1. **Bind the run to the candidate source.** Record the immutable source revision. Use an isolated checkout and runtime so imports and the command entry point come from that revision.
2. **Discover the live route.** Refresh or query the model catalog with a read-only operation. Filter to the rows the gateway reports live — the per-row state and live-replica count, not the row order — and select the first one. If no row is reported live, stop the check instead of firing it against a not-live target. Run the evaluator's preflight against the intended generation route.
3. **Prepare real slices.** Select a small number of representative task types. Derive each slice and configuration from the real dataset and grader configuration. Preserve row identifiers, inputs, ground truth, and parser selection. Give each smoke dataset a unique identity so it cannot resume or overwrite a full benchmark. Start with two rows per task when that budget can exercise the path.
4. **Keep sensitive values at the process boundary.** Load the credential directly into an environment variable without printing it. Pass the endpoint through a separate environment variable. Do not put either value in command arguments, dataset files, generated model configuration, or reports.
5. **Bound the live call graph.** Limit request concurrency, grading parallelism, and total attempts. Enable the evaluator's truncation failure policy. Keep the attempt budget finite even when the client has its own retry defaults.
6. **Run the real producer and consumer together.** Execute the actual evaluator from input through generation, parsing, grading, and score writing. Do not replace the gateway response or generated text with a hand-built fixture.
7. **Reconcile artifacts, not only the exit status.** Parse every output file. Compare input, generation, and grade counts per task. Require nonempty content, the intended terminal finish, and a score artifact that agrees with the grade rows. Inspect retry attempts, failure sidecars, and error logs.
8. **Scan the retained surface.** Check generated configs, identity records, generations, grades, scores, and logs for the actual credential and endpoint values. Do not print a matched secret during the scan. Environment-variable names and a one-way endpoint digest are safe only when the digest cannot disclose the endpoint.
9. **State the evidence boundary.** Report the source revision, real task-type coverage, row budget, completion counts, observed attempts, and redaction result. Keep internal identifiers out of durable public reports. State that the run does not establish model quality, throughput, or coverage of other gateway models.

If every request succeeds on its first attempt, report that the bounded retry policy was configured but not exercised. If a request uses its last allowed attempt, report that limited recovery evidence and do not increase the budget only to make the run look cleaner.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | --------------- |
| N/A | The direct bounded live run succeeded. One request needed its second and final attempt; artifact and redaction checks passed. | No unsuccessful approach was recorded. This row does not claim that alternative approaches were executed. | Preserve the successful workflow and its evidence limits. Do not invent failure evidence. |

## Results & Parameters

### Configuration

```yaml
source:
  revision: immutable_candidate_revision
  runtime: isolated
data:
  source: real_public_records
  rows_per_task: 2
  configured_rows_equal_slice_length: true
  unique_smoke_identity: true
  preserve_real_grader: true
route:
  model_selection: live_catalog_liveness_filter
  preflight: intended_generation_route
credentials:
  endpoint_transport: environment_variable
  credential_transport: environment_variable
  values_in_arguments_or_artifacts: false
limits:
  request_concurrency: 2
  grading_parallelism: 2
  max_total_attempts_per_request: 2
  truncation: fail
assertions:
  generation_rows: equal_input_rows
  grade_rows: equal_input_rows
  content: nonempty
  finish: intended_terminal_reason
  score_artifact: parseable_and_consistent_with_grades
  failure_sidecars: none
  attempts: recorded_per_request
  sensitive_values_in_retained_artifacts: none
claim: pipeline_mechanism_only
```

The values `2` are a small starting budget from the verified run, not a universal service limit. Adjust them to the endpoint's authorized capacity. Keep every budget explicit. A smaller sample can exercise a parser or grader, but it cannot support a quality ranking.

### Expected Output

- One complete generation and grade set for each input row, plus a parseable score artifact for each task.
- Nonempty generations with the intended terminal finish and no accepted truncation.
- A per-request attempt record that distinguishes first-attempt success from bounded recovery.
- No failure sidecar, unexpected error log, credential value, or literal endpoint address in retained artifacts.
- A report such as: `Live pipeline smoke passed for <revision> across <task-types> with <rows> rows per task. Retry coverage: <observed-or-not-exercised>. Model quality and performance were not measured.`

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private evaluator pipeline | Live multi-model gateway; three public task types; two real rows per task | Generation, grading, and score artifacts completed. One bounded second attempt occurred. Nonempty terminal outputs, failure-artifact absence, and sensitive-value absence were checked. See [notes](live-evaluator-smoke-evidence.notes.md). |

## References

- [Test the Real Producer Output Through the Consumer Gate](testing-real-producer-output-through-consumer-gate.md) — exercise the real cross-stage contract rather than a hand-built input.
- [Training Smoke Mechanism CI Gate](training-smoke-mechanism-ci-gate.md) — distinguish mechanism evidence from quality or convergence evidence in a different, synthetic-data training context.
- [Communication Redaction: Avoid Internal Leaks](communication-redaction-avoid-internal-leaks.md) — scan durable operational artifacts and preserve the workflow without internal identifiers.
