---
name: tooling-opencode-v2-headless-node-local-state
license: BSD-3-Clause
description: "Run a headless OpenCode session on a compute node with isolated node-local state. Use when: (1) an automated OpenCode run must execute inside a scheduler allocation on a compute node, (2) the shared-home OpenCode service or database is damaged, slow, or reserved for other work, (3) a standalone headless run must not start or stop the shared background service, (4) the prompt is on shared storage and the report must persist there, or (5) completion must be proven for the exact scheduler step."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - opencode
  - headless
  - standalone
  - scheduler
  - compute-node
  - node-local
  - xdg
  - shared-home
  - sqlite
  - isolation
  - report
---

# Headless OpenCode on Compute-Node Local State

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-30 |
| **Objective** | Run an isolated headless OpenCode session inside a compute-node scheduler allocation without reading or mutating a shared-home service database, and prove completion from the exact scheduler step. |
| **Outcome** | Operational. Headless diagnostic sessions completed on compute nodes with node-local OpenCode data and state, while the shared prompt, launcher log, and reports stayed on shared storage. One cluster avoided a damaged shared-storage SQLite database; exact step records and report artifacts proved completion. |

A headless OpenCode run on a compute node can fail if it uses the default database or background
service under a shared network home. Use standalone mode with fresh OpenCode data and state
directories on node-local scratch. Keep the prompt input and final report on shared storage, and
monitor the exact scheduler step that runs the session.

## When to Use

- An automated OpenCode run must execute on a compute node inside a named scheduler allocation.
- The shared-home OpenCode database or service is damaged, slow, unavailable, or in use by another
  operation.
- The run must use `--standalone` and must not start, stop, or register the shared background
  service.
- The prompt comes from shared storage and the final report must persist on shared storage while
  transient state stays node-local.
- The driver runs outside the allocation and must prove that the exact step completed.

## Verified Workflow

### Quick Reference

```bash
# 1. Select node-local scratch for transient OpenCode data and state.
RUN_STATE="$(mktemp -d "${TMPDIR:-/tmp}/opencode-headless.XXXXXX")"
# Confirm RUN_STATE is on node-local storage, not shared network home.
export XDG_DATA_HOME="$RUN_STATE/data"
export XDG_STATE_HOME="$RUN_STATE/state"
mkdir -p "$XDG_DATA_HOME" "$XDG_STATE_HOME"

# 2. Run a private headless server. Keep HOME for existing config and auth.
opencode --standalone run --auto --model <provider/model> \
  --title <unique-title> "$(cat <shared-prompt-file>)"

# 3. Launch as an overlap step in the named allocation, detached when the
#    submitting harness can end before the run.
setsid srun --jobid=<allocation-job> --overlap --nodes=1 --ntasks=1 --quiet \
  bash <launcher-script> > "<shared-launcher-log>" 2>&1 &

# 4. Verify the exact step, then the report artifact.
sacct -j <allocation-job>.<step-id> -P -o JobID,State,ExitCode,Elapsed
test -s "<shared-report-file>"
```

### Suggested Approach

1. **Confirm placement and allocation.** Find the RUNNING allocation job that the owner names for
   the same user. Run the session as an overlap step in that job, not on a login node. See
   [agent-shell-inherits-scheduler-allocation](agent-shell-inherits-scheduler-allocation.md) and
   [slurm-step-lifetime-server-ownership](slurm-step-lifetime-server-ownership.md).
2. **Use node-local state paths.** Create a fresh scratch directory on the compute node and point
   `XDG_DATA_HOME` and `XDG_STATE_HOME` at subdirectories of it. Verify that the path is not on a
   shared network filesystem. Do not point OpenCode data or state at the shared-home service
   database.
3. **Use standalone mode.** Start the CLI with `--standalone`. This creates a private server for
   the run and does not start, stop, or register the shared background service. Keep `HOME`
   unchanged so existing credentials and configuration remain available. Do not use XDG variables
   alone to isolate a `serve --service` test; service configuration and registration stay under
   `HOME`, as described in
   [tooling-opencode-v2-shared-host-service-port](tooling-opencode-v2-shared-host-service-port.md).
4. **Keep only durable inputs and outputs on shared storage.** Read the prompt from a shared file.
   Write the final report, launcher log, and any evidence that must outlive the step to shared
   storage. Treat the node-local data and state directories as disposable; write the report before
   the step exits.
5. **Launch the step with a durable owner.** Use `srun --jobid=<allocation-job> --overlap
   --nodes=1 --ntasks=1` so the step runs on the allocation node. If the submitting harness can end
   or time out before the run completes, start the step detached and write its output to a log
   path you own. See
   [detached-launch-survives-harness-restart](detached-launch-survives-harness-restart.md).
6. **Record the step ID and verify that exact record.** Record the step ID from the scheduler step
   listing when the step starts, then query
   `sacct -j <allocation-job>.<step-id> -P -o JobID,State,ExitCode,Elapsed`. Success is
   `COMPLETED` with exit code `0:0` and a nonempty report artifact with the expected sections.
   Scheduler state alone is only an availability signal; verify the payload artifact as described
   in [slurm-batch-job-result-verification](slurm-batch-job-result-verification.md).
7. **Do not repair the shared database during a diagnostic run.** If the default shared-home
   database returns a storage or SQLite damage error, record that limit, use fresh node-local state
   for the headless run, and leave the shared service untouched. Use
   [tooling-opencode-v2-corrupt-db-recovery](tooling-opencode-v2-corrupt-db-recovery.md) only for a
   separately authorized recovery.
8. **Handle failure without guessing.** If the step fails, read the exact step record and the
   launcher log. If the failure names damaged shared storage, confirm that the state variables
   point to node-local scratch and start a fresh run with a new scratch directory. If the step is
   still running, keep the exact step record as the progress source; do not use a process ID as the
   completion signal.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|-----------------|---------------|----------------|
| Used the default shared-home OpenCode state on a compute node | Started a headless session with the default data directory on shared network storage | The session returned `Error: Storage is damaged` from the SQLite database | Put `XDG_DATA_HOME` and `XDG_STATE_HOME` on fresh node-local scratch; do not use the damaged shared database |
| Monitored the parent job | Polled the allocation job or used `sacct -X` to decide when the overlap step finished | The parent record hides the step state, so completion or failure was read from the wrong row | Query the exact `<allocation-job>.<step-id>` record |
| Used a process-ID watcher | Stopped or continued the run from a recorded PID | A wrong or reused PID caused a false stop signal | Use the exact scheduler step record and report artifact; do not treat a PID as the step state |
| Asked `squeue` for `%T` in step format | Tried to read step state with a format that included `%T` | `squeue` rejected `%T` for the step format | Read the exact step from `sacct` or use a supported scheduler step query |
| Tried to isolate a background service with XDG variables | Set `XDG_CONFIG_HOME` and `XDG_STATE_HOME` for a service test | The service configuration and registration stayed under `HOME` | Use standalone mode for headless runs; use an isolated `HOME` only when a service test needs it |

## Results & Parameters

### Configuration

```yaml
headless_state:
  mode: standalone
  xdg_data_home: <node-local-scratch>/data
  xdg_state_home: <node-local-scratch>/state
  home: unchanged for config and auth
  shared_paths:
    - prompt_file
    - report_file
    - launcher_log
step_verification:
  query: sacct -j <allocation-job>.<step-id> -P -o JobID,State,ExitCode,Elapsed
  success:
    - State is COMPLETED
    - ExitCode is 0:0
    - report_file exists and is nonempty
```

### Expected Output

- The headless session runs on the allocation node with a private server and node-local OpenCode
  data and state.
- The shared prompt is read, and the report and launcher log are written to shared storage.
- The exact step record shows `COMPLETED` and `0:0`.
- The report is nonempty and contains the expected sections.
- If the shared-home database is damaged, the run reports that limit and does not modify the
  shared service or database.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| Shared accelerator scheduler cluster | Headless diagnostic session run inside a compute allocation | Prompt and report on shared storage; OpenCode data and state on node-local scratch; standalone mode and exact step record verified completion. See [notes](../skills/tooling-opencode-v2-headless-node-local-state.notes.md). |
| Shared network-storage cluster | Default OpenCode state failed with a damaged SQLite database | A fresh node-local state directory let the headless session complete without touching the shared database or service. See [notes](../skills/tooling-opencode-v2-headless-node-local-state.notes.md). |

## References

- [OpenCode V2 corrupt database recovery](tooling-opencode-v2-corrupt-db-recovery.md) — authorized recovery of a damaged shared database.
- [OpenCode V2 shared-host service port](tooling-opencode-v2-shared-host-service-port.md) — service isolation and port ownership limits.
- [Scheduled job per-host state discovery](scheduled-job-per-host-state-discovery.md) — host-local application state selection.
- [Agent shell inherits scheduler allocation](agent-shell-inherits-scheduler-allocation.md) — run a step in a named allocation.
- [Slurm step-lifetime server ownership](slurm-step-lifetime-server-ownership.md) — keep a server step alive for its clients.
- [Slurm batch job result verification](slurm-batch-job-result-verification.md) — verify payload artifacts after scheduler completion.
- [Detached launch survives harness restart](detached-launch-survives-harness-restart.md) — detach long work from the submitting harness.
