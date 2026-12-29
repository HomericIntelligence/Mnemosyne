---
name: serving-scale-in-under-load
description: "Release replicas of a serving pool while it still has load, without going below its peak, flapping, or cutting requests. Use when: (1) an autoscaler removes a replica only at zero running and waiting requests, so light load keeps every replica, (2) you design or review a load-based scale-in rule, (3) you derive how many requests one replica can carry, (4) you size an autoscaled pool from a moving average and a target utilization band, (5) latency rises while few requests wait, or (6) more than one code path stops replicas and each one drains."
category: architecture
date: 2026-12-29
version: "1.2.0"
user-invocable: false
tags:
  - autoscaling
  - scale-in
  - serving
  - capacity
  - moving-average
  - drain
---

# Serving Scale-In Under Load

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep only the replicas that the load needs, down to the floor, and fill each replica before you keep another one. |
| **Outcome** | The moving-average and waiting-aware rule passed unit tests, simulation and code review. It later ran in production, where the desired count did not come down over several days; which release gate held is not proven. An earlier rule that added a replica only after a queue wait let latency rise several-fold. The multi-path drain rules come from code review. |

## When to Use

- A pool keeps many replicas for a few requests because scale-in needs zero load.
- You write or review a rule that removes a replica while requests run.
- A capacity or autoscale calculation needs the request limit of one replica.
- Latency per output token rises while few requests wait and no replica is added.
- Scale-in, take-back, restart and cleanup paths can each stop a replica.

## Verified Workflow

### Quick Reference

```text
load(t)   = running(t) + waiting(t)
average   = time-weighted average of `load` over utilization_window_s (default 300 s)
need      = ceil(average * 100 / (target_percent * limit))   # target_percent = 70
remaining = min(desired - 1, ready)
phase     = max(load, window_peak_load)
fits      = phase == 0
            or (phase * 100 <= target_percent * limit * remaining
                and projected KV availability on `remaining` >= target)
projected_kv = window_peak_kv + waiting * current_kv / running
limit     = min(router slots per replica, engine limit per replica)
release   = one replica, only after `fits` held for the full idle window
```

### Suggested Approach

1. **Count only ready replicas as capacity.** A queued or starting replica carries
   no request.
2. **Size from a moving average of running plus waiting load.** Use a configurable
   window (default 300 s, bounded to 60–3600 s) and target at most 70% of the
   per-replica request limit. This keeps replicas in a 50–70% capacity band
   instead of keeping the peak load or flapping on one sample. Count waiting
   requests in the window and keep the window peak as well.
   **The request limit is a hard cap, not a latency-safe load.** An engine that
   batches accepts requests up to the limit. They do not wait, but each token
   takes longer. A queue-wait signal then fires late or not at all, and a
   percentage of a very high limit can still be too high. When latency matters,
   take the per-replica load target from per-output-token latency measured
   against requests in flight. The target trades latency against output per
   accelerator, so the owner of the service selects it.
3. **Keep the peak of each resource that can bind.** A request count can fit while
   KV cache use does not. Project current waiting requests with the current
   average KV use per running request. If a cache target is set and the telemetry
   is unknown, release only at zero load.
4. **Keep the idle window separate from the load window.** A waiting request that
   still fits on one fewer replica does not restart the idle window. A planner
   `up` signal or a non-fitting peak restarts an idle window that has load. A
   30 s wait adds a replica only when the current or averaged load needs more
   than the serving replicas. If weak evidence would hold an idle pool above its
   floor, apply the restart only to windows that had load.
5. **Do not erase timers on one unknown sample.** An unknown sample changes no
   timer and no count. Skip intervals longer than 60 s in the moving average; if
   less than 50% of the window is covered, hold the last need and release
   nothing. Restart the utilization and release windows only after a longer gap
   (for example 300 s) or a new load signal. If almost every sample is unknown,
   fix the telemetry producer instead of waiting for a clean window.
6. **Read the engine limit from what the launch gives the engine.** Include
   cluster and profile overrides. A later command-line flag replaces an earlier
   value. Multiply a per-rank limit by the data-parallel rank count. Use one
   reader for every consumer. If the limit or its configuration cannot be read,
   release only at zero load.
7. **Drain before stop.** Remove the route, wait until the engine shows no running
   and no queued request (with a time limit), then stop. Check every stop path and
   every replica kind. Until each path drains, do not release the load-based rule.
   With more than one stop path:
   - Share one removal count in each control pass. A path subtracts what the
     other paths already removed.
   - Count only the replicas that stay against a floor or a minimum. A replica
     that drains is not capacity.
   - Do not accept an idle reading from the pass that removed the route. A
     request sent just before the removal can be absent from engine metrics.
     Take the first idle reading in a later pass.
   - Test the paths together in one pass, not only one at a time.
8. **Check the drain on a real engine.** Send a long streaming request and a long
   non-streaming request, remove their only replica from the router, and confirm
   both complete and the engine's running count reaches zero only after they end.
   Also test priority preemption: a router that lowers its admission capacity at
   once can preempt a request that still runs.
9. **Preserve rollback behavior in state keys.** Reusing an old key for a wider
   definition (for example `window_peak_running` now holds running plus waiting)
   lets an older reader reset an idle window on its first pass. Before a rollback,
   set a manual replica count on each pool that must keep its size.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Test the current running count against one replica fewer. | Each later step used the same old window, so a pool went below the peak it had just served. | Keep the window peak and test it again after each release. |
| 2 | Use `desired - 1` as the remaining capacity. | Queued replicas counted as capacity. | Use `min(desired - 1, ready)`. |
| 3 | Reset the window in the decision function only. | A demand signal held by a cap returned before that function, and releases continued. | Reset where the signal is read, and test at the ceiling. |
| 4 | Keep the request peak and check the current cache use. | An earlier cache peak that needed almost all replicas was forgotten. | Keep a peak for each binding resource. |
| 5 | Read the engine limit from the recipe field. | The limit was set as an engine flag in a cluster override, so one replica counted as twice its size. | Read the resolved launch arguments. |
| 6 | Require `waiting == 0` and test only the peak running count. | Light waiting load under the target band kept every replica. A missed wait then had no effect on release. | Include waiting in the load and in the projected KV fit; a wait under the target adds nothing and does not restart the idle window. |
| 7 | Reset the release window whenever a telemetry sample is unknown. | With a saturated or noisy telemetry path, every sample was unknown, so the 3600 s release window never completed while scale-up still ran. | Unknown changes no timer; only a long gap restarts the window. Repair the telemetry producer if samples stay unknown. |
| 8 | Add a replica only after a queue wait, with the engine request limit as the capacity of one replica. | Per-output-token latency rose several-fold at about half to three quarters of the limit. Adds came late, one at a time. | Set a load target below the limit from latency data, or accept the latency as a recorded choice. |
| 9 | Add a drain to each stop path and test each path alone. | Found in review: two correct paths could remove every route of a pool in one pass, and a floor check counted replicas that were leaving. | Share the removal count, exclude leaving replicas and test the combination. |
| 10 | Remove the route and read the engine as idle in the same pass. | Found in review: a request on its way can be invisible, so the replica could stop at once. | Take the first idle reading in a later pass. |
| 11 | Give the new rule the credit for the drop in held accelerators. | A restart in the same period had cancelled most of the held capacity. | Compare periods with no restart or manual change, or state the confound. |
| 12 | Put several release gates in series (no waiting request, no replica still starting, time since the ready count rose, time since the last retried request, a fit window for a cache target) and log no held release. | In production the desired count only rose: many up steps and no down step. Which gate held is not proven: no hold was logged, and the planner log is written on another schedule than the passes that decide. | Keep the release conditions few. In each deciding pass, log the input that it read and the gate that holds. Test that the desired count falls under light continuous load. |

## Results & Parameters

| Parameter | Guidance |
| --------- | -------- |
| Load window | Configurable moving-average window, default 300 s, bounded to 60–3600 s. |
| Target band | Keep replicas at or below 70% of the per-replica request limit; a 50–70% band is the steady goal. |
| Idle window | Default 3600 s; keep it separate from the moving-average window. |
| Load definition | Running plus waiting requests; project waiting KV use with the current average KV use per running request. |
| Step size | One replica for each decision. |
| Check after rollout | Compare per-output-token and end-to-end latency for the same hours before and after, together with output per accelerator-hour and queue waits. |
| Unknown load, limit or required telemetry | Release only at zero load. Unknown samples change no timer; skip intervals over 60 s and hold the last need below 50% coverage. |
| Persisted window state | Keep the peaks beside the window start time. Check that an older reader ignores or accepts the new keys. Before rollback, set a manual replica count on pools that must keep their size. |

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| LLM serving fleet | Autoscaler change with two rejected review rounds, then accepted | See [notes](serving-scale-in-under-load.notes.md). |
| LLM serving fleet | Add-on-wait rule, one production night, read-only measurement | One observation with confounds. See the notes. |
