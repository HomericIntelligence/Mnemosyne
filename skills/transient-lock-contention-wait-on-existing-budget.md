---
name: transient-lock-contention-wait-on-existing-budget
license: BSD-3-Clause
description: "Use when: (1) a worker treats a non-blocking exclusive file-lock miss as a permanent fault and marks the item terminal; (2) parallel workers on shared metadata contend for the same lock and items get poisoned after a few seconds; (3) you need a bounded wait for lock ownership that honours an existing timeout budget; (4) deciding whether lock contention belongs in a retry scheduler or in the wait loop you already have; or (5) logging which process held a contended lock and needing to avoid identifying the waiter after acquisition."
category: tooling
date: 2026-12-04
version: "1.1.0"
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
  - holder-identity
  - lock-owner
  - failed-acquisition
  - self-attribution
---

# Wait for Transient Lock Contention Inside an Existing Budget

A non-blocking exclusive lock miss is a scheduling event. It is not proof that
the work is broken. Treat it as a transient failure and wait, inside a bound you
already own.

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-04 |
| **Objective** | Stop a shared-metadata lock miss from marking an item terminal, wait for the lock inside the budget the caller already owns, and log the observed contender without naming the waiter. |
| **Outcome** | Success: contended items wait and proceed; only an exhausted budget reaches the timeout path the caller already retries. The holder log names an observed contender, or reports `unknown` when no identity is available. |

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
| Lock miss while another process owns the lock | Sample the holder identity during this failed attempt, before the waiter owns the lock. Retain the most recent non-unknown identity. |
| Holder lookup is unavailable or returns `unknown` | Keep the last known contender, or log `unknown` if there is no candidate. Do not sample after acquisition. |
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
5. Sample the holder during each failed acquisition while the contender holds
   the lock. Retain the most recent non-unknown identity. Do not sample after
   acquisition, because a kernel lock table then shows the waiter. An `unknown`
   sample must not erase a known contender. The
   [notes](transient-lock-contention-wait-on-existing-budget.notes.md) contain
   the privacy-safe evidence from the controlled contention check.
6. After acquisition, log a wait only when it exceeds one poll interval. Log
   the duration and the retained contender identity, or `unknown` if no
   candidate exists. Silence shorter waits.
7. Map an exhausted budget to the timeout cause the caller already retries.
   Remove the permanent-fault conversion from this path.
8. Keep the permanent-fault cause for a caller that can prove the lock is gone or
   corrupt. Do not delete the cause while callers or tests still name it.
9. Write the failing test first: hold the lock, call the site, and assert the old
   code raises the permanent cause within milliseconds. Then assert the new code
   waits and succeeds once the holder releases, and that it raises the timeout
   cause when the holder never releases. Add a real two-process test on a
   filesystem that exposes lock ownership. Assert that the wait log names the
   contender and never the waiter. Use a separate check for `unknown` on a
   filesystem without ownership records. A test that only expects the word
   `holder` can pass when the log names the waiter.

```python
# Bounded wait inside an existing budget
started = time.monotonic()
holder = None
while True:
    try:
        with file_lock(path, blocking=False, require_exclusive=True):
            break
    except LockUnavailableError:
        candidate = read_holder(path)  # Contender still owns the lock.
        if candidate and candidate != "unknown":
            holder = candidate
        remaining = deadline.lock_remaining()
        if remaining <= 0:
            raise PreparationTimeout("lock budget exhausted")
        time.sleep(min(POLL_INTERVAL, remaining))
waited_s = time.monotonic() - started
if waited_s > POLL_INTERVAL:
    log_wait(waited_s, holder or "unknown")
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
| Sampled the holder after the waiter acquired the lock | Read the kernel lock record after acquisition and logged it as the holder | The contender had released the lock; the record named the waiter | Sample during failed acquisition and retain the last known contender |
| Asserted only that the log contained `holder` | Checked the word without checking which process it named | The log passed while it attributed the wait to the waiter | Use a real child contender on a filesystem with lock ownership and assert the contender, or honest `unknown` |

## Results & Parameters

| Parameter | Value |
| --- | --- |
| Retry mode | Non-blocking exclusive lock in a poll loop |
| Poll interval | `min(0.1 s, remaining_budget)` |
| Wait logging | INFO only when the wait exceeds one poll interval |
| Holder sampling | During each failed acquisition while a contender owns the lock |
| Holder retention | Keep the most recent non-unknown sample; log `unknown` when none exists |
| Regression oracle | Real child contender on a kernel-visible lock filesystem; reject waiter identity |
| Exhaustion result | Existing timeout cause; permanent lock cause reserved for proven faults |
| New configuration | None |
