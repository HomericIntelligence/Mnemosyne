---
name: thread-loop-deadline-reporting
license: BSD-3-Clause
description: "Preserve deadline reporting when moving an async timeout wrapper to a dedicated synchronous thread loop. Use when: (1) an asyncio.wait_for(asyncio.to_thread(...)) loop becomes a threading.Thread loop, (2) a blocking pass cannot be cancelled and an overrun must be reported after the call returns, (3) existing skip reasons, failure counts, and loop continuation must remain, or (4) documentation and tests must state the post-hoc detection limit."
category: architecture
date: 2026-12-27
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags:
  - concurrency
  - timeout
  - deadline
  - threading
  - asyncio
  - refactor
  - observability
  - behavior-test
---

# Dedicated Thread Loops Preserve Deadline Reporting

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-27 |
| **Objective** | Keep the observable timeout contract when a deadline-bounded async operation moves into a dedicated synchronous thread loop. |
| **Outcome** | Successful. The parent thread reports an overrun with the existing deadline reason, keeps the actual failure count, and continues the loop. |

## When to Use

- A periodic async loop uses `asyncio.wait_for(asyncio.to_thread(...), deadline_s)` and a refactor replaces it with a `threading.Thread` loop that calls the blocking function directly.
- The new thread becomes the production owner of the operation, so the old async timeout path is no longer reached.
- The operation must report the same skip or timeout reason, preserve its failure details, and keep running after an overrun.
- A health or status field reports the completion age of the operation, and its ownership moves from each worker process to one parent component.
- You need a behavior test for the overrun path without a real 120 s wait or a process-global clock patch.

## Verified Workflow

### Quick Reference

Measure monotonic time around the synchronous call. Convert an overrun into the same skipped report shape, preserve the actual report fields, and continue the loop.

```python
started = time.monotonic()
try:
    report = run_once()
finally:
    elapsed = time.monotonic() - started

if elapsed > deadline_s:
    # The thread cannot cancel the blocking call. Report the overrun after return.
    report = replace(
        report,
        skipped=True,
        skip_reason="deadline exceeded",
        next_cursor=None,
    )

delay = reporter.report(report, interval_s=interval_s, now=now)
```

### Suggested Approach

1. **Inventory the timeout contract before the move.** Record these items from the async path:
   - the deadline value and what work it covers;
   - the skip or timeout reason string;
   - the log text, level, and repetition bound;
   - the delay after a normal pass and after an overrun;
   - the failure count and failure-group fields;
   - the completion-age or health field that shows progress.
2. **Keep one reporter for both loops.** Put delay selection, log text, streak counting, and failure-group logging in one helper. The async path and the dedicated thread then emit the same observable result for the same report.
3. **Check whether the new path bypasses the old deadline branch.** If the async loop still exists only for an older mode, run its tests for that mode. If the new production path removes the only caller, do not treat the old branch as proof. Add the check to the path that runs now.
4. **Use `time.monotonic()` around the blocking call.** Record the start immediately before the call and compare the elapsed time after it returns. A wall clock can move backward or forward; monotonic time measures the duration.
5. **State the cancellation limit.** A synchronous thread cannot interrupt a blocked call. Detection is post-hoc: the warning appears only after the call returns. A live health or age field shows the stall during the call. If a real-time warning is required, add a separate watchdog with its own timer, not a claim that the pass loop cancelled the call.
6. **Preserve the real report on an overrun.** Use `dataclasses.replace` or a copy to add `skipped=True`, the shared reason string, and `next_cursor=None`. Keep the failure count, failure groups, and counted items so the log does not hide work that happened before the deadline.
7. **Continue after the overrun.** Return the normal interval from the reporter so one slow pass cannot start a tight retry loop. Do not stop the thread, exit the process, or mark the component unhealthy. Do not wait on a short continuation delay that was meant for budget-ended progress.
8. **Document the new owner and freshness rule.** If a parent now runs the operation for all workers, describe the completion age as a component-wide value, not a per-process value. Name the freshness limit for the aggregate record, and say what a worker reports when the record is missing or stale.
9. **Test the overrun and the control path.** Replace the blocking function with a fake that returns a report with a nonzero failure count. Give the loop a controlled monotonic sequence: one call that starts at `t` and ends after `deadline_s`, then a second call within the deadline. Set a `threading.Event` in the second call to stop the loop. Assert that:
   - the warning contains the deadline reason and the preserved failure count;
   - the loop runs the second pass after the overrun;
   - a pass within the deadline does not emit the overrun reason.
10. **Avoid a process-global clock patch.** If the test also runs an asyncio loop, do not replace `time.monotonic` on the shared standard-library module. Use a module-local clock object or a small injected namespace for the component under test. A frozen global clock can stop the event loop scheduler.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Direct call in the new thread loop | Replaced `asyncio.wait_for(asyncio.to_thread(...))` with a direct call and no elapsed check. | The only deadline check stayed in the old async loop. The new production owner never reported an overrun, while the documentation still promised the reason string. | Measure monotonic elapsed time around the call and report the overrun on the new path. |
| Empty skipped report on overrun | Replaced the returned report with a new empty skipped report. | The log lost the real failure count and failure details from the pass. | Copy the actual report and change only the skip fields and continuation cursor. |
| Stop the loop on overrun | Raised or exited after a slow pass. | One blocked storage call stopped all later maintenance and stopped reporting progress. | Report the overrun, wait the normal interval, and continue. |
| Claim real-time cancellation | Treated the post-hoc warning as proof that the call stopped at the deadline. | The synchronous call can block past the deadline and return later; the warning appears only after return. | Describe post-hoc detection and use a health age field or a separate watchdog for live visibility. |
| Patch the shared clock during an asyncio test | Patched `time.monotonic` on the shared module while an async test loop ran. | The event loop uses the same clock source. Timeouts and scheduled callbacks can stop. | Inject a component-local clock or test the thread loop without an active event loop. |
| Leave the documentation at process ownership | Kept wording that the completion age is per process after one parent took over the work. | The field now reports one component-wide value from an aggregate record, so the old wording misstates what operators read. | Update the docs with the new owner, the aggregate freshness limit, and the null or fallback case. |

## Results & Parameters

### Configuration

```yaml
deadline_reporting:
  detection: post_hoc_monotonic_elapsed
  overrun_threshold_s: 120
  overrun_report:
    skipped: true
    skip_reason: "deadline exceeded"
    next_cursor: null
    preserve_fields:
      - failure_count
      - failure_groups
      - counted_items
  after_overrun:
    delay_s: normal_interval
    continue_loop: true
  log:
    shared_reporter: true
    repeat_bound: bounded
  health_age:
    aggregate_freshness_s: 10
```

### Expected Output

- The overrun log contains the same deadline reason as the async path.
- The log keeps the failure count and failure details from the completed pass.
- The thread waits the normal interval and runs the next pass.
- A pass within the deadline emits no overrun reason.
- The status or health field names the component-wide completion age and reports null or the documented fallback when its aggregate record is absent or stale.
- The documentation states that an overrun warning is reported after the blocking call returns.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python service with periodic maintenance passes | A parent thread took over a pass that used an async timeout wrapper | Focused behavior tests passed (55), Ruff and type checks passed, and all required CI checks passed. |

## References

- [Concurrency and Process Reliability Patterns](concurrency-and-process-reliability-patterns.md) — general process, subprocess, and timeout failure patterns. This entry covers the migration from an async timeout wrapper to a dedicated thread loop.
- [Deterministic Clock vs Thread-Sleep Classification](testing-deterministic-clock-vs-thread-sleep-classification.md) — clock injection choices and the event-loop clock hazard.
