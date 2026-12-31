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

## Evidence from the outage batch coordinator (2026-12-17/18)

- Candidate set: 327 top-level sessions across five stores on three hosts after a multi-cluster outage. After the same-title-and-directory and same-worktree deduplication, the batch queued 164 sessions. Ten sessions were blocked because their recorded directory was missing; most collapsed targets were duplicate titles or a newer session in the same worktree.
- Readiness: the cluster status reported `gateway_available=true` and a live replica for the target model, while `/v1/chat/completions` returned HTTP 503 `serving_set_unavailable`. The model list endpoint returned 503 on the next poll after one good completion. The coordinator waited for three consecutive completion probes at least two minutes apart before the first send.
- Delivery proof: a running session on one host had zero `session_message` rows because its transcript was compacted. The message-table harvest marked the prompt undelivered after five minutes and queued a retry with the same message ID. The session row showed `time_busy > time_idle`, so the correct state was running. The retry used the same message ID, so the API returned the original item instead of adding a second.
- Concurrency cap: the first implementation checked the running cap before harvesting. Stale `sent` entries stayed counted for about 50 minutes while one turn had completed and another had moved to running. Moving harvest before the cap check freed slots and completed the queue.
- Host circuit: a host store returned HTTP 500 on every model-switch call with SQLite `database disk image is malformed`. Without a circuit, the loop tried all queued targets on that host. A three-failure circuit blocked the host; other hosts continued. A manual unblock raced a scheduled pass that had loaded the old state, and the scheduled save restored the block. An exclusive lock plus reloading state inside the lock fixed the race.
- Model substitution: one host could not serve the target model. Its single queued session used a live host-local model, and the queue recorded the substitution. The send path did not prompt after a failed model switch.
- Store recovery: two hosts had corrupt SQLite stores. The repair path is in [tooling-opencode-v2-corrupt-db-recovery](tooling-opencode-v2-corrupt-db-recovery.md). After the repair, the blocked host resumed with four concurrent turns. A session that was already active after the restore was tracked instead of prompted again.
- External coordinator overlap: the user and another coordinator had already continued several local sessions. The remaining local queue items were marked skipped to prevent duplicate prompts; the ordered session rows and the store state showed recent user continuation messages.

## Evidence from the outage batch recovery continuation (2026-12-19)

- One host's managed service registration was replaced when an interactive client started. The live server stayed healthy inside a long-lived scheduler allocation on a compute node and listened only on loopback there. The host's login node had no such process and no listener on the port.
- The coordinator called the loopback URL through SSH to the login node. Each call failed with connection refused. After the host circuit opened, the queued targets spent their attempts and were marked blocked.
- The completion check treated blocked as a terminal state. It wrote a done record and sent an all-done notification while 142 targets were still resumable. The server did not restart; only the API transport changed to run a scheduler step inside the owning allocation.
- After the transport fix, 141 targets were reset to pending (one was skipped because the user already continued it), the false done record was removed, and four targets were sent. The remaining targets continued on later passes.
- A pass that fails before the target receives the prompt (connection refused, model-switch failure) must not consume the target retry budget or make the target terminal.

## Evidence from the certificate-expiry batch (2026-12-31)

- Eleven targeted sessions were interrupted mid-work when a cluster certificate expired and the gateway became unhealthy. The certificate was renewed before the batch; all sends ran inside the renewed validity window.
- Per-lane forge checks before send excluded five families whose work was already terminal or superseded: a merged pull-request family, a superseded implement lane with a dedicated recovery lane, and review lanes whose worktrees were deleted.
- Launch-time busy re-check: one target was resumed externally between candidate inventory and fan-out. The launcher's launch-time re-check found it busy and skipped it; without the re-check, a duplicate worker would have started.
- Guard fail-closed: a launcher guard query contained an operator-precedence bug. SQLite binds `||` tighter than `>`, so the guard expression compared a timestamp against a concatenated string and resolved the directory field to a comparison result. The fail-closed directory guard skipped the send instead of delivering into a bad path. The fix was parentheses; the probe was re-run before fan-out.
- Verify-then-stop: four head-bound review subagents whose recorded review heads had moved, or whose pull requests had merged, stopped without changing any PR state and reported the current heads and merge states. Each became a cheap state reporter instead of a wrong-head reviewer.
- Delivery proof: each target showed a busy transition at its launch time plus new message rows; the count of live resume processes matched the busy set at sweep.
