---
name: node-local-mount-inputs
description: "Run a build or validation that mounts filesystem sources, for example a container-run proof. Use when a container/sandbox runner bind-mounts a source from a shared or virtiofs-backed filesystem (usually a repository worktree): stage the inputs into a node-local scratch work dir before the runner starts."
category: tooling
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags: [node-local, mounts, shared-filesystem, virtiofs, container, scratch-dir, worktree, least-privilege]
---

# Node-Local Mount Inputs for Container Runners

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep headings and table columns
below so the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Run a container/sandbox build or proof that mounts filesystem sources when the sources live on a shared or virtiofs-backed filesystem, so the runner starts cleanly and reads only the staged inputs. |
| **Outcome** | Operational. A runner that was killed by a mount error starts from node-local inputs. |

## When to Use

- A build, validation, or proof runner bind-mounts a file or directory into a container or sandbox (enroot, podman, bubblewrap, or an OCI-style helper) and the source path lives under a shared or virtiofs-backed filesystem.
- The runner's host checkout is a linked worktree or a shared-drive checkout and the runner cannot read it through its own mount path.
- The work directory, evidence file, or harness script is written into a path the runner mounts, and the mount fails with a filesystem- or mount-type error instead of a clean refusal.
- A runner needs a small writable state area while the host checkout stays read-only.

## Verified Workflow

### Quick Reference

```bash
# Stage, do not mount:
mkdir -p <work-dir>/probe        # node-local scratch work dir
cp <harness-or-script> <work-dir>/probe/
# The runner sees only <work-dir> as writable; mount nothing from the host checkout.
```

### Suggested Approach

1. Identify the runner's mount points and check whether any source path is under the shared or virtiofs-backed filesystem (a repository worktree, a shared deployment root, a model cache on a network drive).
2. Create a node-local scratch work dir. The work dir holds the copied harness/script, the runner's scratch state (runtime, temp, data), and any evidence file the harness writes.
3. Copy the harness and the record/inputs into the work dir. Never pass the host checkout itself as a bind-mount source. Never mount the shared filesystem's own subtree into the runner.
4. Start the runner with small writable bind-mounts only: the work dir and, when required, the one record or input file the harness reads, copied or mounted from a node-local path.
5. Verify the failure is gone before relying on a result: the runner must start and reach the proof stage, and the evidence file must exist with the expected contents. If it fails at mount time, do not debug the mount itself — copy the inputs again and retry once.

### Decision Rules

- The runner must not import host code. Copy the minimal harness (or a generated runner script) into the work dir, not the whole checkout.
- Keep writable state in the work dir. The host checkout stays read-only or untouched.
- The mount failure is a staging failure, not a build failure. Do not weaken the harness, raise a timeout, or suppress the mount error to make the run finish.
- The shared path must never be the source of a mount. If the evidence or harness must live on the shared filesystem, copy it after the run or store it in the record, not in the mount.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Mount the repo worktree directly (`-m <worktree>:/opt/...`) | The mount is attempted and the runner exits without a useful diagnostic | A bind-mount of a shared/virtiofs path fails at the mount syscall (for example `No such device`); the runner looks like it is failing for reasons that are not the build's | Stage a node-local copy; do not mount the shared checkout |
| Pass the shared path as read-only (`-m <path>:/...:ro`) | This mount spec is rejected before the start | Some runners reject `:ro` suffixes (for example a newer OCI-style mount parser); the target is not created and the mount fails with `No such file or directory` | Drop the mode suffix; the runner's own rootfs + the work dir mount is enough |
| Debug the mount error as a runner defect | More runner-configured flags were tried | The shared filesystem cannot be mounted by the runner — the correct fix is staging, not flags | Stage inputs node-local; do not keep tuning mounts |

## Results & Parameters

### Configuration

- Work dir: `<node-local>/<proof-or-build>/` — node-local scratch state, never shared filesystem.
- Copied inputs: the harness script (or a generated runner script), and the one record/input the harness reads. Both copied into the work dir.
- Writable mount: only `<work-dir>` at the container's writable root path. No other host path is writable inside the runner.
- Runner flags: no `:ro` suffix on mount specs; harness copied inside the work dir before the runner starts.

### Expected Output

- The runner starts and reaches the proof/validation stage.
- A result file is written by the harness into the work dir and copied or checked on the host.
- The host checkout is unchanged: no mount source, no writes, no state.
- The work dir holds staging, state, and the result; it is disposable or recorded as evidence.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An isolated worktree on a shared drive | Container-run proof wrapper invoked from a repository worktree | First attempt failed at the mount with a shared-filesystem error; the copied-into-work-dir fix then reached the five proof cases cleanly. [Notes](node-local-mount-inputs.notes.md) |

## References

- [Machine-Local Container-Artifact Validation Lane](machine-local-container-artifact-validation-lane.md) — least-privilege mount policy for a containerized validation lane.
- [Containerized tup Build with a FUSE Mount](containerized-tup-build-fuse-mount.md) — containerized build whose runtime cannot provide a mount device.
