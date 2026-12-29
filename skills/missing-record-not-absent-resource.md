---
name: missing-record-not-absent-resource
description: "Treat a missing, unrecorded, or untracked ledger record as a claim about the tracking daemon's memory, not about the resource. Use when: (1) a teardown or cleanup no-ops on an unknown record but the resource stays blocked, (2) you are about to attribute a conflict to a workload the ledger no longer names, (3) a successor daemon starts with empty in-memory records, or (4) an orphaned process from an earlier generation may hold a node resource."
category: debugging
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags: [ledger-record, stale-record, attribution, orphan-process, successor-daemon, node-resource, scheduler-accounting, red-herring, diagnosis, read-only-first]
---

# A Missing Ledger Record Is Not an Absent Resource

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Decide what a missing or "unrecorded" ledger record can prove before you attribute a resource conflict. |
| **Outcome** | Operational. A blocked port was first attributed to a record marked unrecorded. Scheduler accounting and step-log timestamps showed that record's process had ended on another node hours earlier. The real holder was external to the ledger. |

## When to Use

- A teardown, drain, or cleanup command no-ops with "unrecorded", "unknown", or "not tracked", but the resource (port, slot, lock) stays blocked.
- You are about to name a workload as the holder of a conflict because the ledger stopped tracking it.
- A daemon or service generation was replaced, and its in-memory records died with it.
- A resource is blocked on a node where your tracking system shows nothing running.

This entry decides what the ledger can and cannot prove about a holder. It does not cover holder identification itself; step 5 points to the resource-level check that replaces the ledger.

## Verified Workflow

### Quick Reference

```bash
# What ran where, and when — per generation of the workload's scheduler job.
sacct -j <job-id> -o JobID,State,Start,End,NodeList -n
# What is on the node now, for every user.
squeue -w <node> -o "%.12i %.14u %.40j %.8T %.11M"
# When did each replica step of the workload really end?
ls -la --time-style=+%Y-%m-%dT%H:%M <daemon-dir>/step-*.log
```

### Suggested Approach

1. Separate the two claims. "The current daemon has no record" is a claim about the daemon's memory. "Nothing holds the resource" is a claim about the world. A missing record supports only the first.
2. Establish the record's era. Which job generation launched it, on which node, and when did its step log last move? Compare against scheduler accounting: state, start, and end per generation.
3. Test whether the record's process can still exist. In-memory records die with the daemon process. A job generation can end by cancel, preemption, or crash while an engine process or container leaks on the node. A successor daemon starts empty; it inherits nothing.
4. Timeline the block. First failed access attempt vs. record era vs. node history. If the block predates the record, or survives its end on another node, the record is a red herring.
5. Identify the actual holder from the resource, not the ledger. For ports, read socket state in all states; empty tool output means invisible, not absent. Escalate to privileged identification when unprivileged tools return nothing.
6. Hand the recovery decision to the resource's owner with options: reap the orphan (needs node access), move the workload to another node or resource, or free the resource. Do not restart-loop a daemon against a held resource; every retry fails the same way, and backoff only delays the same outcome.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attribute the block to the tracked workload | The most recent record marked "unrecorded" was treated as the orphaned holder of a blocked port. | Scheduler accounting and step-log timestamps showed that record's step had ended on another node seven hours earlier. | A missing record is a memory claim. Timeline the record's node and era before attributing. |
| Assume the successor daemon knows the predecessor's state | The new daemon received a teardown for a replica it had never launched and no-op'd; the diagnosis expected it to reap the old engine. | In-memory step records die with the daemon job; the successor's dictionary was empty by design. | State inheritance requires a persistent store. Verify what the successor actually knows before designing recovery. |

## Results & Parameters

### Configuration

No configuration. The copyable parameters are the decision rows:

```text
ledger says "unrecorded"              -> current daemon memory is empty; world claim unknown
record's step ended on node B         -> record's era closed on B; check B's holder separately
resource still blocked after both     -> holder is external to the ledger; identify from the resource
```

### Expected Output

- Attribution names the node and era where the holder actually lives, backed by scheduler accounting and log timestamps.
- Cleanup targets the real holder, or the owner chooses move or free with evidence.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-model inference gateway | Donation-slot diagnosis on a shared compute node, December 2026 | Eight launch attempts failed against a blocked port. The "unrecorded" record first misdirected attribution; its step had ended on another node seven hours earlier. The holder was an external socket owner invisible to unprivileged tools. See [notes](missing-record-not-absent-resource.notes.md). |

## References

- [Serving pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md) — scheduler-accounting classification for replica loss and launch failures.
- [Pool down drains donation holders](pool-down-drains-donation-holders.md) — donation-holder lifecycle around pool operations.