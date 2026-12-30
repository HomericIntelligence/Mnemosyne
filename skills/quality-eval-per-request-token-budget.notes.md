# Notes: Quality Evaluation Per-Request Token Budget

## Evidence recorded from the 2026-10 to 2026-12 quality campaign

### v1: artificial max_tokens cap (withdrawn)

- Model evaluation configs set `openai_kwargs.max_tokens: 2048` with temperature 0.
- The 2,048-token cap inflated `finish_reason=length` across all five suites, truncated
  long reasoning generations, understated reasoning-capable models, and hid verbosity
  failures.
- Decision (2026-10-28): remove `max_tokens` from the model config template, re-run the
  43 slugs end-to-end; the capped v1 artifacts were archived and not published.
- The re-run driver comment records: "Re-runs every campaign slug end-to-end after
  removing the artificial max_tokens=2048 request cap (generations now fill the
  32768-token slot)."

### v2: serving slot and native context

- llama.cpp serving line: `-ngl 99 --parallel 8 -c 262144`. The engine treats `-c` as the
  total context shared across the `--parallel` slots, so each request received
  262,144 / 8 = 32,768 tokens.
- The vLLM path used `--max-model-len 32768` for cross-engine parity (per-request limit).
- Native context by family: 128K for the small dense family; 512K for the larger dense
  families and the large MoE family. The 32,768-token slot is 25% (small dense) and
  6.4% (others) of native context.
- A run comment described 32,768 as the model family's specified capacity; a review
  correction (2026-11-30) recorded that the slot is below every model's native context.
- Consequences recorded for the final report:
  - `finish_reason=length` means the row hit the 32,768-token slot, not the model native
    context.
  - Saturation sections are a lower bound on rambling at native capacity.
  - Long-context behavior (32K-512K) was not tested.
  - Preferred wording: "32,768-token slot (models natively support 512K; 128K for 0.9B)".
- Cost note for a native-capacity rerun: with 8 parallel slots, giving each slot 512K
  tokens needs a total window near 4,194,304 tokens (KV cache grows about 16x vs 32K;
  on a single GPU with a large MoE build this likely requires fewer parallel slots). The
  small dense family could use a total of 1,048,576 for 128K slots. Saturated items would
  spend up to 16x more tokens before stopping.

### Campaign scale at publication

- Final published sweep: 49 builds over four model families, five suites, 32,768-token
  slots, temperature 0, no artificial max_tokens.

## Capacity-limited deltas between builds (2026-12-30)

Two cross-build comparisons in the same campaign showed that a score delta read without a
generation-shape check is not a quality effect.

- A baseline build and a quarter-precision build of a large MoE family on a knowledge
  suite (n = 12,032): the baseline median output was 81K characters with 7,190/12,032
  (59.8%) rows finishing with `length`; the quant median was 4.8K characters with
  5,069/12,032 (42.1%) `length` rows. The quant scored higher (0.567 vs 0.467). The
  delta measured generation shape at the slot, not quality.
- A baseline build and a 4-bit K-quant build of a dense 7B-scale family on the same suite
  (n = 12,032): the baseline median was 1.3K characters with 10,794/12,032 (89.6%) rows
  finishing with the normal stop token; the quant median was 1.5K characters with
  4,212/12,032 (35.0%) rows finishing with `length`. The baseline scored higher
  (0.720 vs 0.603). The delta is partly truncation, not quantization damage.
- In both cases the reasoning suite (n = 1,319) showed far fewer `length` rows, so the
  truncation confound is suite-specific; check per suite, never one number for the run.
- When a table compares builds, record per-suite median/mean output length and the
  `length` share next to the delta (the main entry's step 6). Read the delta as a
  quality effect only when the generation-shape distributions are comparable.
