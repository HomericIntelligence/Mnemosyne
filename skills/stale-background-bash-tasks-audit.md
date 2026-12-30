---
name: stale-background-bash-tasks-audit
license: BSD-3-Clause
description: "Diagnose stale background tasks, unbounded polling, or a poll loop that reports a failed probe as pending. Use when a background task did not finish, a wait loop has no deadline, or a loop timeout did not come from a valid state observation."
category: tooling
date: 2026-05-25
version: "1.2.0"
user-invocable: false
verification: verified-local
tags:
  - bash
  - run_in_background
  - background-task
  - stale-task
  - timeout
  - polling-loop
  - probe-validation
  - probe-failure
  - false-pending
  - parse-failure
  - tmpdir-cleanup
  - task-audit
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/stale-background-bash-tasks-audit.history"
history-cleanup-date: "2026-09-20"
---

# Stale Background Bash Tasks: Audit and Prevention

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-05-25 |
| **Objective** | Detect, stop, and prevent stale `Bash run_in_background: true` tasks whose shell command hung on a vanished dependency, an unbounded polling loop, or a poll loop that reported a failed probe as pending |
| **Outcome** | Successful — root cause identified; audit, prevention, and probe-validation workflow confirmed |
| **Verification** | verified-local |

## When to Use

- A parent agent realizes it dispatched a background bash task hours ago and never heard back.
- The user reports "X is still running" from their UI panel, with a Runtime far exceeding what the task should need.
- Writing a polling loop that needs to wait on an external condition (PR merge, file appearance, build completion).
- Writing or debugging a polling loop that waits on an external condition through a probe command, such as a CI status query that prints a parsed state token.
- A polling loop ended at its deadline and reported the condition as pending, but its output has no valid state token.
- Writing a repro harness that depends on transient `/tmp` directories or stub binaries.

This skill is about **shell commands dispatched via `Bash run_in_background: true`**. For the DIFFERENT case of silent API-connection failures inside background AGENT dispatches, see [[agent-background-task-failure-recovery]].

## Verified Workflow

### Quick Reference

```bash
# PREVENTION 1: Always wrap one-shot repro/diagnostic bash in `timeout`
timeout 60 bash -c "..."

# PREVENTION 2: Polling loops MUST have a deadline + forced-failure clause
deadline=$(( $(date +%s) + 3600 ))   # 1 hour max
while [ "$(date +%s)" -lt "$deadline" ]; do
  if <success-condition>; then break; fi
  sleep 60
done
if ! <success-condition>; then
  echo "FATAL: deadline expired without success" >&2
  exit 1
fi

# PREVENTION 3: Validate the probe one time before the loop.
# The probe reads the external state and prints exactly one known token.
if ! sample=$(<probe-command>); then
  echo "FATAL: probe command failed" >&2
  exit 1
fi
case "$sample" in
  pending|success|failure) ;;
  *) echo "FATAL: unrecognized probe token: '$sample'" >&2; exit 1 ;;
esac

# PREVENTION 4: Inside the loop, keep probe failure apart from the pending state.
deadline=$(( $(date +%s) + 3600 ))
state=""
while [ "$(date +%s)" -lt "$deadline" ]; do
  if ! state=$(<probe-command>); then
    echo "FATAL: probe command failed" >&2
    exit 1
  fi
  case "$state" in
    success) break ;;
    pending) sleep 60 ;;
    *) echo "FATAL: unrecognized probe token: '$state'" >&2; exit 1 ;;
  esac
done
if [ "$state" != "success" ]; then
  echo "FATAL: deadline expired before success (last token: ${state:-none})" >&2
  exit 1
fi

# DETECTION: Inspect mtimes of background-task output files for stale entries
ls -lat /tmp/claude-*/-home-*/$SESSION_ID/tasks/b*.output 2>/dev/null | head -20

# REMEDIATION: Stop a confirmed-stale task
# (use TaskStop with the task-id reported by the user's UI)
```

### Detailed Steps

1. **After every major task transition** (epic closed, swarm completed, user changed direction), audit live background bash tasks. The parent agent cannot natively enumerate them, but `.output` symlink mtimes provide a hint:
   ```bash
   ls -lat /tmp/claude-*/-home-*/$SESSION_ID/tasks/b*.output 2>/dev/null | head -20
   ```
   Old mtimes on tasks that were never followed up are candidates. False positives possible (completed tasks also have old mtimes); the user's UI panel is the authoritative source.

2. **When the user reports a stale task**, identify it from the host state and command text.
   Inspect progress and ownership before cancelling. If the owned task is hung, use the host
   cancellation mechanism and preserve useful output; if it is still progressing, choose a
   bounded continuation consistent with the user's request.

3. **For repro harnesses specifically**: prefer foreground invocation with explicit `timeout`:
   ```bash
   timeout 60 bash -c "<heredoc>"
   ```
   The `timeout` guarantees terminal state regardless of inner-command behavior. Do **NOT** use `run_in_background: true` for repro work that depends on `/tmp` directories or stub binaries — the OS may clean those mid-run, leaving any `wait` call hung indefinitely.

4. **For polling loops**: always combine an explicit deadline AND a condition AND a forced-failure clause (see Quick Reference). Never write `until <cond>; do sleep N; done` without a deadline — if `<cond>` never becomes true (PR closed without merge, build cancelled, etc.), the loop runs forever.

5. **Validate the probe before the loop, and keep probe failure separate from the pending state.** The probe is the command that reads the external state and prints the token that the loop branches on.
   - Run the exact probe command one time before the loop. It must exit 0 and print exactly one known token. Do not start the loop with a probe that you did not run.
   - Give a probe error its own branch in the loop. A non-zero exit, an empty output, a parse error, or an unknown token means "the probe failed". Stop with a diagnostic. Do not sleep and retry as if the condition were pending.
   - On deadline expiry, report "condition still pending" only after at least one valid observation. If no probe run succeeded, report "probe failed" or "state unobserved".
   - Do not put a complex parser in an inline `python -c '...'` program inside a quoted heredoc. One escaped quote can break the parser on each iteration. Put the parser in a standalone script file, or use the query tool's native filter option. Test the exact command one time before the loop.
   - A timeout line that has no state token is not evidence about the external condition. Query the condition directly before you act on that report.

6. **When a task notification arrives with `summary: completed` but `result: No output available`**: the task may have finished cleanly with output to a redirected file, or may have crashed silently. Distinguish by reading the `.output` file directly with `tail`:
   ```bash
   tail -20 /tmp/claude-*/-home-*/$SESSION_ID/tasks/$TASK_ID.output
   ```
   Do **not** read the symlink target (the JSONL transcript) — it overflows context.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| `Bash run_in_background: true` for a one-shot repro with `/tmp` dir dependency | Wrote stub binaries into `/tmp/repro-XXXX/bin/` and dispatched a backgrounded harness that `wait`ed on a child subshell calling those stubs | OS cleaned `/tmp` mid-run; stubs disappeared; the inner `wait` hung; task stayed "running" for 2h 15m with zero output | One-shot repros must run foreground with an explicit `timeout` prefix — never `run_in_background` when the command depends on transient tmpdirs |
| `until <condition>; do sleep 60; done` with no deadline | Polled for an external state change (PR merge, file appearance) in a loop with no timeout | When the awaited condition never became true (e.g., the PR was closed without merge), the loop ran indefinitely with no terminal state | Every polling loop MUST have a deadline AND a forced-failure clause that `exit 1`s after the deadline expires |
| Forgetting which background tasks were still alive | Parent agent moved on to other diagnostics ~3 hours earlier; never re-checked the background task it had dispatched | Background bash tasks have no built-in completion timeout; one accidentally-stuck task ran for hours and burned compute | Audit live background tasks at every major session transition; the user's UI is the only authoritative list |
| Reading the `.output` symlink's TARGET file directly | Used `cat` on the JSONL transcript pointed to by the symlink | Overflows context — the JSONL is the full subagent transcript | Use `ls -la` for mtime only, or `tail -20` on the `.output` path; never `cat` the target JSONL |
| Poll loop with an unvalidated inline parser | A background poll script ran a CI status query piped to an inline `python -c '...'` parser inside a single-quoted heredoc. An escaped quote made the parser fail with a syntax error at each iteration. The loop treated the empty output as the pending state. | The loop slept for its full 90-minute deadline and printed a timeout that said the condition was still pending. The loop never observed the state. A direct query then showed the condition still queued. | Run the exact probe command one time before the loop. Give probe failure its own branch, and never report a condition as pending without one valid observation. |

## Results & Parameters

**Concrete incident (2026-05-25 ProjectHephaestus session):**

- **Task-id**: `b7v9j872p`
- **Command**: a heredoc that wrote stub binaries into `/tmp/repro-XXXX/bin/hephaestus-plan-issues`, sourced `/tmp/repro.env`, spawned `process_repo fake_repo 1 &`, then called `wait "${ACTIVE_PIDS[0]}"`.
- **Runtime before detection**: 2h 15m 41s.
- **Detection path**: user noticed the running task in their UI panel and reported it (parent agent had no native enumeration).
- **UI panel signature**:
  ```
  Status:   running
  Runtime:  2h 15m 41s
  Command:  source /tmp/repro.env
            # More realistic planner stub: spawns a child...
  Output:   No output available
  ```
- **Root cause**: either (a) `/tmp/repro-XXXX` was cleaned by the OS during normal cleanup, removing the stub binaries the `wait`ed child needed, or (b) the subshell's `process_repo` invoked the now-deleted stub and hung on its own subshell. No terminal condition would have ever fired.
- **Remediation**: `TaskStop` on `b7v9j872p`; audit pass for other stale tasks via `.output` mtimes.

**Prevention parameters:**

| Knob | Recommended value |
| ---- | ----------------- |
| Foreground `timeout` prefix for one-shot diagnostics | `timeout 60` (raise as needed but always set one) |
| Polling-loop deadline | `$(date +%s) + 3600` (1 hour) unless the task genuinely needs longer |
| Polling-loop sleep interval | `60` seconds (balance between responsiveness and noise) |
| Probe pre-check | Run the exact probe command one time; require exit 0 and one known token |
| Probe failure branch | Stop with a diagnostic; do not sleep or retry as the pending state |
| Timeout message | "Condition pending" only after one valid observation; otherwise "probe failed" or "state unobserved" |
| Audit cadence | After every major task transition (epic closed, swarm done, user pivot) |

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| ProjectHephaestus | Background bash repro harness `b7v9j872p` ran 2h 15m 41s before user UI report; `wait` hung after `/tmp/repro-XXXX` cleanup removed stub binaries | Session 2026-05-25 |
| A CI workflow review session | Background poll for a queued CI gate | The inline parser failed with a syntax error on each iteration. The loop reported a 90-minute timeout as still pending; a direct query showed the run still queued. See [notes](../skills/stale-background-bash-tasks-audit.notes.md). |

## See Also

- [[agent-background-task-failure-recovery]] — sibling skill for the DIFFERENT case of silent API errors in background AGENT dispatches. That skill covers `Task` / sub-agent failures (status: completed + result: API Error). THIS skill covers `Bash run_in_background: true` shell commands that hang on vanished dependencies or unbounded polling. The two failure modes look superficially similar (parent agent loses track of a background unit of work) but require completely different remediation: foreground re-dispatch for agents, vs `timeout`/deadline patterns for shells.
- [[swarm-agent-status-misread-as-premature-exit]] — related inverse failure mode: parent re-dispatches an agent that's still running. Both this skill and that one arise from poor parent-agent observability of child task state.
- [[parse-failure-attribution-across-pipeline-layers]] — related rule for a pipeline that returns an empty default for both an absent value and a parse failure, so neither cause is identifiable.
