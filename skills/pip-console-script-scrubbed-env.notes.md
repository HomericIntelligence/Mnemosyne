# Notes: pip-console-script-scrubbed-env

Supporting evidence for the main skill. This file is not part of normal retrieval.

## Source

- Session date: 2026-12-07.
- Trigger: a container build (sglang base image) kept failing at the editable-install step even though the recipe verified `cmake --version` in the outer shell.
- Root cause: the build recipe installed `cmake` via pip, then invoked the pip console script (`/usr/local/bin/cmake`) from a scrubbed environment (`env -i` / cargo build script). The console script imports the `cmake` Python package at launch time. In the scrub, Python imports fail, and the console script exits with a raw `ModuleNotFoundError`. The normal-shell probe hides the failure because the outer shell keeps the package importable.
- Evidence trail: `pip install --no-deps -e python[all]` inside the build image failed inside cargo with `ModuleNotFoundError: No module named 'cmake'` (turbojpeg-sys v1.2.0 custom build step), pip reported `Failed building editable for sglang`, exit 101. Adding `cmake` via pip (PR #7193) and verifying `cmake --version` printed in the outer shell did NOT cure it, because CI green only proved the outer shell, not the scrubbed stage.

## Verification evidence

- Local repro against the real cmake-4.5.1 manylinux wheel: wheel layout contains `cmake/data/bin/{cmake,cpack,ctest}` (ELF binaries). A Python console script fails under `env -i` (ModuleNotFoundError) and succeeds with PYTHONPATH set to the wheel's data dir. The ELF wrapper prints `cmake version 4.5.1` normally and under `env -i` with no PYTHONPATH.
- Recipe-side verification: `bash -n` passes on `scripts/build-sglang-base-image.sh`, `.sbatch`, and the extracted stage 30. PR #7215 (branch `fix/sglang-base-image-cmake-elf`, head 4da8cce) carries the ELF-wrapper fix.
- Build job 5049640 (cpuonly, fs-mbz-cpu-014) COMPLETED 2026-12-07T23:50Z with probes `PASS`. Artifact `sglang-cu131-17c88d2f86.sqsh` SHA256 verified `sglang-cu131-17c88d2f86.sqsh: OK`.

## Failure signature (for diagnosis)

```text
error: failed to run custom build command for turbojpeg-sys v1.2.0
  ...
  ModuleNotFoundError: No module named 'cmake'
error: failed to run custom build command for turbojpeg-sys v1.2.0
error: failed to run custom build command for sglang-server
failed to run custom build command
error: `cargo rustc --lib --manifest-path ../rust/sglang-server/Cargo.toml --release -v --features pyo3/extension-module --locked --crate-type cdylib` failed with code 101
pip error: Failed building editable for sglang
(exit 1)
```

The discriminator: the outer `--version` probe succeeds and the wheel build fails in the scrubbed subprocess. The traceback names the console-script package (e.g. `cmake`), not the recipe's own command logic.

## Limits

- Do not trust the outer-shell `--version` probe as evidence that the scrubbed invocation works.
- The wheel layout (`cmake/data/bin/...`) is not a public contract; a future wheel could move the binary. Fail loudly, do not guess at a fallback path.
- `env -i` without `PATH` will not find the ELF wrapper either; the recipe must pass the wrapper's absolute path explicitly.
