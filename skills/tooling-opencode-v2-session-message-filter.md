---
name: tooling-opencode-v2-session-message-filter
description: "Find and list OpenCode V2 sessions by the content of their stored messages, such as sessions whose last user message lacks a skill invocation, or sessions whose last assistant turn ended in an error. Use when a title filter cannot express the condition, when the last message from the human user or the outcome of the last turn is the decision input, when an invocation can be a full-sentence prompt and a delivered invocation can still fail, when a restored store's message sequence can disagree with time order, or when the result feeds a batch operation."
category: tooling
date: 2026-10-23
version: "1.2.0"
user-invocable: false
tags: [opencode, session, sqlite, message-content, last-message, error-outcome, outage-window, subagent-exclusion, invocation-forms, sequence-order]
---

# OpenCode V2 session filtering by message content

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-23 |
| **Objective** | Select the sessions whose stored messages satisfy a condition, such as a missing skill invocation in the last user message. |
| **Outcome** | Successful. Two fleet questions were answered on a live multi-hundred-session store (OpenCode v2.1.1): a list of sessions whose last user message lacked a skill invocation, and a content-plus-recency target list that fed a batch send. |

## When to Use

- A user asks which sessions satisfy a condition on message text: contains, lacks, starts with, or ends with a token.
- The last message from the human user is the decision input, not any message.
- The outcome of the last assistant turn is the decision input, such as sessions that still end in an error after an outage.
- Authorship matters: only text that the human typed counts.
- A recency condition applies, such as "no changes today".
- The selected sessions feed a follow-up action, such as a batch message.
- The store was restored, merged, or repaired, and `seq` order can disagree with creation time.
- An audit must decide whether a session already ran a skill: the invocation can be a full-sentence dispatch prompt or appear after other text, and a delivered invocation can still fail.

## Verified Workflow

### Quick Reference

```bash
# Last user message of each root session, from the live store (read-only).
# Ordered by time_created (seq as tie-breaker), so a stale sequence counter
# cannot make an old row look newest.
sqlite3 -separator $'\t' "file:$HOME/.local/share/opencode/opencode.db?mode=ro" "
WITH ranked AS (
  SELECT session_id, data,
         ROW_NUMBER() OVER (
           PARTITION BY session_id
           ORDER BY time_created DESC, seq DESC
         ) AS rn
  FROM session_message
  WHERE type = 'user'
)
SELECT s.id, s.title, s.time_updated,
       substr(json_extract(r.data, '\$.text'), 1, 120)
FROM session_v2 s
JOIN ranked r ON r.session_id = s.id AND r.rn = 1
WHERE s.parent_id IS NULL
ORDER BY s.time_updated DESC;"
```

```bash
# Root sessions whose LAST assistant turn (by time_created) ended in an error,
# from the live store (read-only). json_valid guards the rows that hold
# malformed JSON.
sqlite3 -separator $'\t' "file:$HOME/.local/share/opencode/opencode.db?mode=ro" "
WITH ranked AS (
  SELECT session_id, data, time_created,
         ROW_NUMBER() OVER (
           PARTITION BY session_id
           ORDER BY time_created DESC, seq DESC
         ) AS rn
  FROM session_message
  WHERE type = 'assistant'
)
SELECT s.id, s.title,
       datetime(r.time_created/1000,'unixepoch') AS last_err_time,
       json_extract(r.data, '\$.error.type') AS errtype
FROM session_v2 s
JOIN ranked r ON r.session_id = s.id AND r.rn = 1
WHERE s.parent_id IS NULL
  AND json_valid(r.data) = 1
  AND json_extract(r.data, '\$.finish') = 'error'
ORDER BY r.time_created DESC;"
```

### Suggested Approach

1. Open the live store read-only with the URI form `file:<db>?mode=ro`. The service keeps running, and the read gets a consistent snapshot under WAL. Do not stop the service. The transcript-export skill in References uses the same access pattern.
2. If an offline copy is necessary, copy `<db>`, `<db>-wal`, and `<db>-shm` in one operation. A copy of the main file alone is complete only after a full checkpoint; before that, it silently lacks recent transactions.
3. Restrict the message set before any content test:
   - `type = 'user'`: only text that the human sent. `synthetic` rows carry injected tool results (inspect `metadata.source`). `idle`, `compaction`, `system`, and `*-switched` rows are housekeeping rows.
   - `session_v2.parent_id IS NULL`: only root sessions. Child sessions belong to subagents, and their `user` rows contain the prompt of the parent agent. Child sessions can be the large majority of the store; without this filter, agent-authored text dominates the result.
4. Select the last message by `time_created`, with `seq` only as a tie-breaker (`ROW_NUMBER() OVER (PARTITION BY session_id ORDER BY time_created DESC, seq DESC)`). `MAX(seq)` equals the newest row only when the per-session sequence counter was never stale: a restored or merged store can hold new rows at low `seq` values underneath old history, and a repaired counter can leave gaps. If you use `MAX(seq)`, first check the invariant `event_sequence.seq >= MAX(session_message.seq)` for the session; a missing counter row is safe, and a present-but-low counter is the defect. `tooling-opencode-v2-corrupt-db-recovery` (step 9) holds the audit and repair.
5. Read the visible text with `json_extract(data, '$.text')`. It is a top-level field, not a parts array.
6. Treat a substring match on a mention token such as `@skill` as a candidate, not as proof of invocation. The token also occurs in mentions, in quoted requests, and in the request of the querying session itself. For a small result set, examine each match: an invocation starts with the token or states the invocation intent around it. A missing token is also not proof that the skill did not run: a dispatcher can send a full-sentence execution prompt that names the skill without the bare token, and the token can follow other text in the same message. Search for both forms, and adjudicate each match by its context and the turn that follows. Adjudicate the requesting session explicitly.
7. Separate a delivered invocation from a completed turn. Find the last invocation message per session, then read the first `idle` row after it and its `outcome` field. An `idle` outcome of `failed` (for example after an outage or a server restart) means the invocation is present but did not complete; the session stays a re-send candidate. A token- or prompt-only test reports these sessions as done.
8. Express recency on the epoch-millisecond columns (`time_updated`, `time_created`). Divide by 1000 for `datetime(..., 'unixepoch')`. State the day boundary (UTC or local) before you apply a "today" filter.
9. Compose the filters in SQL: the content test on the joined last row, plus the recency and authorship predicates. When the result feeds a delivery, give the candidate list to `tooling-opencode-v2-batch-session-messages` and re-derive the state at send time. Do not add send logic here.
10. To select sessions that an outage killed, filter on the turn outcome, not on message text. Read `json_extract(data, '$.finish')` and `json_extract(data, '$.error.type')` from the last `assistant` row. A session still needs revival when its last turn ends in an error; a session that already completed a later turn recovered. Guard the whole selection with `json_valid(data) = 1`: a few rows hold malformed JSON, and `json_extract` over them stops the query with a stepping error before any row returns.
11. Attribute a failure cluster to the outage with a time window, not with a title or a session name. A long-lived store holds dead sessions from many past incidents; the window is the discriminator. Bound the window with a durable outage record (a release or change record in the forge), then require the last error to fall inside it. Compare the cluster pattern against earlier incidents to confirm the attribution.
12. Classify the errors inside the window before you select. A transport-refusal or unserved-model error in the window is an outage casualty. A model-content error (an input that the model refuses) is not a casualty, even inside the window. A step interrupt that falls exactly at the outage start is a boundary case; adjudicate it against the outage record and flag it in the report.
13. Target root sessions only, and leave subagent children to their parents. Deliver the revival with `tooling-opencode-v2-batch-session-messages`, and re-derive the busy or idle state at send time.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Offline copy of the database file only | Copied `opencode.db` to scratch space, then ran the selection | The copy silently missed every transaction still in the WAL; recent sessions and messages were absent | Copy `<db>`, `<db>-wal`, and `<db>-shm` together, or skip the copy and query the live store with `mode=ro` |
| `REGEXP` word-boundary match in the `sqlite3` CLI | `text REGEXP '(^|[^a-z])@skill'` to separate invocations from mentions | The stock CLI has no REGEXP implementation; the query returned no rows and no visible error in the pipeline | Use `LIKE` to make a shortlist, then post-filter or adjudicate in the shell |
| Unscoped substring count | `LIKE '%@skill%'` over all user-type rows to count invocations | The matches included the querying session's own request (a mention, not an invocation) and subagent prompts | Apply the type, root-session, and last-row restrictions first; examine the matches that survive |
| `paste`-built SQL `IN` list | `ids | paste -sd"','"` to build `'a','b','c'` | `paste -d` cycles through its delimiter string one character at a time; the generated SQL was malformed | Quote each value first, then join with a single-character delimiter: `sed "s/.*/'&'/" | paste -sd,` |
| `json_extract` over a store with malformed rows | Selected last assistant turns by the JSON error fields, without a validity guard | A few message rows hold malformed JSON; `json_extract` stopped the whole query with a stepping error and no rows returned | Guard every JSON test with `json_valid(data) = 1` before `json_extract` reads a field |
| Bare token prefix as the only invocation form | Selected sessions with `text LIKE '@learn%'` and reported the rest as missing the invocation | Most of the candidate set had already received a full-sentence execution prompt that names the skill without the token; one session held the token after other text. The list was mostly false positives, and it hid sessions whose invocation turn failed. | Search every dispatch form (bare token and full-sentence prompt), adjudicate mid-message tokens, and read the `idle` outcome after the invocation before you classify a session as missing a completed run. |
| `MAX(seq)` selector on a restored store | Joined each session to its `MAX(seq)` row after a database merge and counter repair | New rows had landed at low `seq` values underneath old history; `MAX(seq)` returned old rows as the newest message and marked completed turns as undelivered | Check the per-session counter invariant first, and select the last message by `time_created` with `seq` as a tie-breaker; see `tooling-opencode-v2-corrupt-db-recovery` step 9. |

## Results & Parameters

### Configuration

- Store: `~/.local/share/opencode/opencode.db` (SQLite, WAL mode).
- `session_v2`: one row per session. Columns used here: `id`, `parent_id`, `title`, `time_updated` (epoch ms).
- `session_message`: one row per message. Columns used here: `session_id`, `type`, `seq`, `time_created`, `data` (JSON). Unique index on `(session_id, seq)`.
- Message text: `json_extract(data, '$.text')`. Turn outcome: `json_extract(data, '$.finish')` and `json_extract(data, '$.error.type')` on `assistant` rows. Turn result: `json_extract(data, '$.outcome')` on `idle` rows (`succeeded` or `failed`).
- Last-message selector: `time_created` descending, with `seq` as a tie-breaker. `MAX(seq)` is valid only when `event_sequence.seq >= MAX(session_message.seq)` for the session; a missing counter row is safe, and a present-but-low counter is the defect. See `tooling-opencode-v2-corrupt-db-recovery` step 9.
- Invocation tests: bare-token prefix `text LIKE '@skill%'`; full-sentence dispatch prompt that names the skill; and full-text `LIKE '%@skill%'` for mid-message tokens and mentions. Adjudicate every match and every missing-token candidate.
- Completed-invocation test: the first `idle` row after the invocation has `outcome = 'succeeded'`; `failed` means the invocation did not complete and the session stays a re-send candidate.
- Still-dead test: `json_extract(data, '$.finish') = 'error'` on the last `assistant` row, with `json_valid(data) = 1` on every JSON test.

### Expected Output

- One row per root session: session id, title, last update, and a text preview.
- A fleet with heavy subagent use returns far fewer rows than the raw session count. That ratio is a useful sanity check on the `parent_id` filter.
- The list is stable for finished sessions. Active sessions can change their last user message at any time; state the snapshot time in the report.
- On a restored store, the `MAX(seq)` selector and the `time_created` selector can disagree; a mismatch is evidence of a stale sequence counter. Stop and repair the counter before you trust sequence-based results.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Local OpenCode V2 installation (v2.1.1) | Operator request: list root sessions whose last user message lacks a skill invocation, then deliver the invocation only to the subset that a title prefix and a staleness rule selected | [notes](tooling-opencode-v2-session-message-filter.notes.md) |
| Local OpenCode V2 installation (v2.3.0) | Operator request: find the sessions that a serving-gateway cutover killed and send each one a continue command; selection joined the failure-signature cluster to the outage window and kept only the still-dead sessions | [notes](tooling-opencode-v2-session-message-filter.notes.md) |
| Local OpenCode V2 installation (v2.x, restored store) | Operator request: fleet audit of root `Done:` sessions missing a skill invocation after a bulk backfill; the candidate set included full-sentence dispatch prompts, and a restored store with repaired sequence counters | [notes](tooling-opencode-v2-session-message-filter.notes.md) |

## References

- [OpenCode V2 documentation](https://opencode.ai/v2/docs/) and the V2 troubleshooting guide (storage locations)
- [tooling-opencode-v2-batch-session-messages](tooling-opencode-v2-batch-session-messages.md) — delivery to the selected sessions
- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md) — the unserved-model error state that a cutover can leave behind
- [tooling-opencode-v2-bulk-transcript-export](tooling-opencode-v2-bulk-transcript-export.md) — the same read-only WAL access pattern for full export
- [tooling-opencode-v2-session-model-audit](tooling-opencode-v2-session-model-audit.md) — `json_extract` message-store queries for model inventory
- [tooling-opencode-v2-corrupt-db-recovery](tooling-opencode-v2-corrupt-db-recovery.md) — per-session sequence-counter audit and repair after a merge; step 9 covers the restored-store selection hazard
