---
name: slurm-multi-stage-workspace-lifecycle
description: "Keep a temporary workspace visible to each stage of a multi-node scheduler job and remove it after the run. Use when: (1) a CLI creates one workspace for build, probe, or publish stages that run as separate scheduler jobs on different nodes, (2) the workspace is placed under a local temporary directory that compute nodes cannot read, (3) a persistent workspace under a shared administrative or deployment root accumulates disk use, (4) cleanup on success or failure must keep useful diagnostics, or (5) a temporary workspace path can point inside the protected administrative root or published store."
category: tooling
date: 2026-12-25
version: "1.0.0"
user-invocable: false
tags:
  - slurm
  - workspace
  - temporary-directory
  - shared-filesystem
  - cleanup
  - stage-jobs
  - diagnostics
  - administrative-root
  - artifact-publish
---

# Slurm Multi-Stage Workspace Lifecycle

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-25 |
| **Objective** | Keep a driver-owned temporary workspace readable by every scheduler stage, outside durable deployment roots, and remove it after the run. |
| **Outcome** | Operational pattern: use a shared temporary location for cross-node handoff, keep stage-only scratch in node-local temporary space, clean the workspace in a `finally` path, and preserve a bounded log tail before removal. |
| **Verification** | verified-local: focused local tests and static path review; no live multi-node scheduler run was performed. |

## When to Use

- A CLI creates one workspace for stages that run as separate scheduler jobs on different nodes.
- The workspace holds stage inputs, outputs, receipts, logs, or a repository clone that more than one node must read.
- The workspace is under a local temporary directory, so compute nodes cannot see its paths.
- A persistent workspace under a shared administrative or deployment root grows from caches, logs, clones, and staged artifacts.
- Cleanup must run on success and failure without losing the cause of a failed stage.
- A temporary path setting can place the workspace inside the administrative root or the published artifact store.

## Verified Workflow

### Quick Reference

```text
driver workspace  -> filesystem shared with every stage node, outside durable roots -> remove in finally
stage scratch     -> node-local temporary directory inside that stage job -> remove in that job
forbidden roots   -> administrative root, deployment root, public root, published store
failure output    -> bounded recent log tail from the failing stage, then remove workspace
```

```python
workspace = mkdtemp(prefix="job-stage-", dir=shared_parent_outside_durable_roots)
try:
    run_stages(workspace)
except StageError as error:
    diagnostics = bounded_tail(workspace / "logs", stage=error.stage)
    error.add_note(diagnostics)
    raise
finally:
    remove_tree(workspace)
```

### Suggested Approach

1. **Separate the two workspace classes.** A driver-owned workspace carries data between stage jobs and the driver. It must be on a filesystem that every stage node can read and write. Stage-only scratch, such as caches, container state, and inner build trees, belongs in the node-local temporary directory of that stage job and is removed when the job exits.

2. **Keep the workspace outside durable roots.** Put the driver workspace on a deployment-declared shared filesystem or a transient handoff directory on the operator's shared user filesystem. Refuse paths under the administrative root, deployment root, public root, and published artifact store. Apply the same guard to a default temporary path when the local temporary setting points inside a protected root.

3. **Do not treat the submit host local temporary directory as shared.** A path under `/tmp` on the driver host is node-local. A stage job on another node fails at its first path access, and later probe or publish stages cannot read the staged artifact. Confirm visibility from a real execution node or use a declared shared mount. Equal device numbers on the driver host are not proof of cross-node visibility; see [Slurm shared-storage artifact relocation](slurm-shared-storage-artifact-relocation.md).

4. **Remove the workspace on every exit path.** Put cleanup in a `finally` block so success, typed failure, unexpected exception, and interruption run it. Remove read-only files and directories through a chmod repair path, remove empty temporary parents, and report a cleanup failure. If the artifact is already published when cleanup fails, name the published artifact in the error so the operator does not repeat a successful publication.

5. **Read diagnostics before removal.** A deleted workspace cannot supply failure evidence. Read a bounded tail from each log without loading a multi-gigabyte file into memory. Prefer the failing stage log, sort other logs by recency, and cap the total text. Append the tail to the typed error, or add a note for an unexpected exception, before cleanup. Do not let a small late-sorting log push the failing stage tail out of the result.

6. **Make cleanup the default and retention explicit.** Default removal deletes stage receipts and prevents resume; a retry rebuilds from the start. Keep a separate explicit retained-workspace path for verified-stage-receipt tests or operator diagnostics. Do not make a shared persistent workspace under a durable root the default.

7. **Test cleanup paths as well as placement.** Unit tests with stubbed stage submission prove the temporary root placement, admin-root refusal, success cleanup, failure cleanup, and bounded diagnostics. Stubs run on one host and cannot prove cross-node visibility. Add a review or live check of path visibility on execution nodes when stage jobs run on other nodes.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Persistent workspace under a shared administrative root | Kept repository clones, caches, logs, stage receipts, and staged images in a plan-keyed directory beside the published store. | The workspace grew with old plans and left large shared-storage residue after builds completed. | Keep temporary workspaces outside durable administrative and deployment roots, and remove them after the run. |
| Submit-host local temporary directory for multi-node stages | Replaced the shared workspace with a directory from the driver host temporary directory while stage jobs still ran on other nodes. | Compute nodes cannot read the driver host `/tmp` path; the base, probe, or publish stage fails before it produces a result, while same-host stubs pass. | Use a filesystem shared with every stage node for the driver workspace, or keep node-local scratch inside each stage job. |
| Cleanup before collecting logs | Removed the workspace first and reported only the original stage error. | The log path in the error was already gone, so the operator could not inspect the failing stage cause. | Collect a bounded log tail before cleanup and include it in the error or exception note. |
| Unbounded log read and last-log-wins truncation | Read entire log files, joined them in filename order, and kept only the final characters. | A large log caused excessive allocation during failure handling, and a late-sorting small log could push the failing stage tail out. | Read only a bounded tail per file, prioritize the failing stage and recent logs, and cap the combined diagnostic text. |
| Device-number equality as shared-visibility proof | Treated equal `st_dev` values on the driver host as proof that another node sees the temporary directory. | Mount views and device numbers can differ across nodes, and a distributed filesystem can translate metadata between clients. | Use a declared shared mount or probe visibility from an execution node; treat device numbers as hints only. |
| Default temporary path under the administrative root | Allowed the temporary root setting to point under the administrative root without a guard. | A crash or kill can leave scratch inside the protected root even when normal cleanup works. | Guard both explicit and default workspace paths against the administrative root and published store. |

## Results & Parameters

### Configuration

```yaml
workspace:
  owner: driver
  parent: shared_filesystem_or_transient_user_handoff
  forbidden_roots:
    - administrative_root
    - deployment_root
    - public_root
    - published_store
  stage_scratch: node_local_temp_inside_stage_job
cleanup:
  on_success: remove
  on_failure: remove_after_bounded_diagnostics
  default_cleanup: true
  retained_workspace: explicit_only
diagnostics:
  source: stage_logs
  priority: failing_stage_then_recent
  max_lines_per_log: 40
  max_total_chars: 8000
```

### Expected Output

- Every stage job reads and writes the driver workspace only on storage shared with its node.
- Stage-only scratch stays in node-local temporary storage and is removed by the stage job.
- The temporary workspace is absent after success and after failure; no workspace remains under the administrative root or published store.
- A failure message includes the bounded recent log lines for the failing stage and states whether cleanup succeeded.
- A cleanup failure after publication names the published artifact.
- A retry rebuilds from the start after default cleanup, unless an explicit retained workspace is used.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Generalized multi-stage pipeline | Local focused tests with stubbed scheduler jobs and static path review | Temp-root placement, admin-root refusal, success and failure cleanup, and bounded log diagnostics passed locally. Live cross-node visibility was not run. See [notes](slurm-multi-stage-workspace-lifecycle.notes.md). |

## References

- [Slurm shared-storage artifact relocation](slurm-shared-storage-artifact-relocation.md)
- [Slurm queued srun timeout false failure](slurm-queued-srun-timeout-false-failure.md)
- [Job-scoped staging root collision](job-scoped-staging-root-collision.md)
- [Shared-storage cleanup candidate triage](shared-storage-cleanup-candidate-triage.md)
- [Coordinator-owned terminal review lanes](coordinator-owned-terminal-review-lanes.md)
