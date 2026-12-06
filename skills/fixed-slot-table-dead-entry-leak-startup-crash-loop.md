---
name: fixed-slot-table-dead-entry-leak-startup-crash-loop
license: BSD-3-Clause
description: "Diagnose a service that restarts itself about once a day because a fixed-size worker slot table fills with dead entries. Use when: (1) workers fail at startup with a 'table is full' error, (2) workers are killed by a hang watchdog (exit -9) and replaced, (3) worker deaths grow slowly for hours and then jump to hundreds per hour, or (4) health probes fail and the supervisor starts a handoff at a steady multi-hour cadence."
category: debugging
date: 2026-12-04
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [worker-pool, shared-memory, slot-table, stale-entry, crash-loop, hang-watchdog, health-probe, restart]
---

# Fixed Slot Table Leaks Dead Entries and Causes a Startup Crash Loop

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-04 |
| **Objective** | Find why a multi-worker service rolls over on its own, and fix the leak instead of the symptom. |
| **Outcome** | Operational. The cause was found by log and code reading. The code fix is a register-time reap. |

Several worker processes share a small table with N slots. A worker takes one slot at
startup. A worker that exits cleanly frees its slot. A worker that is killed with SIGKILL
frees nothing. If the code removes dead entries only on a later acquire, the dead entries stay.
Each kill leaks one slot. When all N slots hold dead entries, no new worker can register. Every
replacement crashes at startup, the health probe fails, and the supervisor restarts the service.
A new generation has a new table, so the leak starts again.

## When to Use

- The log has many `table is full` or `no free slot` errors from worker startup.
- A hang watchdog kills workers (`exit_code=-9`, `hung_kill`) at 1 to 5 per hour.
- Worker deaths per hour rise slowly, then jump to hundreds, and stay there.
- Probe-triggered restarts keep the same release. Only restarts that change the release are deploys.

## Verified Workflow

### Quick Reference

```text
1. Classify each restart: release changed (deploy) or release the same (probe-triggered).
2. For probe-triggered restarts, group worker deaths per hour and by cause (killed vs exited).
3. Read the first startup traceback of the crash loop. A table-full error names the leak.
4. Compare: kills before the loop begins ~= table size N. If yes, the leak explains the timing.
5. Read the register path. Fix: reap dead entries (liveness check by pid) before it reports full.
6. Separately find why the watchdog killed workers. The leak only turns a few kills into an outage.
```

### Suggested Approach

1. Count restarts that kept the release. Release-changing restarts are not the symptom.
2. Count worker deaths per hour. A slow phase of a few per hour followed by a jump shows a
   capacity limit, not a new fault.
3. Read the traceback of one startup failure. The error text names the table.
4. Read the code that registers a worker. Check three things: what it does with an entry whose
   pid is dead, where dead entries are reaped, and whether the reap needs a live worker to run.
5. Fix registration. Before it raises "full", reap entries whose pid no longer exists, then retry
   once. Add one behavior test: fill the table with dead pids, then register a new worker.
6. The fix is in the worker code, so it reaches a running service only with the next generation.
   Do not cold-restart a running lane only to load it.
7. Keep a second work item for the hang trigger. The leak fix does not remove the kills.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Blame the probe | Looked at probe deadline and threshold. | The probe was correct. Workers could not start. | Read worker startup errors before the detection. |
| Blame the handoff | Looked at the handoff steps of each restart. | Each handoff completed. The same cause started the next one. | A restart chain with one release has one upstream cause. |
| Rely on reap in acquire | Assumed dead entries are cleared in time. | Reap ran only when the gate was full and a live worker acquired. | A reap that needs a live worker fails when none can start. |

## Results & Parameters

```yaml
symptom:
  startup_error: "worker table is full"
  kill_signal: -9
  deaths_per_hour: "few, then hundreds"
  restart_cadence: "about one day, release unchanged"
check:
  kills_before_loop: "~= table size"
fix:
  where: worker register path
  action: reap dead pids, then retry once
  test: fill with dead pids, register one worker
follow_up: find the cause of the watchdog kills
```

## References

- [Dead draining generation holds the second slot](bluegreen-dead-draining-generation-blocks-handoff.md)
- [Supervisor restart trigger for a vanished worker](supervisor-restart-trigger-vanished-worker.md)
