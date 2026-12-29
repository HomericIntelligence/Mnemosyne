---
name: poison-pending-upload-blocks-later-data
description: "Find and fix a producer that resends one rejected payload for ever and so stops all later data. Use when: (1) one source's data stops while its other data paths stay current, (2) a sender log repeats failed and recovered lines for the same upload, (3) a stored pending payload keeps an old capture time, (4) a receiver answers HTTP 500 to a payload that its database rejects, or (5) you design a store-and-forward or retry-pending path."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [retry, store-and-forward, poison-message, head-of-line-blocking, telemetry, ingest, http-500, check-constraint, dead-letter]
---

# Poison Pending Upload Blocks Later Data

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Find why one data path stopped, restore it without losing the stored payload, and stop one bad payload from blocking later data. |
| **Outcome** | The diagnosis and the receiver fix are verified: the stored payload was accepted after the fix. A bounded-retry sender was later merged and is verified by tests; no production occurrence has exercised it. |

## When to Use

- One category of data from one source stops at a point in time, and other data from the same source stays current.
- The sender keeps one pending payload and sends it again before it sends new data.
- The sender log says only that the upload failed and then that it recovered, with no time and no reason.
- The receiver rejects a whole request in one transaction when one row is not valid.
- You design retry, spool, or store-and-forward behavior.

## Verified Workflow

### Quick Reference

```text
1. Find when the data stopped: newest stored time, per source and per category.
2. Read the RECEIVER log at that time. The sender log usually hides the reason.
3. Compare the capture time in the sender's pending payload with the time now.
4. Old capture time + same error on each attempt = one payload blocks the path.
5. Fix the receiver so that it accepts the stored payload. Keep the file.
```

### Suggested Approach

1. Treat "one category is silent, the others are current" as a blocked path, not as a down source.
2. Read the receiver log. A database constraint violation that reaches the client as HTTP 500 looks temporary to the sender, but it fails the same way on each attempt.
3. Confirm the block on the sender side: the pending payload has an old capture time, and state files that advance only after a successful upload have stopped.
4. Read the sender code to learn what happens to new samples while a payload is pending. If the sender does not queue them, expect a permanent gap and say so.
5. Prefer a receiver fix that accepts the stored payload. Do not delete the pending file first: it is the evidence, and it can be the only copy of that data.
6. After the fix, verify with new rows for the affected category and a removed pending payload. A healthy service status does not prove that data flows.
7. Then remove the design hazard. Choose at least one:
   - the receiver answers a data error with a client error that names the rejected rows, or stores the valid rows;
   - the sender moves a payload aside after a bounded number of rejections and continues with new data;
   - a metric or alert shows the age of the oldest pending payload.
8. For a bounded-retry sender:
   - count only answered HTTP errors (4xx or 5xx) for the same pending payload, and do not count transport failures;
   - store the count with the payload before the next attempt;
   - at the limit, move the payload to an owner-only rejected file (keeping the latest one is enough) and collect a fresh report in the same pass;
   - advance sender cursors and acknowledgements only after a success.
9. Know the trade-off: an outage that answers 503 also counts, so a good payload can be set aside. Keep the rejected file, and print one line when you move it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read only the sender log | Looked for the cause in the "upload failed, ignored" and "recovered" lines | The lines had no time, payload identity, or cause beyond an HTTP status, and the recovery lines made the fault look temporary | Read the receiver log and the age of the pending payload |

## Results & Parameters

### Configuration

```yaml
pending_payload:
  keep_on_data_error: true        # evidence and only copy
  max_rejections: 3               # answered HTTP errors only; then set aside
  report_oldest_age: true
receiver:
  data_error_status: 4xx          # not 500
```

### Expected Output

- The newest stored time of the affected category moves forward.
- The pending payload is gone, and the receiver log has no new errors for that upload.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A production telemetry service | One source's engine metrics stopped for several hours | A database check constraint rejected one row of a report; the cause was a ratio one float step above 1 |

## References

- [PostgreSQL check constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
