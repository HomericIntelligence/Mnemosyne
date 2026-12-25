# Notes: experimental-foundation-image-build

## Evidence

The foundation build ran an unreviewed upstream support commit inside a
foundation image and failed three times before it published. Each failure is a
distinct, repeatable mode.

### Failure modes and the fix that closed each one

- **Missing directory at the constraint write.** The base stage wrote the
  torch/CUDA constraint file to a `/etc/pip/` directory that the foundation
  image never created. The shell redirect failed with `No such file or
  directory` and the stage stopped before the source was compiled. Fix:
  `mkdir -p /etc/pip` before the write; keep the write scoped to the
  foundation constraint path.
- **pip build isolation hiding the base image's packages.** The editable
  install ran inside an isolated environment, which shadowed the cmake,
  scikit-build-core and torch the foundation already carries. The build then
  failed when the build called the cmake wrapper: `ModuleNotFoundError: No
  module named 'cmake'`. Fix: `--no-build-isolation`, which installs into the
  outer environment the image already carries.
- **Rust workspace requiring a reachable toolchain.** With build isolation
  left alone, the Rust workspace build fails at the cmake wrapper because the
  foundation carries no cargo reachable from the build context. Fix: skip the
  Rust extension (`SGLANG_BUILD_RUST_EXTS=none`; the upstream build reads
  exactly that variable and short-circuits discovery) and carry no toolchain
  into the image.

### Runtime behavior

- The foundation image carries the editable package (no bundled native
  extension) and no cargo on the launch path.
- The engine launches the default mode and the registry's toolchain-probe
  fallback selects the Python stack with a log line.
- Do not persist a runtime mode variable (e.g.
  `SGLANG_RUST_BUILD_MODE=never`) into the image. The runtime loader reads it
  strictly at launch: a never mode on a bundle miss raises `ModuleNotFoundError`,
  and a rust backend selected on a missing bundle raises an error. The
  default mode's fallback is the safe behavior here.

### Verification

- `bash -n` passes on the foundation inner script and on the emitted heredoc.
- The build-mode test tier passes (37/37).
- The reviewed NGC path is verified untouched (the editable install there
  still uses build isolation and still builds the Rust extension).
- End-to-end: the build completed, the image published read-only in the store,
  the basename digest token verified, the sidecar records the engine and the
  upstream source identity, and the unverified list includes production
  readiness.
