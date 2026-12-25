---
name: experimental-foundation-image-build
description: "Build an experimental runtime image from an unreviewed upstream support commit inside a foundation image without replacing or breaking the foundation stack. Use when: (1) upstream support is unmerged and a reviewed recipe cannot carry it, (2) the experimental image must serve the upstream source with the foundation's own torch/compiler/toolchain stack, (3) the inner build script writes a constraint file, clones the source, or runs the editable install inside the foundation container, (4) an unreviewed build fails at the constraint write, or at the editable install, and the fix must not re-import pins the foundation already carries."
license: BSD-3-Clause
category: ci-cd
date: 2026-12-25
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [image-build, foundation, build-base, pip-build-isolation, rust-extension, experimental-images, sglang]
---

# Experimental Foundation-Image Build

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-25 |
| **Objective** | Build and publish an experimental runtime image from an unreviewed upstream support commit inside a foundation image, without replacing or breaking the foundation's torch/compiler/toolchain stack. |
| **Outcome** | Operational. The foundation build completes (constraint file, source clone, editable install, markers, publish) and the published image carries the upstream source revision marker and an experimental build sidecar. No bundled native extension is shipped; the runtime falls back to the Python stack by design. |

## When to Use

- A support change is not merged into the reviewed engine tree, and the only supported way to build the image is the experimental build-base path on a foundation image.
- The foundation image carries the torch and toolchain stack the upstream source expects; the image must extend it, never replace it.
- An inner build script writes a constraint file, clones the upstream source at a pinned commit, runs an editable install, or sets the image identity marker.
- An editable build inside the foundation container fails with a missing-directory or missing-module error at the constraint-write or the cargo/cmake stage.

## Verified Workflow

### Quick Reference

```bash
# Foundation inner script (build-base mode). Preserve the foundation's
# torch, compiler and toolchain; this writes no pins of its own.
mkdir -p /etc/pip                    # the foundation ships no /etc/pip directory
export SGLANG_BUILD_RUST_EXTS=none   # skip the Rust workspace build
python3 -m pip install --no-cache-dir --no-deps --no-build-isolation \
  -e "python[all]"
```

### Suggested Approach

1. Resolve the base-image manifest and the upstream source revision, and verify the resolved commit matches the pinned revision (not a tag or a float) before any build step.
2. Create each in-image path the inner script writes before the write. The foundation image has no `/etc/pip` directory; the constraint-file write fails with "No such file or directory" and the base stage stops. Create the directory first; keep the constraint file out of the pinned torch and the foundation stack.
3. Do not build the Rust extension. Set the build-time skip (`SGLANG_BUILD_RUST_EXTS=none` or the engine equivalent: `none` skips the workspace; unset or `all` builds everything). Do **not** export a runtime mode variable such as the engine's `RUST_BUILD_MODE=never`: the runtime loader reads that strictly at launch, and the image carries no bundled extension, so a persisted `never` would refuse to start instead of falling back. The auto mode probes the toolchain, and when no toolchain is reachable, selects the Python stack with a log line.
4. Install the editable package with `--no-build-isolation`. pip's build isolation hides the foundation's cmake, scikit-build-core and torch, so the editable build fails when the build calls the cmake wrapper (`ModuleNotFoundError: No module named 'cmake'`). The outer environment already carries the required build inputs; installing in isolation re-downloads or shadows them.
5. Verify the foundation image carries no reachable toolchain on the launch path — a toolchain that the build installs under the builder user is not reachable from the engine launch context, and the engine must not depend on it. The runtime then falls back to the Python stack by design, not by accident.
6. Publish with the standard build flow, verify the basename digest token, the published mode, the sidecar, and that the source-revision marker in the image matches the pinned revision.

### Continue When a Step Is Unavailable

- If the editable install cannot be verified (no reachable source clone or no workstation with the foundation image), stop before publishing and report the exact failure — do not proceed on a warning.
- If the foundation image is unavailable or unreadable, report the limit instead of falling back to a different base image: the build-base contract assumes the foundation carries the expected torch and toolchain stack.
- If the build is killed by a transient failure (WiFi or disk pressure), resume from the existing stage: the image build flow reuses verified stages when their receipts match, so a re-run continues rather than rebuilds.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | -------------- | -------------- |
| Redirect to a directory the foundation lacks | Write `/etc/pip/constraint.txt` onto a foundation image with no `/etc/pip` | The shell redirect fails with "No such file or directory"; the builder stops before the source is compiled | Create the directory first; keep the write scoped to the foundation constraint path |
| Keep pip build isolation | `pip install --no-deps -e "python[all]"` unchanged | Isolated env hides the base image's cmake, scikit-build-core and torch; the editable build then fails when the build calls the cmake wrapper (`ModuleNotFoundError: No module named 'cmake'`) | Build the editable package with `--no-build-isolation` inside the outer environment |
| Keep the Rust workspace build | Editable install with the Rust workspace compiling | The Rust crate calls the `cmake` wrapper to configure `sentencepiece-sys` and `turbojpeg-sys`; without a reachable toolchain the wrapper cannot import the cmake module and the build fails | Skip the Rust workspace (`SGLANG_BUILD_RUST_EXTS=none`) and keep the runtime on the Python stack |
| Persist the build-time mode variable to the image | `export SGLANG_RUST_BUILD_MODE=never` inside the foundation build (or `/etc/environment`) | The export is inert for the runtime (never persisted), and persisting it would refuse to start without a bundled extension — the loader reads it strictly and raises | Do not persist a runtime build-mode variable; keep only the build-time skip |

## Results & Parameters

### Configuration

```bash
# Foundation inner script, install-and-publish order
mkdir -p /etc/pip
export SGLANG_BUILD_RUST_EXTS=none
python3 -m pip install --no-cache-dir --no-deps --no-build-isolation -e "python[all]"
```

### Expected Output

- The base stage completes and writes the experimental image to the source-revision marker, the build env renders, and the publish stage lands the image read-only in the store.
- The basename ends with the measured `sha256-<digest>.sqsh` token; the image is mode 0444; the sidecar records the engine, the source repository and the source revision; the unverified list includes production readiness.
- The reduced dependency graph is installed from the upstream pyproject with the torch stack already present in the foundation.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Experimental runtime-image build for an unreviewed support branch | Shared-GPU cluster with an unreviewed upstream source commit | Built and published end-to-end from a foundation image; digest in the basename verified; tests for the build-base mode passed (37/37); the reviewed NGC path was verified untouched. See [notes](experimental-foundation-image-build.notes.md). |
