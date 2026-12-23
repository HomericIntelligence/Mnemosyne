---
name: simulator-prediction-scope-validation
description: "Qualify a serving-performance simulator prediction before using it to compare measured results or choose an engine configuration. Use when: (1) a measured serving benchmark is compared with a simulator prediction, (2) a collected forward-pass profile is offered for a workload outside its collected token or batch domain, (3) a framework adapter stack rejects explicit engine precision controls, or (4) the platform model lacks compute throughput for a precision path."
category: optimization
date: 2026-12-23
version: "1.0.0"
user-invocable: false
tags: ["simulation", "benchmarking", "performance-model", "inference", "serving", "configuration", "capacity"]
---

# Simulator Prediction Scope Validation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-23 |
| **Objective** | Use a serving-performance simulator prediction as comparison or recommendation evidence only within its supported workload, topology, stack, and hardware scope. |
| **Outcome** | Operational. The scope check separated a close prediction from a large miss, identified unsupported parallelism and unmodeled engine features as the causes, and recorded one engine lane as unmeasured when the hardware model lacked its precision compute entry. |

## When to Use

- A measured serving result is about to be compared with a simulator prediction.
- A collected forward-pass profile is offered as validation evidence for a long-context or high-concurrency workload.
- The target input length, decode batch size, or KV read length may be outside the collected profile rows.
- A framework adapter stack rejects explicit engine precision controls.
- A simulator error names a missing compute throughput entry for a precision mode.
- A simulator run stops with a host resource limit instead of a model error.

## Verified Workflow

### Quick Reference

```yaml
# Check every gate before a comparison or recommendation uses the prediction.
scope_gate:
  profile_domain: [input_tokens, decode_batch, kv_read_tokens]  # strict range; no extrapolation
  estimator_outside_domain: analytic_or_hybrid                 # label the result as non-profile
  topology: [tensor, attention_data, pipeline, context]        # map only supported fields
  runtime_features: [speculation, cache_tier, scheduler_passes, graph_capture]
  stack_role: {engine_only: engine_precision_controls, adapter_stack: router_planner_policy}
  hardware_entry: required_compute_flops_for_precision_dtype   # never synthesize it
comparison:
  require_same: [shape, concurrency, metric_unit, cache_or_warmup_state]
  report: [predicted, measured, signed_delta_percent, unmapped_features]
```

### Suggested Approach

1. Record the measured configuration first: sequence shape, concurrency, topology, runtime features, metric unit, and warmup or cache state. Link every baseline value to its retained result file.
2. Inspect the collected profile rows before using profile accuracy. Check the minimum and maximum input tokens, decode batch size, and KV read length. A collected profile does not extrapolate. Select analytic or hybrid mode when the target is outside the collected rows, and label the prediction as non-profile.
3. Check topology and runtime feature parity. When the simulator rejects a parallelism dimension, map to the nearest supported topology and list every unmapped feature, such as speculative decoding, cache tiers, scheduler passes, or graph capture. Do not generalize the error of one shape to another shape.
4. Check the selected stack. Use the engine-only stack for engine precision controls. When a framework adapter stack rejects those controls, remove the overrides and use inferred precision modes; use the adapter stack to test router or planner policy and compare its engine output with the engine-only result.
5. Check the hardware precision model. The system definition must contain compute throughput for the precision compute dtype, not only its memory bytes. A missing entry remains a scope limit after explicit precision overrides. Do not edit the hardware definition to add an unmeasured throughput value. Mark that backend and hardware lane as unmeasured and use a lane that the model represents, or report the gap.
6. Compare predictions and measurements for each shape with the same metric unit and concurrency. Report the signed delta and name the mapped gaps that explain it. One close shape does not validate the model for other shapes.
7. Map a recommended configuration to the actual serving recipe. Resolve every unsupported simulator field from the measured recipe, and keep unmeasured cells explicit.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Quoted profile accuracy for a long-context workload | Used a collected forward-pass profile to predict input and output lengths far above the collected rows. | The profile covered only short input, small decode batch, and short KV reads. The simulator refused with a non-extrapolation error. | Check profile bounds before quoting accuracy. Use analytic mode outside the domain and label the result. |
| Assumed one topology mapping works for all shapes | Mapped a data-parallel serving run to pure tensor parallelism and compared two shapes. | One long-output shape matched total throughput within 8 percent, while a prefill-heavy shape was 63 percent below the measurement because speculative decoding, cache tiers, and parallel execution were unmapped. | Validate each shape separately and list unmapped runtime features beside every delta. |
| Sent explicit precision controls through a framework adapter stack | Tried to set engine precision overrides in a prediction that also selected a router adapter. | The adapter stack rejected all engine precision controls and required the engine-only stack. | Use the engine-only stack for precision sweeps. Use the adapter stack for router and planner policy, with inferred precision modes. |
| Forced every precision mode to avoid a missing throughput error | Overrode both weight and expert precision to modes the platform supports. | The static evidence path still requested a native four-bit compute mode and raised a missing system FLOPS error for an unaccelerated platform. | Mark the backend unmeasured on that hardware, use the modeled weight-only lane, or report the gap. Do not patch the hardware model. |
| Read a host resource limit as model infeasibility | Stopped after the simulator reported a host memory budget error on a shared login session. | The process cgroup allowed about 6 GiB with about 1.2 GiB free, while the host displayed about 125 GiB total. The 0.58 GiB estimate exceeded the 0.36 GiB budget. | Read the resource plan host and budget fields. Use a host with enough budget or an explicit suitable resource policy. |

## Results & Parameters

### Configuration

```yaml
scope_gate:
  profile_domain:
    input_tokens: [collected_min, collected_max]
    decode_batch: [collected_min, collected_max]
    kv_read_tokens: [collected_min, collected_max]
  outside_domain_mode: analytic_or_hybrid
  topology_fields: [tensor, attention_data, pipeline, context]
  runtime_features: [speculation, cache_tier, scheduler_passes, graph_capture]
  stack_roles:
    engine_only: engine_precision_controls
    adapter_stack: router_planner_policy
  hardware_precision_entry: required_tc_flops_for_compute_dtype
comparison:
  matched_fields: [shape, concurrency, metric_unit, cache_or_warmup_state]
  report: [predicted, measured, signed_delta_percent, mapped_gaps]
  allow_single_shape_validation: false
```

### Expected Output

- A scope table for each simulated point that shows the covered gates and each mapped gap.
- Predicted and measured values with the same shape, concurrency, and metric unit, plus a signed delta.
- An explicit unmeasured record for a backend or hardware lane that the model cannot represent.
- A configuration recommendation mapped to real serving fields, with unsupported fields taken from the measured recipe.
- Profile accuracy quoted only for in-domain shapes.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal inference-serving benchmark | Four-GPU comparison across two long-context shapes, one framework adapter router test, and one unmodeled precision lane | Identifiers are withheld under the privacy rules. See [notes.md](../skills/simulator-prediction-scope-validation.notes.md). |

## References

- [Technical English policy](../docs/asd-ste100.md)
- [External benchmark configuration match for adoption](external-benchmark-config-match-adoption.md)
- [Serving benchmark evidence and profile validity](serving-benchmark-evidence-profile-validity.md)
- [Inference benchmark warmup regime](inference-benchmark-warmup-regime.md)
