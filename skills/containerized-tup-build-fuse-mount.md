---
name: containerized-tup-build-fuse-mount
description: "Build a tup project inside a container. Use when the tup server cannot start in the container, when host build state must not reach the container workspace, or when the run environment has no FUSE device."
category: tooling
date: 2026-12-16
version: "1.0.0"
user-invocable: false
tags: [tup, container, fuse, podman, build-system, reproducible-build, fallback]
---

# Containerized tup Build with a FUSE Mount

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-16 |
| **Objective** | Run a tup build inside a container so the build uses only the container toolchain, and host build state cannot enter the run. |
| **Outcome** | Operational. A fresh tree built with a container-only toolchain and exit 0. The same build rules drove the host and the container runs. |

## When to Use

- A project uses tup as its build system, and the build must run inside a container.
- The tup server does not start in the container, or it reports that it cannot mount its filesystem.
- The host workspace holds `.tup/` state, a build output directory, or a generated compile database, and the container run must not reuse that state.
- The run environment cannot provide a FUSE device, but the build must still run.
- The container image does not contain tup, and you must install tup without a host tup binary.

## Verified Workflow

### Quick Reference

```bash
# Run flags that the tup server needs in the container:
podman run --rm --device /dev/fuse --cap-add SYS_ADMIN -v <source-dir>:/src:ro <image>

# FUSE-less fallback: generate a plain build script, then run it:
tup generate build.sh
sh build.sh
```

### Suggested Approach

1. Check the FUSE path first. The tup server mounts a FUSE filesystem at
   `.tup/mnt` and runs every build command inside that mount. The container
   needs the FUSE device and the right to mount. Pass `--device /dev/fuse`
   and `--cap-add SYS_ADMIN`. `SYS_ADMIN` grants the mount right inside the
   container; state this boundary in the run documentation. If the runtime
   cannot provide the device, go to step 5.
2. Install the FUSE runtime library with the distribution package name. On
   current Debian the package is `fuse3`. The package name follows the
   shared-object name that the distribution ships, and that name changes
   between releases. Do not guess the package name from an older release.
3. Isolate the workspace. Copy the source read-only into a scratch workspace
   inside the container. Strip the build tool state before the first build:
   `.tup/`, the output directory (for example `build/`), and any generated
   compile database. Host state carries host paths and platform-specific
   object files. If it enters the run, the build can reuse host objects or
   fail on stale paths.
4. If tup is not in the image, build tup from its source tree with the
   upstream `build.sh`. This needs no existing tup. Pin the source tarball
   with a checksum.
5. If the environment has no FUSE device, run `tup generate build.sh`. The
   generated script runs the same build rules without the tup server. This
   is the documented path for FUSE-less environments, such as some CI
   runners. Record in the run documentation that the script path does not
   use the server.

If the runtime itself does not expose `/dev/fuse` (for example, a VM-backed
container runtime), check the device in the runtime environment before you
change the image. No image change can fix a missing host device.

## Failed Attempts

The rows below state the failure modes that the build design must rule out.
The receipts record successful runs after the rules were applied; see the
notes file for the evidence boundary.

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Run the tup build in a container without the FUSE device and the mount right. | The tup server mounts `.tup/mnt` through FUSE and runs every build command inside that mount. Without the device and the mount right, the server cannot start the build. | Pass `--device /dev/fuse` and `--cap-add SYS_ADMIN`, or use the `tup generate build.sh` fallback. |
| 2 | Copy the host workspace into the container as is. | The host `.tup/` state and build outputs carry host paths and platform-specific objects. The container run can reuse that state or fail on stale paths. | Copy the source read-only into a scratch workspace. Strip `.tup/`, the output directory, and the generated compile database before the first build. |
| 3 | Install the FUSE runtime library from a package name guessed at an older release. | The distribution renamed the library package. The guessed name does not exist, and the install fails. | Install the package that the current distribution ships (on current Debian, `fuse3`), and check the shared-object name that the package provides. |

## Results & Parameters

### Configuration

```bash
# Required container runtime access for the tup server:
--device /dev/fuse        # FUSE device
--cap-add SYS_ADMIN       # mount right inside the container

# Source mount: read-only. The build writes only to the scratch workspace:
-v <source-dir>:/src:ro

# State to strip from the copied workspace before the first build:
.tup/                 # tup server state; holds absolute paths
build/                # output directory; host objects, platform-specific
compile_commands.json # generated compile database; host paths
```

### Expected Output

- The tup build completes with exit 0 inside the container and produces the
  build outputs.
- The build uses only the container toolchain. Record the tool versions in
  the run receipt.
- The stripped state directories are absent from the workspace before the
  first build.
- In fallback mode, the generated `build.sh` runs the same build rules
  without the tup server.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A C++ project with a Tupfile build | Container-only build gate: no host toolchain in the build path | [notes](containerized-tup-build-fuse-mount.notes.md) |

## References

- [tup upstream project](https://github.com/gittup/tup): the FUSE server
  design and the `tup generate` fallback are documented upstream.
- [Podman containerized validation](ci-podman-containerized-validation.md):
  related pattern for running a validation gate inside a container.
- [Podman from source install](podman-from-source-install.md): related
  container-tooling topic; builds podman from a source tree.
