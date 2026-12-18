---
name: serving-set-unavailable-means-gateway-outage
description: "Classify an HTTP 503 inference error with code serving_set_unavailable as a gateway outage and prove recovery with one completion request before you continue. Use when: (1) a session turn or automation job fails with HTTP 503 and error code serving_set_unavailable or the text 'the current serving set is unavailable; retry shortly', (2) a provider wrapper reports a provider-internal error with HTTP status 503 and a gateway response body, (3) a resume prompt says a previous turn stopped with this error after an outage, (4) you must decide whether to repair a session model record, a credential, or the gateway configuration, or (5) a health route or model list answers while inference requests still fail."
category: debugging
date: 2026-12-18
version: "1.0.0"
user-invocable: false
tags: [inference-gateway, outage, serving-set, "503", model-unavailable, recovery, completion-probe, session-resume, diagnosis]
---

# A Serving-Set-Unavailable 503 Means a Gateway Outage

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Classify an inference HTTP 503 with error code `serving_set_unavailable` as a gateway serving-set outage, and prove that the serving path works again before you continue work. |
| **Outcome** | Operational. The error code identified a gateway condition, not a session model or credential fault. A bounded completion request proved recovery. The health route and the model list answered, but they were not serving proofs. |

## When to Use

- A model request fails with HTTP 503 and an error body with code `serving_set_unavailable` and message `the current serving set is unavailable; retry shortly`.
- A provider wrapper or agent host reports a status-503 provider-internal error and includes the gateway error body.
- A resume prompt says that a previous turn stopped with this error after an outage, and asks you to continue.
- You must decide whether the fault is a session model record, a credential, the gateway configuration, or a temporary gateway condition.
- A gateway health route or a model-list request answers, but inference requests still fail.
- An automation loop's review panel (or review agent) is configured without an explicit model and runs the CLI's configured default, which is down or unavailable; every panel job exits rc=1 and the loop fails the item with no review verdict.

Do not use this entry when:

- One model is refused with `not in the current serving set` while sibling models work. That is an unserved model entry; see [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md).
- The gateway answers HTTP 401 or 403. That is credential admission.
- One serving pool loses replicas or stays below its floor; see [serving-pool-replica-outage-diagnosis](serving-pool-replica-outage-diagnosis.md).

## Verified Workflow

### Quick Reference

```text
1. Read the response body, not only the status code.
   code == serving_set_unavailable  ->  the gateway could not read its serving set.
   The gateway cannot decide admission for any model in this state.
2. Do not repair the session model record, the credentials, or the gateway configuration.
3. Wait for the outage to clear. The response says "retry shortly".
4. Prove recovery with one bounded chat completion request to a served model.
   Pass = HTTP 200 and the expected short answer.
   A health route answer or a model-list answer is not a serving proof.
5. Continue from durable task records. Do not treat the quoted error as the task state.
```

### Suggested Approach

1. Classify the error from the response body. HTTP 503 with code `serving_set_unavailable` means the gateway failed its bounded serving-set read. Admission cannot be decided for any model. The response body asks the client to retry later.
2. Separate this code from the nearby errors:
   - `<model> is not in the current serving set` for one model while siblings work means the selected model entry is not served. Repair the session model choice instead.
   - HTTP 401 or 403 means credential admission.
   - A panel or review agent that runs with no explicit model is not one of these: the loop defaults the panel to the CLI's configured default model. That default is a provider-configured value and is not liveness proof. When it returns 503s, the panel job exits rc=1, the loop spends its budget, and the item fails with no review verdict. Pass an explicit healthy model to the panel instead: `<agent>:<model>` for each reviewer slot and the aggregator (for example `claude:<model>` or `opencode2:comet/<model>`). A missing explicit model reproduces the failure regardless of how many rounds the loop retries.
3. Do not change the session model record, rotate credentials, or change the gateway configuration for this code. No client-side change repairs a gateway serving-set read failure.
4. Treat a health route answer or a model-list answer as proof of that route only. These routes can answer while inference admission still fails. Only a completion request tests the serving path.
5. After the outage clears, send one bounded completion request with a served model and a small output budget. Require HTTP 200 and the expected short answer. Use this completion probe, not a catalog listing, as the recovery gate.
6. When a resume prompt quotes this 503 as the error that stopped a previous turn, read the durable task records first: run logs, launch records, and issue state. The quoted error shows the outage. It does not show the current task state, because other runs or sessions can advance the task during the outage window. Continue from the durable state, and do not repeat steps that are already complete.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Use the health route and the model list as recovery proof | After the outage notice, the health route answered `ok` and a model-list call returned the registered models. | Neither route tests the serving-set admission path of an inference request. The catalog is a publication, not an admission test. | Gate the resume on one bounded completion request with a served model. |
| Continue from the error quoted in the resume prompt | The resume prompt quoted the last turn's 503 error as the point where work stopped. | The quoted error came from an infrastructure outage. The task's durable progress had stopped at an earlier step, and other runs had advanced it during the outage window. | Re-read the durable task records first. Do not treat the quoted error as the task state. |
| Repair the session model or credentials for the 503 | The failed turn first looks like an unserved model entry or an authentication fault. | The error code and message named a gateway serving-set read failure that applies to every model. The stored model and the credentials were correct. | Classify by the error code and message before you change session or credential state. |
| Run the review panel without an explicit model | The loop defaults the panel to the CLI's configured default model. That model was down or unavailable; the CLI recorded a chain of serving-set-unavailable 503 retries and exited rc=1. | The loop exhausted its review budget and failed the item with no verdict and routed the pull request back to implementation. | Pass an explicit healthy model to the panel slot and aggregator (for example `claude:<model>` or `opencode2:comet/<model>`). The CLI default is a provider-configured value, not a liveness proof. |

## Results & Parameters

### Configuration

```yaml
panel_default_model:
  problem: the loop defaults the panel to the CLI's configured default model when no model is passed
  fix: pass an explicit healthy model per panel slot and the aggregator
  example: `--pr-review-panel claude:<model>` / `opencode2:comet/<model>`
error_envelope:
  http_status: 503
  body:
    error:
      code: serving_set_unavailable
      message: "the current serving set is unavailable; retry shortly"
client_surface: provider-internal error with HTTP status 503 and the gateway response body
recovery_gate:
  request: one bounded chat completion with a served model and a small output budget
  pass: HTTP 200 and the expected short answer
  not_proof: health route answer, model-list answer
nearby_errors:
  not_in_serving_set: "<model> is not in the current serving set"  # one unserved model entry
  credential: HTTP 401 or 403
```

### Expected Output

- The failed inference request returns HTTP 503 with error code `serving_set_unavailable` and the retry message.
- The health route and the model list can answer before the serving path works again.
- After recovery, one bounded completion request returns HTTP 200 with the expected short answer.
- The resumed work starts from the durable task state, not from the quoted error.
- A panel invoked with no explicit model fails with no verdict; an explicit healthy model lets the panel complete and the loop continue.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Self-hosted inference gateway and agent host | A session turn failed with HTTP 503 code `serving_set_unavailable` during a gateway outage. An outage resume came after cluster recovery. The health route was `ok`, a model list returned registered models, and a bounded completion request returned HTTP 200 with the expected answer (2026-12-18) | Verified live: error envelope from the failed turn; completion probe after recovery |
| Issue-automation loop, PR-review panel, isolated checkout | A panel that ran with no explicit model and fell back to the CLI's configured default model failed with 503s; the CLI retried, exited rc=1, the loop exhausted its review budget, and the pull request was handed back with no verdict. The same loop with an explicit healthy model probed clean. (2026-12-17 to 2026-12-18) | Verified live: session records show the 503 retries, the loop summary shows the failed panel, and the explicit-model probe returns the expected answer |

## References

- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md) — one unserved model entry while sibling models work.
- [serving-pool-replica-outage-diagnosis](serving-pool-replica-outage-diagnosis.md) — replica-loss classification.
- [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md) — provider models lost after a tunnel outage.
