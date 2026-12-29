# Notes: sparse-mla-fp8-kv-cache-dtype

Supporting evidence for the main entry. Privacy-checked: no internal paths,
repository names, model names, deployment names, hostnames, issue IDs, or pull
request IDs.

## Source evidence

- The review used the exact engine revision bound to a serving image, not the
  current default branch.
- The sparse attention backend lists `auto`, `bfloat16`, `fp8_ds_mla`, `fp8`,
  and `nvfp4_ds_mla` as KV-cache dtypes. `nvfp4_ds_mla` is SM100-only, and the
  capability check accepts capability major 9 and 10 for the sparse
  head-size path.
- The model validator accepts `bfloat16` and `fp8_ds_mla` with
  `FLASHMLA_SPARSE`. It rejects explicit `fp8_e4m3` with that backend and
  requires `FLASHINFER_MLA_SPARSE`, an SM100 path in the same source.
- The `fp8_ds_mla` layout stores 512 E4M3 NoPE values, four FP32 scales, and
  64 BF16 RoPE values per token. This is 656 bytes per token for the checked
  sparse MLA geometry.
- The sparse attention path on SM90, or with TP or PP above one, selects
  power-of-two FP8 KV scales and logs a warning. Continuous FP32 scales
  require SM100, TP1, PP1, a non-FP8 query, no KV transfer, single decode
  context, bounded batched tokens, and the other constraints in that source.
- Tests for the FP8 sparse KV bank, continuous FP8 scales, and FP8-bank
  prefill skip on non-SM100 hosts. The model document at the same revision
  records the backend choices and scale limits. No accuracy, KV capacity, or
  throughput measurement exists for the FP8 layout on one SM90 node.

## Delivered change

- Two engine recipes served the same model. One recipe already used
  `kv_cache_dtype: fp8_e4m3`. The other used `kv_cache_dtype: bfloat16` and
  changed to `kv_cache_dtype: fp8_ds_mla`.
- The changed recipe kept `FLASHMLA_SPARSE`, compute dtype `bfloat16`, its
  topology, context limit, memory fraction, request limit, MoE backend, and
  absent image binding. The recipe that already used FP8 did not change.
- The operator record now states that both recipes use FP8 KV cache, with
  `fp8_e4m3` for one recipe and `fp8_ds_mla` for the other. It records the
  backend refusal rule, the SM90 power-of-two fallback, the upstream test skip
  condition, and the missing accuracy and capacity measurements. It states
  that earlier BF16-KV smoke tests are not FP8-KV evidence.
- The stored golden launch digest changed. Each deployment target had one
  changed command: the updated recipe's command. Each changed only
  `--kv-cache-dtype bfloat16` to `--kv-cache-dtype fp8_ds_mla`. All other
  captures matched the base revision.
- Focused recipe, context-limit, resolution-boundary, launch-argument, and
  golden-digest tests passed: 267 passed. The required CI workflow and the
  documentation workflow passed on the final head. No live launch used the
  FP8 layout, so accuracy, KV capacity, and throughput remain unmeasured.

## Disposition and duplicate checks

- Disposition: `create`. No merged entry covers sparse MLA FP8 KV-cache dtype
  selection.
- Nearest merged entries and boundaries:
  - `forked-engine-model-support-evidence` covers engine model-support
    matrices from pinned source and separates code support from qualification.
    It does not cover backend-specific FP8 KV dtype selection, scale fallback,
    or the recipe and launch-digest update.
  - `engine-argument-compat-before-launch` covers runtime validation of engine
    flag and dtype combinations in config and render code. It does not cover
    recipe value selection or documentation.
  - `external-recipe-adoption-parity` covers porting an external recipe and
    binding performance claims to target evidence. It does not cover sparse
    MLA KV dtype selection or scale behavior.
  - `serving-variant-validation-evidence` covers binding validation records to
    resolved launch views. It does not cover KV dtype selection.
- Open pull-request discovery inspected all 41 open pull requests at the
  resolved base and each changed flat main skill file. No open pull request
  targets the new files or covers sparse MLA FP8 KV-cache dtype selection. The
  closest open pull requests covered replica-outage argument-conflict
  diagnosis, scale-in under load, and memory-fraction regressions across engine
  versions; none was the selected target.

## Provenance

- Distilled from a serving-recipe change on 2026-12-28.
- The local knowledge checkout was clean but not synchronized with upstream.
  The resolver reported that refresh was unavailable because the local
  revision was not an ancestor of the upstream revision. The delivery worktree
  was bound to the remote default-branch commit instead.
