---
name: retry-driver-manifest-reload
description: Reload or restart a long-lived retry driver after you change its work manifest. Use when a retry loop reads its work list once at startup and an operator removes or corrects work while the loop is running. Prevents stale submissions, wasted retry attempts, and a supervisor that stops early.
category: tooling
date: 2026-11-29
version: "1.0.0"
user-invocable: false
tags:
  - retry
  - manifest
  - cache
  - stale-work
  - automation
---

# Reload a Retry Driver's Work Manifest After an Edit

## Overview

| Date | Objective | Outcome |
| --- | --- | --- |
| 2026-11-29 | Stop a retry loop from acting on an obsolete work list. | A corrected manifest takes effect on the next attempt. |

## When to Use

Use this skill when all of these conditions are true:

- A long-lived driver reads a work manifest at startup.
- An operator edits the manifest while the driver is running.
- The driver keeps submitting work that the edit removed or changed.
- The driver has a retry limit, or its completion blocks later work.

Do not use this skill for a driver that reloads the manifest before every attempt.

## Verified Workflow

### Quick Reference

After you edit the manifest, restart the driver. Do not assume that the running process sees the file change.

### Suggested Approach

1. Find where the driver loads the manifest. Check whether it loads the file once or on every attempt.
2. If it caches the list, stop the supervisor first. Then stop the driver.
3. Do not cancel work that is already running. Let it finish, or record its state.
4. Restart the driver with the corrected manifest.
5. Read the first submission after the restart. Confirm that it contains only the corrected work.
6. If the driver fails again, keep the completed results and resubmit only the missing work.
7. Add a regression test. Change the manifest between two attempts. Assert that the second attempt reads the new list.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Edit the manifest in place | The operator corrected the bad work and waited. | The driver held the old list in memory. It retried removed work until it reached its attempt limit. | A file edit does not change an in-memory list. |
| Restart only the wrapper | The operator restarted the process that starts the driver. | The existing driver still held the cached list. | Stop the driver process, not only its parent. |
| Increase the retry limit | The operator allowed more attempts. | The driver repeated work that was already removed. | More retries do not fix a stale work list. |

## Results & Parameters

### Configuration

- Driver retry limit: 12 attempts in the observed case.
- Manifest load point: startup only.
- Correct recovery: stop the supervisor and driver, then restart from the corrected manifest.

### Expected Output

- The first submission after recovery lists the corrected work only.
- No removed work is submitted again.
- The driver does not exhaust its retry limit on obsolete items.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Benchmark data campaign | Multi-cell sweep with a retry driver | A corrected manifest did not affect the running driver. Restarting the driver cleared the stale list and the remaining work completed. |

## References

- `automation-stale-plan-recheck-replans`
- `generated-artifacts-stale-after-input-change-pinned-regeneration`
- `batch-retry-errors-checkpoint-reset`