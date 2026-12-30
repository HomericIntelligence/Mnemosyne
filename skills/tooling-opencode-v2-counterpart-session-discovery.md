---
name: tooling-opencode-v2-counterpart-session-discovery
description: "Find which local OpenCode V2 session coordinates with an external agent or investigates a scheduler job. Use when the owner asks which session works with another agent or tries to run work on an account, when a handoff note or job has no proven local actor, or when near-identical session titles make a title match unsafe. Separate requester, investigator, and submitter roles before reporting ownership."
category: tooling
date: 2026-12-30
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [opencode, session, sqlite, multi-agent, handoff, counterpart, goal, liveness, external-agent, scheduler-job, attribution]
---

# OpenCode V2 Counterpart Session Discovery

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Name the local session that coordinates with an external agent or investigates a scheduler job. Distinguish that session from an external actor or the job submitter when the evidence does not bind those roles. |
| **Outcome** | Successful in two cases. Content and goal evidence bound an external-agent counterpart. A second content query bound a scheduler-job investigator while the queried session records did not bind a submitter; the report kept those roles separate. |

## When to Use

- The owner asks which session is working with another agent, or names a shared handoff directory.
- The owner asks which session tried to run work on a named scheduler account or owns a scheduler job.
- Several sessions have similar, duplicated, or auto-generated titles.
- The latest handoff note may be authored by an external account, or the job may have been submitted outside the local session store.
- A title match would select the current question-and-answer session or an idle sibling.

## Verified Workflow

### Quick Reference

```bash
DB="file:$HOME/.local/share/opencode/opencode.db?mode=ro"
SELF="${OPENCODE_SESSION_ID:?}"

# Candidate sessions by distinctive content, not by title. Search messages and
# parts: recent tool records can exist only in session_part. Run this with the
# request phrase or handoff filename first, then with a discovered job ID.
sqlite3 -separator $'\t' "$DB" "
WITH records AS (
  SELECT session_id, time_created, data FROM session_message
  UNION ALL
  SELECT session_id, time_created, data FROM session_part
)
SELECT s.id, s.title, s.directory,
       datetime(MAX(r.time_created)/1000,'unixepoch') AS last_message
FROM records r
JOIN session_v2 s ON s.id = r.session_id
WHERE r.data LIKE '%<distinctive phrase or job ID>%'
  AND s.id <> '$SELF'
GROUP BY s.id
ORDER BY MAX(r.time_created) DESC;"

# Resolve a colloquial account label and the literal scheduler job identity.
sacctmgr show assoc where user="$USER"
scontrol show job <job-id> | tr ' ' '\n' \
  | grep -E '^(JobName|UserId|Account|QOS|Partition|SubmitTime|Command|WorkDir)='

# Stated objective, when a goal record exists.
sqlite3 -separator $'\t' "$DB" "
SELECT key, json_extract(value,'$.objective'), json_extract(value,'$.status')
FROM kv
WHERE value LIKE '%\"objective\"%'
  AND key LIKE '%<session-id>%';"

# Identity proof: the first user prompt and the latest message time.
sqlite3 "$DB" "
SELECT seq, datetime(time_created/1000,'unixepoch'),
       substr(json_extract(data,'\$.text'),1,200)
FROM session_message
WHERE session_id='<session-id>' AND type='user'
ORDER BY seq LIMIT 3;"
```

### Suggested Approach

1. Search the newest handoff artifact's exact filename or a distinctive phrase in `session_message.data` and `session_part.data`. Recent assistant tool records can exist only in `session_part`; a message-only query can miss the evidence that decides attribution. Exclude the current session in both searches. For a scheduler request, start with the owner's distinctive request phrase, then search the literal account and job ID discovered from the session evidence.
2. Exclude `OPENCODE_SESSION_ID`. An auto-generated title can make the current question-and-answer session look like the target.
3. Bind by two independent signals: message content and the stated goal. A goal record is in the plugin `kv` state under a key that ends in the session ID. The key prefix can be encoded. Match the JSON `$.objective` value when a literal key search returns no rows. If no goal record exists, use the exact user request and the following investigation commands as the second signal.
4. Measure activity with `MAX(time_created)` across the message and part records. A service restart or store reconcile can touch `time_updated` on many idle sessions.
5. Check the newest handoff note's author and the local reader set. If no local session read it, the counterpart is external. Report that limit. Do not attribute the note to a title-matched local session.
6. Resolve scheduler names before drawing a negative conclusion. `squeue -A <label>` or `sacct -A <label>` tests only the literal charged account. An empty result does not disprove a session request that uses a team or model nickname. Read the user's associations with `sacctmgr`, then bind the job with the `Account`, `QOS`, and `Partition` fields in `scontrol show job`.
7. Separate job observation from job submission. A job ID in a transcript proves only that the session mentioned or inspected the job. Bind a local submitter only when a persisted tool input or shell record contains a real submit command and its matching returned job ID, with a consistent `SubmitTime` and `WorkDir`. Reject `sbatch --test-only`: its estimated job ID is not a submission receipt and can differ from the target ID in the same output. Later `squeue`, `scontrol`, or diagnostic calls identify an investigator, not the submitter. If the queried session records do not bind a submitter, report the bound investigating session and `submitter not established in the queried session records` separately. Do not cancel or mutate the job from an ownership guess.
8. Report the bound ID, title, directory, first user prompt, stated goal when present, last message time, and any external-session limit. For a scheduler case, also report the literal account, job ID and state, the evidence for each session role, and whether the submitter remains unknown.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Title match | Selected the session whose title matched the handoff topic | The current question-and-answer session had an auto-generated title from the same words. An idle sibling had a similar title. | Titles are labels. Exclude the caller and bind by message content. |
| `time_updated` recency | Read the most recently updated session row | A store reconcile stamped many idle sessions in the same minute. | Use the latest message `time_created` for activity. |
| Local-store assumption | Assumed every agent session is in the local database | The external agent ran under another account. Its row was absent, and only its note authorship was visible. | Report the external limit. Do not invent a local owner. |
| Literal scheduler-account query | Queried the colloquial account name from the owner's request | The queue and accounting results were empty because the charged account had a different name. The session-store content query still found the investigation. | Resolve the literal account from associations and job metadata; an empty alias query is not evidence that no session exists. |
| Job ID mention as submitter proof | Searched session records for the job ID and selected the matching session | The match was a later investigator whose own record said the job came from a separate attempt. No direct submission receipt was present. | Separate requester, investigator, and submitter. Require submission evidence before naming a submitter or changing the job. |
| Message-only evidence search | Searched only `session_message` for the target job ID | Later `session_part` rows held more inspection and coordination evidence that the parent rows did not contain. | Query both tables and exclude the current session in each query. |
| Probe output as a submission receipt | Matched a record that contained the target job ID and `sbatch` output | The command was `sbatch --test-only`, and the returned IDs were different estimates. It proved scheduling diagnostics, not submission. | Require an exact returned-ID match from a real submission command. Reject test-only probes. |
| Note as authority | Took the handoff note's requested mutation as approval | A note is evidence, not an authorization record. | Verify owner authority before a production change. |

## Results & Parameters

### Configuration

```yaml
store: "$HOME/.local/share/opencode/opencode.db"
access: "file:<store>?mode=ro"
session_table: session_v2
message_table: session_message
message_text: "$.text"
activity: "MAX(time_created) across session_message and session_part"
goal_table: kv
goal_objective: "$.objective"
```

### Expected Output

- One bound session ID, or an explicit `no local reader` result.
- The first user prompt matches the coordination or scheduler-investigation task.
- The latest message time is newer than the idle siblings.
- The report states whether the counterpart is local or external.
- A scheduler report distinguishes the requester, investigator, and submitter. It names the literal account and job metadata, and marks submission provenance unresolved when the queried session records contain no direct submission receipt.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Local OpenCode V2 installation | An owner asked which session coordinated with an external agent through a shared handoff | The content query and goal record bound the active local session. The newest note had no local reader, and the external session ID was absent from the local store. |
| Local OpenCode V2 installation and shared Slurm cluster | An owner asked which session tried to run work on a colloquially named account | The current session's auto-title was a false lead. Content evidence bound one investigating session and its pending job, but the queried message and part records did not bind a submitter. See [notes](tooling-opencode-v2-counterpart-session-discovery.notes.md). |

## References

- [tooling-opencode-v2-prior-session-evidence-recovery](tooling-opencode-v2-prior-session-evidence-recovery.md)
- [tooling-opencode-v2-current-session-identity-binding](tooling-opencode-v2-current-session-identity-binding.md)
- [tooling-opencode-v2-session-message-filter](tooling-opencode-v2-session-message-filter.md)
- [slurm-account-partition-discovery](slurm-account-partition-discovery.md)
- [slurm-job-content-attribution](slurm-job-content-attribution.md)
- [multi-agent-discussion-board-debugging-protocol](multi-agent-discussion-board-debugging-protocol.md)
