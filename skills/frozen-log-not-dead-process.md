---
name: frozen-log-not-dead-process
description: "Distinguish a dead service from a broken log pipeline when the captured log of a running service stops growing. Use when a long-running service's log freezes mid-operation, when you consider restarting a service because its log went silent, or when missing logs would destroy incident evidence."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [log-capture, frozen-log, liveness, log-relay, broken-pipe, observability]
---

# Frozen Log Is Not a Dead Process

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Decide whether a frozen service log means a dead process or a broken log pipeline, before you restart anything or declare an outage. |
| **Outcome** | Operational. A production service log froze mid-operation while the service kept serving for days. Rising application counters proved the service alive. The log relay was the defect, not the service. |

## When to Use

- A long-running service's captured log stopped growing, and the service might still be alive.
- You consider a restart, a kill, or an outage declaration because "the log went silent".
- A supervisor or daemon captures a child process through a relay chain (process pipe, scheduler step daemon, scheduler client, drain thread, log file), and the file stopped updating.
- You must decide whether missing logs are evidence of a crash or evidence of a broken capture path.
- An incident postmortem would depend on this service's logs.

## Verified Workflow

### Quick Reference

```text
A frozen log is not a dead process.
  1. Prove liveness from the service, not from the log:
     a. Application counters that only real work can raise
        (completed requests, tokens generated, queue drain, fresh heartbeats).
        Take two samples seconds apart.
     b. A health endpoint or a port accept is a second, weaker signal.
  2. Stat the log before you diagnose the process: mtime, exact size, last line.
     - Exact power-of-two size and a cut last line: a capped log.
       See readiness-probe-over-log-watcher.
     - Normal size, complete last line, frozen mtime, live service:
       a broken log pipeline.
  3. If the service is alive and the log is frozen, the capture chain is the
     defect. Do not restart the service to fix logging. Report or fix the relay.
  4. If traffic cannot raise the counters, use an internal liveness signal
     (scheduler step state, process fds, watchdog) before you conclude.
```

### Suggested Approach

1. **Prove liveness with rising counters.** A health endpoint can answer from a process that listens but is stuck. Counters that only active work raises (completed requests, generated tokens, drained queue items) are stronger evidence. Two samples seconds apart show the direction.
2. **Characterize the frozen log first.** Record the mtime, the exact byte size, and whether the last line is complete. A hard stop at an exact power-of-two size with a cut final line shows a cap by the launcher or log layer; that is a different failure. A frozen mtime at a normal size with a complete final line, plus a live service, shows the capture path broke while the process kept running.
3. **Trace the relay chain to find the silent link.** A captured log usually crosses hops: the process writes a pipe; a scheduler step daemon reads and relays; a scheduler client carries it to the supervisor; a drain thread writes the file. Any hop can stop forwarding while staying alive. The process's own writes then fail silently: runtimes commonly ignore SIGPIPE, and logging frameworks swallow write errors, so the process keeps working with no log and no error.
4. **Do not restart a healthy service to fix logging.** A restart drops live work and destroys the evidence that shows which link broke. Preserve the state first: process fds and pipe inodes, thread list, last log lines. Then fix or report the relay.
5. **Make the next loss detectable.** If you own the capture code, add the inverse check: a running step whose capture went quiet, or whose drain task exited, must be reported instead of silently ignored. A design note that "a full pipe never stops the step" protects the service; it does not protect observability.
6. **Compare sibling captures on the same host.** If other logs on the node keep growing, the fault is per-step (one drain thread or relay), not host-wide. This narrows the search.

If a step is unavailable (for example, you cannot enter the job's allocation), continue with the signals you can read: log stat, service health endpoint, and scheduler state. Request access only when the missing signal changes the verdict.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read the frozen log as a crash signal | Considered restarting the service after its log stopped mid-operation | The service was alive and serving; a restart would have dropped live traffic and destroyed the evidence of the broken link | Prove liveness with rising counters before any restart |
| Search the log tail for an error | Looked for a crash line at the end of the frozen log | The last line was a normal complete line; the failure left no trace because the write path was already dead | A missing error is evidence of a broken capture path, not of health |
| Trust "a full pipe never stops the step" | Assumed the capture design made log loss impossible | The design guarantees the service never blocks on a full pipe; it does not detect a dead reader | Add the inverse check: report capture loss for running steps |

## Results & Parameters

### Configuration

```yaml
liveness:
  primary: application counters, two samples seconds apart
  secondary: health endpoint or port accept
log_forensics:
  stat: mtime, exact size, last line completeness
  capped_log_sign: exact power-of-two size, cut final line
  relay_break_sign: normal size, complete final line, frozen mtime, live service
fault_domain: compare sibling captured logs on the same host
```

### Expected Output

- One verdict: dead process, capped log, or broken log pipeline.
- For a broken pipeline: the relay hop that stopped forwarding, named or bounded, and the loss reported instead of silent.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A GPU inference replica under a batch scheduler | Production investigation, Dec 2026 | A long-running replica's step log froze mid-operation at a normal, non-power-of-two size with a complete final line. The engine kept serving for 5+ days: health endpoint 200, rising token counters, and the same stdout pipe inode since launch. The defect was the log relay. The service was never restarted. See [notes.md](../skills/frozen-log-not-dead-process.notes.md). |

## References

- [Related skill: readiness-probe-over-log-watcher](readiness-probe-over-log-watcher.md) — startup waits and capped logs.