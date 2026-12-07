---
name: integrated-gpu-long-context-benchmark-validity
description: "Validate a long-context LLM serving benchmark on an integrated GPU that shares system RAM with the CPU. Use when: (1) a short microbenchmark or a smaller context is about to choose a long-context profile, (2) a multi-minute run can stall or run on battery, (3) the reported memory margin comes only from load-time buffer sums, or (4) speculative decoding is assumed to help at the target depth."
category: optimization
date: 2026-12-07
version: "1.0.0"
user-invocable: false
tags: [benchmarking, inference, serving, long-context, integrated-gpu, shared-memory, vram, headroom, speculative-decoding, power, idle-stall]
---

# Integrated-GPU Long-Context Benchmark Validity

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Produce throughput and headroom numbers for a long-context profile that predict production behavior on a GPU that shares RAM with the CPU. |
| **Outcome** | Operational. A 10-run matrix replaced a microbenchmark ranking, two contaminated runs were found and re-measured, and the live headroom number became the operating floor. |

## When to Use

- The GPU is integrated. Weights, KV cache, compute buffers, and the desktop share one memory pool. The driver enforces a heap cap.
- A 128-token microbenchmark or a 32K-context run is about to choose a profile for much longer prompts.
- A run takes tens of minutes on a laptop that can sleep, index, update, or switch to battery.
- The headroom figure is the sum of buffers printed at load, not the live adapter use.
- Speculative decoding is enabled by default or assumed to be faster.
- Two profiles differ by a few percent, and the ranking must be stable.

## Verified Workflow

### Quick Reference

| Check | Rule |
| ------- | ------ |
| Workload | Measure the production input and output lengths. Do not choose a long-context profile from a 128-token or 32K run. |
| Power | Refuse to measure on battery. A DC run throttles the GPU and corrupts the timing. |
| Idle | Hold the machine awake. Parse log timestamps and discard a run with a multi-minute gap. |
| Headroom | Report the load-time fit margin and the live adapter margin. The live peak is the floor. |
| Speculation | Measure it at the target depth on realistic output. It can cost prefill and not improve decode. |
| Repeats | Re-run a contaminated row. Do not average a stalled run into the result. |

### Suggested Approach

1. **Fix the workload.** Use the production input sequence length (ISL) and output sequence length (OSL). Send one request per run with cold prefill, one slot, greedy sampling, and a fixed output count. Record the exact prompt tokens.
2. **Guard the environment.** Require AC power. Hold the display and system awake for the full run. Set a fine log level that prints a timestamp for each batch.
3. **Measure the matrix.** Run each profile in isolation. Stop other model servers first so they cannot share the GPU.
4. **Measure two margins.**
   - **Fit margin:** heap cap minus the sum of the model, KV, rotation, RS, and compute buffers at load. It is stable and useful for comparison.
   - **Live margin:** adapter total minus the adapter shared-memory use after the request. It includes the desktop and other processes.
   - Keep the minimum live value as the operating floor. A profile can pass the fit check and fail the live check under desktop load.
5. **Detect contamination.** Parse the log timestamps. Flag a gap above 60 s. Compare wall time with prompt time plus decode time. Flag a large positive difference. Flag a short generated count.
6. **Re-run contaminated rows.** Discard the bad row. Do not average it. Compare the re-run with the other rows and confirm that prefill and decode are in the expected range.
7. **Compare by wall time and floor.** Sort by wall time, then remove any profile below the live floor. Do not select a profile from prefill or decode alone.
8. **Test speculation at depth.** Measure draft acceptance on realistic output. Check prefill and decode separately. A method that wins at short context can lose at long context.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Choose from a short microbenchmark | Ranked profiles with a 128-token prefill and decode test. | The microbenchmark overstates long-context prefill and hides the steady-state decode cost. The ranking can reverse. | Measure the production ISL and OSL on the real server. |
| Choose from a shorter context | Used a 32K-context run to predict a 70K prompt. | KV size, layer offload, and compute buffers change with context. Decode falls faster than prefill. | Run the target context and the target prompt depth. |
| Measure on battery | Started a long run on DC power. | The GPU clock dropped mid-run. Prefill fell by about 80 percent and the wall time doubled. | Refuse to start on battery. Re-run on AC. |
| Leave the machine idle | Let the laptop run unattended for an hour. | Automatic maintenance stalled the run for tens of minutes. The decode rate looked like a hardware limit. | Hold the machine awake and check the log timestamps. |
| Trust the load-time sum | Reported the sum of load buffers as the memory margin. | The sum omits desktop and compositor growth. The live adapter total can also exceed the heap figure. | Report fit and live margins. Use the live peak as the floor. |
| Enable speculation by assumption | Turned on draft decoding for every profile. | At depth it needed more CPU layers. Prefill fell by about 20 percent and decode did not improve. | Measure acceptance and throughput at the target depth. |
| Average a stalled run | Included a stalled row in the mean. | The stall inflated wall time and lowered decode. The mean described no real configuration. | Discard the row and measure it again. |

## Results & Parameters

### Configuration

```yaml
workload:
  input_tokens: 70000        # production ISL, not a microbenchmark
  output_tokens: 1024        # production OSL
  cold_prefill: true         # cache_prompt=false
  concurrency: 1
run_guards:
  require_ac: true
  hold_awake: true
  stall_gap_s: 60
  wall_delta_check: true
margins:
  fit: heap_cap - sum(load_buffers)
  live: adapter_total - adapter_shared_use
  operating_floor_mib: 1024
report: [prefill_tps, decode_tps, wall_s, fit_margin_mib, live_margin_mib, acceptance_rate]
```

### Expected Output

- One row per profile with prefill, decode, wall time, fit margin, and live margin.
- A note that names each discarded run and gives the measured re-run result.
- A profile selection that uses wall time and the live floor, not one throughput number.
- A speculation result at the target depth, or an explicit statement that it was not measured.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal laptop inference stack | Single-stream 70K/1K benchmark on an integrated GPU | 10 profiles, 2 contaminated runs, 2 clean re-runs. Names, paths, and exact hardware identifiers are withheld under the privacy rules. See [notes.md](../skills/integrated-gpu-long-context-benchmark-validity.notes.md). |

## References

- [Technical English policy](../docs/asd-ste100.md)
- [Inference benchmark warmup regime](inference-benchmark-warmup-regime.md)
- [Serving benchmark evidence and profile validity](serving-benchmark-evidence-profile-validity.md)
- [GPU OOM in long-context prefill](gpu-oom-long-context-prefill-transient-peaks.md)
