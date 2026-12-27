---
name: opencode-session-drive-waiter-check
description: "Decide whether to prompt, wait, complete, or recover an OpenCode session while driving open sessions to completion. Use when: (1) a monitored session ends its turn and you must check for a live self-resume waiter before sending a continue prompt, (2) an active session stalls on a down provider, (3) a session records a failed outcome after a transient model or gateway error and needs one continuation prompt, (4) a re-prompted session keeps a stale failed outcome while its new turn streams, or (5) an active session's newest assistant message stays empty without streaming while its model serves other sessions."
category: tooling
date: 2026-12-18
version: "1.1.0"
user-invocable: false
tags:
  - opencode
  - session-coordination
  - idle-session
  - continue-prompt
  - self-resume
  - background-shell
  - subagent
  - stuck-turn
  - interrupt
  - model-switch
  - provider-outage
  - failed-outcome
  - transient-failure
  - stale-outcome
  - empty-turn
  - resume-parameter
---

# OpenCode Session Drive — Check for a Live Self-Resume Waiter

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Choose the correct action for each open session while driving sessions to completion: prompt, wait, mark complete, or recover a stalled turn, without duplicate prompts. |
| **Outcome** | Operational. In one coordinator sweep, idle sessions with a live background shell or child subagent resumed without a prompt; idle sessions with no waiter and unfinished work received one bounded continue prompt and progressed; one turn stalled on a down provider and recovered after interrupt, model switch, and prompt; plan deliverables and owner-blocked reports were classified as terminal. In a later recovery sweep, failed sessions resumed after one continuation prompt while their stored outcome stayed failed during the new turn, and a stalled turn on a live model recovered after interrupt and prompt on the same model. |

## When to Use

- You coordinate several OpenCode sessions and drive them to completion; a watcher reports that a session ended its turn.
- A session ended its turn idle but started a background shell watcher or a child subagent during that turn.
- A monitored session records a failed outcome after a transient provider or gateway error, with a failed stream or no error detail, and no pending operator question.
- A re-prompted session remains active and streams new messages, but its stored outcome still says failed.
- A session stays in the running set with no new message or part updates, and the provider that serves its model is down.
- A session stays in the running set, its newest assistant message is empty without streaming, and the same model serves other sessions.
- You must decide whether to send a continuation prompt, wait for self-resumption, mark the deliverable complete, or stop on an owner blocker.

## Verified Workflow

### Quick Reference

```text
For a session that ended its turn (not in GET /api/session/active):
  1. Deliverable done?  plan returned by a plan-mode or advise turn, Done title,
     finished learn result, or report that ends on owner-only actions
     -> do not prompt.
  2. Live self-resume waiter?  running child session, or last-turn background
     shell with status running and a live pid
     -> do not prompt; the session resumes on the completion notification.
  3. Pending operator question as the last message? -> report and wait; do not prompt.
  4. Otherwise unfinished -> send one bounded continue prompt:
     opencode api POST /api/session/<id>/prompt -d '{"text":"continue — <next step>; stop and report plainly if blocked."}'

For a session with a recorded failed outcome from a transient error:
  1. Read the terminal message: a pending question is blocked, not retryable.
     Otherwise POST one continuation prompt that names the transient failure and
     requires a live-state check before action.
  2. Verify a new assistant message or tool call after the prompt timestamp.
     The stored outcome can still say failed while the new turn streams; send no
     second prompt while new output appears.
  3. If a new turn fails again, check provider and gateway state and generation
     changes before another prompt; avoid a prompt loop.

For a session stuck in the running set:
  Down provider:
    1. POST /api/session/<id>/interrupt -d '{}'
    2. POST /api/session/<id>/model -d '{"model":{"providerID":"<live>","id":"<model>","variant":"default"}}'
    3. POST /api/session/<id>/prompt with the reason and the new model.
    4. Confirm that the session leaves the active set after the interrupt and
       becomes active again after the prompt.
  Model live for other sessions, newest assistant message empty with no stream
  for about 10 minutes:
    1. POST /api/session/<id>/interrupt?resume=false
    2. POST /api/session/<id>/prompt with the continuation text; keep the same model.
    3. Confirm new assistant output or a tool call after the prompt.
```

### Suggested Approach

1. Use `GET /api/session/active` as the running signal. Do not use the stored
   `idle_outcome` or `time_idle` as the only state. A session can record
   `succeeded` while a child subagent still runs, and an interrupted turn can
   update the outcome before the next turn starts.
2. Check for a self-resume waiter before you prompt an idle session. Look for
   two kinds:
   - a child session with `parent_id` equal to the session that is active in
     the server;
   - a background shell from the last assistant turn whose tool metadata has
     `status: running`, a shell id, and a live process id.
   A session with a live waiter resumes on the shell-completion or subagent
   notification. A prompt sent before that adds a competing user message.
3. Read a bounded tail of the last messages and classify the deliverable
   before you prompt:
   - a plan-mode or advise session that returned a plan is complete for that
     request;
   - a session titled `Done:`, or one that finished a learning task and
     reported its pull request, is complete;
   - a report whose remaining items are owner actions (a missing label,
     deployment, credentials, capacity) is blocked; do not loop on it.
4. When the session is idle with no waiter and work remains, send one bounded
   continue prompt. Name the current evidence and the next step, and require a
   plain stop-and-report when blocked. The prompt endpoint returns when the
   message is queued, not when the turn finishes. Confirm that the session
   appears in the active set after the send.
5. When a session records a failed outcome after a transient error, classify
   its terminal message first. A pending unexecuted operator question is
   blocked, not retryable; use
   [session-failed-outcome-pending-question](session-failed-outcome-pending-question.md).
   Otherwise send one continuation prompt that states the previous turn failed
   transiently and requires a live-state check before action. Confirm that the
   session is back in the active set and that an assistant message or tool call
   has a timestamp after the prompt. The stored outcome can remain `failed`
   while the new turn streams and clears to `succeeded` only when a turn
   completes successfully; do not send a second prompt while new messages or
   tool calls appear. If a new turn fails again, read the provider or gateway
   state and generation changes before another prompt; avoid a prompt loop.
6. When a session stays in the running set, check the provider of its model. If
   the provider gateway is down and another provider or model is live, interrupt
   the turn, switch the session model, and send a continue prompt that states
   why the previous turn hung and which model now serves it. Confirm new
   messages after the switch.
7. When the session's model serves other sessions but its newest assistant
   message is an empty placeholder with no content or part timestamp advance
   for about 10 minutes, treat the turn as stalled. Interrupt it with
   `POST /api/session/<id>/interrupt?resume=false`, then send one continuation
   prompt on the same model. Do not switch the model: it is proven live. The
   interrupt endpoint's `resume` query parameter controls whether pending
   steering input and next-in-line control items resume after the interrupt;
   use `resume=true` only when that queued input should resume. Confirm that a
   new assistant message or tool call starts after the prompt.
8. Re-check the active set immediately before any send. Never prompt a
   session that runs. Drive from a bounded watcher that exits on an event so
   each wake does one decision, and keep a durable tracker of waiting state
   (job ids, shell ids, child session ids, and handled idle timestamps) so a
   restarted coordinator can tell waiting from complete.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Wait for the down provider while the session stayed in the active set | Observed a session in the running set for 37 minutes while its provider gateway was down, and left it untouched because it still appeared active | No new message or part appeared; the in-flight request never completed and the turn stayed stalled | Treat the active flag with stale part timestamps on a down provider as a stalled turn: interrupt it, switch to a live model, and prompt again |
| Classify a session only from its stored idle outcome | Read the stored outcome and the last text before checking live child sessions and background shells | A session with a running reviewer child and a session with a live background shell both ended their turns with a success outcome; a prompt would have competed with their self-resume notification | Inspect live child sessions and background shell metadata before you send any continuation prompt |
| Use the stored failed outcome to judge whether a re-prompt started work | Listed sessions by stored `failed` outcome after sending the continuation prompts and checked the outcome label again | The list still showed the same sessions as failed while they were active and streaming new tool calls; the stored outcome clears only after a successful turn completes | Verify new assistant message and tool-call timestamps after the prompt instead of the stored outcome; send no second prompt while new output streams |
| Wait out an empty active turn on a live model | Left a session in the running set after its newest assistant message had empty reasoning content and no part updates for more than 12 minutes, while the same model served other sessions | No content or part timestamp advanced; the turn stayed hung even though the model was healthy | Treat an empty active assistant message with no advance for about 10 minutes as stalled even when the model is live; interrupt and prompt on the same model |

## Results & Parameters

### Configuration

```yaml
running_signal: "GET /api/session/active"
self_resume_waiters:
  - "active child session with parent_id equal to the parent"
  - "background shell with status running and a live pid in the last assistant turn"
prompt:
  endpoint: "POST /api/session/<id>/prompt"
  body: {text: "continue — <next step>; stop and report plainly if blocked."}
  returns: "when queued; verify with the active set"
failed_turn_recovery:
  classifier: "terminal message content, not the stored outcome"
  pending_question: "blocked; do not prompt"
  transient_failure: "one continuation prompt; require live-state verification"
  progress_proof: "new assistant message or tool-call timestamp after the prompt"
  stale_outcome: "stored outcome can remain failed while the new turn streams"
  outcome_clears_on: "successful turn completion"
  repeated_failure: "check provider and gateway generation before another prompt; avoid a prompt loop"
recover_stalled_turn:
  down_provider:
    interrupt: "POST /api/session/<id>/interrupt"
    model_switch: "POST /api/session/<id>/model"
    then: "POST /api/session/<id>/prompt"
  live_model_empty_turn:
    wait_threshold: "about 10 minutes with empty assistant content and no part updates"
    interrupt: "POST /api/session/<id>/interrupt?resume=false"
    then: "POST /api/session/<id>/prompt on the same model"
    interrupt_resume_parameter:
      resume_true: "resume pending steering input and next-in-line control items"
      resume_false: "do not resume pending steering or control items"
terminal_classes:
  - "plan output from a plan-mode or advise turn"
  - "Done title or finished learn result"
  - "owner-blocked report"
```

### Expected Output

- Every idle session is classified as complete, waiting on its own waiter, or
  needing one prompt.
- A session with a live waiter resumes without a duplicate prompt.
- A failed session that receives one continuation prompt returns to the active
  set and produces new assistant messages or tool calls. No second prompt goes
  out while new output streams, and a successful new turn sets the outcome to
  `succeeded`.
- A session stalled on a down provider leaves the active set after the
  interrupt and returns to active after the prompt, then produces new messages.
- A stalled empty turn on a live model leaves the active set after the
  interrupt and resumes on the same model after one prompt with new output.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| OpenCode session coordinator sweep on one host | A sweep across several open sessions during a provider outage and a later resume sweep | Counts, API responses, and timings in [notes](opencode-session-drive-waiter-check.notes.md). |
| OpenCode session fleet on one host | Recovery after a gateway generation switch and one stalled active turn | Failure counts, timings, and API evidence in [notes](opencode-session-drive-waiter-check.notes.md). |

## References

- Failed outcome with a pending operator question: [session-failed-outcome-pending-question](session-failed-outcome-pending-question.md)
- Delivery of one message to many sessions: [tooling-opencode-v2-batch-session-messages](tooling-opencode-v2-batch-session-messages.md)
- Model switch API: [tooling-opencode-v2-session-model-audit](tooling-opencode-v2-session-model-audit.md)
- Interrupting a running session: [hephaestus-interrupted-implementation-lane-recovery](hephaestus-interrupted-implementation-lane-recovery.md)
- A lane that wakes on its own background shell: [background-agent-silent-lane-wait-or-replace](background-agent-silent-lane-wait-or-replace.md)
- Goal lane revival: [opencode-goal-lane-revival](opencode-goal-lane-revival.md)
