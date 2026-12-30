---
name: external-release-watch-automation
description: "Watch a public model-hub collection or release API on a schedule without waking a model on every check, and trigger a self-contained follow-up only when the target appears. Use when: (1) a user asks to watch a public collection, organization listing, or release endpoint for a future item, (2) the follow-up is blocked for days or weeks and each check must be cheap and quiet, (3) the watcher must stop itself and hand off implementation context on a match, or (4) a scheduled send must outlive the originating session."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [automation, scheduler, watcher, polling, release, model-hub, collection, silent, handoff, session-lifetime]
---

# External Release Watch Automation

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Watch an external release source on a fixed interval, stay silent until the target appears, then stop the watcher and start a self-contained implementation follow-up. |
| **Outcome** | Operational for no-match cycles: an hourly watcher completed more than 40 consecutive checks with no model run and no false match. The live match-and-handoff branch was not exercised because the target did not appear before this lesson. A session-bound delivery target failure mode was observed in other automations. |

A scheduled code action can poll a public release source without spending model
tokens. Keep the no-match path quiet, and make the match path stop the watcher
and deliver complete context. The delivery target must survive a wait of days
or weeks.

## When to Use

- A user asks to watch a public collection, organization listing, or release
  endpoint for a future model or artifact drop.
- The follow-up implementation is blocked for days or weeks. Each check must
  be cheap, quiet, and repeatable.
- The watcher must stop itself and hand off implementation context when the
  target appears.
- A scheduled follow-up target is the originating session, and the wait can
  exceed the session lifetime.
- A model release is a prerequisite for activation, but engine or other
  dependency support is also required.

## Verified Workflow

### Quick Reference

```js
// Code action on a recurring trigger. No model runs on a no-match check.
const headers = { Accept: "application/json" };
const ids = [];

// 1. Scoped view. Filter item types; collections can hold papers or other items.
const collection = await fetch("<hub>/api/collections/<owner>/<collection>", { headers });
if (collection.ok) {
  for (const item of (await collection.json()).items || []) {
    if (item.type === "model" && item.id) ids.push(item.id);
  }
}

// 2. Source-wide view. It can see a publication before the collection is updated.
const listing = await fetch("<hub>/api/models?author=<owner>&search=<family>&limit=50", { headers });
if (listing.ok) {
  for (const model of (await listing.json()) || []) {
    const id = model && (model.modelId || model.id);
    if (id) ids.push(id);
  }
}

// 3. Normalized predicate. Match one target, not a sibling version.
const hits = [...new Set(ids)].filter((id) =>
  /<target-family-with-optional-separators>/i.test(id)
);
if (hits.length === 0) return; // quiet; keep the watcher active

// 4. Match: stop the watcher and send one self-contained implementation brief.
return {
  done: true,
  send: {
    prompt: "<target id, detection time, source link, blocked checklist, dependency gate>"
  }
};
```

### Suggested Approach

1. **Use a code or script action for the wait.** A model-free code action
   polls the source on each trigger and returns no output when the item is
   absent. A prompt action wakes a model on every interval and creates repeated
   status noise.

2. **Query both the scoped view and the source-wide view.** A collection
   endpoint can lag the organization listing. Fetch the collection items and
   the organization search or listing. Filter collection items by type: a
   collection can include papers or other non-model entries that share the
   item array. Use the model search endpoint or a created-at sorted listing to
   detect a publication that the collection does not yet list.

3. **Normalize the target predicate.** Match the model id without case
   sensitivity and allow common separators such as hyphen, dot, underscore,
   or space between name segments. Keep the target tokens distinct so that a
   sibling version or another variant does not match.

4. **Keep no-match and failure runs silent.** Return nothing when the item is
   absent. Return nothing on a fetch or parse failure and do not return
   `done`; the next interval retries. Do not send "no change" messages. A
   temporary network error must not stop the watcher.

5. **Make the match handoff complete and idempotent.** On a match, return
   `done: true` with one send to stop the watcher. Include the matched id,
   detection time, source link, the blocked issue or scaffold, and the ordered
   implementation or activation steps. The receiver must not need this
   conversation. For a model release, require both the published immutable
   checkpoint revision and serving-engine support for the new architecture
   before you unblock activation or claim it. See
   [prepublication model enablement](prepublication-model-enablement-scaffold.md)
   and
   [model version retarget](model-version-retarget-issue-tracked-enablement.md).

6. **Select a delivery target that outlives the wait.** A send that names one
   session id fails if that session is removed before the match. A rejected
   send commits neither its state nor `done`, so the watcher stays active and
   fails at each later interval. For waits of days or weeks, target a fresh
   agent or another durable delivery path, or verify delivery when the match
   occurs. See
   [agent session broadcast delivery verification](agent-session-broadcast-delivery-verification.md)
   and
   [detached launch survives harness restart](detached-launch-survives-harness-restart.md).

7. **Keep one watcher for each condition.** When the user asks for a different
   interval, update the existing trigger. Do not add a second watcher with the
   same predicate; two watchers can each send a follow-up for one match.
   Updating the trigger also preserves the run history.

8. **Verify silence, schedule health, and the predicate.** Confirm the trigger,
   time zone, next due time, and active status. Inspect the run count, last run
   time, and outcome after intervals. A quiet run still reports `fired`; a
   `late` outcome shows a missed schedule slot, not a detection result. Test
   the predicate against a positive id and against sibling or non-model ids.
   State the verification limit when the live event has not occurred.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Bind a long-delay watcher to the originating session | Older scheduled prompts stored one session identifier as the delivery target. | The target session was removed before delivery. The send was rejected with a missing-session message. A rejected send commits neither state nor `done`, so the watcher failed again at each interval. | Use a delivery target that outlives the wait, or start a fresh agent on a match. |

The live match-to-handoff path was not exercised in this task, so no other
failed match attempt is recorded. The dual-source query and normalized
predicate are design rules from the observed API shape, not recovery steps from
a miss.

## Results & Parameters

### Configuration

```yaml
watcher:
  action: code_or_script
  trigger:
    type: every
    every: 1 hour
  sources:
    - /api/collections/<owner>/<collection>
    - /api/models?author=<owner>&search=<family>&limit=50
  match_rule: case-insensitive id regex with optional . - _ or space separators
  no_match: return nothing
  fetch_error: return nothing without done
  match:
    done: true
    sends: 1
    prompt: target id + time + source + blocked checklist + dependency gate
  delivery_target: fresh agent or durable target that outlives the originating session
verification:
  no_match_cycles_observed: ">40 hourly runs over several days"
  live_match_handoff: not_exercised
```

### Expected Output

- No-match runs show a `fired` outcome with no output and no model wake-up.
- A fetch failure leaves the watcher active for retry and produces no false
  match or follow-up.
- A match run returns `done: true`, stops the watcher, and sends one brief.
- When the target is a model, the brief requires the checkpoint revision and
  engine support before activation.
- A missing delivery target is visible as a failed outcome in the watcher
  record, not as an ignored match.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Recurring public model-release watcher | A model-hub collection watcher changed from an 8-hour to an hourly interval and stayed quiet for more than 40 consecutive no-match runs over several days. The target did not drop, so the live match path stayed unverified. | [Supporting evidence](./external-release-watch-automation.notes.md) |

## References

- [Prepublication model enablement scaffold](prepublication-model-enablement-scaffold.md) — assumed configuration and non-claims before checkpoint and engine support exist.
- [Model version retarget for issue-tracked enablement](model-version-retarget-issue-tracked-enablement.md) — pin an immutable model-hub revision when a checkpoint is published.
- [Agent session broadcast delivery verification](agent-session-broadcast-delivery-verification.md) — prove that a scheduled prompt targets a live session and starts work.
- [Detached launch survives harness restart](detached-launch-survives-harness-restart.md) — keep follow-up work independent of the originating session.
- [Periodic task scheduler fallback chain](periodic-task-scheduler-fallback-chain.md) — alternative cadence mechanisms when the host scheduler is unavailable.
