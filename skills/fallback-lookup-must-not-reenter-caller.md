---
name: fallback-lookup-must-not-reenter-caller
license: BSD-3-Clause
description: "Prevent a fallback lookup from calling its own caller again, and diagnose the symptom when it happens. Use when: (1) a record that lacks a field triggers a fallback to a shared resolver, (2) the resolver can call the same function that called the fallback, (3) tests pass in a bare environment but the real install loops, (4) you write a regression test for an entry-condition-dependent bug, or (5) a directly submitted job starts, never registers, and one process uses a full CPU core while the log shows only one repeated warning."
category: debugging
date: 2026-12-02
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [recursion, fallback, resolver, regression-test, environment, fail-first, reentrancy-guard, startup-check, busy-process, diagnosis]
---

# A Fallback Must Not Re-Enter Its Caller

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Stop an unbounded recursion that only appears under the real install environment. |
| **Outcome** | Operational. A data record without a recipe triggered a fallback to shared resolution. The shared resolution called the first function again. The fix was to warn and skip. |

## When to Use

- A data record is incomplete, and the code falls back to a shared lookup.
- The shared lookup can reach the same entry point.
- The loop appears only when install identity settings exist in the environment.
- A test in a bare environment passes, so it did not reproduce the failure.
- A job starts but never registers. One process stays near 100% CPU for a long time. The log has only a flood of one identical warning. The parent batch script is alive. The engine is idle or not started. Only jobs that run the startup check directly show this (a job started by a pooling path can skip the check).

## Verified Workflow

### Quick Reference

```text
1. Draw the call path: entry -> fallback -> shared resolver -> entry?
2. If the path returns to the entry, the fallback must warn and skip. It must not resolve again.
3. Write the test so it sets the real entry conditions (the install identity settings).
4. Run the test against the old code first. It must fail (fail-first). Then fix.
```

### Diagnose a busy job

Run a process listing in an overlapping step inside the job allocation:
`ps -eo pid,etimes,pcpu,args --sort=-pcpu`. Find the long-lived process with high CPU. Read its full command line and its parent. Compare the release tree path of that process with the current release. An older tree can lack the fix, so a stuck job is not proof of a new regression. Do not wait on the silent engine log when a separate registration process is the real blocker.

### Suggested Approach

1. List the environment and record shapes that select the fallback branch.
2. In that branch, log one warning that names the record, and skip it. When the cycle crosses several modules (policy lookup, catalog lookup, environment resolution, the startup check), add a re-entrancy guard on the shared lookup with a context variable, so a nested call returns at once. Skipping the startup check is only a stopgap.
3. Build the test from the real conditions, not from a clean environment.
4. Confirm the test fails before the fix and passes after.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Test in a bare environment | Ran the unit test with no install settings. | The fallback branch was never taken. | Reproduce the entry conditions. |
| Wait on the silent engine log | Watched the engine log of a job that never registered. | The log was empty because a separate registration process was spinning. | Find the busy process first. |
| Resolve again in the fallback | Called the shared resolver for the bad record. | It re-entered the caller. | Warn and skip. |

## Results & Parameters

```yaml
fallback_branch:
  on_incomplete_record: warn_and_skip
  re_resolve: false
  cross_module_cycle: reentrancy_guard_on_shared_lookup
  skip_check: stopgap_only
test:
  environment: real_entry_conditions
  order: fail_first
```

## References

- [Registry map total lookup silent empty fallback](registry-map-total-lookup-silent-empty-fallback.md)
