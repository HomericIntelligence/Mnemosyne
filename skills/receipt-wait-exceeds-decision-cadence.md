---
name: receipt-wait-exceeds-decision-cadence
description: "Size a client receipt wait above the coordinator's decision cadence, and treat an expired wait as unknown. Use when a client publishes a request and blocks for a receipt while a coordinator decides on a fixed pass, when a retry may publish a new request instead of replaying, or when a timed-out publish can leave an admission that holds the owner's exclusive identity."
category: architecture
date: 2026-11-30
version: "1.0.0"
user-invocable: false
tags:
  - async-request
  - receipt
  - decision-cadence
  - timeout
  - idempotency
  - orphaned-admission
  - resume
---

# Size the Receipt Wait Above the Coordinator Decision Cadence

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-30 |
| **Objective** | Stop a client with a blocking receipt wait from reporting a false failure, or leaving an orphaned admission, when the coordinator decides on a periodic pass instead of on arrival. |
| **Outcome** | Operational as a measurement rule and a resume procedure. Validated on one asynchronous capacity-admission service with live traffic. |

## When to Use

- A client publishes a request, then blocks until a receipt appears.
- The coordinator decides requests on a periodic pass, not when the request arrives.
- The client wait is a fixed constant, and the coordinator's pass interval is near it.
- The owner has one exclusive identity, such as one control job per owner, so an
  abandoned admission blocks later work.
- A retry resends the same content and you expect a fast replay.

## Verified Workflow

### Quick Reference

```text
measure   decided_at - requested_at for every publish
rule      wait >= 2 x pass interval, or resume from the decision record
expiry    unknown, not failure: read the decision record for the request id
```

### Suggested Approach

1. Measure the cadence from decision timestamps, not from log lines. Collect
   `decided_at` for several publishes and take the differences. Whole multiples of
   one interval mean the pass runs on that interval and skips cycles.
2. Compare the client's wait constant with the measured interval. A wait equal to
   the interval expires before any decision when the request lands just after a
   pass.
3. On expiry, read the decision record for that request id. It holds the outcome
   and `decided_at` even when the client has already exited. The exit code tells
   you that the wait expired, not what the coordinator decided.
4. If the decision is an admission and the client's remaining work did not run,
   do that work from the record. Do not resend: the coordinator keys the decision
   on the request id, so a resent request is a new request and waits another full
   interval. Content idempotency returns the same admission, not a fast replay.
5. If a resend already expired too, the admission is an orphan. It holds the
   owner's exclusive identity and blocks later work until the documented terminal
   operation drains it.
6. Prefer one of these two fixes: a wait of at least two intervals, or a resume
   path that reads the decision record when the wait expires. Use both when the
   protocol allows it.
7. Test both branches. Publish just before a pass boundary so the decision lands
   inside the wait, then publish just after a boundary to exercise the expiry
   path and the resume.
8. Report the two timestamps with the latency. A latency claim without
   `requested_at` and `decided_at` cannot show the cadence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| 1 | Resent the same request when the wait expired | The coordinator keys the decision on the request id, so the resend waited another full interval (186 s) and the client exited again | Treat a resend as a new request; resume from the decision record |
| 2 | Raised the client wait to 1.5 times the interval | A pass that fails internally skips a whole cycle, so latency reached 296 s and 326 s against a 110 s interval | Use at least two intervals, or a resume path |
| 3 | Read the client exit code as the outcome | The client printed a pending status and exited 0; the coordinator later decided succeeded | Read the decision record for the request id |
| 4 | Measured the cadence from pass log lines | Successful passes logged at a level the deployment did not print, so only the failed passes were visible | Use request and decision timestamps, or log the pass summary at the printed level |

## Results & Parameters

### Configuration

```text
pass interval          ~110 s (decision clusters differ by 651.7, 222.4, 438.3 s
                       = 6, 2, 4 intervals)
client receipt wait    120 s
observed latencies     121.1, 137.3, 177.9, 186.3, 187, 296.3, 326 s
decision record        request id, outcome, decided_at, admitted registration
```

### Expected Output

A healthy pair of runs: the publish just before a pass boundary gets its decision
inside the wait, and the publish just after a boundary gets the same outcome from
the resumed decision record. No second admission appears, and the owner's
exclusive identity is free after the first run or after the documented drain.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Asynchronous capacity-admission service | Production lane, live traffic | 110 s pass, 120 s client wait; every retry expired; one timed-out admission held the owner's exclusive identity until it was drained |

## References

- [Daemon request loop failure visibility](daemon-request-loop-failure-visibility.md):
  the coordinator-side pass summary and per-request containment.
- [CLI rate-limit deferral safe retry](cli-rate-limit-deferral-safe-retry.md):
  retry rules for a deferred command that is safe to repeat.