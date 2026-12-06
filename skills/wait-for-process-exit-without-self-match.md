---
name: wait-for-process-exit-without-self-match
license: BSD-3-Clause
description: "Wait for a background process to end without a wait loop that matches its own command line. Use when: (1) a background shell runs `until ! pgrep -f <pattern>; do sleep ...; done` and never ends, (2) a monitor or wait task stays alive after the work it waited for has finished, (3) a goal or status check keeps reporting background work after the work ended, or (4) you must choose how to wait for a process that you did not start."
category: tooling
date: 2026-11-28
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - pgrep
  - wait-loop
  - background-task
  - self-match
  - process-exit
  - shell
---

# Wait for Process Exit Without Self-Match

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-28 |
| **Objective** | End a background wait when the awaited process ends, and not before or never. |
| **Outcome** | Successful. The stuck wait was stopped. The replacement waits on a process ID or on an artifact, and it ends. |
| **Verification** | verified-local in a shell tool that runs each command as a background task. |

## When to Use

- A wait loop tests for a process with `pgrep -f <pattern>` (or `pkill -f`, `ps | grep <pattern>`), and the pattern text is also inside the loop's own command line.
- A background wait task is still "running" long after the work it waited for ended. The loop matches itself, so the test is always true.
- A status or goal check reports "background work still running" for a task that only waits.
- You must wait for a process that another tool or session started, and you do not have its process ID.

Do not use this entry for these intents:

- Stop a supervisor safely with `pkill -f`, or restart an interrupted automation loop: see `interrupted-automation-loop-relaunch-salvage`.
- Decide whether a worktree process is live: see `git-worktree-parallel-execution-lifecycle`.

## Verified Workflow

### Quick Reference

```bash
# BAD: the loop's own command line contains the pattern, so pgrep always finds the loop.
until ! pgrep -f "git worktree remove" >/dev/null; do sleep 3; done

# GOOD 1: wait on a process ID that you own (a child of this shell).
wait "$pid"

# GOOD 2: wait on a PID that you read once, not on a pattern.
while kill -0 "$pid" 2>/dev/null; do sleep 3; done

# GOOD 3: poll the artifact the work writes (a done marker, a result file, a job state).
until [ -s "$out/result.json" ]; do sleep 3; done

# GOOD 4: if you need a pattern, make the pattern not match its own text.
until ! pgrep -f "[g]it worktree remove" >/dev/null; do sleep 3; done   # excludes this loop
```

### Suggested Approach

1. Prefer the process ID. Start the work with `&` and keep `$!`, then `wait` on it. Use `kill -0 <pid>` when the process is not a child.
2. If the work writes a result, wait on the result. A marker file, a job state from the scheduler, or a status record is stronger than a process test, because it also shows that the work succeeded.
3. If you must match by name, use `pgrep -x <name>` for an exact name, or the bracket form `[x]yz` so the pattern text does not match the loop. Test it first, in its own tool call: run the matcher once while no work runs, and it must find nothing. A plain copy of the pattern in any parent shell's command line, such as an earlier line of the same script, makes the matcher find that shell.
4. Bound every wait. Add a timeout (`timeout 600 bash -c '...'` or a loop counter) so a wrong test ends in minutes and not never.
5. If a wait task is stuck, stop that task. Do not start a second copy. Check the real state of the awaited work by its output, then continue.
6. Read a "still running" report from a goal or status check as a wait-task report. Check that the wait task is not the cause before you look for work that is still running.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Pattern wait | `until ! pgrep -f "<cmd text>"; do sleep 3; done` in a background shell, to wait for a cleanup command. | The loop's command line contains `<cmd text>`, so `pgrep -f` matched the loop. The wait never ended, and the status check kept reporting running work. | A `-f` pattern in the waiter's own text matches the waiter. |
| Sleep in the foreground | `sleep 45` then check, to avoid a background wait. | The shell tool blocks long sleeps and asks for a wait on a condition. | Wait on a condition in a background task, with a bound. |
| Second wait copy | Start another wait while the first seemed slow. | Two loops matched each other. | Stop the first task, then start one corrected wait. |
| Bracket form in a mixed script | Put the bracket form in the same tool call as an earlier test that held the plain pattern text. | The outer shell's command line held the plain text from the earlier line, so `pgrep -f` matched the outer shell and the loop hung. | The pattern must not appear in plain form anywhere in a parent shell's command line. Run the check in its own call, or use a PID or an artifact. |

## Results & Parameters

### Configuration

```text
Order of preference: wait "$pid"  >  kill -0 "$pid"  >  poll a result artifact  >  pgrep -x name  >  pgrep -f "[x]pattern"
Always: add a timeout.
```

### Expected Output

- The wait ends within one poll interval after the awaited process ends.
- A control run of the matcher, with no work running, finds nothing.
- No background wait task remains after the work ends.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Agent session in a shell tool with background tasks | A wait loop on `pgrep -f "<cleanup command text>"` for a worktree cleanup that had already finished. | The loop kept the goal check "deferred" until it was stopped by hand. |

## References

- [Interrupted automation-loop relaunch](interrupted-automation-loop-relaunch-salvage.md): the same self-match on `pkill -f` when you stop a supervisor.
- [Worktree parallel execution lifecycle](git-worktree-parallel-execution-lifecycle.md): process-liveness checks for worktree owners.
