# Notes — inference-image-cuda-runtime-fit

Supporting evidence for the main skill. Kept out of normal retrieval; cited from
`inference-image-cuda-runtime-fit.md`.

## Origin of the rule

The trigger was a deployment goal for a 1.1T-total MoE model served through a
fleet of 8× accelerators (SM90). The current published image for that model
listed a newer CUDA runtime than the fleet driver supports. The test sequence
that produced this skill, in order:

1. Driver census: `nvidia-smi` on the pool nodes reported a single driver
   series (570.xx). The runtime ABI it served was 12.8.
2. The published image's torch reported `torch.version.cuda == 13.0`; first
   CUDA call failed with `RuntimeError: driver too old (found version 12080)`.
   The check `python -c "import torch; print(torch.cuda.is_available())"` alone
   is not an ABI check.
3. So the image could not serve the model on that fleet, by a code-language
   rule, regardless of accelerator capability.
4. Recovery branch: the fleet supports an older, proven base runtime (a cu128
   torch). The model/fork-specific logic lives almost entirely in the serving
   framework's Python space (model adapter class, launch-time override hooks,
   tokenizer/recipe).
5. Grafted the newer Python space over the proven base, keeping torch, C++/CUDA
   kernels, and the older Python API as the runtime backbone. The Python space
   is acceptable because its contract surfaces are version-pinned.
6. The probe: a tiny, seeded random MoE config served through the framework with
   a `marlin` MoE-runner path (the runner that satisfies the unweighted
   per-route-row contract this model needs), graduate against a naive
   reference implementation, teacher-forced outputs. Pass condition: p90 of
   |Δlogit| < 0.1.
7. A stored hard platform gate existed in the model-override file:
   `if quantization == "mxfp4" and not ...is_sm100: raise ValueError(...)`.
   Softening = keeping a warning and validating numerically, per item 6.

## The gate pattern thrown at the engineer

The gate text was not identical across revisions (a plain "requires X" message
in one rev; a different console spell in the next). That is why the skill says:
match the exact gate source text before operating, and fail loudly when the
pattern is absent rather than guessing.

## Probe re-runs: what to record

- Node domain: the cluster job node (Slurm batch), not an interactive login
  node; login nodes often cannot grant GPU steps.
- Log placement: merged stdout of the batch `tee` file allows one scan for both
  the soft-gate warning and the numeric PASS/FAIL line.
- Success markers: `p90|<0.1` in the log; any `ValueError` after the gate was
  softened means a wrong leaf — check the model-override file name spelling
  against the actual installed revision.

## Boundary detail

The model described here supports 16 global layers that grow KV; the chosen
engine args can include fp8 KV and a small windows ratio — that tuning is a
cookbook-profile concern, not part of this skill.

## Host-driver library overlay branch (2026-12-22)

Evidence from a multi-cluster serving rollout with two different host driver
versions (570.133.20 and 595.91.07):

1. The image carried zero-byte `libcuda.so.1` and `libnvidia-ml.so.1`
   placeholders under `/usr/local/nvidia/lib`; the recipe mounted a host driver
   copy over them.
2. On the newer-driver cluster, the older cluster's overlay
   (`libcuda.so.570.133.20`) was mounted over the placeholder. The container
   failed before weight load: PyTorch reported CUDA initialization error 803
   ("system has unsupported display driver / cuda driver combination") and
   SGLang raised "No accelerator (CUDA, ...) or platform plugin is available".
   `nvidia-smi` inside the same allocation showed the GPUs.
3. The host libraries on that node were
   `/usr/lib/x86_64-linux-gnu/libcuda.so.595.91.07` and
   `/usr/lib/x86_64-linux-gnu/libnvidia-ml.so.595.91.07`. Staging those files
   atomically under the shared overlay root and making the legacy versioned
   path and a new generic path hard links to them made the next step load
   weights, capture graphs, and serve; a fresh smoke returned HTTP 200 `OK`.
4. Replacing the mount source with a symlink was rejected by the renderer's
   canonical path check. The mount source must be the non-symlink path; hard
   links passed.
5. The previous version-pinned recipe kept the old versioned path; keeping that
   path as a hard link to the current bytes prevented the running pin from
   breaking until the recipe could be adopted.
