---
name: bluegreen-reload-candidate-worker-replay
license: BSD-3-Clause
description: "Reload a front-end gateway by blue/green handoff while workers are live, and read the real rejection reason. Use when: (1) an in-place gateway restart times out or reports a release mismatch, (2) the front-end log says the candidate worker readiness timed out and the active generation remains serving, (3) you must load a front-end change without a cold restart, (4) a dashboard shows no entries for the new generation, (5) a source fix did not take effect after a reload because a long-running process still holds the old module in memory, or (6) a restart wait expires just before the new generation activates, or a resume starts another swap instead of completing the first."
category: debugging
date: 2026-10-29
version: "1.3.0"
user-invocable: false
verification: verified-local
tags: [blue-green, gateway-reload, candidate-readiness, worker-registration, handoff, dashboard-lag, restart-timeout, resume]
---

# Blue/Green Reload With Live Workers

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-29 |
| **Objective** | Switch a gateway to a new generation without a cold stop, and diagnose a rejected candidate from the right log. |
| **Outcome** | Operational. A reload with live workers was rejected twice because no worker registered on the candidate. After the active workers were replayed onto the candidate in the readiness window, the handoff completed in the same allocation. |

A candidate generation starts on an idle slot. The front waits until every
worker that the active generation holds is registered on the candidate. Nothing
registers them by default. With live workers the candidate always times out and
the active generation keeps serving. The restart command then waits for its own
timeout and prints a message that looks like a release-name mismatch.

A timeout warning can also race a successful activation. The candidate can
finish startup, worker replay, and the switch seconds after the wait expires.
Reconcile the discovery record and allocation log before a retry. A restart
verb can send a new signal even when the release is current, so a repeated
release resume can start another full swap.

## When to Use

- A restart command with a wait ends in a timeout and exit code 1.
- The gateway log shows `candidate rejected` and `reload rejected; active
  generation remains healthy`.
- A restart wait ends in a timeout warning, while the discovery record or
  allocation log shows a new generation shortly after.
- A release step resumed after a restart timeout starts another swap instead
  of completing the first.
- You must apply a front-end change without a drain or a cold restart.

## Verified Workflow

### Quick Reference

```bash
# Real reason is in the gateway lifecycle log, not in the CLI timeout text:
grep -n "candidate rejected\|reload rejected\|phase=candidate" <gateway log>
# Handoff with workers: start the candidate without waiting, replay workers, then wait.
# Refusal is safe when it happens before any signal.
# Before the restart, prove:
# - one context-owned live job in RUNNING,
# - a supported reload marker (or a documented legacy support probe),
# - the active control pointer resolves to the selected release tree, and
# - that release tree has its readiness marker.
<admin> gateway restart --no-wait
<replay active workers to the candidate slot>      # same records, same labels
# done when the discovery record has a new started_at and the same allocation id

# On a wait timeout, reconcile before another signal:
# - did the discovery record started_at and generation change?
# - does the allocation log show activation after the wait exit?
# - set the next wait above the measured end-to-end activation time.
```

### Suggested Approach

1. Prove that the restart verb can start. Require one context-owned live job
   in `RUNNING`, a supported reload marker or a documented legacy support probe,
   an active control pointer that resolves exactly to the selected release tree,
   and a readiness marker in that tree. A failed check can refuse the restart
   before it sends a signal. Use the supported cold path in that case, only
   after you accept its outage.
2. Start the candidate with a no-wait restart. Read the active slot and the
   candidate slot from the discovery record; the slot ports come from the
   deployment context.
3. Read the active service's worker list and post each record unchanged to the
   candidate service (the service answers 409 for a known identity). Do not
   rewrite labels: a worker must never look like it runs another release.
4. Poll the candidate worker list until it matches, then wait for the discovery
   record to change. Confirm the allocation id is unchanged.
5. On a timeout, reconcile live state before a retry. Read the discovery
   record `started_at` and generation and the allocation log activation line.
   If the record changed, the swap completed. Complete the outer release step
   with a longer wait, not with a second signal. If the record did not change,
   read the rejection record or lifecycle log and correct the blocking cause.
   Do not send the signal again while that cause remains.
6. Size the wait above the complete activation path. The candidate readiness
   budget measures worker readiness only; startup, worker replay, and switch
   add time outside it. Measure end-to-end time from the restart command to
   the discovery-record change, then set the wait above that value with a
   margin. If a release orchestrator hard-codes a shorter wait and has no wait
   option, use a temporary operator-side wrapper around the same restart call
   that changes only its wait value, then remove it. Do not change the deployed
   release tree or write orchestrator completion markers by hand.
7. Check whether a release resume sends a new restart signal. A restart verb
   can send a signal even when the discovery record names the current release.
   In that case, repeated resume starts another full swap and repeats the
   timeout. Change the wait and run one attempt instead of looping resumes.
8. Verify the front end with a status-only request and the model list. Expect
   the dashboard entries for the new generation about one minute later.
9. A restart that is rejected is safe: the active generation keeps serving.
   Read the lifecycle log and fix the cause before you retry.
10. Code of a separate long-lived process (a pool supervisor, a credential
    routine) is not necessarily reloaded by a front-end handoff. Check which
    processes start in the candidate before you rely on a reload for a patch.
11. Find the process that runs the failing check before any reload. Read which component owns the failing operation (the process that fulfills the request, not the process that you call). Then confirm read-only with `ps` and the executable path of that process. A long-running process keeps the old module in memory until it restarts. A reload of a different process, for example the operator, cannot change it.
12. Use the supported hot path when that process is part of the front-end runtime: render a candidate generation, wait until it is ready, flip, then drain. This keeps the allocation. Never use a cold restart to load one fix.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Restart with a wait while workers were live | Ran the admin restart with its wait | The candidate had no workers, readiness timed out, and the CLI printed a timeout that named a release path | The cause is in the lifecycle log; read it first |
| Treat every restart timeout as a rejected candidate | Read the timeout line only and assumed the old generation stayed active | The discovery record and allocation log showed a new generation activated seconds after the wait exit | Compare the record `started_at` and generation with the activation line before a retry |
| Repeat the release resume after a timeout | Ran the resume action again without checking whether it signals | The restart verb sent a new signal, so each resume started another full swap and timed out again | Check whether resume is a no-op; use one restart with a wait above the measured activation time |
| Set the wait equal to the readiness budget | Reused the candidate readiness timeout as the command wait | Startup, worker replay, and switch add time outside the readiness budget | Measure end-to-end activation and add a margin above it |
| Reload to load a supervisor patch | Reloaded the front end after patching the supervisor module | The handoff replaced the front runtime, not the pool supervisor process | Prove which process loads the changed code before you choose the reload |
| Judge the reload by the dashboard | Looked at the dashboard right after the handoff | The generation entries lagged about one minute | Verify with the discovery record and a status-only request |
| Reload the operator for a fix in the control-plane supervisor | Reloaded the process that was easy to reach after a source fix. | A different process, the control-plane supervisor, fulfilled the failing request and still held the old module. | Read the owner of the failing operation, then check the process with `ps` and its executable. Reload that process through the generation handoff. |

## Results & Parameters

### Configuration

```yaml
slots: "blue = base port + stride, green = base port + 2 * stride (from the context)"
preflight:
  jobs: "exactly one context-owned live job; state RUNNING"
  reload_support: "supported reload marker, or documented legacy support probe"
  active_control_pointer: "resolves exactly to the selected release tree"
  readiness_marker: "present in that release tree"
  refusal_before_signal: "safe; use the supported cold path only after accepting its outage"
replay_window_s: 170
handoff_wait_s: 240
wait_rule: "measure end-to-end activation (startup + worker replay + readiness budget + switch), then add margin"
on_timeout:
  inspect: [discovery record started_at and generation, allocation log activation line, rejection record]
  record_changed: "swap completed; complete the outer step with a longer wait, no second signal"
  record_unchanged: "fix the blocking cause; do not repeat the same signal"
resume_check: "confirm whether the resume action sends a new restart signal before using it"
success: "new started_at in the discovery record, same allocation id, model list not empty"
```

### Expected Output

The candidate worker list equals the active list, the record changes, and the
retired generation drains empty and is reaped.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A scheduler-managed model-serving deployment | Production, 2026-10 | One worker replayed; the handoff completed in about one minute. |
| A scheduler-managed model-serving deployment | Release lifecycle source inspection, 2026-11 | The restart refuses before any signal without one RUNNING job, supported reload support, an exact active-control-pointer match, or a readiness marker. |
| A scheduler-managed model-serving deployment | Production hot cutover, 2026-12 | A 180 s wait exited about 4 s before the discovery record changed; repeated resume started another swap; one restart with a 240 s wait completed. See [notes](bluegreen-reload-candidate-worker-replay.notes.md). |

## References

- [release-activation-with-live-old-release-outage](release-activation-with-live-old-release-outage.md) — why a live activation needs care
- [bluegreen-dead-draining-generation-blocks-handoff](bluegreen-dead-draining-generation-blocks-handoff.md) — diagnose a deferred swap with a dead draining generation
- [reconcile-before-retry-mutation-status-loss](reconcile-before-retry-mutation-status-loss.md) — reconcile state before a retry after an ambiguous or timed-out mutation
