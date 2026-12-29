---
name: autoscaler-hold-trace-effective-ceiling-layers
description: "Diagnose an autoscaler that runs but does not scale out. Use when the decision log shows a hold at a ceiling, when one backlogged pool has no recent decision at all (manual target, capacity hold, or unfinished rolling operation), or when pool sizes fell after a deployment-policy handover."
category: debugging
date: 2026-12-24
version: "1.1.0"
user-invocable: false
verification: verified-local
tags:
  - autoscaling
  - diagnosis
  - effective-bound
  - configuration-layers
  - handover
  - manual-override
  - rolling-restart
  - silent-skip
---

# Autoscaler Hold: Trace the Effective Ceiling Through Every Layer

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-24 |
| **Objective** | Find why an autoscaler that is running does not add capacity. |
| **Outcome** | Operational. One cause was an outer policy layer with a low ceiling. Another was a pool that the controller skipped, with no log line, while a rolling restart could not finish. |
| **Verification** | verified-local: operational sessions and code reading; no automated test. |

## When to Use

- A user reports "autoscaling does not start", but the controller logs decisions.
- The decision log shows `hold N->N` with a reason that names a ceiling, a pending-replica limit, or a budget veto.
- Pool sizes fell in one step after a release, a policy change, or a context handover.
- The workload spec shows a high maximum, but the live pool never exceeds a small number.
- One pool has a backlog or timeouts and no recent decision line, while other pools get decisions.
- A pool stopped scaling after an operator action: a manual scale, a capacity reservation, a pause, or a rolling restart.

## Verified Workflow

### Quick Reference

1. Read the last decision lines for each pool, with their time. The hold reason names the gate that stopped the step. If there is no decision line for the backlogged pool in the window, the controller skipped it: check the skip conditions below.
2. If the reason is a ceiling, compute the effective ceiling. It is the minimum of every layer that can set one.
3. Compare the layer values with the pool size before the change. A fall in size at one timestamp points to a changed layer.
4. After you clear a blocker, confirm that a new decision appears for that pool.

### Suggested Approach

- Treat "the autoscaler is off" as a hypothesis, not a fact. First prove that decisions are made. A controller that logs `hold` is on, but it can still leave one pool out.
- **A skipped pool leaves no line.** Do not infer the gate from an old line. Read the eligibility function in the deployed revision; it lists the states that remove a pool before any decision. Then read the pool records for each state:
  - a paused, blocked, or out-of-service pool;
  - a fixed manual target. A scale command can record one, including a scale to zero, and it can then also block start-on-demand although the command help says otherwise;
  - a capacity hold or reservation that pins the count until it expires;
  - an active rolling operation, such as a restart or a bulk launch.
- **A rolling operation that cannot finish suspends scaling without limit.** This occurs when the restart path waits for one replica class and the pool runs a different class. Check that the deployed revision can restart this class before anyone starts a restart. A fix on the default branch does not help a running release.
- **Clear the blocker with the action that resumes automatic scaling.** Another fixed-count command can record a new fixed target. A resume action can leave a capacity hold in place, so read the records again. Clearing also cancels the pending operation; tell its owner.
- Separate the hold gates. Each one has a different owner and fix:
  - ceiling: bounds from configuration;
  - pending-replica limit: capacity that is still starting;
  - budget veto: fleet-wide node limit;
  - residency or cooldown: time gates that expire.
- List all layers that bound the replica count. Typical layers are the workload spec, the per-workload entry in the deployment policy, and one global per-workload cap. The code takes the minimum. A lower outer layer silently overrides a higher workload spec. Do not read only the workload spec.
- Find the active layer files from the running process, not from the default branch. A handover can change the active deployment policy while the checkout shows another value.
- Check a second, separate cause. A circuit breaker on scale-out or a missing workload file can block growth even when the ceiling is high. Look for open breakers and file-not-found errors in the same log.
- Report the layer and the value that set the bound. Do not change a production policy without the owner's approval. Offer the change as a reviewed pull request.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Read the workload spec ceiling. | The spec showed a high maximum, but the active policy capped it lower. | Compute the minimum of all layers. |
| 2 | Look for an on/off switch. | The controller was always on and made decisions. | Read the decision log before you look for a switch. |
| 3 | Run a rolling restart on a pool during a period of load. | The restart path could not replace that replica class. The operation stayed active and the controller skipped the pool without a log line, so requests queued and timed out. | Check for an unfinished operation when a pool has no decisions. |
| 4 | Set a pool to zero with a scale command and expect demand to start it. | The command recorded a fixed target, which removes the pool from automatic scaling. | Read the pool records after the command. Then resume automatic scaling. |

## Results & Parameters

### Configuration

```text
effective_ceiling = min(spec.max, policy.per_workload.max, policy.global_per_workload_cap)
effective_floor   = policy floor (or spec floor) + elastic baseline
```

A step up is allowed only when `desired < effective_ceiling`, the pending-replica limit has room, and the budget does not veto.

### Expected Output

A one-line cause that names the gate or skip condition, the layer or action that set it, its value, and the time of the change. Add any second blocker, such as an open breaker. When the pool was blocked at different times by different states, give each period.
