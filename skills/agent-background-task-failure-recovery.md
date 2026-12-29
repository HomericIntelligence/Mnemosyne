---
name: agent-background-task-failure-recovery
license: BSD-3-Clause
description: "Recover unfinished agent work when completion messages contain API failures or expected edits are missing. Also use when skill-bearing subagent spawns fail repeatedly with infrastructure errors while a minimal probe succeeds, and the failed lane carries a verdict that gates a merge. Also use when background-lane dispatches fail at admission near a measured concurrent-lane ceiling on a loaded host, and the lane queue needs a throttled, guarded readmission instead of a mass relaunch or inline degradation. Also use when admission-slot timeouts persist after the concurrent-lane count falls well below the ceiling, because the bound resource is one model or deployment rather than the host. Also use when a dispatch fails at admission with an explicit no-ready-replica message naming one bound model as starting, and a scheduled retry may be pending or may be cancelled by a server restart."
category: tooling
date: 2026-04-17
version: "1.6.0"
user-invocable: false
verification: verified-local
tags: [background-agent, run_in_background, api-error, connection-refused, recovery, foreground-agent, spawn-failure, inline-degradation, operator-escalation, admission-ceiling, readmission-throttle, admission-model-keyed, model-capacity-isolation, resume-stopped-session, model-starting-admission, scheduled-retry-moot, retrieval-degradation]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/agent-background-task-failure-recovery.history"
history-cleanup-date: "2026-09-20"
---

# Background Agent Failure Detection and Recovery

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-04-17 |
| **Objective** | Detect and recover from silent background agent failures that report `status: completed` but contain `result: API Error` |
| **Outcome** | Successful — pattern identified and recovery workflow confirmed |
| **Verification** | verified-local |

## When to Use

- A background agent's completion notification shows `result: API Error: Unable to connect to API (ConnectionRefused)`
- Files that the background agent was supposed to modify appear untouched or only partially edited
- A background agent consumed many tokens (~12K–26K) and tool uses (~50–77) over 20–40 minutes before "completing"
- Deciding whether a multi-file task should use `run_in_background: true` or run in the foreground
- The user changes requirements while a background agent is already running
- Admission-slot timeouts continue after the concurrent-lane count falls well below the measured ceiling, and you must decide whether the host or one model is the bound resource
- A dispatch fails at admission with an explicit no-ready-replica message — the named model is starting or unavailable and the harness schedules a retry — and the scheduled retry may be cancelled by a server restart, or the dispatch carries a read-only retrieval whose deliverable the failure loses

## Verified Workflow

### Quick Reference

```bash
# Step 1: When notification arrives with "API Error", do NOT assume work is done
# Step 2: Re-check what the agent actually changed
grep -rn "<pattern-agent-was-fixing>" <target-directory>/

# Step 3: Launch a fresh foreground agent scoped to remaining unfixed files
# (No run_in_background — use default foreground execution)
```

### Detailed Steps

1. **Recognize the failure signature**: The notification arrives with `status: completed` but the `result` field contains `API Error: Unable to connect to API (ConnectionRefused)` rather than a task summary. This is a silent failure — it looks like completion.

2. **Do NOT assume the work was done.** The agent may have partially edited files or left them entirely untouched.

3. **Audit what was actually changed**: Re-run the grep or search pattern the agent was supposed to fix to see which files it touched vs. which remain unchanged.

4. **Continue the unfinished work** directly or with a fresh agent scoped to the remaining files. Consider foreground execution when background connectivity has failed.

5. **For changed requirements**, use available agent messaging or interruption controls. If those controls are unavailable, reconcile the returned work with the latest request before integration. Continue independent work while waiting.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Trusting `status: completed` | Assumed the task was done when the notification arrived with `completed` status | `status: completed` only means the agent process exited — it does not mean the task succeeded | Always check `result` field content, not just `status` |
| Waiting for background agent on large multi-file task | Used `run_in_background: true` for a task requiring 50–77 tool uses across many files | Background agents can hit connection timeouts after ~20–40 minutes, silently failing with ConnectionRefused | Use foreground for tasks estimated >5 minutes or requiring many sequential tool calls |
| Attempting to redirect running background agent | Tried to send updated instructions mid-flight | `SendMessage` is not available in the main conversation context | Plan for immutable instructions when using background agents; prefer foreground when requirements may evolve |

## Results & Parameters

**Failure signature to watch for:**
```
status: completed
result: API Error: Unable to connect to API (ConnectionRefused)
```

**Second failure signature — host-wide credential wave (added 2026-10-26):**
```
state: error
result: Failed to drain Session: invalid or missing API key
```

This signature behaves differently from ConnectionRefused, and the recovery changes with it:

- **Zero footprint.** The agent dies before its first tool call. No edits, no commits, no pushes.
  Recovery starts from re-verification, not from partial-work reconciliation. Check for output
  before assuming any exists.
- **Host-wide, not task-specific.** Many agents on the same host die in the same window with the
  same message. Treat one such death as a signal to stop launching: run a short, cheap probe
  first. If the probe dies the same way, the wave is still active. Do not spawn replacements
  until a probe completes end to end.
- **Short probes can pass during a wave.** A completed probe does not prove a long background task
  will survive. Rotate, re-verify gateway health, then re-dispatch the real work.
- **Early-push defense.** For any background task whose product is a branch, instruct the agent
  to commit and push incrementally as it goes, not once at the end. A wave death then costs
  only the unsaved tail instead of the whole run.
- **Independent completion happens.** A review or merge that the dead agent was dispatched to
  drive may still complete through another route. Before relaunching, read the forge state:
  pull request state, labels, reviews, and merge record. Resume only the gap, never the whole
  assignment from memory.

**Third failure signature — verdict-lane spawn wave (added 2026-10-30):**

```text
spawn fails at dispatch, repeated across replacements:
result: Failed to drain Session: invalid or missing API key
also observed: Timed out waiting for response headers
(while a minimal no-skill probe spawn succeeds)
```

This signature lands at dispatch time and adds a deliverable dimension to the
wave behavior:

- **Spawn-time death.** The failure surfaces at or near the spawn call, before
  any work starts. The footprint is zero, as in the credential-wave signature.
- **Probe with a matching profile.** A minimal no-skill probe proves only that
  minimal spawns survive. In the recorded session, one trivial probe passed
  while five skill-bearing review spawns failed in the same window. Probe with
  the same profile as the failing work before you trust a recovery signal.
- **Bound the retries.** Probe, then retry the real dispatch once. The same
  failure means the path is unavailable for this session; each further
  replacement spends budget and adds no evidence.
- **Degrade the deliverable, not the standard.** When the dead lane carried an
  independent verdict that the author cannot issue, such as a review GO that
  gates a merge, complete the review inline, publish it labeled as an author
  evidence record — never as the independent verdict — and move the merge
  decision to the operator. The independence requirement stays; only the
  reviewer changes.
- **Record the infrastructure failure.** Put the spawn error text, the retry
  count, and the probe result in the evidence record, so that the operator can
  judge the degradation.

**Fourth failure signature — concurrent-admission ceiling (added 2026-11-01):**

```text
dispatch-time failures that track the concurrent-lane count:
admission-slot timeouts and
Timed out waiting for response headers
at around eight concurrent general background lanes,
with no equivalent failures at six or fewer
```

This signature is a capacity finding, not a credential or spawn wave, and the
recovery adapts to it:

- **Count-keyed onset.** The failures begin near a measured concurrent-lane
  count and stop below a stable count on the same host. The absence of
  failures below the ceiling confirms the ceiling as much as the failures
  above it.
- **Readmit below the ceiling; do not degrade.** Unlike the verdict-lane
  spawn-wave signature, no merge-gating verdict was lost: every
  admission-failed lane completed on one relaunch once the host ran below the
  ceiling. Reserve inline degradation for a failed readmission, per the
  earlier signatures.
- **Guard each relaunch against duplicate work.** A failed lane can have
  started work before its admission slot gave the failure. Give each relaunch
  a duplicate-work guard: search open pull requests and branches for the
  assigned issue first, and stop and report on a find.
- **Throttle the readmission and order it.** Fill freed slots one at a time,
  and alternate the plan and implement queues. A mass relaunch reproduces the
  same ceiling pressure that caused the failures.
- **Hold after repeated identical infrastructure failures.** Two consecutive
  identical infrastructure failures on one lane end its retry budget for the
  session. Record the evidence and hold the lane; each further attempt only
  samples the ceiling again.
- **Plan below the measured ceiling.** Treat the stable observed count (six
  on the recorded host) as the admission bound for waves of general
  background lanes on that host. The bound is a measured host property, not a
  constant: re-measure it for each host and each tooling generation.
- **Test the bind: host count or one model.** The ceiling reading is wrong when
  admission timeouts continue at a concurrent count well below the measured
  bound. Then the bound resource is not the host. Decide between the two
  readings with a model-keyed comparison, not with more throttling.

**Fourth-signature branch — model-keyed admission (added 2026-11-07):**

```text
same host, same minutes, opposite results:
admission-slot timeouts cluster on sessions bound to one model
  (87 timeouts against 15 successes for that model id)
sessions bound to another model id succeed
  (117 successes, no timeouts)
at a concurrent count near four, far below the measured host ceiling
```

A model-keyed admission failure is a capacity finding about one deployment,
so the recovery decision differs from the host ceiling:

- **Compare by bound model id, not by lane count.** Group the last idle
  outcome of each session by its bound model id for the same time window. A
  timeout rate that separates one model id from another identifies the bound
  resource. Do not lower the concurrent count further: it is not the cause.
- **Read the failure as backpressure on one deployment.** The request reached
  the provider and waited for a slot on that model. It did not fail to
  authenticate, and the lane did not die mid-work. Do not treat the lane as
  broken and do not degrade its deliverable.
- **Retry the same lane once behind the slimmed queue.** Confirm that the
  concurrent count is low, then readmit. Readmit once, not in a mass wave, and
  apply the duplicate-work guard from this signature.
- **Move the work, not only the retry.** A model that keeps timing out does
  not become available because the lane waits. Rebind the lane to a model that
  shows successes in the same window, or schedule the lane for when the
  deployment has capacity. Report a rebind, because it changes the evidence
  that the lane produces.
- **Distinguish the payload error from the capacity error.** An idle outcome
  that fails on every retry with the same non-timeout error, including before
  the readmission, is not an admission failure. Hold that lane and report it.
  Do not count it as evidence for either reading.

**Fifth-signature branch — model-starting admission and restart (added 2026-12-29):**

```text
a harness skill dispatch fails at admission:
the message names one bound model id as having no ready replica —
"it is starting, retry later" — with an explicit scheduled retry pending.
A server restart can land before the scheduled retry fires.
```

A model-starting admission failure is a capacity finding about one deployment
that is not yet ready, not a mid-work death, and the recovery is different from
both the verdict-lane spawn wave and the model-keyed timeout:

- **Read the failure as starting, not dead.** The dispatch died at admission,
  before any work started (zero footprint). The message names one bound model id
  as unavailable but starting, not as a credential or spawn failure. Do not count
  it as payload evidence, and do not treat the lane's work as lost.
- **Treat the scheduled retry as moot under restart.** The retry schedule is
  harness-resident and is not durable. A server restart cancels the pending retry;
  the timer does not fire. Do not wait on the schedule, do not re-enter it, and do
  not block the rest of the work on it.
- **Bound the retry at one, with a matching profile.** If a re-probe is warranted,
  run it with the same profile as the failing work and re-dispatch once. The same
  failure ends the retry budget for the session; each further attempt samples the
  same no-replica limit.
- **Degrade the retrieval deliverable inline, without upgrading the claim.** For a
  read-only retrieval task, complete the bounded read-only machinery inline with
  the same inputs (resolve the checkout, list the corpus, list open pull requests),
  then report exactly what was verified: the checkout revision, the freshness
  limit, the corpus size, and the open-PR count. When no task intent is given,
  report `no-local-guidance` — the exact limit and what is needed to continue —
  instead of fabricating ranked guidance or a current-state claim.
- **Report the limit exactly.** State what was verified and what was not; do not
  upgrade the report into a recovery that the restart cancelled. The user decides
  whether to supply an intent or move on.

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Relaunching verdict-lane spawns without a bound | Re-dispatched a dead review spawn as soon as each failure arrived | Every replacement failed with the same infrastructure error while the gated merge decision waited | Probe with a matching profile, retry once, then degrade inline |
| Mass relaunching admission-failed lanes | Relaunched every admission-failed lane at once after admission-slot and response-header timeouts | The mass relaunch kept the host at the same concurrent count that produced the failures; each new dispatch met the same ceiling | Fill freed slots one at a time and alternate the plan and implement queues; the stable measured count is the admission bound |
| Throttling below the host ceiling after the queue was already slim | Waited for the concurrent count to fall to a few lanes, then readmitted | The timeouts repeated at a count far below the measured ceiling, because one model deployment was the bound resource | Compare by bound model id before you lower concurrency; a count that does not explain the failures is not the bound resource |
| Reading a model-keyed timeout as a dead lane | Planned a replacement or an inline degradation for the timed-out lane | The lane had waited at admission, so its work and deliverable were intact and the retry succeeded once capacity returned | Separate backpressure from death: an admission timeout preserves the lane |
| Treating a minimal probe as recovery proof | Read one trivial no-skill probe success as clearance to re-dispatch skill-bearing spawns | The probe exercised a different spawn profile; the skill-bearing spawns kept failing | Match the probe profile to the failing work before you trust the signal |
| Relaunching replacements during the wave | Spawned new agents as soon as deaths were noticed | The credential failure was still active host-wide; each replacement died the same way | Probe first; re-dispatch only after a probe completes |
| Assuming a dead agent left partial work | Searched for its edits and commits | The wave killed agents before their first tool call; the footprint was zero | Verify the footprint before reconciling; zero-footprint deaths need only a fresh dispatch after the wave |
| Waiting to push until the branch was finished | Held all commits locally for a final push | A death would have lost the whole product | Push incrementally during long background runs |
| Waiting on the scheduled retry after a no-ready-replica failure | Assumed the harness would fire the scheduled retry or resume the pending retry | The server restart cancelled the pending retry; the timer did not fire, and the rest of the work waited | Treat the scheduled retry as moot under restart; do the bounded work inline and report the limit |
| Looping retries against an unavailable model | Re-dispatched repeatedly against the named model | Every further attempt sampled the same no-replica limit and added no evidence | Bound the retry at one, matching the failing profile, then degrade inline |

**Typical failure profile:**
- Token consumption: ~12,000–26,000 tokens
- Tool uses: ~50–77 tool calls
- Wall-clock time: ~20–40 minutes

**Background vs. foreground decision guide:**

| Condition | Use |
| ----------- | ----- |
| Short task (<5 min estimated) | `run_in_background: true` |
| Truly independent — don't need result before proceeding | `run_in_background: true` |
| Many file edits or sequential tool calls | Foreground (default) |
| Instructions might need refinement based on what the agent finds | Foreground (default) |
| User may change requirements mid-task | Foreground (default) |

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| ArchIdeas | Background agent launched to fix patterns across many research files; failed silently with ConnectionRefused after ~26K tokens and 77 tool uses | Session 2026-04-17 |
| LLM360/comet | Five skill-bearing review-dispatch spawns failed (four times `invalid or missing API key`, once a response-header timeout) while one trivial probe passed; the review completed inline as a labeled author evidence record on pull request #3239 and the operator took the merge decision | [notes](agent-background-task-failure-recovery.notes.md) |
| LLM360/comet | Admission-slot and response-header timeouts appeared at around eight concurrent general background lanes on one loaded host, with no equivalent failures at six or fewer; four admission-failed lanes relaunched once each with a duplicate-work guard while freed slots refilled one at a time across alternating plan and implement queues; all four completed | [notes](agent-background-task-failure-recovery.notes.md) |
| Autonomous agent host | Advise-type retrieval dispatch failed at admission with an explicit no-replica message naming one bound model id ("it is starting, retry later"); the scheduled retry was cancelled by a server restart; the session completed the bounded read-only retrieval inline and reported no-local-guidance with the exact freshness limit | [notes](agent-background-task-failure-recovery.notes.md) |
