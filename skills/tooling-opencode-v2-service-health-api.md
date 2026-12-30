---
name: tooling-opencode-v2-service-health-api
description: "Diagnose a running OpenCode V2 service read-only through its HTTP API before you blame the database or restart anything. Use when: (1) history, sessions, or a project look missing and you must decide between a client fault, a stale server process, and lost data; (2) you need proof of what the running service can serve without a restart; (3) you script health checks against a live instance; or (4) the API returns stale session metadata that disagrees with a newer database row, or a restart refreshes API reads while the file still reports malformed."
category: tooling
date: 2026-10-30
version: "1.1.0"
user-invocable: false
tags: [opencode, http-api, diagnostics, service-health, read-only, sqlite, stale-metadata, service-restart]
---

# OpenCode V2 service health through the HTTP API

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-30 |
| **Objective** | Decide, before you blame the database or recover data, whether missing history or stale metadata comes from the client, a stale server process, or the database. |
| **Outcome** | Successful. Read-only API probes proved that the service served a project and its history while the server log repeated SQLite malformed errors. This cancelled a destructive recovery of an intact database. In a second verified incident, a restart refreshed API metadata that disagreed with the database rows, but the file stayed malformed. Verified against OpenCode v2.1.x and a shared-WAL OpenCode V2 instance. |

## When to Use

- The product shows no history, a missing project, or database errors, and you must choose between "restart the client", "restart the service", and "recover the database".
- A server log repeats SQLite errors and you must show what the running process can still serve before you repair or replace data.
- You must script a health check against a live instance and need the exact endpoints and authentication.
- The API returns old session metadata, such as a title, while the session row in the database holds the newer value.
- A service restart refreshed the API response, and you must decide whether the database file is also sound.

Do not use the API probes in this workflow to change state. Use GET requests only; they are safe while sessions run. A service restart or a file recovery is a separate action. Snapshot a suspect WAL file set before you stop the service, then follow [tooling-opencode-v2-corrupt-db-recovery](tooling-opencode-v2-corrupt-db-recovery.md).

## Verified Workflow

### Quick Reference

```bash
SVC=~/.local/state/opencode/service.json          # url, pid, password, version
URL=$(python3 -c "import json;print(json.load(open('$SVC'))['url'])")
PW=$(python3 -c "import json;print(json.load(open('$SVC'))['password'])")
curl -s -u "opencode:$PW" "$URL/api/project"                                  # known projects
curl -s -u "opencode:$PW" "$URL/api/session?directory=<abs project path>&limit=5"
curl -s -u "opencode:$PW" "$URL/api/session/<session-id>/message?limit=3"     # transcript proof
```

Basic auth is required: `-u "opencode:<password from service.json>"`.

| Rule | Reason |
| --- | --- |
| Compare the exact row value, not only table counts | The API can return `200` with stale metadata while the database row already holds the new value |
| Treat a restart as a metadata refresh, not a file repair | A restart can make the API match the rows while `PRAGMA integrity_check` still reports malformed pages |

### Suggested Approach

1. **Read the service file, then confirm the process.** The state file gives the base URL, the serving PID, the password, and the version. Check that the PID is alive. A file whose PID is gone describes a dead instance; treat the file as stale, not as evidence.
2. **Authenticate with basic auth, not a bearer token.** A bearer header or a custom password header returns `401` with `Authentication required`. The same password works as an HTTP basic password with any username. This one detail decides whether a probe works at all.
3. **Judge the body, not the status code.** Paths outside `/api/*` return the single-page application with HTTP `200`. A green status can hide a wrong path. Success is a JSON body with the expected shape; unknown `/api/*` paths return a JSON `404`.
4. **Split the fault with a three-way comparison.** Compare what the API serves, what the database file holds (`SELECT count(*)` per key table, plus the exact row value for metadata such as a session title), and what the client displays. Service and database agree but the client shows nothing: a client or transport fault. The database holds rows but the API errors: a server-side fault, often a stale process reading a changed schema. The database row holds a new value but the API returns the old value with `200`: stale served metadata, not a failed write. Both are empty: data loss.
5. **Pair the API proof with a file-integrity proof.** `PRAGMA integrity_check` shows the file is sound; the API shows the product can serve it. Together they justify or cancel a destructive recovery. A restart can refresh API metadata while `integrity_check` still returns errors, so do not use the refreshed API read as proof that the file is sound. On a WAL database on shared or network storage, snapshot the main, `-wal`, and `-shm` files and delete the live `-shm` before a stop or restart. See [tooling-opencode-v2-corrupt-db-recovery](tooling-opencode-v2-corrupt-db-recovery.md) for the recovery path, the shared-storage stop sequence, and the stale-reader decision branch.
6. **Report what you proved, not what you assume.** An API probe that returns the expected sessions is evidence that history is servable. Keep the probes read-only so the evidence stays valid while you decide. Report the API readback and the file-integrity result as separate evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Bearer token from the service file | Sent the service password as `Authorization: Bearer <password>`. | `401` with `{"_tag":"UnauthorizedError","message":"Authentication required"}`; a custom password header failed the same way. | The service expects HTTP basic auth. Use `-u "opencode:<password>"`. |
| Trusted HTTP status alone | Probed a project path without the `/api` prefix and got `200`. | The body was the web application HTML, not data. The path was wrong and the check proved nothing. | Only `/api/*` paths return data. Verify the JSON shape of the body. |
| Treated stale API metadata as a failed database write | The API returned old session titles with `200` after the database rows already held the new titles. | The write had completed; the running service served stale metadata until restart. A second write or a repair would treat a served-metadata fault as data loss. | Compare the exact row value with the API response. If they differ, restart the service once and probe again before any recovery. |
| Treated refreshed API metadata as a repaired file | After the restart, the API returned the new titles and the file was marked healthy. | The restart refreshed the served metadata, but `PRAGMA integrity_check` still reported page errors and message reads still failed with `database disk image is malformed`. | Keep the API readback and the file-integrity proof separate. A metadata refresh does not repair a corrupt file. |

## Results & Parameters

### Configuration

| Endpoint | Returns | Use |
| --------- | --------- | --------- |
| `/api/project` | JSON array of projects (`id`, `canonical`, `vcs`, `time`) | Confirms the service sees the project |
| `/api/session?directory=<abs path>` | `{"data":[<session>]}`; `projectID` also works | Lists sessions for one project |
| `/api/session/<id>/message` | `{"data":[<message>]}` with content blocks | Proves a transcript is servable |

### Expected Output

- A healthy instance returns JSON for every `/api/*` probe, and the session list contains the sessions that the database holds.
- A stale-reader fault returns `500` with a SQLite error for indexed reads while point reads and the file integrity check stay clean. Restart every process of the product once; do not recover data.
- A stale served-metadata fault returns `200` with the old value while a point read of the database row holds the new value. One service restart makes the API match the row.
- When the file is corrupt, a restart can refresh the API metadata while `PRAGMA integrity_check` still reports page errors and message reads still return `database disk image is malformed`. Report the refreshed API read and the failed integrity check as separate results.
- A dead service file (PID gone) means the next client start creates a new instance; re-read the service file after any restart.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| OpenCode v2.1.x (public release) | Stale-reader incident: log repeated malformed-database errors, API served the full history, file integrity clean | [notes.md](../skills/tooling-opencode-v2-service-health-api.notes.md) |
| OpenCode V2 (public release), shared WAL storage | Stale served metadata after a database row update: the rows held the new titles, the API returned the old titles, a restart refreshed the API, and `integrity_check` still reported page errors | [notes.md](../skills/tooling-opencode-v2-service-health-api.notes.md) |

## References

- [OpenCode V2 documentation](https://opencode.ai/v2/docs/)
- Related: [tooling-opencode-v2-corrupt-db-recovery](tooling-opencode-v2-corrupt-db-recovery.md)
- Related: [tooling-opencode-v2-batch-session-messages](tooling-opencode-v2-batch-session-messages.md)
