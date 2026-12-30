---
name: rlimit-nproc-live-thread-baseline
description: "Set the Linux RLIMIT_NPROC ceiling from the live per-user thread count, and fail closed when the count is unavailable. Use when a process wrapper sets RLIMIT_NPROC, a thread-spawning tool aborts with SIGABRT on a shared host, a process baseline returns zero for an unreadable or empty /proc snapshot, or a test checks only that the limit exceeds an old constant."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - rlimit
  - rlimit-nproc
  - linux
  - proc
  - threads
  - fail-closed
  - shared-host
  - sigabrt
  - baseline
---

# RLIMIT_NPROC Live Thread Baseline

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent a low RLIMIT_NPROC ceiling from blocking thread creation on a shared Linux host, and stop the wrapper when the baseline measurement is unavailable. |
| **Outcome** | Operational. The wrapper sets the ceiling to the live per-user thread count plus headroom. An unreadable or empty `/proc` snapshot stops the wrapper with a boundary error. |

## When to Use

- A Linux wrapper sets `RLIMIT_NPROC` through `setrlimit`, `prlimit`, or `ulimit -u`.
- A child tool that starts threads aborts with SIGABRT (`rc=-6`) or an error such as `Resource temporarily unavailable`.
- The host is shared, and the real user owns more threads than the fixed ceiling permits.
- The baseline reader can return zero when `/proc` is hidden, unreadable, or holds no owned task.
- A test asserts only that the new limit is larger than the old constant, or it counts process leaders and not threads.

## Verified Workflow

### Quick Reference

```python
import os


def active_thread_count() -> int:
    uid = os.getuid()
    total = 0
    for name in os.listdir("/proc"):
        if not name.isdigit():
            continue
        try:
            if os.stat(f"/proc/{name}").st_uid != uid:
                continue
            total += len(os.listdir(f"/proc/{name}/task"))
        except OSError:
            continue
    if total == 0:
        raise OSError("/proc shows no task for the current user")
    return total
```

```python
try:
    baseline = active_thread_count()
except OSError as exc:
    raise BoundaryError("process_baseline_unavailable") from exc
limit = baseline + HEADROOM
```

Useful commands:

```bash
ls "/proc/$$/task" | wc -l    # thread count for one process
ulimit -u                     # current RLIMIT_NPROC ceiling
```

### Suggested Approach

1. **Confirm the cause.** On Linux, `RLIMIT_NPROC` limits all threads of the real user, not only the processes. A fixed ceiling below the live thread count stops new threads from starting. A thread-spawning child such as a Rust async runtime can then abort with SIGABRT (`rc=-6`) or `Resource temporarily unavailable`. Compare the ceiling from `/proc/<pid>/limits` or `ulimit -u` with the live thread total.
2. **Count threads, not process leaders.** Read each numeric entry in `/proc`. Keep only processes whose `/proc/<pid>` owner matches `os.getuid()`. Add the number of entries in `/proc/<pid>/task`. Use the real user id because `RLIMIT_NPROC` applies to it.
3. **Tolerate a process that exits during the scan.** Catch `OSError` for each entry and continue. Let an `OSError` from the top-level `os.listdir("/proc")` propagate to the wrapper boundary.
4. **Fail closed on a zero count.** Raise a boundary error when the count is zero. Do not return `1`, and do not clamp with `max(count, 1)`. With the fixed headroom, a fallback value of `1` sets the ceiling back to the low value that caused the abort. Stop the wrapper, and do not start the child.
5. **Add fixed headroom to the live baseline.** Keep the measured baseline and the headroom as separate values. Pass their sum as the limit so the value stays explicit and testable.
6. **Cover the decisions with tests.**
   - Assert the wrapper passes `baseline + headroom` in the exact argument slot. Do not assert only that the value is larger than the old constant.
   - Start a group of threads and assert that the live count rises above the baseline. A count of process leaders alone cannot pass this probe.
   - Patch the directory read to raise `OSError`, and assert the boundary error.
   - Patch the directory listing to contain no owned numeric task, and assert the boundary error and the absence of a fallback limit.
7. **Run the wrapper with a harmless child.** Use a shell such as `dash` or `/bin/true` and assert that the child starts and sees the computed limit. Guard a real `/proc` probe with `skipif(sys.platform != "linux")` when the suite also runs on macOS.
8. **Inspect nested limits.** A fix to an outer wrapper does not change an inner `prlimit`, `--nproc`, or container limit. Apply the same baseline rule there, or record the nested path as separate work.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Fixed ceiling | Set `RLIMIT_NPROC` to a fixed value such as 64 in the wrapper | The shared host already held more threads for the user, so a thread-spawning child aborted with SIGABRT and `rc=-6` | Derive the ceiling from the live per-user thread count plus headroom |
| Fallback minimum | Return `max(count, 1)` when `/proc` was unreadable or empty | The ceiling became `1 + headroom`, which recreated the abort the wrapper prevents | Fail closed with a boundary error when the count is zero or `/proc` cannot be read |
| Count process leaders | Count only numeric entries in `/proc` | One multithreaded process counts as one entry, so the baseline was too low | Add the entries in `/proc/<pid>/task` for each owned process |
| Weak limit assertion | Assert only that the computed limit is larger than the old constant | A broken baseline that returned 1 still passed the assertion | Assert the exact baseline-plus-headroom value and add a real thread-spawn probe |
| Outer wrapper only | Repair only the outer process ceiling | The inner container command kept its own fixed ceiling; it can still fail if the container shares the user namespace (not observed) | Check nested limit settings and track each remaining path separately |
| Unguarded `/proc` test | Call the Linux baseline reader directly on every supported host | A macOS host has no `/proc`, so the test fails with `FileNotFoundError` | Guard Linux-only probes with `sys.platform` when the suite supports macOS |

## Results & Parameters

### Configuration

```yaml
baseline:
  source: /proc/<pid>/task for processes owned by os.getuid()
  unreadable_or_empty: raise boundary error
  zero_count: raise boundary error
limit: live_thread_baseline + fixed_headroom
```

### Expected Output

- The wrapper sets `RLIMIT_NPROC` to the measured live thread count plus headroom.
- An unreadable or empty `/proc` snapshot stops the wrapper with a boundary error, and no child starts.
- The wrapper test observes the exact computed limit, and the thread probe observes the count increase.
- A nested wrapper or container limit is checked separately and is not assumed to inherit the outer value.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared Linux automation host | Process-wrapper repair and independent review | Local wrapper tests and a live thread probe proved the baseline and both fail-closed cases. |
| Container-based automation path | Review observation | The outer wrapper was fixed. An inner fixed `--nproc` value remained and was tracked as separate work. |

## References

- [setrlimit(2) — RLIMIT_NPROC](https://man7.org/linux/man-pages/man2/setrlimit.2.html)
- [proc(5) — /proc/<pid>/task](https://man7.org/linux/man-pages/man5/proc.5.html)
- [Soft open-file limit cascades into worker eviction](service-soft-open-file-limit-cascades-into-worker-eviction.md)
