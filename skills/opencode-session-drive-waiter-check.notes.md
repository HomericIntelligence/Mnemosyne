# Notes: OpenCode Session Drive — Live Self-Resume Waiter Check

Supporting detail for [opencode-session-drive-waiter-check](./opencode-session-drive-waiter-check.md).
Nothing here is required to apply the skill. Host, session, model, and cluster
identifiers are omitted.

## Observed session states and decisions

One coordinator sweep followed a set of open root sessions on one host.

| State seen | Count | Decision |
| ------- | ------- | ------- |
| Idle with a live background shell watcher | 2 | No prompt; the session resumed on the shell-completion notification |
| Idle with a running child review session | 2 | No prompt; the parent resumed on the child result |
| Idle with no waiter and unfinished work | 4 | Sent one bounded continue prompt; each became active and produced new messages |
| Idle after a plan-mode response | 2 | Classified complete; no prompt |
| Idle after a finished `Done:` or learning task | 3 | Classified complete; no prompt |
| Idle with an owner-blocked report | 1 | Stopped; no prompt |
| Running but stalled on a down provider | 1 | Interrupt, model switch, and prompt |

Some sessions moved between classes during the sweep. The counts list the
states that caused a decision, not distinct sessions.

## API evidence

The local agent server CLI reached the running service without a manual
credential.

```bash
# Running set: data maps session id to {"type": "running"}.
opencode api GET /api/session/active

# Prompt returns a queued user message with delivery "steer".
opencode api POST /api/session/<id>/prompt -d '{"text":"continue — ..."}'

# Interrupt returned {"interrupted":true}; the session then left the active set.
opencode api POST /api/session/<id>/interrupt -d '{}'

# Model switch accepted the model reference with providerID, id, variant.
opencode api POST /api/session/<id>/model \
  -d '{"model":{"id":"<live-model>","providerID":"<live-provider>","variant":"default"}}'
```

A subagent child session is a row in the session store with `parent_id` equal
to the parent session. An active child is in the active set. A background
shell shows in the last assistant message tool part with metadata fields
`status: running`, `shellID`, and `pid`; the shell process was still listed
with that pid while the parent session was idle.

## Stall timeline observed

- 09:14:35: the last assistant message had a first token, and its only part was
  an empty reasoning block. No later message or part followed.
- 09:14-09:51: the provider gateway of the session model stayed down; the
  session stayed in the active set and produced no output.
- 09:51: interrupt returned `{"interrupted":true}` and the session left the
  active set. The model switch completed. The continue prompt returned a queued
  message.
- 09:51 onward: the session became active again and produced new messages on
  the new model; it later reported merged work and opened a new pull request.

## Evidence limits

- One host and one coordinator session; no repeated controlled trials.
- The active set came from the running agent server; a restart can change the
  set, so callers must re-read it at send time.
- The stalled-turn recovery used a model on a different live provider; the
  observation does not show that a model switch to the same down provider works.
