# Serving Engine Startup Phase Isolation — Notes

Supporting evidence for the main entry. All evidence is session-observed and privacy-safe.

## Phase markers observed (ordered)

1. Weight load (shard progress, "Load weight begin")
2. Memory-pool allocation ("Memory pool end")
3. Prefill CUDA graph capture ("Capture target prefill CUDA graph begin/end")
4. Decode CUDA graph capture ("Capture target decode CUDA graph begin/end")
5. Warmup (no log marker; metrics show the warmup request completing)

## Four phase-scoped failures and their fixes

| Phase | Failure | Fix layer |
| ----- | ------- | --------- |
| Attention backend initialization | 0-byte driver/helper placeholders in the image; crash at the backend stage | Host driver libraries as read-only mounts at the default library path + linker env value that bypasses the stale placeholder entry |
| Memory pool sizing | First graph-capture allocation failed near the first shape (default pool leaves too little headroom) | Match the proven reference memory fraction (e.g. 0.75) instead of the engine default |
| Decode capture | 8-rank warmup barrier spun (0% GPU, 100% CPU for >1 h); log frozen at "Capture target decode CUDA graph begin" | Disable the decode capture backend and keep the prefill graph enabled |
| Platform gate | Kernel-generation gate blocked a supported accelerator | Stage a patched module, committed and digest-verified, as a read-only mount; never silently remove the gate |

## Sizing evidence

- Default memory fraction: fewer than 7 GB left for the prefill graph capture; allocation failed at the first capture.
- Matching reference fraction: prefill capture completed in ~54 s (7.05 GB used, ~19.25–19.3 GB available, 58 shapes).
- KV pool holds fewer tokens than the requested context length when the fraction is lowered; record this honestly as a serving limit, not a defect.

## Honesty discipline

- The image rebuild that was proposed to fix the platform gate never completed; it produced no artifact and is not the fix of record.
- The staged overlay + flags are recorded as a workaround with the overlay digest recorded beside the image digest.
- The rebuilt image is kept as the recorded final fix; the overlay is never presented as the final fix.
