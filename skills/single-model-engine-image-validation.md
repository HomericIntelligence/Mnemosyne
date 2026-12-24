---
name: single-model-engine-image-validation
description: "Validate one checkpoint against multiple engine-default serving images through dynamic pull, engine-qualified private donation, load, and smoke with one model identity. Use when: (1) a validation matrix must test pull, load, and donate for two or more engine default images, (2) a dynamically pulled model must keep one canonical name while the selected engine changes, (3) an engine-qualified private donation must be validated beside a general load, or (4) cleanup must remove a dynamic model, load hold, donor jobs, and staged weights."
category: evaluation
date: 2026-12-22
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [serving, validation, engine-default-image, dynamic-model, private-donation, load-smoke, cold-start, cleanup, capacity]
---

# Validate One Model Across Engine Default Images

**Supporting details:** [notes](./single-model-engine-image-validation.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Prove pull, engine-qualified private donation, load, and serving smoke for one checkpoint on every selected engine-default image, using one model identity. |
| **Outcome** | Operational. Four production cells (two clusters by two engines) passed all steps after the sequence used one identity, retired the model between engines, serialized donations, retried cold-start smoke, and cleaned every layer. |

A passing chat smoke proves bounded serving for that cell. It does not prove
the engine-default image digest unless the pull result is checked against the
published default pointer, and it does not prove the next engine unless the
old recipe is retired first.

## When to Use

- Validate a newly pulled checkpoint with `pull`, `load`, and `donate` for two
  or more engine-default images on one or more clusters.
- Keep one canonical model name while the engine changes between cells.
- Exercise both an engine-qualified private donation and a general donated
  capacity load.
- Clean up a dynamic model, its load hold, service-owned donor jobs, and the
  staged checkpoint after validation.

Do not use this entry to select a performance profile or record benchmark
evidence. Use the validation-record and benchmark-profile entries for those
claims, and use
[slurm-qos-group-cap-regression-diagnosis](slurm-qos-group-cap-regression-diagnosis.md)
to diagnose a scheduler group cap.

## Verified Workflow

### Quick Reference

| Question | Rule |
| -------- | ---- |
| Which model name? | One canonical name across all engine cells. Do not add an engine suffix. |
| Which image? | Omit the explicit container. Compare the full pull digest with the engine default pointer and check the generated recipe engine. |
| Which order? | One cell at a time: pull, engine private donation and smoke, clear that donation, then general donation, load, and smoke. |
| How switch engines? | Clear the load hold, retire the dynamic model, then pull the same name with the next engine. The pull reuses the sealed checkpoint and regenerates the recipe. |
| How start a private donation? | Wait until the pulled model is visible in the effective roster. Use a private, engine-qualified donation with its own holder. |
| How wait for serving? | Retry the private no-replica 403 and the 503 within one deadline. Use the remaining seconds for each attempt. |
| How clean up? | Clear the hold, retire the model, purge pool records, drain service-owned donor holders, remove the staged tree, and confirm no job or registration remains. |

### Suggested Approach

1. **Bind one identity and one engine per registration.** Pull with an explicit
   model name and the selected engine. Reject the cell unless the pull result
   is accepted, reports the full engine-default digest for that cluster, and
   the generated recipe names that engine. Validate the recipe directory and
   the expected digest before any mutation. Do not use a custom container when
   the cell validates the default image.

2. **Make the engine cells sequential.** A second pull with the same name while
   the first recipe is installed adopts the existing recipe and keeps its
   engine. After the first cell passes, clear its hold, drain the pool, retire
   the dynamic model, and then pull the same name with the next engine. The
   pull reuses the sealed checkpoint bytes by manifest match and writes the new
   engine recipe. Do not delete the checkpoint between engines.

3. **Keep the two donation kinds separate.** An engine-qualified donation
   requires a private donation, the pulled model, and a model already visible
   in the effective roster. A general donation uses general capacity and has
   its own holder. Give each registration a distinct holder and separate
   cleanup state. Match a registration by its exact owner-qualified control
   job name and model preference, deregister by the recorded registration ID,
   and confirm the control job reaches a terminal state. Serialize the engine
   donation and the general donation when a shared account or QOS node limit
   can bind. Check the live group limit before you assume two allocations fit.

4. **Wait for cold start with one bounded deadline.** After the donation
   becomes active, the private route can answer 403 with a no-replica message
   until the donated replica serves, and 503 while the replica starts. Retry
   those two transient answers within the same deadline. Fail at once on 401,
   400, 404, or a 403 that is not the no-replica answer. Compute the remaining
   seconds before each attempt so a late retry cannot exceed the overall wait.
   Require HTTP 200, a usage line, and the expected answer substring. Size the
   deadline for the full engine start, which can take about 8 to 20 minutes on
   an eight-way tensor-parallel replica.

5. **Clean up in dependency order.** Clear the load hold first and wait for the
   pool to drain. Retire the dynamic model only after the hold is gone, then
   purge the pool records after replicas, holders, and jobs are gone. A load
   can create service-owned holder donations; drain those registrations and
   confirm their control jobs exit. A published model tree is read-only, so
   make the owner writable only after every reference is gone, then remove it.
   Redact one-time allocation keys from kept logs. Verify that the model is
   absent, no load hold remains, no validation donation or control job remains,
   and the pool record directory is gone.

6. **Keep only the requested evidence.** Remove failed-run directories,
   intermediate logs, and temporary script copies. Keep the final successful
   run records, or none when the owner requests full cleanup. A final record
   names the exact command, digest, registration IDs, load operation ID, hold
   timestamp, and smoke result.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| 1 | Pulled the same model name again with the second engine while the first recipe remained installed. | The pull adopted the installed recipe and kept the first engine. | Retire the dynamic model between engine cells so the next pull writes the selected engine recipe and reuses the sealed weights. |
| 2 | Kept a general donation and an engine-qualified donation active together. | The shared account/QOS node group limit blocked the second control job, which stayed pending. | Serialize the two donations and check the live group limit instead of assuming both fit. |
| 3 | Failed the private smoke at the first 403 answer. | The private route returns a no-replica 403 while the donated engine is still loading. | Retry the no-replica 403 and 503 within one bounded deadline; do not fail on cold start. |
| 4 | Used the full timeout for every smoke attempt and checked the deadline only after each attempt. | A late retry could run almost twice the total wait. | Compute the remaining deadline seconds and pass that value to each attempt. |
| 5 | Stopped after pool down and model removal. | Service-owned holder jobs and the read-only staged tree remained. | Drain service-owned holders, confirm terminal jobs, purge pool records, and remove the staged tree only after all references are gone. |

## Results & Parameters

### Configuration

```yaml
identity:
  model_name: one canonical name for all engine cells
  engine_recipe: regenerated by pull after the previous registration is retired
  weight_reuse: sealed manifest match; do not remove weights between cells
image_check:
  container_override: absent for engine-default validation
  expected_digest: full 64-hex digest from the engine default pointer
  recipe_check: readable recipe directory and matching engine field
donations:
  holders: distinct per registration
  engine_donation: private, model visible in roster, engine-qualified
  deregistration: recorded registration ID; confirm control job terminal
  serialization: engine donation cleaned before general donation starts
smoke:
  deadline: total seconds for one cold-start wait
  retry_answers: [403 no-replica, 503]
  fail_fast_answers: [400, 401, 403-other, 404]
  attempt_timeout: remaining seconds in the deadline
  pass: HTTP 200 plus usage line plus expected answer
cleanup:
  order: [clear hold, drain pool, retire model, purge pool records, drain holder jobs, remove staged tree]
  verification: [model absent, no hold, no donation, no control job]
```

### Expected Output

- One record per cluster and engine with the pull request ID, full image
  digest, generated recipe name, engine donation registration and control job,
  load operation ID and hold, both smoke results, and cleanup result.
- A single model name used across all cells, with a new recipe per engine and
  one sealed checkpoint copy per cluster.
- A clean end state with no model registration, hold, donation, control job, or
  staged checkpoint left behind.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------------- |
| Internal model serving platform | Multi-cluster, two-engine validation of one pulled checkpoint, 2026-12-22 | All four cells passed; failures and cleanup sequence are recorded in [notes](./single-model-engine-image-validation.notes.md). Raw identifiers are generalized. |

## References

- [Containerized Serving Smoke Verification](containerized-serving-smoke-verification.md) — bounded smoke evidence boundary.
- [Slurm QOS Group-Cap Regression Diagnosis](slurm-qos-group-cap-regression-diagnosis.md) — group-cap saturation and pending reasons.
- [Pool Down Drains Donation Holders](pool-down-drains-donation-holders.md) — donor holders and pool lifecycle.
- [Serving-Pool Replica Outage Diagnosis](serving-pool-replica-outage-diagnosis.md) — cold-start and startup-failure classification.
