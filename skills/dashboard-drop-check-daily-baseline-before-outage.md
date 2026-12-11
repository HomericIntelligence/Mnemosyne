---
name: dashboard-drop-check-daily-baseline-before-outage
description: "Decide whether a dashboard that suddenly shows no data is an outage or a normal low-traffic period. Use when a request-rate panel falls to near zero for hours and the owner reports missing data."
category: debugging
date: 2026-12-11
version: "1.0.0"
user-invocable: false
tags:
  - dashboard
  - observability
  - traffic-drop
  - diurnal-baseline
  - incident-triage
  - status-classes
---

# Check the Daily Baseline Before You Call a Dashboard Drop an Outage

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-11 |
| **Objective** | Separate a broken data feed from a normal low-traffic period, using read-only queries. |
| **Outcome** | Operational. The feed was healthy. The drop repeated at the same hours on the day before, and the failing traffic had fallen after a change. |

## When to Use

- A rate or throughput panel shows zero or no points for several hours, and the owner says the data stopped.
- A deploy or restart happened near the start of the drop, so the change looks like the cause.
- The panel draws a per-user or per-tenant series, and some series stop while the data source still has rows.

## Verified Workflow

### Quick Reference

```text
1. Prove the feed: the newest row in the source table is recent, and the
   ingest path has no gap. If rows exist, the feed is not the cause.
2. Compare the same hours on each of the previous two days (convert to the
   owner's local time). Count rows, distinct users, and the panel's value.
3. Split rows by status class (success, auth refusal, other client error,
   server error, no status) before and after the change.
4. Report: a repeating shape on earlier days is a normal lull; a drop that is
   new, with auth refusals or server errors, is an outage.
```

### Suggested Approach

- Convert the drop's start time to the owner's local time first. A start at the local night hour is a strong sign of a daily lull.
- A rate that is the sum of per-series values can read 0.0 for many hours while rows still arrive, so compare the rate with the row count.
- Look at what vanished, not only what stayed. Failing retry traffic often disappears after a fix and lowers the total, so the drop can mean fewer failures.
- Say what the queries cannot see. A request that is rejected before the service writes a usage row never reaches the table.
- If the drop is not a lull and the status classes show refusals, then trace the auth or routing path.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Blame the change | Treat the first deploy near the drop as the cause. | The same shape appeared on the previous day with no deploy. | Compare earlier days before you link a drop to a change. |
| Read the log for status codes | Search the access log for refusal lines. | The log had no per-request lines, only startup warnings. | Use the usage table, which stores a status per request. |

## Results & Parameters

### Configuration

- Windows: the same clock hours on the previous two days.
- Columns: row count, distinct users, panel value, and status class per hour.
- Evidence to report: the hourly table, the refusal counts, and the stated blind spot.
