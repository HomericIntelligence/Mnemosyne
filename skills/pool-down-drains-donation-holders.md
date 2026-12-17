---
name: pool-down-drains-donation-holders
license: BSD-3-Clause
description: "Decide how to cycle or replace a serving pool whose replicas come from donation holders. Use when: (1) you consider a pool down or a rolling restart while donation holders serve the pool, (2) a rolling restart stays in a steady-state wait because the pool cannot reach its recorded target, (3) a down/up cycle leaves the model with 503 no-ready-replica answers and the floor holder not serving, or (4) a pool reports serving but requests queue or hang."
category: debugging
date: 2026-12-17
version: "1.0.0"
user-invocable: false
tags:
  - serving-pool
  - donation-holder
  - pool-down
  - rolling-restart
  - capacity-loss
  - replica-floor
  - queue-timeout
  - read-only-first
---
# Pool Down Drains Donation Holders

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-17 |
| **Objective** | Cycle or replace a serving pool without losing its donated capacity by surprise. |
| **Outcome** | Operational. A down/up cycle drained the only serving donation holder. The pool then answered 503 until new capacity started. |

A serving pool can run on donated nodes. The pool record does not own those nodes. A donation control job holds them. Operator verbs that change the pool service state also change the holder registrations.

## When to Use

- You plan a pool down or a rolling restart on a pool whose replicas come from donation holders.
- A rolling restart reports a steady-state wait and replaces nothing.
- After a cycle, the model answers 503 with no ready replica, and the floor holder is not serving.
- The public status summary shows the model live, but requests queue or hang.

## Verified Workflow

### Quick Reference

```bash
# Before any cycle: save the target counts.
<pool-admin-cli> pool plan capture --out BEFORE.json
# Read the pool entry from the admin status: holders, desired, live, floor state.
<pool-admin-cli> status
# Read the holder control job states.
squeue -u <service-user> -h -o "%i %T %j %N" | grep <pool>
```

The admin status needs the host that owns the operator socket. Use the operator host, not an arbitrary node.

### Suggested Approach

1. Read the holder state before you change anything: serving floor holders, queued low-priority holders, floor shortfall, queued job ids, and the desired and live counts. Save the plan file.
2. Prefer the rolling restart when the pool has at least one live replica. It keeps the recorded target and replaces replicas one at a time.
3. Read the roll phase before you wait. A roll in a steady-state wait with `remaining` equal to the target replaces nothing while the pool cannot reach that target. A pool with one live replica and a large target stays in this phase.
4. A pool down sets the pool out of service and drains its holders. A running donation control job sees its registration drain, exits, and the scheduler cancels the job. The donated nodes return to the donor.
5. A pool up with a replica count puts the pool back in service. It does not re-register the drained donation. The pool serves again only when a queued holder starts or the owner registers a new donation.
6. After a cycle, confirm the result with the admin status and one bounded request. Transitional values are: live 0, floor holder serving 0, floor shortfall positive, and a 503 no-ready-replica answer.
7. Report the capacity loss to the owner and ask for the donation decision. Do not cancel other components to clear a queue.
8. Separate a queue timeout from a hang. A request that returns 408 with a JSON error body waited in a scheduler queue. A request that returns no byte before the client timeout can come from a wedged replica. A pool that reports serving can still hang.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Rolling restart on an unsteady pool | A rolling restart with 1 live replica and a target of 25 | The roll waited for steady state and replaced nothing. | Read the roll phase. A restart is not a repair for a pool that cannot reach its target. |
| Down/up to force a cycle | A pool down, then a pool up with one replica | The down drained the serving floor donation. Its job exited and was canceled. The up did not restore it. | A down drains holders. An up does not re-register them. |
| Read the public summary only | Used the model summary that showed one live replica and the serving state | The replica accepted connections but returned no response. | Use the admin pool entry and a bounded request probe, not the summary. |

## Results & Parameters

### Configuration

```yaml
pre_cycle:
  capture: pool plan file
  read: [desired, live, floor_holder_serving, lowprio_holders, floor_shortfall]
choose:
  live_replica_and_steady: rolling restart
  restart_stuck_in_steady_state_wait: down/up only with the owner capacity decision
  hung_replica_with_serving_holder: restart first, preserve the holder
post_cycle:
  expect: [live 0, floor_holder_serving 0, 503 no ready replica]
  restore: new donation registration or a started queued holder
```

### Expected Output

- A recorded before and after plan.
- The named capacity source and its state.
- A 503 or 408 classification with the exact error body.
- An owner request when the capacity must be re-registered.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared-cluster inference deployment | Pool maintenance with donated replicas | A roll wait at a 25-replica target with 1 live replica, a down/up cycle, a canceled floor holder job, a 503 after the cycle, and a 408 from a wedged pool with a serving holder. See [notes](pool-down-drains-donation-holders.notes.md). |

## References

- [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md)
- [Inference gateway backlog with low engine load](inference-gateway-backlog-low-engine-load-diagnosis.md)
- [Host-bound admin CLI: overlap step and release tree](host-bound-admin-cli-overlap-step-release-tree.md)
