---
name: runtime-group-rebind-after-reinit
description: "Re-bind cached runtime groups after a teardown-and-rebuild transition. Use when a process is rebuilt at runtime (snapshot restore, distributed-state reinit, epoch rebuild) and components cached process groups or handles at launch still point at the destroyed runtime, so the first post-rebuild collective raises."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - runtime-reinit
  - cached-references
  - process-groups
  - restore
  - teardown-rebuild
  - distributed
  - post-resume
  - scheduler
  - stale-handle
---

# Re-bind Cached Runtime Groups After a Teardown-and-Rebuild

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent post-rebuild collectives from crashing on pre-rebuild cached group references. |
| **Outcome** | Fixed at the patch-stack apply and unit-test boundary. A multi-rank serving runtime re-bound every cached group from the fresh runtime after a rebuilt distributed state; the stale-reference crash signature that killed the post-restore collectives is addressed by the rebind call. The vendor-side unit tests and the live end-to-end restore proof remain separate boundaries. |

## When to Use

Apply this skill when:

- A process is torn down and rebuilt at runtime (snapshot restore, distributed-state reinit, epoch-scoped rebuild, cache replacement), and
- Components cache runtime handles at launch rather than reading them per use (scheduler fields, cache layers, controllers, async workers), and
- The post-rebuild path performs collectives or shared-memory accesses that the rebuild invalidated, and
- A first post-rebuild collective or call raises an obscure error such as `Process group ... is not initialized`.

Do not use it for one-shot launch paths where no rebuild happens. The failure mode is a stale reference, not a bad allocation.

## Verified Workflow

### Quick Reference

```text
after the rebuild publishes fresh runtime state:
  fresh = read the fresh runtime (the new runtime provider / the fresh handles)
  re-assign every cached group on the owner   # scheduler fields and their cpu arms
  re-assign the cache layer's group references # duck-typed, attrs that exist
  re-assign the cache controller's group references
  then: first post-rebuild collective
```

### Suggested Approach

1. Enumerate every reference cached at launch. Group the list by owner: the top-level runtime owner (the scheduler), the storage/cache layer, and the controller. A cached reference is not the same as a handle passed per call.
2. Place the rebind after the new runtime is published and before the first post-rebuild collective. In the restore path, that is the rebind point in the same phase that re-binds the control group, not the teardown path, not the final sync.
3. Re-fetch values from the fresh runtime provider. Do not re-create handles by hand, and do not cache the rebuilt handles at launch time for later reuse.
4. Duck-type the cache-layer assignment. A cache that does not hold groups must not break the rebind. Assign only the attrs the cache actually holds, and guard the missing attributes.
5. Rebind the cpu arms together with the device arms. A `cpu_group` of the device group is a reference to the destroyed runtime exactly as a device group is.
6. Test the order, not only the outcome. A fake owner records the call sequence; the first collective must observe the fresh groups. Cover the full replacement, not only the control group.

A failed rebind leaves the stale reference in place. Do not treat a successful control-group rebind as sufficient evidence that the runtime is ready; the sibling references are still stale.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Re-bind only the control group | The resume path re-bound only the control-group owner that drives the coordinated collective. | The first post-resume cache-layer collective raised `Process group ... is not initialized in the world group map`, and both cache-layer schedulers crashed before any inference ran. | Every cached runtime reference must be re-bound, not only the one the rebuild path already touches. |
| Trust launch-time handles | No rebind was added; engine ran until the first post-rebuild collective. | Identical crash signature in the first collective. | A teardown/rebuild invalidates every cached handle. Do not infer validity from the launch-time scope. |

## Results & Parameters

### Configuration

```yaml
rebind:
  trigger: "after the fresh runtime is published and before the first post-rebuild collective"
  source: "the fresh runtime provider (the new handles, not the pre-teardown handles)"
  targets:
    - scheduler-level arms: tensor, attention-tp, attention-cp, pipeline, world, data-parallel, and their cpu arms
    - cache layer: storage-coupled cache containers and their controllers
  duck_typing: "assign only the attrs the cache actually holds; guard the missing ones"
  ordering: "control-rebind -> group-rebind -> first collective"
```

### Expected Output

- Every cached runtime reference is re-fetched and assigned.
- The first post-rebuild collective addresses the rebuilt fresh groups.
- No post-resume crash on the stale reference.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A multi-rank GPU serving runtime | A cross-node restore with a teardown/rebuild in the middle | Full-stack patch-apply check, py_compile, and the engine-side unit lane passed (345 passed, 3 skipped); vendor-side tests deferred to the in-image CI lane. |

## References

- [supervised-restart-stale-worker-state-guard](./supervised-restart-stale-worker-state-guard.md) — filesystem artifacts surviving a supervised restart; this lesson covers the equivalent stale-handle pattern for runtime groups.
- [plan-identity-rebind-before-review](./plan-identity-rebind-before-review.md) — re-binding a plan identity to the live tracker; the same shape for tracker state rather than runtime state.
