---
name: serving-scale-in-under-load
description: "Release replicas of a serving pool while it still has load, without going below its peak, flapping, or cutting requests. Use when: (1) an autoscaler removes a replica only at zero running and waiting requests, so light load keeps every replica, (2) you design or review a load-based scale-in rule, (3) you derive how many requests one replica can carry."
category: architecture
date: 2026-12-24
version: "1.0.0"
user-invocable: false
tags:
  - autoscaling
  - scale-in
  - serving
  - capacity
  - drain
---

# Serving Scale-In Under Load

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-24 |
| **Objective** | Keep only the replicas that the load needs, down to the floor, and fill each replica before you keep another one. |
| **Outcome** | The rule passed unit tests, simulation and code review. It did not run in production. |

## When to Use

- A pool keeps many replicas for a few requests because scale-in needs zero load.
- You write or review a rule that removes a replica while requests run.
- A capacity or autoscale calculation needs the request limit of one replica.

## Verified Workflow

### Quick Reference

```text
remaining = min(desired - 1, ready)
fits      = waiting == 0
            and window_peak_running <= limit * remaining
            and window_peak_cache_use projected on `remaining` stays within the target
limit     = min(router slots per replica, engine limit per replica)
release   = one replica, only after `fits` held for the full window
```

### Suggested Approach

1. **Count only ready replicas as capacity.** A queued or starting replica carries
   no request.
2. **Keep the peak of the window, not the current sample.** After each release,
   test the same peak against the smaller pool. If it does not fit, start a new
   window.
3. **Keep the peak of each resource that can bind.** A request count can fit while
   KV cache use does not. If a cache target is set and the telemetry is unknown,
   release only at zero load.
4. **Restart the window on every demand signal.** Include a signal that a ceiling
   or a pending limit turns into "hold", and a signal that is still building. Such
   a path can skip the decision function, so reset the window where the signal is
   read. If weak evidence would hold an idle pool above its floor, apply the
   restart only to windows that had load.
5. **Read the engine limit from what the launch gives the engine.** Include
   cluster and profile overrides. A later command-line flag replaces an earlier
   value. Multiply a per-rank limit by the data-parallel rank count. Use one
   reader for every consumer. If the limit or its configuration cannot be read,
   release only at zero load.
6. **Drain before stop.** Remove the route, wait until the engine shows no running
   and no queued request (with a time limit), then stop. Check every stop path and
   every replica kind. Until each path drains, do not release the load-based rule.
7. **Check the drain on a real engine.** Send a long streaming request and a long
   non-streaming request, remove their only replica from the router, and confirm
   both complete and the engine's running count reaches zero only after they end.
   Also test priority preemption: a router that lowers its admission capacity at
   once can preempt a request that still runs.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Test the current running count against one replica fewer. | Each later step used the same old window, so a pool went below the peak it had just served. | Keep the window peak and test it again after each release. |
| 2 | Use `desired - 1` as the remaining capacity. | Queued replicas counted as capacity. | Use `min(desired - 1, ready)`. |
| 3 | Reset the window in the decision function only. | A demand signal held by a cap returned before that function, and releases continued. | Reset where the signal is read, and test at the ceiling. |
| 4 | Keep the request peak and check the current cache use. | An earlier cache peak that needed almost all replicas was forgotten. | Keep a peak for each binding resource. |
| 5 | Read the engine limit from the recipe field. | The limit was set as an engine flag in a cluster override, so one replica counted as twice its size. | Read the resolved launch arguments. |

## Results & Parameters

| Parameter | Guidance |
| --------- | -------- |
| Window length | Use the existing idle window. |
| Step size | One replica for each decision. |
| Unknown load, limit or required telemetry | Release only at zero load. |
| Persisted window state | Keep the peaks beside the window start time. Check that an older reader ignores or accepts the new keys. |

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| LLM serving fleet | Autoscaler change with two rejected review rounds, then accepted | See [notes](serving-scale-in-under-load.notes.md). |
