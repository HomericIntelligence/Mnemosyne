---
name: fleet-model-smoke-validation
description: "Validate every model a gateway serves across one or more clusters with bounded smoke requests and report per-model truth: pass with mechanism evidence, fail with bounded retries and state evidence, or not-smokable with its recorded state. Use when a fleet smoke-validation or model-availability sweep across clusters is requested, or when a smoke failure must be classified against pool state before it is called a model defect."
category: evaluation
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags: [smoke-test, fleet, multi-cluster, gateway, model-inventory, validation, reporting, state-drift]
---

# Fleet Model Smoke Validation

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Turn a gateway model inventory into a truthful per-model smoke report across clusters: pass with mechanism evidence, fail with bounded evidence, or not-smokable with its recorded state. |
| **Outcome** | Operational. One two-cluster sweep classified every registered model: bounded completions proved the request path for served models, state rechecks separated pool transitions from stable failures, and unregistered recipes became coverage gaps instead of failures. |

## When to Use

- You must validate or smoke-test every model served on one or more clusters and report the result.
- A report must separate working models, degraded or transitioning pools, retired alias rows, and recipes that no gateway registers.
- The gateway publishes a model inventory with a per-row state and live-replica count, and a smoke command issues one bounded completion through the full stack.

Do not use this entry for model-quality or performance claims; use a benchmark for those. It also does not cover single-image pre-gate evidence (see
[containerized-serving-smoke-verification](containerized-serving-smoke-verification.md)), evaluator-pipeline evidence (see
[live-evaluator-smoke-evidence](live-evaluator-smoke-evidence.md)), or sweep-harness design (see
[live-cli-sweep-invariants](live-cli-sweep-invariants.md)).

## Verified Workflow

### Quick Reference

```text
1. Enumerate each cluster's inventory with a read-only model-list call.
2. Attempt smoke only on rows reported live with at least one replica.
3. Record every other state as not-smokable with its state evidence.
4. Pass gate: HTTP 200, nonempty content, expected short answer.
5. On failure, recheck the row state before you conclude anything.
6. Retry a bounded number of times with a state recheck between attempts.
7. Attribute failures across clusters, then report with the evidence boundary.
```

### Suggested Approach

1. **Enumerate before you attempt.** Query each cluster's model-list route; it
   usually needs no credential. Record per row: id, state, live-replica count,
   and queued-job count. Row order is not a liveness signal.
2. **Scope attempts to live rows.** Only a row reported `live` with at least one
   replica can pass. Record `starting`, `off`, `unknown`, and floor-breach rows
   as not-smokable with their state; do not spend a request timeout on them. A
   row for a retired name spelling can appear as `unknown` with a null replica
   count; that row is expected, not a defect.
3. **Capture full output; never parse by line number.** A blank line between the
   status line and the content can masquerade as empty content and turn a pass
   into a false "empty content" finding. Read the whole command output and
   locate the content and usage fields inside it.
4. **Apply one pass gate.** Require HTTP 200, nonempty content, and the expected
   short answer from the smoke prompt. A reasoning model can spend completion
   budget on reasoning tokens; the visible content can still be the short answer.
5. **Recheck state around every failure.** Pool state drifts during a sweep: a
   row can move from `live` to `starting`, drop its replicas, and queue
   scale-out jobs between enumeration and request. A serving-set refusal on a
   row that changed state is a pool-transition artifact. Report it as "not
   validated — pool transitioning", not as a model defect.
6. **Bound the retries.** Retry a failing row once or twice, with a state recheck
   between attempts. If the inventory still reports a live replica while every
   bounded attempt fails with a serving-set refusal, a read timeout at the client
   deadline, or a remote-protocol error, report the mismatch itself as the
   finding: the replica is registered but the serving set does not answer. Do not
   retry without bound to force a pass.
7. **Attribute across clusters.** The same model failing on every cluster points
   at the shared model artifact — checkpoint, image, or recipe — and the report
   should name that as a suspicion, not a confirmed root cause. A failure on one
   cluster only points at the local pool or replica. Smoke evidence cannot
   confirm either; name what remains unknown.
8. **Account for coverage.** Compare the registered names against the recipe
   catalog. A recipe that no gateway registers cannot be smoke-validated; report
   it as a coverage gap, not a failure.
9. **State the evidence boundary.** Each pass proves that one bounded completion
   traversed the full stack. It is not a quality, throughput, or
   production-readiness claim.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| 1 | Line-numbered extraction of the smoke output: read the second line as the content. | A blank line between the status line and the content made passing models look like they returned empty content. | Capture the full output and locate the fields inside it; never map output positions to fields. |
| 2 | Read the first serving-set refusal on a row as a candidate model defect before rechecking the row. | The row had moved from `live` to `starting` with pending scale-out jobs between enumeration and request. The refusal was a pool transition; only the state recheck classified it correctly. | Recheck state around every failure and classify transition from stable failure before you report. |

## Results & Parameters

### Configuration

```yaml
scope:
  attempt_states: [live]              # rows with live state and >= 1 replica
  record_states: [starting, off, unknown, floor-breach]
  alias_rows: expected                # retired spellings, not defects
pass_gate:
  http_status: 200
  content: nonempty-expected-answer
failure_handling:
  recheck_state: before-and-after-every-attempt
  max_retries: 2
  classify: pool-transition | serving-set-mismatch | stable-failure
attribution:
  fails-on-all-clusters: suspect-shared-model-artifact
  fails-on-one-cluster: suspect-local-pool-or-replica
coverage:
  unregistered_recipes: report-as-gap-not-failure
```

### Expected Output

- Per model per cluster: state at enumeration, attempt count, HTTP result,
  content check, and one verdict: pass, fail-with-evidence, or not-smokable.
- Every failure carries its error shape, attempt count, and the state recheck
  that classified it.
- The report names the evidence boundary and the coverage gap.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| An inference-service fleet (private deployment) | Two-cluster smoke-validation sweep, 2026-12-15 | 15 attempts against live models; 12 passed. One model failed on both clusters and one on a single cluster; see [notes](fleet-model-smoke-validation.notes.md). |

## References

- [Containerized Serving Smoke Verification](containerized-serving-smoke-verification.md) — single-image pre-gate smoke; this entry excludes its scope.
- [Live Evaluator Smoke Evidence](live-evaluator-smoke-evidence.md) — selecting one live model for an evaluator run.
- [A Session Error Means an Unserved Entry, Not a Stale Catalog](session-error-means-unserved-not-stale-catalog.md) — declared, published, and served states; one serving-set probe.
- [Serving-Pool Replica Outage Diagnosis](serving-pool-replica-outage-diagnosis.md) — classifying replica loss from scheduler evidence.
- [Live CLI Sweep Invariants](live-cli-sweep-invariants.md) — harness design for PASS/FAIL/SKIP sweeps.