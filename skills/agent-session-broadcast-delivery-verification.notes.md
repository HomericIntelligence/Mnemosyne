# Agent Session Broadcast Delivery Verification — Notes

## Evidence from the batch that produced this lesson

- Candidate set: 74 top-level sessions in a 24-hour window across three agent hosts. The orchestrator session was excluded, which left 73 targets.
- Admission results: 57 local-server prompt admissions, 5 queue-and-resume admissions, and 11 background resumes.
- Verified delivery: 65 targets had the prompt as the latest user message and a new turn. 8 targets were discarded by authentication expiry.
- One session was already working and continued its own turn; a probe confirmed the model worked before the configuration change.

## Authentication discard

The failed turns reported these conditions in sequence:

1. The selected model was not available to the host.
2. The login had reached its time limit.
3. The host was not logged in.
4. The host asked to resend the message after the fix.

The prompt stayed in the input line but was not accepted. A retry before re-authentication failed with the same message. The host's integration files and model environment disappeared during the batch, at the same time as the failures. The batch did not modify that configuration.

## Fork behavior

A resume of a session that the host still considered running started a copy with a new session identifier. The copy then processed the prompt. The original session stayed at its failed state. Record the mapping before you send a retry, or two workers can write the same files.

## Verification queries

- Confirm the latest user message for each target in the session store.
- Confirm that a turn started after that message.
- Classify each target as running, completed, authentication discard, or prompt absent.
- Do not use the send command exit status as delivery evidence.

## Evidence from the targeted per-session batch

- Candidate set: interrupted sessions in a 48-hour window. The recorded outcome for each session was "interrupted"; no restart-specific marker existed in the store (an event table stayed empty and a wake-on-restart flag was never set), so the outcome plus the recent activity window was the best available proxy for a session stopped by an external stop.
- The directive required one prompt per session, tailored to each session's recorded work, not one blanket prompt.
- Delivery used a one-shot scheduled prompt action that targets a session ID. The acknowledgment that a prompt was queued proved admission only; the durable store must still be read to confirm the prompt became the latest user message and a new turn started.
- Two refusal classes occurred, and both were terminal for the affected targets:
  - "session in another project" — the dispatcher refused the target. The boundary is deliberate; the nudge must be routed through the target's own project. Do not bypass the boundary by writing to the session store directly.
  - "directory no longer exists" — the dispatcher refused each delivery. The recorded work was already terminal: the linked pull request had merged and its worktree was removed as post-merge cleanup. Confirm this with the forge before any retry; a missing directory is a completion signal.
- The batch was not retried after these refusals. The remaining delivered targets were verified in the store rather than by the send command exit status.
