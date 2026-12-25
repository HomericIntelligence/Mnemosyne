---
name: large-context-text-prompt-harness-failure
description: "Handle a large-context serving benchmark whose text-prompt harness rejects every request before any generation. Use when a text prompt approached the model context limit (hundreds of thousands or millions of tokens), a small-shape smoke gate passes, every level request fails immediately with HTTP 400, or a max-context serving claim must be recorded."
category: optimization
date: 2026-12-25
version: "1.0.0"
user-invocable: false
tags:
  - benchmarking
  - serving
  - long-context
  - max-context
  - text-prompt
  - smoke-gate
  - http-400
  - harness-failure
  - validation
---

# Large-Context Text-Prompt Harness Failure

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-25 |
| **Objective** | Keep a large-context serving benchmark honest when the harness text-prompt path rejects every request, so the recipe is not judged by a smoke gate that never exercised the shape. |
| **Outcome** | Operational. A full 1M-context PerfHC campaign failed before any generation; the smoke gate stayed green; the failed attempt was excluded from the record, and 1M-context serving support was recorded from the validated token-ID path instead. |

## When to Use

- A text-prompt benchmark harness (random token IDs decoded to text) is used at or near the model max context, for example a 1M-token shape.
- Every benchmark level request fails immediately with HTTP 400 Bad Request, before any generation, while a small-shape smoke gate (e.g. 128 input / 64 output) passes.
- The smoke gate passes while the level fails, and the record would otherwise claim a throughput cell for the failed shape.
- A max-context serving claim must be recorded and the recipe already supports the context limit.

## Verified Workflow

### Quick Reference

```text
smoke PASS (small shape) + level all-400 before generation
-> record campaign as failed-before-result, exclude from means
-> do NOT claim a throughput cell for the failed shape
-> validate max-context serving via exact token-ID /generate path
   (single requests through the context boundary)
-> record the small-context throughput evidence for the recipe
```

### Suggested Approach

1. **Confirm the failure is in the text-prompt path, not the engine.** A small-shape smoke gate passing is expected: the smoke shape carries no large text payload. The level failing with the same smoke gate, with the engine log showing healthy startup and no preemption, is the signature of a text-prompt request-path failure, not a serving regression or a recipe defect.
2. **Do not re-run identical arms.** Keep the failed campaign and its artifacts as evidence. Do not average the failed rows into the record; do not substitute the rerun numbers afterward.
3. **Validate max-context serving through the trusted exact-token-ID path.** Send single requests with the exact token IDs through the context boundary (e.g. an input at or under the server's max input-token limit with the output budget) on the same image and checkpoint. If that path passes, the recipe supports the max context; record that path as the 1M-context evidence.
4. **Record the text-prompt failure as a failed-before-result campaign**, with both shapes tried, the exact-shape gate, the HTTP status, and the smoke-gate result. State plainly that no throughput cell is claimed for that shape.
5. **Keep the recipe record on the small-context measurements.** For the recipe that the campaign chose, record the measured-at-small-context throughput and latency numbers, and bind the max-context claim to the exact-token-ID validation, not to the failed text-prompt path.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Text-prompt level at ~1M tokens | Send a text prompt near the max context (e.g. 1,047,556 input + 1,000 output) through /v1/completions with the full measured/warmup protocol. | Every request was HTTP 400 Bad Request before any generation; the engine smoke gate passed. | The failure is in the text-prompt request path, not the engine or the recipe. Smoke passing does not prove the large text payload passes. |
| Same shape, different output budget (e.g. 1,048,496 input + 64 output, the validated max-context shape) | Re-run with the exact validated 1M-context shape. | Same HTTP 400 on every request. | Both shapes failed. Not a shape boundary issue; the text payload itself is what the server rejects. |
| Smoke gate at small shape (e.g. 128 input / 64 output) | Reuse the smoke gate as the only gate before the level. | The gate passed, but every level request still failed. | Do not gate a large-context campaign on a small-shape smoke gate. The smoke proves serving, not shape. |

## Results & Parameters

### Configuration

```yaml
large_context_campaign:
  smoke_shape: small_128_64        # never proves the large text payload
  level_shape: real_context         # e.g. ~1M input, real output budget
  check: all_requests_http_400_before_generation
  verdict: failed_before_result     # exclude from means
max_context_serving_validation:
  path: exact_token_id_generate     # /generate with input_ids, not text prompts
  shape: single_request_through_boundary
  expected: HTTP 200, exact input/output token counts, terminal finish
recipe_record:
  throughput_source: small_context_measured   # e.g. 70K/1K shape
  max_context_claim: exact_token_id_validation
```

### Expected Output

- A failed-before-result record with the HTTP status, shape, smoke-gate result, and both attempts noted.
- A max-context serving claim bound to the exact-token-ID validation record.
- A recipe record whose throughput numbers come from the small-context measured campaign, with no 1M-context PerfHC throughput cell.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal 1M-context serving benchmark | Text-prompt benchmark harness at ~1M tokens against a serving engine | Both the default and alternative recipes failed all-400 at two shapes. The smoke gate stayed green; a separate exact-token-ID validation passed 1M-context single requests. Identifiers withheld under privacy rules. See [notes](large-context-text-prompt-harness-failure.notes.md) |

## References

- [Integrated-GPU long-context benchmark validity](integrated-gpu-long-context-benchmark-validity.md)
- [Serving benchmark evidence and profile validity](serving-benchmark-evidence-profile-validity.md)
- [Cross-stack serving client compatibility](cross-stack-serving-client-compatibility.md)
- [Slurm-scheduled serving benchmark sweeps](slurm-scheduled-serving-benchmark-sweeps.md)
- [Serving benchmark harness timeout and rerun](serving-benchmark-harness-timeout-and-rerun.md)
