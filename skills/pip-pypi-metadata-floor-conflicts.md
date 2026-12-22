---
name: pip-pypi-metadata-floor-conflicts
description: "Recover a Python install whose version-pinned foundation conflicts with upstream dependency floors. Use when (1) pip reports ResolutionImpossible between a constraint on an installed package and a dependency floor from the index, (2) pip 'Processes' a recorded local wheel path that does not exist in the derived image, or (3) metadata edits and --no-deps installs fail to stop the conflict."
category: debugging
date: 2026-12-22
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [pip, dependencies, resolution, constraints, wheels, python-packaging, container-images]
---

# Pip Resolves Floors From Index Metadata, Not Installed Packages

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-22 |
| **Objective** | Install an upstream application stack onto a version-pinned foundation (for example, a serving image with a fixed deep-learning framework) when upstream dependency floors demand a newer foundation version, without silently upgrading the foundation. |
| **Outcome** | The conflict source was proven by a sandbox reproduction, a working recovery was implemented, and one structural check stopped a doomed lane before a multi-hour source build. |

## When to Use

- A pinned foundation package (call it the foundation, for example a framework wheel with a local version suffix) is already installed, and a `pip install -r requirements.txt` fails with `ResolutionImpossible` that names a conflict between the foundation constraint and a dependency floor such as `>=2.10.0`.
- Pip prints `Processing /some/path/<package>-<version>.whl` for a path that does not exist in the container, then fails with `OSError: No such file or directory`.
- Editing the installed distribution's metadata, or installing a conflicting package with `--no-deps`, does not stop the failure.
- You are about to source-build a companion package to bridge a version gap, and want to know first whether the gap is bridgeable at all.

## Verified Workflow

1. **Read the conflict as index metadata, not local state.** Pip resolves dependency
   floors from the wheel metadata it downloads from the package index. It ignores
   `Requires-Dist` edits in installed `dist-info/METADATA`, and it still reads the
   floors of packages installed with `--no-deps`. A sandbox with a fake wheel
   reproduces this in minutes: install a fake foundation wheel from a local file,
   record its origin URL, delete the file, install a conflicting package with
   `--no-deps`, relax its installed metadata, then `pip install --dry-run` the real
   requirements file. The conflict persists. Skip every fix that works only at the
   installed-metadata level.
2. **Interpret the `Processing <missing path>` signature.** When the constraint
   pins an installed version that no index has (a local-version wheel such as
   `<pkg>==1.2.3+local.build`), and a requirement floor conflicts with it, pip
   falls back to the installed distribution's recorded origin from
   `direct_url.json` and tries to process that wheel. The path is the build
   machine's staging directory and never exists in derived images. Do not try to
   recreate it; remove the conflict instead.
3. **Run a floor probe over the whole requirements set before the next attempt.**
   For each requirement, read its `requires_dist` from the index (the JSON API is
   enough) and collect every package whose active (non-extra) requirement floor on
   the foundation exceeds the foundation version. This turns a sequence of
   one-stage-failure-per-hour cycles into one planning pass.
4. **Recover a range-floor conflict at the requirements level.** For a package
   whose floor is a conservative range (`>=X.Y.0`): install it with `--no-deps`
   before the main resolution and remove it from the requirements file, so pip
   never resolves its floors. Verify its remaining dependencies are present in the
   foundation. Record the override in the build recipe and the image receipt.
5. **Run the exact-pin structural check before any source build.** If a
   load-bearing companion package pins the foundation with an exact specifier
   (`==X.Y.Z`) or a floor that far exceeds it, the version divergence is
   structurally impossible: the companion wheel is compiled against the newer
   foundation ABI and cannot run on the older one. Stop the lane; do not build
   companions from source unless the runtime need survives the check.
6. **Keep the foundation constraint authoritative.** The constraint file (or
   `-c` input) is what stops transitive requirements from upgrading the
   foundation. Keep it; recover by removing conflicts from the resolution, never
   by loosening the constraint.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Relax the installed metadata | Edited `Requires-Dist` in the installed `dist-info/METADATA` of the conflicting package to drop the floor | Pip resolves candidate floors from the index metadata it downloads, never from the installed dist-info | Metadata edits on installed packages cannot change resolution; work at the requirements level |
| Pre-install with `--no-deps`, keep the entry | Installed the conflicting package with `--no-deps` but left its line in the requirements file | The requirements entry still makes pip download and resolve the index metadata, reproducing the same conflict | Remove the package from the requirements set; the `--no-deps` pre-install only supplies the distribution |
| Clear index configuration | Unset `find-links` and proxy environment variables on the theory of a stale local index | The recorded wheel path comes from the installed foundation's `direct_url.json`, not from any index source | Recognize the `Processing <missing path>` signature as a recorded-origin fallback, not an index problem |
| Loosen the foundation constraint | Considered dropping the constraint pin so resolution could succeed | Resolution would upgrade the foundation to a build for a different accelerator runtime and defeat the pinned image | Keep the constraint authoritative; recover by removing conflicts from the resolution |

## Results & Parameters

- Sandbox reproduction: a fake foundation wheel installed from a local file
  (so `direct_url.json` records it), the file deleted, the conflicting package
  installed with `--no-deps`, its installed metadata relaxed, then
  `pip install --dry-run -r <full requirements>` reproduces `ResolutionImpossible`
  with the same conflict pair. This isolates pip behavior from the real
  environment in minutes.
- Floor probe: the index JSON API per requirement, concurrent requests, printing
  each package whose active floor exceeds the foundation version. One pass lists
  every conflict; treat exact pins as structural and range floors as recoverable.
- Recovery validation: after the pre-install and requirements removal, a full
  `--dry-run` resolution completes without the conflict, and the subsequent real
  install proceeds past the previously failing stage.
- Keep a record of every overridden floor in the build recipe comments and the
  image receipt, so a later reader sees the compatibility decision and can
  re-check it at the next upstream upgrade.

## Verified On

- A container image build that installs a large upstream application stack onto
  a foundation image with a locally versioned deep-learning framework, where the
  upstream requirements pin a quantization-format package whose floor exceeds
  the foundation, and two kernel-companion packages pin exact newer versions.
- Reproduced and fixed with pip 24.x and 26.x; the behavior is resolver-level
  and not expected to be version-specific.

## References

- pip dependency resolution documentation (constraints do not override direct
  URL requirements; resolution reads candidate metadata from the index).
- PEP 440 for local version identifiers and why an index cannot carry them.
