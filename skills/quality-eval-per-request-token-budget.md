---
name: quality-eval-per-request-token-budget
license: BSD-3-Clause
description: "Compute the real per-request generation budget in an LLM quality evaluation and report its limit correctly. Use when: (1) a quality or capability evaluation sets a fixed max_tokens output cap, (2) a serving command gives a total context window with parallel slots such as llama.cpp -c with --parallel, (3) results show finish_reason=length or claim 'at model capacity', (4) a reasoning-capable model scores low while outputs end mid-thought, or (5) two builds are compared and a score delta might be a truncation artifact, not a quality effect."
category: evaluation
date: 2026-12-30
version: "1.1.0"
user-invocable: false
verification: verified-local
tags:
  - evaluation
  - quality
  - reasoning
  - max-tokens
  - context-window
  - llama.cpp
  - parallel-slots
  - truncation
  - capacity
  - finish-reason
---

# Quality Evaluation Per-Request Token Budget

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep each quality-evaluation request's generation budget equal to the model's native capacity, or state the smaller budget that actually bounded it. |
| **Outcome** | Operational. A quality campaign first capped every request at `max_tokens: 2048`; that run was withdrawn because the cap truncated reasoning traces and hid verbosity failures. The re-run removed the cap. A later review found the serving command still limited each request to 32,768 tokens (`-c 262144 --parallel 8`) while the model families support 128K-512K, so the report wording was corrected to name the slot limit instead of "model capacity". A later comparison found capacity-bounded deltas flip naive readings: a baseline that rambles into the slot scored below quants that fit inside it, so reports now pair every score delta with the generation-shape distribution. |

## When to Use

- You configure a quality or capability evaluation (not a throughput benchmark) and the model or harness config has a fixed `max_tokens` or output cap.
- The serving command sets one context window and a parallel slot count, for example llama.cpp `-c` with `--parallel`, or you compare engines whose context flags have different scopes.
- Results contain many `finish_reason=length` rows, or a report calls the result "at model capacity" or "capacity-bounded".
- A reasoning-capable model scores surprisingly low and sampled outputs end mid-sentence or mid-thought.
- You publish saturation or "capacity failure" analysis and must state which limit the model hit.
- Two builds are compared and a suite delta looks like a quality win (or regression) that did not follow the quantization ladder.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the model's native context from its own config, not from server flags.
jq '.max_position_embeddings' config.json

# 2. Compute the per-request serving limit for the engine.
#    llama.cpp: -c is the total KV budget shared across --parallel slots.
#    n_ctx_slot = c / parallel  ->  262144 / 8 = 32768 tokens per request
#    vLLM: --max-model-len is a per-request limit.

# 3. Quality evaluation: do not set max_tokens; let EOS or the serving slot stop the row.
# 4. Compare and label:
#    per-request limit == native context -> "at model capacity"
#    per-request limit <  native context -> "N-token slot (models natively support M)"
# 5. Before reading a delta between two builds: record each build's median/mean
#    output length and the share of finish_reason=length rows, per suite.
```

### Suggested Approach

1. **List every limit that can stop a generation.** Three limits can truncate a row: the request parameter `max_tokens` (or `openai_kwargs.max_tokens` in the harness), the engine's per-request context slot, and the model's native context from its config. The effective budget is the smallest. Record all three in the run record.
2. **Remove fixed `max_tokens` caps from quality evaluations.** For reasoning-capable models, a small cap such as 2,048 tokens measures the cap, not the model: it truncates long reasoning traces, understates accuracy, and hides verbosity failure modes. Leave `max_tokens` unset and let the model emit its stop token or fill the slot. Raise harness request timeouts for the longer generations; a row can now take minutes.
3. **Compute the server's per-request limit from its flag scope.** Check the engine documentation and source. In llama.cpp (mainline and forks that follow it), `-c`/`--ctx-size` is the total context budget shared across the `--parallel` slots: `n_ctx_slot = c / parallel`. For example `--parallel 8 -c 262144` gives 32,768 tokens per request. In vLLM, `--max-model-len` bounds one request. Match effective per-request values across engines for parity, not raw flag names.
4. **Compare with native context per model.** Read `max_position_embeddings` (or the engine's equivalent) from each model's config. Do not assume one value across a family. If the slot is below native context, long-context behavior above the slot is untested.
5. **Classify every `finish_reason=length` row by its limiter.** If the slot is below native context, the truncation is a serving-slot limit, not a model-capability limit. Saturation counts then give only a lower bound on how much the model would ramble at native capacity.
6. **Compare the generation-shape distribution before reading a delta.** For the two builds under comparison and each suite, compute the median and mean output length and the share of `finish_reason=length` rows. If the reference build rambles substantially more — more length-finish rows or a much larger mean — the score delta is a capacity-limited generation effect, not a quality effect. Do not report it as a quality win or loss; report the delta next to the truncation confound it could hide.
7. **Label published results with the real bound.** Write "32,768-token slot (models natively support 512K; 128K for smaller models)" or the corresponding values; do not write "at capacity" when the slot is smaller than native context. State that the chosen slot was kept for cross-build comparability when that is the reason.
8. **Check one sampled row before publishing.** Confirm the token usage and `finish_reason` match the declared limit, and that a report that mentions capacity names both the slot and the native context.
9. **Plan the cost of native-capacity reruns.** Giving each slot the full native context multiplies the KV cache and the tail generation budget. Expect to need fewer parallel slots or more device memory, and allow up to one order of magnitude more generated tokens for saturated items.

Supporting measurements and the correction record are in [notes](quality-eval-per-request-token-budget.notes.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | -------------- | --------------- |
| 1 | Set `max_tokens: 2048` in the model evaluation config to bound run time. | Generations that needed more tokens were cut mid-answer; every suite gained `finish_reason=length` rows; reasoning models were understated and verbosity failures disappeared. The whole run was withdrawn and repeated without the cap. | A fixed output cap in a quality evaluation measures the cap, not the model. Leave `max_tokens` unset; bound the run with the serving slot and timeouts instead. |
| 2 | Read `-c 262144` as 262K tokens of context per request. | With `--parallel 8`, llama.cpp divides the total window across slots, so each request had 32,768 tokens. That value was treated as the model's capacity in run comments and reports. | Compute `n_ctx_slot = c / parallel` and compare it with the model config's native context. |
| 3 | Matched cross-engine context by comparing raw flags (`--max-model-len 32768` vs `-c 262144`). | The raw values are not the same quantity: `--max-model-len` is per request, `-c` is total across slots. Only the computed per-request slot (32,768) matched. | Compare effective per-request budgets across engines, never raw flag values. |
| 4 | Wrote "at model capacity" and "capacity-bounded at 32,768-token slots" in the report. | The slot is 6-25% of the native context (128K-512K), so the wording claimed a model limit where the harness imposed a smaller one. | Name the slot value and the native context in the report; reserve "capacity" for native context. |
| 5 | Read a knowledge-suite delta between two builds as a quality win for the quantization. | The baseline build truncated at the slot on 59.8% of items (median output 81K characters); the 4-bit K-quant fit inside the slot (median 4.8K characters) and scored higher. The delta measured generation shape, not quality. | Check length and finish-reason distributions per suite before reading a delta as quality; state the confound beside the number. |

## Results & Parameters

### Configuration

```yaml
serving:
  engine: llama.cpp             # llama-server
  parallel: 8                   # concurrent slots sharing the KV pool
  c: 262144                     # total context across all slots
  n_ctx_slot: 32768             # c / parallel = per-request limit
  # vLLM parity path: --max-model-len 32768 (per request)

evaluation:
  temperature: 0.0
  max_tokens: unset             # no artificial per-request cap
  request_timeout: long enough for a full slot of reasoning

native_context:
  small_dense_family: 131072
  larger_families: 524288
```

### Expected Output

- A quality config has no fixed `max_tokens`; sampled `usage.completion_tokens` reaches the per-request slot only for rows that do not emit EOS early.
- `finish_reason=length` rows are reported as slot exhaustion, with the slot value and native context stated.
- A run whose slot equals native context may be labeled "at model capacity"; a run whose slot is smaller states the slot and that long-context behavior above it was not tested.
- Every per-suite delta between two builds is recorded with the median/mean output length and the `finish_reason=length` share of both builds, so a truncation-shaped delta cannot be read as a quality effect.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Shared GPU cluster | Multi-model quantization quality campaign, 2026-10 to 2026-12 | Models first ran with a 2,048-token `max_tokens` cap; the run was withdrawn and repeated with no cap. Later review found 32,768-token slots from `--parallel 8 -c 262144` against 128K-512K native context; report wording corrected. See [notes](quality-eval-per-request-token-budget.notes.md). |

## References

- [llama.cpp server README](https://github.com/ggml-org/llama.cpp/tree/master/tools/server): `--parallel` and `-c`/`--ctx-size` options.
- [llm-baseline-spec-verification.md](llm-baseline-spec-verification.md): read native context from the model config instead of a secondary source.
- [serving-benchmark-harness-timeout-and-rerun.md](serving-benchmark-harness-timeout-and-rerun.md): raise harness request timeouts when generations fill a large slot.
- [llm-behavioral-benchmark-failure-channels.md](llm-behavioral-benchmark-failure-channels.md): separate non-completion and loop failure channels in behavioral benchmarks.
