---
name: pip-console-script-scrubbed-env
license: BSD-3-Clause
description: "Install a Python CLI whose entry point is a pip console script into a scrubbed-environment build recipe (env -i, cargo build script, isolation wrapper). Use when a build step prints the tool's --version cleanly under the normal shell env but fails inside the scrubbed build environment with ModuleNotFoundError on the package that ships the console script."
category: tooling
date: 2026-12-08
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags: [python, packaging, console-scripts, build-recipes, scrubbed-env, cargo, env-i, entry-points, error-boundaries]
---

# Pip Console Script in a Scrubbed Build Environment

## Overview

| Field | Value |
|-------|-------|
| Date | 2026-12-08 |
| Objective | Let a Python-shipped CLI run inside a scrubbed build environment (env -i, cargo build script, or an isolation wrapper) instead of crashing at import time. |
| Outcome | The recipe now invokes the wheel's ELF wrapper binary directly (or sets PYTHONPATH to the wheel's data directory), so the tool responds to `--version` inside the scrubbed shell. Job 5049640 completed with probes `PASS` and the artifact SHA256 verified. |

A pip console script is a thin Python launcher that imports the package it wraps. In a normal shell, `cmake --version` prints the version even though the same command inside a scrubbed environment fails, because the normal shell's PYTHONPATH and environment carry the package. The build recipe masks the defect with a `--version` probe in the normal env, then fails in the scrubbed stage with `ModuleNotFoundError`. The fix is to invoke the wheel's real binary directly, or to make the scrubbed environment carry the package, not to loosen the scrub or to trust the shell probe.

## When to Use

- A build step calls a Python-shipped CLI (cmake, ninja, ninja-ish tools, and similar) inside a scrubbed environment — an `env -i`-style build script, a cargo build script, or a language-toolchain isolation wrapper.
- A recipe stage verifies the tool with `--version` under the normal environment, and that print succeeds, but the scrubbed stage fails with `ModuleNotFoundError` naming the package that ships the console script.
- You review a build whose wheel-build step fails inside the cargo/pip subprocess while the recipe's outer `--version` probe stays green.
- You consider using `env -i` in a build recipe and must verify the console-script tool inside that scrub, not only in the outer shell.

## Verified Workflow

### Quick Reference

```bash
# Find the wheel's data directory (the real binary location)
python3 -c "import cmake, os; print(os.path.join(os.path.dirname(cmake.__file__), 'data'))"
# The ELF wrapper lives here (e.g. cmake/data/bin/{cmake,cpack,ctest})
```

- Do not rely on the console script shipped on PATH in a scrubbed build environment. Invoke the ELF wrapper directly from the wheel's data directory.
- Do not probe the tool only in the normal environment — the outer shell keeps the package importable and hides the scrubbed-env failure.
- Accept PYTHONPATH as a fallback, but prefer the ELF wrapper: it is self-contained and needs no package import at all.
- Verify the tool inside the scrubbed shell itself (e.g. `env -i /path/to/bin/cmake --version`), not only in the outer shell.

### Recipe Pattern

```bash
# Install the package that ships the CLI
python3 -m pip install --no-cache-dir <package>

# Point the recipe at the ELF wrapper instead of the console script
python3 -c "import cmake, os; print(os.path.join(os.path.dirname(cmake.__file__), 'data'))" > /tmp/cmake-data
cat >> /tmp/env <<'SH'
CMAKE=/path/to/cmake/data/bin/cmake
SH
source /tmp/env
"$CMAKE" --version   # must print in the scrubbed shell, e.g. env -i $CMAKE --version
```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Install the CLI package via pip and invoke the console script (`/usr/local/bin/cmake`) inside the scrubbed build environment. | The console script is a thin Python launcher. In the scrub, the `cmake` package is not importable, so launch fails with `ModuleNotFoundError` before any tool logic runs. | Do not invoke a pip console script inside a scrub. Invoke the wheel's ELF wrapper directly. |
| 2 | Add the package via pip and verify with a `--version` probe in the outer shell (PR #7193). | The outer probe passed. CI green proved only the outer shell. The recipe's scrubbed stage still failed with `ModuleNotFoundError` during the wheel build. | A probe in the normal shell hides a scrubbed-env failure. Verify the tool inside the scrub, e.g. `env -i <wrapper> --version`. |

## Results & Parameters

### Configuration

```bash
# Resolve the wheel's data directory (the ELF wrapper's location)
python3 -c "import cmake, os; print(os.path.join(os.path.dirname(cmake.__file__), 'data'))"
# Invoke the wrapper directly; do not invoke the console script in the scrub
env -i /path/to/cmake/data/bin/cmake --version
```

### Parameters Observed

- Console script shape: `#!<python>` + `from cmake import cmake` + `import sys; sys.argv[0] = '<name>'; cmake()`.
- Failure signature (rust/cargo build script): `cargo rustc --lib --manifest-path ../rust/<crate>/Cargo.toml --release -v --features <features> --locked --crate-type cdylib` exits 101; pip reports `Failed building editable for <crate>` → `failed-wheel-build-for-install`.
- Verified on: cmake 4.5.1 (manylinux wheel); cargo/turbojpeg-sys v1.2.0 custom build step inside a sglang editable install; recipe stage 30 of `scripts/build-sglang-base-image.sh`.
- Evidence: job 5049640 (cpuonly) COMPLETED 2026-12-07T23:50Z with probes `PASS`; artifact `sglang-cu131-17c88d2f86.sqsh` SHA256 verified `sglang-cu131-17c88d2f86.sqsh: OK`. PR #7215 (head 4da8cce).
- Env-i proof: `env -i` on the console script fails with `ModuleNotFoundError: No module named 'cmake'`; `env -i` on `cmake/data/bin/cmake` prints `cmake version 4.5.1`. With PYTHONPATH set to the wheel's data dir, the console script works — useful as a fallback only.

### Expected Output

- `env -i /path/to/cmake/data/bin/cmake --version` prints `cmake version <version>`; the scrubbed launch no longer fails with `ModuleNotFoundError`.
- Recipe stage passes the wrapper absolute path explicitly; the recipe does not depend on the console script being on the scrubbed `PATH`.
- CI and build probes pass with `PASS` and the artifact SHA256 verified.

## Limits

- The wheel layout is not a public contract. A future cmake wheel could drop `cmake/data/bin/cmake`; the recipe must fail loudly, not fall back to a silently wrong binary.
- This rule covers tools shipped as packaged console scripts. It does not cover tools that ship plain ELF binaries or use system installations, where `--version` is still a reliable probe.
- The console-script failure mode is a missing-env error, not a missing-package error after install. Verify the scrubbed invocation, not the outer shell probe, before the recipe is marked green.
