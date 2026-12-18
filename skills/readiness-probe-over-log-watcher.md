---
name: readiness-probe-over-log-watcher
description: "Wait for a slow-starting service by polling a readiness probe of the service itself, not a startup line in its log. Use when a service needs tens of minutes to load weights or compile kernels, when a log watcher never fires although the service seems healthy, when a log stops at a round byte size, or when a status counter reads zero during a wait."
category: debugging
date: 2026-12-18
version: "1.0.0"
user-invocable: false
tags: [readiness, startup-wait, log-cap, health-probe, truncated-log, scheduler]
---

# Readiness Probe Over Log Watcher

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Wait reliably for a long-starting service to become ready, with no watcher that never fires. |
| **Outcome** | Operational. A watcher for a "startup complete" log line never fired because the launcher capped the log. The service was healthy. A health probe showed it ready. |

## When to Use

- A service needs a long start (large weight load, kernel compile or warm-up) and you must wait for it.
- A watcher for a "startup complete" line has not fired, but the service can be healthy.
- A log file stops growing at a round byte size (for example 65536) and its last line is cut in the middle.
- You are about to kill or restart a service only because its log shows no ready line.
- A status counter reads zero during the wait, and you must decide whether the start failed.

## Verified Workflow

### Quick Reference

```text
Gate readiness on the service, not on its log.
  1. Probe: HTTP health endpoint, TCP accept on the service port,
     or the registration record that the service writes.
  2. Poll with a timeout. Print progress at each poll.
  3. Use the log only as a hint for progress.
  4. Before you trust a log watcher: stat the log.
     Old mtime + size equal to a power of two (65536, 1048576) = capped log.
  5. Remote node under a scheduler: run the probe inside the job's own
     allocation (an overlapping step in the same job).
```

### Suggested Approach

1. **Choose a probe of the service itself.** Use an HTTP health endpoint (ready = status 200), a TCP accept on the service port, or the registration record that the service writes when it is ready. All three keep working when the log is capped, rotated, or buffered.
2. **Bound the wait and show progress.** Poll at a fixed interval with a total timeout. Print one line for each poll (elapsed time, probe result). A silent wait looks the same as a stuck start.
3. **Treat the log as a hint.** A growing log shows progress. A log that is silent or old does not show failure.
4. **Check for a capped log before you trust a log watcher.** Read the size and the mtime. A hard stop at an exact power-of-two size, with the last line cut in the middle, shows that the launcher or the log layer capped the file. Do not wait for a line that cannot appear.
5. **Probe a remote node from inside the job.** When a scheduler runs the service on a compute node, run the check as an overlapping step in the same job allocation. Read three signals together:

   | Signal | Meaning |
   | ------ | ------- |
   | High GPU memory used, low GPU use | Weights are loaded. Warm-up has not finished. |
   | Low GPU use, process CPU active | Kernel warm-up or compile. Keep waiting. |
   | Health endpoint 200 | Ready. |

6. **Check which code path fills a counter.** A status counter (for example "live replicas launched by the supervisor") can read zero while a different subsystem serves the traffic. Before you wait on a counter, read which path fills it. Prefer the gate that the release process uses (for example the public discovery record) over a convenient counter.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Watch the log for a ready line | Tailed the service log for "startup complete" | The launcher capped the log at exactly 65536 bytes. The line never appeared while the service was healthy and serving | Probe the service. Stat the log first |
| Treat a silent wait as a failed start | Considered a restart after a long wait with no new log lines | A restart would kill a good service | Probe first. Restart only when the probe fails after the timeout |
| Wait on a supervisor counter | Waited until the "live replicas" counter was not zero | A different subsystem served the traffic, so the counter stayed zero | Read which path fills a counter. Use the release gate |

## Results & Parameters

### Configuration

```yaml
probe: health endpoint | port accept | registration record
poll_interval: fixed, a few seconds to a minute
timeout: longer than the slowest known start
progress: one printed line for each poll
log_use: progress hint only
remote_probe: overlapping step inside the job allocation
```

### Expected Output

- The wait ends when the probe succeeds, or fails at the timeout with the last probe result printed.
- A capped log is named as a capped log, not as a stuck start.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A GPU inference service under a batch scheduler | Release wait, Dec 2026 | A log-line watcher never fired because the log stopped at 64 KiB. A health probe run inside the job allocation showed the service ready. |

## References

- [Related skill: serving-engine-start-through-launcher](serving-engine-start-through-launcher.md)
- [Related skill: slurm-nested-step-gpu-overlap](slurm-nested-step-gpu-overlap.md)
