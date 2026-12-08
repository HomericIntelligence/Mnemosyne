---
name: transient-lock-contention-wait-on-existing-budget
license: BSD-3-Clause
description: "Use when: (1) a worker treats a non-blocking exclusive file-lock miss as a permanent fault and marks the item terminal; (2) parallel workers on shared metadata contend for the same lock and items get poisoned after a few seconds; (3) you need a bounded wait for lock ownership that honours an existing timeout budget; (4) deciding whether lock contention belongs in a retry scheduler or in the wait loop you already have."
category: tooling
date: 2026-12-04
version: "1.0.0"
user-invocable: false
tags:
  - locking
  - file-lock
  - contention
  - transient-failure
  - deadline-budget
  - parallel-workers
  - poison-state
  - bounded-wait
---

# Wait for Transient Lock Contention Inside an Existing Budget

A non-blocking exclusive lock miss is a scheduling event. It is not proof that
the work is broken. Treat it as a transient failure and wait, inside a bound you
already own.

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-04 |
| **Objective** | Stop a shared-metadata lock miss from marking an item terminal, and wait for the lock inside the budget the caller already owns. |
| **Outcome** | Success: contended items wait and proceed; only an exhausted budget reaches the timeout path the caller already retries. |

## When to Use

- A worker calls an exclusive file lock with `blocking=False` and converts the
  miss directly into a permanent failure cause.
- Several workers share one metadata lock, and items are marked terminal after
  seconds of contention.
- You are about to add a retry scheduler for a lock miss.

## Decision Rule

| Observation | Action |
| --- | --- |
| Lock owned by another process, and the caller still has budget | Sleep a short interval and try again, up to the budget. |
| Lock still owned when the budget ends | Raise the timeout cause the caller already retries. |
| Lock miss, no budget left | Fail as a timeout, not as a permanent fault. |
| Lock miss caused by a real error (permission, missing directory) | Propagate the original error unchanged. |

The wait belongs in the lock acquisition site. A separate retry scheduler for
lock misses duplicates ordering and cancels semantics that the caller already
owns.

## Verified Workflow

1. Find the lock-acquisition site and every caller that maps its error to a
   terminal state.
2. Find the deadline budget the caller already threads through. Reuse it; do not
   add a new global timeout.
3. Split the budget if the caller needs two bounds:
   - a short per-subprocess budget for child commands;
   - a longer overall budget for the work item.
4. Poll in a loop:
   - try the non-blocking exclusive lock;
   - on a miss, sleep `min(poll_interval, remaining_budget)`;
   - stop when the budget reaches zero.
5. Log a wait only when it exceeds one poll interval. Log the duration and, when
   available, the holder. Silence shorter waits.
6. Map an exhausted budget to the timeout cause the caller already retries.
   Remove the permanent-fault conversion from this path.
7. Keep the permanent-fault cause for a caller that can prove the lock is gone or
   corrupt. Do not delete the cause while callers or tests still name it.
8. Write the failing test first: hold the lock, call the site, and assert the old
   code raises the permanent cause within milliseconds. Then assert the new code
   waits and succeeds once the holder releases, and that it raises the timeout
   cause when the holder never releases.

```python
# Bounded wait inside an existing budget
while True:
    try:
        with file_lock(path, blocking=False, require_exclusive=True):
            return
    except LockUnavailableError:
        remaining = deadline.lock_remaining()
        if remaining <= 0:
            raise PreparationTimeout("lock budget exhausted")
        time.sleep(min(POLL_INTERVAL, remaining))
```

```bash
# Prove the miss is transient, not persistent
python - <<'PY'
lock = hold_exclusive(<lock-path>)
try: site_under_test()          # old code: permanent cause in ~0.05 s
finally: release(lock)
site_under_test()               # new code: succeeds after release
PY
```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Treated the lock miss as a permanent fault | Converted the non-blocking miss straight to a terminal cause | With many workers the same lock is held for milliseconds; the item died in under a second although nothing was wrong | A lock miss is a scheduling event; wait inside a bound |
| Added a retry scheduler for lock misses | A second component re-queued items after a delay | It duplicated the caller's ordering and cancellation, and the second attempt raced a third worker | Keep the wait in the acquisition loop; reuse the caller's budget |
| Added a new global lock timeout | A dedicated constant only the lock path used | It ignored the operator's existing timeout flag and produced two different timeouts for one operation | Reuse the budget the caller already threads through |
| Mapped the exhausted budget to a permanent cause | Kept the terminal cause for the timeout case | The caller already retries the timeout cause; the retry never ran | Map exhaustion to the timeout cause the caller already retries |

## Results & Parameters

| Parameter | Value |
| --- | --- |
| Retry mode | Non-blocking exclusive lock in a poll loop |
| Poll interval | `min(0.1 s, remaining_budget)` |
| Wait logging | INFO only when the wait exceeds one poll interval |
| Exhaustion result | Existing timeout cause; permanent lock cause reserved for proven faults |
| New configuration | None |