---
name: sparse-mla-fp8-kv-cache-dtype
description: "Select and validate the FP8 KV-cache dtype for a sparse MLA serving recipe from the pinned engine source, attention backend, and GPU capability, and separate code support from measured capacity or accuracy. Use when: (1) a task asks to enable FP8 KV cache for an inference recipe, (2) two engine variants must use the same logical KV-cache precision, (3) a sparse MLA backend accepts only a layout-specific dtype token, (4) FP8 KV scale behavior or tests depend on GPU capability or parallelism, or (5) a recipe change moves a documented launch digest or enablement record."
category: optimization
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags: [serving, kv-cache, fp8, mla, sparse-attention, attention-backend, recipe, engine-support, sm90, sm100]
---

# Sparse MLA FP8 KV-Cache Dtype Selection

**Supporting details:** [notes](./sparse-mla-fp8-kv-cache-dtype.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Enable FP8 KV cache for a sparse multi-head latent attention (MLA) recipe with the exact dtype that the pinned attention backend and GPU capability support, and record only evidence-backed limits. |
| **Outcome** | Operational. The updated recipe uses the backend FP8 layout, the other recipe already uses FP8 E4M3, the operator record states the scale fallback and limits, and the stored launch digest matches the new commands. Accuracy and capacity remain unmeasured. |

An FP8 KV-cache label does not name one dtype. For sparse MLA, the dtype
literal, attention backend, GPU capability, and scale behavior form one
compatibility set. A value accepted by another backend can fail validation,
select another path, or change the quantization behavior.

## When to Use

- A task asks to enable or verify FP8 KV cache for a serving recipe or engine variant.
- A task asks to update two engine variants to the same logical KV-cache precision, and one variant may already have it.
- A sparse MLA model uses a backend with layout-specific dtype tokens.
- The FP8 KV scale behavior or test coverage depends on GPU capability, tensor parallelism, or pipeline parallelism.
- A recipe flag change moves a stored golden launch digest or an operator enablement record.

Do not use this entry to add runtime compatibility checks to config or render
code; use
[engine-argument-compat-before-launch](engine-argument-compat-before-launch.md).
Do not use it to prove which models a fork supports; use
[forked-engine-model-support-evidence](forked-engine-model-support-evidence.md).
Use [llm-baseline-spec-verification](llm-baseline-spec-verification.md) for
architecture-field arithmetic, and use
[inference360-dynamic-serving-capacity](inference360-dynamic-serving-capacity.md)
for capacity evidence.

## Verified Workflow

### Quick Reference

| Question | Rule |
| -------- | ---- |
| Which dtype token? | Read the supported dtype list and model validator at the exact source revision of the image. Use the explicit layout token for the active backend. Do not copy a generic FP8 name or another backend's token. |
| Which sparse MLA branch? | With `FLASHMLA_SPARSE`, use `fp8_ds_mla` for FP8 KV cache on SM90. The validator rejects explicit `fp8_e4m3` with that backend. Explicit `fp8_e4m3` requires `FLASHINFER_MLA_SPARSE`, which is an SM100 path in the reviewed source. |
| What does the change affect? | KV-cache storage only. Keep compute and weight dtype (`--dtype bfloat16`) and precision labels unchanged unless the task changes them. |
| What about each recipe? | Resolve every selectable recipe first. Change only values that differ from the target FP8 setting. Keep an existing FP8 recipe unchanged. |
| What must the record state? | Code support, scale behavior, test skip conditions, and non-claims for accuracy, KV capacity, and throughput. |
| What else changes? | Recipe comments, the enablement record, and the stored golden launch digest when a rendered flag changes. Prove that only the expected commands change. |

### Suggested Approach

1. **Bind to the image source and hardware.** Review the engine source
   revision that built the image, not the default branch or a newer upstream
   checkout. Record GPU compute capability, tensor and pipeline parallel sizes,
   effective attention backend, and sparse MLA fields from the checkpoint
   config. If the full checkout is absent, fetch the specific files at that
   revision and record the limit.

2. **Read the backend list and validator.** Build a small matrix of backend,
   GPU capability, accepted dtype literals, and refused pairs. In the reviewed
   source, `FLASHMLA_SPARSE` accepts `bfloat16` and `fp8_ds_mla`, lists `fp8`
   as an alias, and lists `nvfp4_ds_mla` as an SM100-only option. Its model
   validator rejects explicit `fp8_e4m3` and requires
   `FLASHINFER_MLA_SPARSE`, an SM100 path. Use the explicit layout token so the
   launch states the layout.

3. **Read the scale branch.** Sparse MLA FP8 cache can use continuous FP32
   scales or power-of-two scales. When continuous scales are not available,
   such as on SM90 or with TP or PP above one, the reviewed engine uses
   power-of-two scales and logs a warning. Continuous scales require SM100,
   TP1, and PP1 plus other constraints in that source. Record the fallback as
   an accuracy risk.

4. **Check test skip conditions.** Tests for the FP8 sparse bank, continuous
   FP8 scales, and FP8-bank prefill can skip on non-SM100 hosts. A passing
   build or a registered test name does not qualify SM90. Keep code support,
   test coverage, and hardware qualification as separate claims.

5. **State the layout and limits.** For sparse MLA with 512 NoPE elements and
   64 RoPE elements, `fp8_ds_mla` stores 512 E4M3 values, four FP32 scale
   slots, and 64 BF16 RoPE values per token, or 656 bytes per token. This
   storage fact is not a capacity measurement. State that accuracy, KV
   capacity, and throughput are unmeasured for the FP8 layout on the target
   node. Earlier BF16-KV smoke tests are not FP8 evidence. Keep the model
   context ceiling separate from measured active context.

6. **Resolve each recipe and change only the differing value.** Resolve the
   base recipe and every selectable variant through the production
   configuration path. If one recipe already uses FP8, keep it unchanged.
   Change the variant that uses `bfloat16` to the backend FP8 layout. Keep the
   attention backend, compute dtype, context limit, memory fraction, request
   cap, topology, MoE backend, image binding, and base recipe unchanged. Do not
   bind an experimental image as part of the KV-dtype change.

7. **Update the record and launch digest.** Update recipe comments and the
   enablement or operator page. Record both recipes' FP8 dtypes, the backend
   refusal rule, the scale fallback, the test skip condition, and the missing
   measurements. When the change alters a rendered flag, recompute golden
   launch captures from the production resolver and engine adapter on the base
   and branch revisions. Verify the capture count, confirm that only expected
   commands changed, and replace the stored digest. Record an unbound or
   unavailable image as pending live evidence.

8. **Run focused checks and required checks.** Run recipe selection,
   context-limit, resolution, launch-argument, and golden-digest tests for the
   changed modules. Run documentation checks when documentation changes.
   Confirm that required checks pass on the exact head. Record an unrun live
   launch as unavailable evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | ------------- | -------------- |
| Use `fp8_e4m3` for a sparse MLA variant because another recipe uses it | Set the variant to the other recipe's FP8 dtype | The model validator rejects explicit `fp8_e4m3` with `FLASHMLA_SPARSE`; that dtype requires the SM100 `FLASHINFER_MLA_SPARSE` path | Select the dtype from the active backend and GPU capability, then pin the explicit layout token |
| Change both engine recipes without reading current values | Edited both recipes in one pass | One recipe already used `fp8_e4m3`; only the other used `bfloat16` | Resolve each recipe first and change only the differing value |
| Treat code support as measured capacity or hardware qualification | Read the backend dtype list and assumed the node could serve the layout | Upstream FP8 sparse-bank tests skip on non-SM100 hosts, and no accuracy or capacity measurement exists | Separate source support, test coverage, and measurement; write explicit non-claims |
| Assume SM90 gets continuous FP32 KV scales | Planned the accuracy record around continuous scales | The SM90 path uses power-of-two scales and logs a warning; continuous scales need SM100 with TP1 and PP1 | Read the scale constraints and record the fallback and its accuracy risk |
| Update the recipe value only | Changed `kv_cache_dtype` and the prose | The stored golden launch digest test failed because the rendered launch command changed | Recompute the digest and prove that only the expected commands changed |

## Results & Parameters

### Configuration

```yaml
kv_cache_choice:
  source_revision: <image-source-commit>
  gpu_capability: SM90
  tensor_parallel: 8
  compute_dtype: bfloat16
  attention_backend: FLASHMLA_SPARSE
  kv_cache_dtype: fp8_ds_mla
  other_fp8_dtype:
    value: fp8_e4m3
    required_backend: FLASHINFER_MLA_SPARSE
    required_capability: SM100
  continuous_fp8_scales:
    required_capability: SM100
    required_topology: {tp: 1, pp: 1}
    fallback_when_continuous_unavailable: power_of_two_scales_with_warning
  fp8_ds_mla_layout:
    nope: 512 E4M3 values
    scales: 4 FP32 slots
    rope: 64 BF16 values
    bytes_per_token: "656 for this sparse MLA geometry"
  non_claims:
    - no_accuracy_measurement
    - no_kv_capacity_measurement
    - no_throughput_measurement
    - no_hardware_qualification
```

### Expected Output

- The updated recipe resolves `fp8_ds_mla`, and its launch command contains
  `--kv-cache-dtype fp8_ds_mla` with `--attention-backend FLASHMLA_SPARSE`.
- The recipe that already uses `fp8_e4m3` keeps it, and its other fields do
  not change.
- The enablement or operator record states both recipes' FP8 dtypes, the
  backend refusal rule, the scale fallback, the test skip condition, and the
  missing accuracy and capacity measurements.
- The stored golden launch digest matches the new commands, and only the
  expected engine and deployment commands differ from the base.
- Focused tests and required checks pass. A live launch with the FP8 layout
  stays pending when no capable image is bound.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Private model-serving platform | Sparse MLA recipe FP8 KV-cache enablement across two engine variants; focused tests and required checks passed | [notes](./sparse-mla-fp8-kv-cache-dtype.notes.md) |

## References

- [Forked engine model-support evidence](forked-engine-model-support-evidence.md) — bind model and backend support to a pinned engine source.
- [Engine argument compatibility before launch](engine-argument-compat-before-launch.md) — enforce backend and dtype refusals at config and render boundaries.
- [External recipe adoption parity](external-recipe-adoption-parity.md) — port engine settings without losing a required flag or reusing foreign measurements.
- [Serving variant validation evidence](serving-variant-validation-evidence.md) — bind validation records to the resolved launch view.
- [LLM baseline spec verification](llm-baseline-spec-verification.md) — verify architecture fields before layout arithmetic.
- [Inference360 dynamic serving capacity](inference360-dynamic-serving-capacity.md) — derive capacity from measured facts, not from a dtype label.
