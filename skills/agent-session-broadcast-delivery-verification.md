---
name: agent-session-broadcast-delivery-verification
description: "Resume many stopped or completed agent sessions with a continuation prompt — one blanket prompt or a per-session tailored prompt — and prove each session accepted it. Use when a directive requires a batch continuation, a batch send reports success but delivery is unproven, a repeated coordinator must gate readiness, bound concurrency, and stop on a failing host, a completion check reports success while a host is circuit-blocked, or a staggered launch must re-check running state at launch time and a resume prompt must stop on a stale recorded target."
category: tooling
date: 2026-12-18
version: "1.4.0"
user-invocable: false
tags: [agent-sessions, broadcast, resume, delivery, verification, batch, orchestration, targeted, readiness-gate, queue-control, launch-recheck, stale-target]
---

# Agent Session Broadcast Delivery Verification

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Deliver a continuation prompt to many stopped or completed agent sessions, and prove that each target session accepted the prompt and started a turn. A directive may require one blanket prompt or a per-session tailored prompt, and a repeated batch coordinator must gate sends on live completions and bound each host. |
| **Outcome** | successful |

## When to Use

Use this skill for these conditions:

- A directive requires a continuation prompt to many recent sessions that did not end with a defined wrap-up step.
- The directive requires one prompt per session, tailored to each session's work.
- Many stopped or completed agent sessions must resume in one batch.
- A batch send command reports success, but each session must prove that it accepted the prompt.
- A batch spans more than one agent host, and each host has a different resume mechanism.
- A set of sessions was interrupted by an external stop, for example a host restart, and a restart-specific marker does not exist in the store.
- A repeated batch coordinator shares one ledger between scheduled and manual runs, and must gate readiness, bound host concurrency, and stop on a failing host.
- A target service reports itself available, but you must first prove that a completion works before a batch send.

## Verified Workflow

### Quick Reference

| Rule | Reason |
| ------ | -------- |
| Define "ended with X" from the last user message only | An earlier occurrence of X does not prove that the session ended with X |
| Exclude the orchestrator session from the batch | A continuation prompt to the sender can create a loop |
| Probe one target per host before fan-out | One probe shows the admission response and the failure mode without a large rollback |
| Use the durable non-interactive path for each host | Interactive attach and picker commands cannot run a batch unattended |
| Verify the prompt in the durable session store | A send command exit status shows admission, not execution |
| Treat an authentication failure as a discard | The turn fails and the prompt is not accepted; a retry before re-authentication fails the same way |
| Send a per-session prompt when the directive is tailored | A per-session prompt names the task and the format the receiver needs; a blanket prompt cannot verify each target |
| Check that the target's working directory exists | A session in a deleted worktree has nothing to resume; a nudge into a missing directory is lost work, not resumption |
| Do not bypass the dispatcher's project boundary | A refusal reports a scoping boundary, not a failure to fix; do not write around it to force delivery |
| Gate the batch on consecutive end-to-end completion probes | A service status can report live replicas while completions return `serving_set_unavailable`; one good sample can be a flap |
| Prove delivery from the session lifecycle row, not the transcript table alone | A compacted session can run a new turn with zero `session_message` rows |
| Harvest outstanding sends before you apply the concurrency cap | A stale `sent` entry keeps the cap full and stops all progress |
| Open a per-host circuit after three consecutive send failures | A broken store fails every queued target in a loop and spends each target retry budget |
| Serialize the ledger and reload it inside the lock | A scheduled pass that loaded old state can overwrite a manual unblock when it saves |
| Verify the host-local service on the node that owns its listener | A loopback URL in a shared service record can belong to a server inside a scheduler allocation on a compute node; a login-node check finds no process or listener |
| Treat a circuit-blocked item as resumable, not terminal | An infrastructure outage blocks queued items; a completion check that counts `blocked` as terminal sends a false all-done notice |
| Re-check the running state at launch time inside the launcher | The gap between candidate selection and a staggered launch is a race window; a target resumed in the gap gets a duplicate worker |
| Make every launcher guard fail closed, and test it on a known row before fan-out | A guard expression can resolve to a wrong value through an operator-precedence bug; a fail-closed guard skips the send instead of acting on bad data |
| Give every resume prompt a stop-and-report branch for stale or terminal targets | A pre-send check can go stale before the agent acts; without the branch, the session reworks a merged or moved target |

### Suggested Approach

1. Build the candidate set from the durable session store of each host. Select top-level sessions unless the directive includes delegated sessions. Use a recent-activity window, not a creation-time window.
2. Apply the end condition to the last user message only. Exclude the orchestrator session. Record the excluded identifiers and the reason.
3. Classify "stopped" from the store, not from memory. When no restart-specific marker exists, a session with an interrupted outcome and recent activity is the best available proxy for a session stopped by an external stop.
4. Exclude terminal work before any send. A target whose recorded task is already merged, closed, or otherwise terminal is not a resumable session. Verify this with the forge or the authoritative record, not with the send path.
5. Gate the batch on live completions before any send. Run one end-to-end completion probe for each provider and model the batch needs, and require three consecutive successes at least two minutes apart. A service status field or model list is not proof: a gateway status reported available with a live replica while completions returned `serving_set_unavailable`, and a good poll followed by a 503 poll showed a flap. If the target model is not served on a host, do not switch to it; choose a live model on that host and record the substitution. Do not send a prompt after a failed model switch.
6. For each target, confirm the request can be delivered: the dispatcher must accept the target and the working directory must exist. Do not send into a missing directory.
7. Probe one target for each host. Resolve the host-local service before the probe. A service record with a loopback URL can describe a server that runs inside a scheduler allocation on a compute node. Confirm the server process and listener on the node that owns the allocation, not on the login host: the same PID is absent and the port is closed there. Run the API helper inside that allocation (for example with a scheduler step that targets the job, such as `srun --jobid=<job> --overlap`) or use an address that reaches the owning node. An interactive client can replace the service registration; check the live process on the owning node and the current registration before you treat the record as dead. Then send a real continuation prompt to one session and confirm the result in that session's store before you continue.
8. Send with the durable path for each host. These path types are known to work:
   - a local server prompt endpoint that durably admits the input and schedules agent-loop execution;
   - a queue command that stores the message and resumes the thread;
   - a background resume command that returns immediately and starts the session as a background agent;
   - a one-shot scheduled prompt that targets a session ID and delivers the prompt when the trigger fires.
   Pass a stable client-supplied message ID when the API supports it: a retry with the same ID returns the original item instead of adding a second. Do not use an interactive attach, resume picker, or terminal UI for a batch.
9. Tailor the prompt per session when the directive is tailored. Name the session's recorded task, ask for verification of the current state, and forbid redoing completed work. Give every resume prompt an explicit stop-and-report branch: if the recorded target is stale or terminal when the session acts — a review head has moved, a pull request merged, the worktree changed — report the current state and stop. Do not rework or re-review a stale target. A pre-send state check can go stale before the agent acts, especially in a staggered batch where sends lag candidate selection.
10. Check the running state before you resume a session. A resume of a session that is still running starts a copy with a new session identifier. If a copy starts, record the original-to-copy mapping, treat the copy as the resumed worker, and prevent the original and the copy from writing the same files. Check both the server active set and the session lifecycle row (`time_busy > time_idle`): a running session can be absent from a transient active listing. If the user or another coordinator already continued the session, mark it skipped and do not queue a second prompt. Re-check the running state at launch time inside the launcher, not only at candidate selection. A staggered launch has a gap between the two; a target that the user or another coordinator resumed in that gap must be skipped at launch, or a duplicate worker starts.
11. Confirm delivery for each target in the durable session store, using the lifecycle row together with the transcript:
    - a session row with `time_busy > time_idle` after the send means running;
    - an idle timestamp after the send with outcome `succeeded` or `failed` means the turn ended with that outcome;
    - an inbox row or a message row with the sent message ID confirms admission;
    - report prompt absent only when there is no new inbox or message row and no busy transition after the send.
    A session with compacted transcripts can have zero message rows while it runs a new turn, so a message-table-only check can mark a delivered prompt as absent. A send command exit status, a printed acknowledgement, or a queue entry alone is not evidence that the agent started work.
12. Classify the store state after the send: running, completed turn, failed or blocked, or prompt absent. Report the count for each class and each host.
13. On an authentication failure, the prompt is discarded, not queued. Restore the authentication first, then resend. Do not retry the batch before the authentication is restored.
14. Treat a project-boundary refusal as terminal for that target. Record the refusal and the exact recovery step for the owner; do not bypass the boundary by writing to the session store directly.
15. If a directory is missing, verify the terminal state with the forge (for example the pull request is merged and the linked issue is closed) before you re-send or retry. A missing directory is a completion signal, not a reason to retry.
16. Keep the exact failed identifiers and timestamps. A batch can overlap an external configuration change; the timestamps and identifiers let you retry only the failed targets.
17. Do not change another tool's configuration to repair an authentication failure. Report the failure and the exact recovery step for the owner.
18. Run the batch as a bounded queue. Cap concurrent turns for each host. Harvest outstanding sends and update their outcomes before you compare the running count with the cap; a cap check before harvest leaves finished sessions marked `sent` and stops all progress. Refill freed slots. After three consecutive send failures on one host, stop that host and continue the other hosts; use a longer block when the failure names storage damage. Do not spend a target's retry budget on a pre-send failure such as a model-switch error; reset the retry count after the host is repaired. Retry only outage-shaped turn failures; stop on a non-outage failure.
19. Serialize the shared ledger. Hold an exclusive lock around each coordinator pass and reload the state after you acquire it. A scheduled pass that loads state before a manual unblock can save the old state at the end and restore the block. Send an owner notification only for a durable milestone: ready, all terminal, or a new blocker class.
20. Define the completion condition from explicit terminal outcomes only. Completed turns, intentional skips, and failures that cannot be retried are terminal. `pending`, `sent`, `running`, and circuit-blocked or outage-blocked items are not terminal. A completion check that includes `blocked` sends a false all-done notice while a repaired host can still resume work. If a host is repaired, reset the blocked items to pending, reset their attempt counts, remove the completion marker, and resume the coordinator. Send the all-done notification only when no item remains in a non-terminal state and the counts agree with the ledger.
21. Harden the launcher guards before fan-out. Make every guard fail closed: when a guard cannot resolve its inputs, skip the send instead of delivering into an unverified state. Test each guard expression on a known row before the batch. An operator-precedence bug in a guard query silently resolved a directory field to a comparison result; an independent fail-closed guard turned that defect into a skip instead of a bad send.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Trusted the send command result as proof of delivery | The command exit status showed that the host admitted or queued the input; it did not show that a turn started | Read the durable session store and confirm the latest user message and the new turn |
| 2 | Retried sessions after a login failure | The failed turn had a login or time-limit error, and the host had discarded the prompt | Re-authenticate first, then resend |
| 3 | Resumed every target without a running-state check | Sessions that were still running started copies with new identifiers, which created two workers for one task | Check running state first; bind the copy as the worker and record the mapping |
| 4 | Resent prompts to sessions whose working directory vanished | The dispatcher refused each delivery with a missing-directory error; the sessions' work was already merged and the worktree was deleted | Verify the terminal state with the forge before re-sending; a deleted directory is a completion signal |
| 5 | Targeted sessions that live in another project | The dispatcher refused each delivery with a project-scope error | Treat the refusal as terminal; route the nudge through the session's own project; do not bypass the gate |
| 6 | Applied the concurrency cap before harvesting outstanding sends | Stale `sent` entries kept the cap full for about 50 minutes while completed turns stayed unharvested | Harvest and update outcomes before you compare the running count with the cap |
| 7 | Let the batch loop try every queued target on one host after a send failure | A corrupt store returned HTTP 500 on every model-switch call across about 150 targets, and each failure spent a target attempt | After three consecutive send failures, open a host circuit and block longer for storage damage |
| 8 | Required a new transcript row as delivery proof | A delivered session ran with zero message rows because its transcript was compacted, so the coordinator marked it undelivered and queued a resend | Use the session lifecycle row together with the inbox or message ID |
| 9 | Trusted the service status field as readiness | Status reported available with a live replica while completions returned HTTP 503 `serving_set_unavailable`; one good poll was a flap | Gate the batch on three consecutive completion probes |
| 10 | Let a scheduled pass and a manual run share state without a lock | The scheduled pass loaded the old blocked state, then restored the block when it saved after the manual unblock | Hold an exclusive lock and reload the state inside it |
| 11 | Called the loopback prompt API through SSH to the login host | The server ran inside a scheduler allocation on a compute node; the login host had no process or listener, so every call returned connection refused and the host circuit opened | Confirm the process and listener on the node that owns the allocation; execute the API call inside that allocation |
| 12 | Counted circuit-blocked targets as terminal in the all-done check | The unreachable API marked 142 targets as blocked and the coordinator sent a false completion notice | Keep blocked states resumable; exclude them from the completion check and reset them after the host repair |
| 13 | Trusted a selection-time running-state check across a staggered launch | A target was resumed externally between candidate selection and fan-out; the launch-time re-check inside the launcher caught the race and skipped it | Re-check busy state at launch time; skip targets that became busy |
| 14 | Wrote a launcher guard query without testing it on a known row | An operator-precedence bug in the guard expression silently resolved the directory field to a comparison result; an independent fail-closed directory guard absorbed the defect and skipped the send | Probe the launcher's own guards on a known row before fan-out; a guard that cannot resolve its inputs must skip, not send |
| 15 | Relied on pre-send forge checks to keep resume targets current across a staggered batch | A pull request head moved during the outage window, between the pre-send check and the review subagent's action; the recorded exact head was stale | Carry the verify-then-stop rule inside each resume prompt; a stale-target stop turns the session into a state reporter that names the current head or merge state |

## Results & Parameters

### Configuration

```yaml
batch_rules:
  end_condition: last_user_message_only
  orchestrator_excluded: true
  probe_targets_per_host: 1
  readiness_gate:
    probe: completion
    consecutive_polls: 3
    min_interval: 2 minutes
  delivery_source_of_truth: durable_session_store
  delivery_signals: [session_busy_idle_outcome, inbox_or_message_id]
  required_evidence: latest_user_message_and_new_turn
  state_classes: [running, completed, auth_discard, prompt_absent]
  running_session_resume: forks_copy
  per_session_tailored_prompt: true
  pre_send_checks: [directory_exists, terminal_state_verified, project_scope_checked, running_state_rechecked_at_launch]
  refusal_handling: [project_boundary_refusal_terminal, directory_missing_stops_delivery]
  guard_fail_closed: true
  stale_target_action: report_and_stop
  queue_control:
    harvest_before_cap: true
    host_circuit_failures: 3
    storage_damage_block: longer
    state_lock: exclusive
  service_locality: check_listener_on_owning_allocation_node
  completion_states:
    terminal: [completed, skipped, permanent_failure]
    non_terminal: [pending, sent, running, blocked]
```

### Expected Output

A per-host table with the candidate count, the delivered count, and the count for each state class. Then a list of failed identifiers with the failure class and the exact recovery step. A successful batch has a store record for every target, not only a successful send command. A gated batch also reports the completion probe result and the consecutive count; no send starts while the probe fails.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Session batch | 73 top-level sessions in a 24-hour window across three agent hosts | 65 accepted and proved; 8 discarded by authentication expiry. See [notes](agent-session-broadcast-delivery-verification.notes.md). |
| Session batch | 22 interrupted sessions in a 48-hour window | 8 delivered and proved; 8 rejected because the recorded directory was missing and the work was already merged; 6 blocked by a project-scope boundary. See [notes](agent-session-broadcast-delivery-verification.notes.md). |
| Session batch (outage recovery) | About 160 queued sessions across five stores and three hosts after a multi-cluster outage | One host store was corrupt and repaired; readiness waited for three consecutive completion probes; the bounded queue used per-host caps, a three-failure circuit, and session-row delivery proof. See [notes](agent-session-broadcast-delivery-verification.notes.md). |
| Session batch (outage recovery continuation) | About 140 queued sessions on one host after the same outage batch | The service ran in a scheduler allocation on a compute node; the login-node API path returned connection refused and blocked the host. The completion check treated blocked as terminal. After the API path moved into the owning allocation and 141 items were reset to pending, the queue resumed. See [notes](agent-session-broadcast-delivery-verification.notes.md). |
| Session batch (certificate-expiry recovery) | 11 targeted sessions interrupted mid-work by a cluster certificate expiry, resumed in a staggered 45-second launch | 5 turns running at sweep and 5 completed; 1 skipped by a launch-time busy re-check after an external resume. Four stale-target reviewers stopped and reported current heads or merge states. See [notes](agent-session-broadcast-delivery-verification.notes.md). |

## References

- [Parallel Agent Swarm Dispatch Patterns](parallel-agent-swarm-dispatch-patterns.md)
- [Agent Background Task Failure Recovery](agent-background-task-failure-recovery.md)
- [OpenCode V2 corrupt database recovery](tooling-opencode-v2-corrupt-db-recovery.md)
