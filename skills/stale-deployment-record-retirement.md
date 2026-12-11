---
name: stale-deployment-record-retirement
description: "Retire the stale records of a renamed or superseded model in an installer-managed deployment tree. Use when a rename moves the live model to a canonical spelling while the tree keeps the retired spelling, and the stale records point at a missing weights tree or a wrong topology."
category: tooling
date: 2026-12-07
version: "1.1.0"
user-invocable: false
tags: [deployment-tree, records, rename, retirement, equivalence, release-refresh]
---

# Stale deployment record retirement

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Remove the stale records left for a retired name from an installer-managed deployment tree, without touching the canonical record. |
| **Outcome** | Operational: the stale records were retired behind a backup, the tree carried the canonical spelling, and the release process was left the owner of the tree refresh. |

## When to Use

- A rename or re-registration moved a model to a canonical spelling and the repo surfaces were updated, but the installer-managed tree still carries records for the retired spelling.
- A stale recipe record points at a missing weights tree or pins the wrong topology.
- A stale desired-state record claims replicas or a load hold that a missing serving pool never realizes.
- A client shows the retired spelling as down (no ready replica) while the canonical spelling answers. The public model list still advertises the retired name, and a user can select it by mistake.

Do not use this lesson for a record in a repo-controlled tree or a record that still serves live traffic. The canonical record is never removed, edited, or duplicated.

## Verified Workflow

### Quick Reference

```text
1. Search the whole tree. List every file that names the retired spelling
   and every file that contains it.
2. Split the list into live records (policy record, recipe record,
   registration record, pool records) and frozen history (logs, audits,
   ledgers, snapshots). Only live records are in scope.
3. Verify the canonical record carries equivalent settings: the same source
   revision and checkpoint, the same slot cost and bounds, the same serving
   profile, and a live or declared serving state.
4. Confirm the owner has instructed the removal. Without that instruction,
   stop and report.
5. Back up the live records to a scratch location outside the tree.
6. Remove only the live records. Leave frozen history untouched.
7. Confirm the tree now carries the canonical spelling and that the status
   reflects the canonical state.
8. Let the release carry any tree refresh. Do not seed new records in place.
```

### Suggested Approach

0. Triage a "model is down" report first. Compare the exact model ID in the
   client with the canonical ID. Send one request to each through the same
   gateway. If the canonical ID answers and the reported ID is a retired
   spelling, the cause is the stale name in the list, not an outage. Tell
   the user the canonical ID, then retire the stale records.
1. Detect the stale records. Search the tree for the retired spelling. Do
   not trust the directory layout alone; the record can live under a
   different directory name than the model it serves. Group the hits by
   record kind: policy record, recipe record, registration record, and pool
   records (desired, status, retry, applied). Logs, audits, ledgers, and
   snapshot files are frozen history; leave them.
2. Distinguish absent from stale. A canonical record whose pool is absent
   or floor-breached is still the canonical record; do not use its failure
   as a reason to delete the canonical file or to re-register under the
   stale name.
3. Verify equivalence before any removal. Compare the canonical record
   against the stale one: same source revision and checkpoint, same bounds
   and slot cost, same serving profile. When the canonical record carries
   the same seed and the same serving identity, the stale record is fully
   superseded and safe to retire. A mismatch is a stop condition, not a
   cleanup target.
4. Require the owner's instruction. Installer-managed shared records carry
   an ownership boundary that a generic user does not cross by default.
   The explicit instruction (for example, "remove the stale records as long
   as the canonical record has equivalent settings") is what authorizes
   the removal. Absent it, stop and report; do not rename or repair the
   stale record to reach a convenient state.
5. Back up before deleting. Copy the live records to a scratch location
   outside the tree and note the backup path in the report. Do not delete
   before the backup exists.
6. Remove the live records only. Do not delete a frozen log, an audit, a
   ledger, a snapshot, or a historical verdict. Frozen history is never
   duplicated into the retirement path.
7. Verify after the removal: the tree carries the canonical spelling, the
   stale spelling appears only in frozen history, and the status reads the
   canonical state. Also read the public model list again, after the
   service refreshes it. A typed retire command can delete the recipe and
   the pin but leave a separate registration record, and that record keeps
   the retired name advertised as unknown. If the name stays, find the
   record that keeps it. Do not delete a registration record by hand when
   the admin tool has no verb for it. Report the leftover and file the gap
   against the tool instead.
8. Let the release carry the refresh. Hand-re-seeding new records in place
   duplicates the installer and leaves the tree inconsistent with the
   release. The release process re-seeds the tree from the canonical
   source; a stale record removed by hand simply does not come back.
9. Report every removed file and every frozen file you kept.

### Scope and limits

- Frozen history (logs, audits, ledgers, snapshots, verdicts) is never in
  scope and is never deleted or copied into the retirement path.
- The canonical record is never removed or edited. Removing the canonical
  record is a release action, not a cleanup action.
- A local checkout can be stale about both the identity of the file and
  its contents. Re-check the records against the live tree before the
  removal.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | ---------------- | ---------------- |
| N/A | No failed approach was exercised in the verified case. The direct approach (verify, back up, remove) succeeded without incident. | Not reproduced: the failure branches are the ones this lesson exists to prevent, not attempts that ran. | State the limit honestly: the removal branches are rules, not reproduced failures. Do not claim a retry, patch, or rollback was tried. |
| Retire command | Ran the typed retire command for each retired spelling and treated its "retired" message as proof. | One retired name stayed in the public list as unknown, because a separate registration record remained. | Read the public list again after the retire. A tool message does not prove the list is clean. |

## Results & Parameters

### Configuration

No configuration is required. This lesson changes a procedure, not values.

### Expected Output

- The tree carries the canonical spelling only; the stale spelling appears
  only in frozen history.
- The canonical record and pool are intact and serve.
- The stale records are gone behind a backup with a path in the report.
- The release process owns any tree refresh.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An installer-managed deployment tree | A renamed model with stale records beside a canonical serving pool | The stale records were retired behind a backup; the status read the canonical state. See [notes](stale-deployment-record-retirement.notes.md). |

## References

- [Canonical visible naming](canonical-visible-naming.md) — the repo-side rename that this retirement completes
