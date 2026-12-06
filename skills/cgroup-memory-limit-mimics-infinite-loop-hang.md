---
name: cgroup-memory-limit-mimics-infinite-loop-hang
license: BSD-3-Clause
description: "Diagnose a process that runs inside an explicit memory-limited container or scheduler step (a Slurm job step, a cgroup-limited container, a resource-capped CI job), produces no output for many minutes, and looks like an infinite loop or a deadlock in the application's own logic. Use when: (1) the command has no apparent bug and worked before outside a memory-limited step, (2) the process never exits, is never OOM-killed, and never gets swapped, (3) the command's own startup cost (importing a large dependency graph, loading many modules, building in-memory structures) is heavy relative to the step's memory limit, or (4) you are about to read application source for a retry loop or a blocking call before checking the process's OS-level state."
category: debugging
date: 2026-11-29
version: "1.0.0"
user-invocable: false
tags:
  - cgroup
  - memory-limit
  - slurm
  - scheduler-step
  - hang
  - infinite-loop
  - page-cache
  - reclaim
  - thrashing
  - proc-status
  - cpu-time
  - diagnosis
---

# Cgroup Memory Limit Mimics an Infinite-Loop Hang

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-29 |
| **Objective** | Tell a true application hang (a retry loop, a lock wait, a blocking call) apart from a process that only looks stuck because its own memory-limited container or scheduler step is too tight for its startup cost. |
| **Outcome** | Successful. Diagnosis needs only `/proc` inspection and a bisected re-run; the fix is to size the step's memory limit for the heaviest realistic startup cost. |

## When to Use

- A command runs inside an explicit memory-limited container or scheduler step
  (for example a Slurm job step with a small `--mem` value, a cgroup-limited
  container, or a resource-capped CI job) and produces no output for many
  minutes.
- The same command, or an equivalent one, is known to be correct and has no
  retry loop, lock wait, or blocking call that would explain an indefinite
  stall.
- The process is never OOM-killed and never swapped; it simply never finishes
  and never prints anything.
- The command's own startup cost varies with what it loads: importing a large
  dependency or plugin graph, loading many modules, or building sizeable
  in-memory structures before doing any of its real work.
- Before reading application source for a suspected infinite loop or
  deadlock, when the process is inside a resource-capped step.

## Verified Workflow

### Quick Reference

```bash
# 1. Sample the process state a few times over several seconds.
for i in 1 2 3 4 5; do
  grep '^State:' /proc/<pid>/status
  sleep 1
done
# "R (running)" every time -> busy, not blocked on I/O or a lock.
# "D" or "S" -> a real wait; look elsewhere (I/O, a lock, a network call).

# 2. Confirm it is genuinely busy, not sleeping in a long retry interval.
awk '{print $14, $15}' /proc/<pid>/stat   # utime, stime (clock ticks)
sleep 5
awk '{print $14, $15}' /proc/<pid>/stat
# stime (and utime) climbing by close to one full core's worth of ticks
# over that wall-clock interval confirms real CPU work, not a sleep loop.

# 3. Re-run the same command with only the memory limit raised.
# Same code, same arguments, nothing else changed.
# Completes in seconds instead of minutes -> the limit was the cause.
```

### Suggested Approach

Every visible symptom of this failure mode points toward "the code is stuck":
no output, a stall of minutes rather than a quick failure, and nothing
externally observable happening. The natural first reaction is to read the
source for a retry loop, a lock wait, or a blocking call with no timeout.
Check the process's own OS-level state first, before spending time on that
source read, whenever the process runs inside an explicit memory limit.

The underlying mechanism: a tight memory limit on the container or step does
not fail the process outright and does not make it merely a little slower.
Instead, the kernel evicts cold pages from the limited cgroup's page cache to
make room, the process immediately needs those same pages again (for example
to continue importing its own module graph), and the evict-then-refault cycle
repeats continuously. This consumes very heavy CPU time while making zero
forward progress, which looks exactly like an infinite loop or a deadlock in
the application's own logic rather than a resource problem.

Diagnosis, in order of effort:

1. Read `/proc/<pid>/status` and look at the `State:` field repeatedly over a
   few seconds. A busy `R (running)` state the whole time is the signature
   this entry covers: the process is actively consuming CPU, not blocked on
   I/O or a lock. A `D` or `S` state points elsewhere (a real I/O wait, a
   lock, a network call) and this entry does not apply.
2. Read `/proc/<pid>/stat` fields 14 and 15 (`utime`, `stime`) at two points a
   few seconds apart. Kernel time (`stime`) accumulating at a rate close to
   one full CPU core's worth of wall-clock time confirms the process is
   genuinely busy, not merely waiting in a `sleep`-based retry loop with a
   long interval.
3. Bisect which specific step is slow. Re-run the smallest reproducible piece
   of the command directly (for example, only the import of the one module
   graph it needs) under a generous, explicit memory limit, with per-step
   timing. Then run the same bisected piece under the original, tight limit.
   A step that is fast under a generous limit and pathologically slow under
   the original tight one confirms memory pressure as the cause, not a logic
   bug in that step.
4. As independent confirmation, re-run the exact same command with only the
   memory limit raised (same code, same arguments, nothing else changed). If
   it now completes in seconds instead of minutes, the limit was the cause.

Fix: size the command's container or step memory limit for what it actually
needs, not a minimal or omitted value. For a command whose own startup cost
varies a lot by what it imports or loads (a CLI with a very large
dependency or plugin graph, compared with a single small script), size the
limit for the heaviest realistic case, not the lightest one typically
exercised in development.

Do not treat omitting the memory limit entirely as automatically safer. In a
multi-tenant scheduler, an unspecified memory request can make step creation
fail outright when sibling steps already hold most of the allocation's
memory, trading a slow pathological run for an immediate refusal. Both
outcomes are symptoms of the same missing-sizing root cause, not unrelated
bugs, and both need the same fix: an explicit, adequately sized limit.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Read the application's own source for a retry loop, a lock, or a blocking call with no timeout, based solely on "it never returns and prints nothing". | Found no such loop, because the cause was outside the application entirely: a kernel page-cache reclaim-and-refault cycle driven by the step's own memory limit. | Check the process's own OS-level state (`/proc/<pid>/status`, `/proc/<pid>/stat`) before reading application source for a suspected hang. |
| Attempt 2 | Attach a process profiler or debugger to get a stack trace. | The tooling was unavailable in the environment: denied by policy, or blocked by restricted `ptrace` permissions for a process that was not a direct parent. | Fall back to the `/proc` state-and-CPU-time check first; it needs no special tooling or elevated privilege. |
| Attempt 3 | Treat "it took this long before, so it is just slow" as a sufficient explanation, without checking CPU state. | This conflates two different causes: slow-but-progressing and busy-but-stuck. They need opposite responses (patience versus resource sizing), so guessing from past duration alone gives the wrong fix. | Confirm which case applies with the `/proc` state and CPU-time check before deciding whether to wait or to resize the limit. |

## Results & Parameters

### Configuration

```yaml
# Illustrative only; size for the heaviest realistic startup cost, not the
# lightest observed in development.
scheduler_step:
  memory_limit: generous_explicit_value   # e.g. several hundred MB to a few GB,
                                           # sized to the command's worst-case
                                           # import/load footprint
  memory_limit_unset: not_automatically_safer  # can cause outright step-creation
                                                # failure under sibling pressure
```

### Expected Output

- `/proc/<pid>/status` shows `State: R (running)` continuously while the
  command appears stalled.
- `/proc/<pid>/stat` kernel time (`stime`) climbs by an amount close to one
  full CPU core's worth of wall-clock elapsed time between two samples.
- A bisected re-run of the slow step under a generous memory limit completes
  in a few seconds, versus tens of minutes under the original tight limit.
- The full command, unchanged except for a raised memory limit, completes in
  seconds instead of minutes.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Operational incident | A typed CLI subcommand with a large internal module and dependency graph, invoked as a memory-constrained scheduler step with a small explicit memory value. It ran for tens of minutes producing no output, first misread as an infinite loop in the subcommand's own logic. `/proc/<pid>/status` showed `R (running)` continuously with kernel time (`stime`) accumulating near one full core. A direct bisection of the import graph under a generous memory limit completed in a few seconds per step, and the exact same command succeeded in seconds once the scheduler step's memory limit was raised. | Generalized; no product, command, or path names retained. |

## References

- [slurm-memcg-oom-kills-cross-filesystem-copy.md](slurm-memcg-oom-kills-cross-filesystem-copy.md) — same general resource class, a scheduler memory-cgroup limit, but the opposite failure shape: an outright kill (exit 137), not a process that stays alive and thrashes.
- [debugging-wsl-host-hang-oom-forensic-diagnosis.md](debugging-wsl-host-hang-oom-forensic-diagnosis.md) — a different scale: the whole host hangs from unconstrained overcommit, not one process under its own explicit memory limit.
