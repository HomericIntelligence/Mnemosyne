---
name: bluegreen-dead-draining-generation-blocks-handoff
license: BSD-3-Clause
description: "Diagnose a blue/green restart that stays deferred because the previous generation is still draining with dead workers. Use when: (1) a restart request is deferred while a second generation slot is occupied, (2) a draining generation shows idle connections and no bytes moving, (3) workers of the draining generation respawn in a loop, or (4) the drain bound only logs and never escalates."
category: debugging
date: 2026-12-02
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [blue-green, drain, handoff, deferred-restart, gateway, diagnosis]
---

# Dead Draining Generation Holds the Second Slot

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Free the second generation slot so a deferred hot swap can run, without touching the active generation. |
| **Outcome** | Operational. A draining generation with dead workers held the slot. The hot swap started after only that draining runtime was retired. |

A front with two generation slots defers a restart while the previous generation drains.
The drain bound is a deadline that only logs. Nothing escalates at the deadline. If the draining
workers are dead, the drain never finishes and the swap stays blocked.

## When to Use

- A restart request is deferred and the log names a draining previous generation.
- The deadline in the log is already past, and nothing happened.
- The draining generation has a full accept backlog, idle connections, and no byte movement.
- Workers of the draining generation exit and respawn again and again.

## Verified Workflow

### Quick Reference

```text
1. Prove the drain is dead (all must hold):
   - per-connection bytes: zero movement over 30 s; queue and age fields do not change
   - worker liveness: respawn loop or no live worker
   - deadline < now, compared in the SAME clock units (monotonic, not wall clock)
2. Prove the active generation is untouched: it serves, and its ids differ from the draining ones.
3. Retire only the draining runtime, by the recorded pid.
   Before the signal, check its command line and its generation id against the record.
4. Signal once. Never send the same deferred operation twice.
5. Never cancel the job. Then wait for the deferred restart to run.
```

### Suggested Approach

1. Read the state record for both slots. Note each generation id and each recorded pid.
2. Read the connection table of the draining runtime. A drain moves bytes or closes connections. Zero movement over a full interval is dead.
3. Compare the deadline with the current time in the unit that the record uses. A monotonic deadline is not comparable with a wall-clock time.
4. Do not trust process age. A process that is old is not necessarily draining for long; use the drain start time from the record.
5. Retire the draining runtime by pid only after the command line and generation id match. Then check that the slot is free and that the deferred restart starts.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Wait for the drain bound | Waited for the logged deadline. | The deadline only logs. No escalation follows. | A past deadline is evidence, not an action. |
| Use process age as drain age | Judged the drain by how long the process ran. | The process started before the drain began. | Use the drain start in the record. |
| Send the restart again | Repeated the deferred request. | The same operation then ran twice. | Signal a deferred operation once. |
| Cancel the job | Considered a job cancel to clear the slot. | It ends the active generation too. | Retire only the dead runtime. |

## Results & Parameters

```yaml
dead_drain_proof:
  bytes_moved_30s: 0
  workers: respawn_loop_or_none
  deadline_vs_now: same_clock_units
retire:
  target: draining_runtime_only
  select_by: recorded_pid_checked_against_cmdline_and_generation_id
  repeat_signal: false
  cancel_job: false
```

## References

- [Blue/green reload with live workers](bluegreen-reload-candidate-worker-replay.md)
- [Rolling restart: prove the replacement before drain](rolling-restart-prove-replacement-before-drain.md)
