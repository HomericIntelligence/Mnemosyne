---
name: bounded-startup-log-head-and-tail
description: "Keep both the head and the tail of a long-running step's output in a size-bounded log. Use when: (1) a service startup wrapper caps a step log at a fixed byte count, (2) a long start loses its latest progress or failure after the cap fills, (3) a log stops at a round byte size with a line cut in the middle, or (4) you are about to gate readiness on a line from a bounded log."
category: debugging
date: 2026-12-22
version: "1.0.0"
user-invocable: false
tags: [startup, logging, bounded-log, head-and-tail, pipe-drain, subprocess, diagnostics, log-cap, readiness]
---

# Bounded Startup Log Must Keep Head and Tail

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Keep a long-running service step's log small without losing the latest progress or failure. |
| **Outcome** | Successful. A step log that kept only its first 65,536 bytes hid later startup progress and errors. A head-and-tail capture kept the file within the same bound and kept the latest output readable during the start. |

A hard byte cap that keeps only the first bytes of a step's output helps a
launch error that occurs at once. It fails for a service that needs minutes to
load weights, compile kernels, or initialize a cache. The cap fills early, and
everything after it disappears. A slow start then looks the same as a stopped
start, and the final failure is missing.

The cap is a property of the log collector, not a property of the service.
Fix the collector first. Do not change the service startup timeout, restart
the service, or blame the last visible stage because the tail is missing.

## When to Use

- A wrapper, daemon, or scheduler captures the output of a long-running service
  step into a log with a fixed byte limit.
- A log stops at a round byte count (for example 65,536), and its last line is
  cut in the middle while the service continues to run.
- Startup evidence can be either the first launch error or the last progress
  line, and a single cap must keep both.
- You repair or review a step-log collector or its tests.
- You must wait for a service and its log has reached the cap.

Do not use this entry to choose the readiness gate. Probe the service for
readiness; see
[readiness-probe-over-log-watcher](readiness-probe-over-log-watcher.md).
Use this entry to keep the diagnostic log useful while that probe waits.

## Verified Workflow

### Quick Reference

```text
bounded step log = head bytes + tail bytes
  head: first output, kept for a launch error
  tail: latest output, rewritten as bytes arrive
  drain: always read the stream to end of file
  write failure: keep draining; never block the child on a full pipe
  size: head + tail <= total limit at all times
  quiet step: keep the last tail; do not clear it
```

### Suggested Approach

1. **Split the cap into a head region and a tail region.** For example, divide
   a 65,536-byte limit into 32,768 head bytes and 32,768 tail bytes. Write the
   first bytes of the stream at offset 0. Keep the last bytes of the stream in
   the tail region. The total file size must stay at or below the limit.
2. **Always drain the child stream.** Use a reader thread or a reader loop
   that continues until end of file, even when the log file cannot be opened
   or a write fails. Stop reading only on end of file, or the child can block
   when the pipe buffer fills and the start will hang.
3. **Rewrite the tail after each read.** Append the new bytes to an in-memory
   tail buffer, remove the oldest bytes that exceed the tail budget, seek to
   the fixed head offset, write the full tail, and truncate the file after it.
   Use the fixed offset, not append mode, so a shorter later tail cannot leave
   stale bytes after it. If a read returns no new bytes, keep the existing tail
   in the file for a quiet step.
4. **Open the log with narrow permissions and safe flags.** Create the file
   with mode `0600` where the log can contain secrets or internal values. Use
   no-follow and close-on-exec flags where the platform provides them so the
   step cannot inherit or replace the log descriptor.
5. **Do not use the log as a readiness signal.** Continue to probe the service
   itself with a health route, a TCP accept, or a registration record. The log
   is a diagnostic record; the service probe decides when the start is done.
6. **Test the collector behavior, not only its constants.** Use behavior tests
   for: short output (no duplication or reordering), exact head and tail
   bounds, a readable mid-stream tail while the writer is still open, a write
   failure that still drains the stream, and output larger than the pipe
   capacity that completes without a deadlock. Require the file to remain
   within the total limit in each case.

Keep an unbounded log only where a separate sink or rotation bounds it. A
bounded local file is still necessary when the log stays on the host.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Head-only cap | Kept the first 65,536 bytes of each step's output to preserve launch errors. | Long starts filled the cap in their first minutes. Readiness, later weight-load progress, and the final error were dropped, and a slow start could not be told from a stalled start. | Reserve part of the bounded log for the latest output. |
| Wait for a readiness line in the capped log | Treated the startup-complete log line as the readiness gate. | The line could not appear after the cap filled. In one case the service was healthy and serving; in another the missing tail hid the real failure. | Probe the service for readiness. Use the log only as an aid for diagnosis. |
| Read the capped log as complete output | Took the end of the head-only file as the place where the process stopped. | The last line was cut at a fixed byte count while the process continued to write. | Detect a fixed-size cap when the log stops at a round size with a partial line. Keep a tail to show the latest output. |

## Results & Parameters

### Configuration

```yaml
step_log:
  total_limit_bytes: 65536
  head_bytes: 32768
  tail_bytes: 32768
  file_mode: "0600"
  write_rule: "write head once; rewrite tail at the fixed head offset and truncate after each read"
  quiet_step: "retain the last tail"
  drain_rule: "read until end of file; a file open or write failure does not stop draining"
  readiness_gate: service_health_or_registration
```

### Expected Output

- The log file stays within the configured byte limit during and after the
  step.
- The head region holds the initial launch output.
- The tail region holds the latest output and stays readable while the step is
  still running.
- A quiet step keeps its last tail.
- A write failure does not stop the stream drain or block the child process.
- Focused tests cover short output, bounds, mid-stream tail visibility, write
  failure, and output larger than the pipe capacity.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal agent infrastructure | Scheduled service step wrapper and daemon step-log capture | A 65,536-byte head-only cap hid later startup progress and failure. The head-and-tail collector passed focused tests for short output, bounds, mid-stream tail readability, write failure, and pipe capacity. See [notes](bounded-startup-log-head-and-tail.notes.md). |

## References

- [Readiness probe over log watcher](readiness-probe-over-log-watcher.md)
- [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md)
- [Automation event log retention and bounded lifecycle](automation-event-log-retention-concurrency-safe-bounded-lifecycle.md)
