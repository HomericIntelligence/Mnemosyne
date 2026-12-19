---
name: control-plane-allocation-move-inventory
license: BSD-3-Clause
description: "Inventory everything that lives inside an old scheduler allocation before you move a gateway or operator to a new one. Use when: (1) a control-plane service is moved to a new scheduler allocation, (2) an operator process runs the move command as a step of the old allocation, (3) tunnels, claims, public records, or keepers belong to the old allocation, (4) a new allocation cannot publish because the old record remains, or (5) a cold cutover cancels the job that also runs the operator, and later resume attempts report the operator dead or its endpoint record stale."
category: architecture
date: 2026-11-13
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [control-plane, scheduler, allocation, migration, tunnel, discovery-record, keeper, operator, cold-cutover, stale-endpoint]
---

# Control-Plane Allocation Move: Inventory First

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-13 |
| **Objective** | Move a gateway or operator to a new allocation with no piece left behind. |
| **Outcome** | Operational. The operator ran as a step of the old allocation and died with it. The old public record blocked the new publish, the database tunnel was gone so key requests stayed queued, and a person repaired each piece. The same failure occurs when a cold cutover stops the job that also runs the operator: the stop cancels the operator that must activate the release and start the gateway, and resume attempts fail until the operator runs in a standing job outside the canceled set. |

## When to Use

- A service is moved to a new scheduler allocation (planned or after expiry).
- Any helper runs as a step or child of the old allocation.
- The service publishes a discovery record, holds claims, or needs a network forward.
- A cold cutover cancels the job that also runs the operator, and later resume attempts report the operator dead, a connection refused, or a stale endpoint record.

## Verified Workflow

### Quick Reference

```text
Before: list every item inside the old allocation -> owner + start step in the new one.
        Remove the operator from every job that the cutover stops; run it in a
        standing host job that outlives the stop.
After : old record retired | new record published | tunnel listening
        | operator heartbeat fresh | keeper restarts each piece
```

### Suggested Approach

1. List all items that live inside the old allocation: the operator process (and the process that runs the move command), network forwards or tunnels, claims and leases, public discovery records, and keepers or supervisors.
2. Give each item one owner and one explicit start step in the new allocation. An item with no start step is a defect.
3. Do not run the operator as a step of an allocation that a stop or cutover cancels. For a one-time move, run it outside or start it in the new allocation. When a cold cutover cancels the lane job and then needs the operator to activate the release, start the gateway, and restore pools, put the operator in a standing host job outside the canceled job set before the stop. If the stop cancels the operator, later resumes fail with connection refused or a stale endpoint record. Start the standing operator job, confirm that it answers, and then resume the cutover.
4. Make the new publish able to replace a stale old record (compare generation or allocation id), or retire the old record in the move.
5. After the move, check each item by a positive signal: record state, tunnel listening, heartbeat age, keeper status. A queue that does not drain is a symptom of a missing tunnel or operator.
6. A keeper must restart each piece again if it dies. Do not rely on a person.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Operator as allocation step | The move command ran inside the old allocation. | The operator died when the old allocation ended. | Own the operator outside the old allocation. |
| Operator inside the canceled cutover job | Started the operator as a step of the lane job that the cold cutover stops. | The cold stop canceled the whole job, including the operator. Later resumes found no live operator and a stale endpoint record; activation, gateway start, and pool restore did not run. | Start the operator in a standing host job outside the jobs the cutover cancels before the stop. Do not retry the cutover while the operator is dead. |
| Publish over an old record | The new service published while the old record stayed. | The old record blocked the publish. | Retire or supersede the old record. |
| Move without a tunnel step | Only the service was started in the new allocation. | The database tunnel was gone; requests stayed queued. | Every forward needs a start step. |

## Results & Parameters

```yaml
move_checklist:
  inventory: [operator, tunnels, claims, discovery_records, keepers]
  per_item: [owner, start_step_in_new_allocation]
  operator_survives_stop: standing_job_outside_canceled_job_set
  verify: [old_record_retired, new_record_published, tunnel_listening, heartbeat_fresh, keeper_active]
cold_cutover:
  precondition: live operator in a standing job outside the jobs the stop cancels
  failure_signature: [operator dead after stop, connection refused, stale endpoint record, no published gateway record]
  recovery: start the standing operator job, confirm that it answers, then resume the cutover
```

### Expected Output

- A cold cutover does not cancel the operator that it needs for activation, gateway start, and pool restore.
- After the move, the discovery record, tunnel, heartbeat, and keeper show live values.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Project-neutral scheduler-backed gateway | Release and deployment session | Each piece needed a manual repair after a move. |
| Project-neutral scheduler-backed gateway | Cold cutover stopped a job that also ran the operator, 2026-12 | Activation, gateway start, and pool restore failed until the operator moved to a standing host job outside the canceled job set. |

## References

- [Scheduler service replacement identity continuity](scheduler-service-replacement-identity-continuity.md)
- [Cutover: stop the previous release daemon](cutover-stop-previous-release-daemon.md)
- [Give every service one supervision owner](service-supervision-ownership-parity.md)
