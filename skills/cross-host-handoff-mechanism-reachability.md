---
name: cross-host-handoff-mechanism-reachability
description: "Deliver a prepared multi-step mechanism (patched checkout, helper scripts, receipts) to an executor lane on another host, and keep the executed mechanism equal to the planned one. Use when (1) a runbook segment is handed to another agent session, operator, or lane whose shell runs on a different host from the preparing host, (2) the handoff includes prepared executable artifacts, not only text, (3) a downstream consumer requires a specific mechanism (for example an in-place handoff that keeps the allocation) and not only the end state, (4) an audit must show the executed mechanism matches the plan from allocation or receipt records, or (5) a lane reports an outcome complete while a mechanism step remains unverified."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [handoff, cross-host, shared-storage, executor-precondition, mechanism-deviation, allocation-identity, control-receipt, deploy-runbook, silent-substitution]
---

# Cross-Host Handoff: Reachable Mechanism Artifacts and Recorded Deviation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Hand a prepared multi-step mechanism to an executor on another host so the executed mechanism stays equal to the planned one, or the deviation is explicit and accepted. |
| **Outcome** | Operational. The outcome shipped, but the receiving lane on another host could not see the prepared mechanism left in node-local scratch, so it used a colder mechanism. An audit from scheduler records found the deviation after the fact. |

A runbook plan can require both an end state and a mechanism (for example: new
release serving, and the old allocation kept through an in-place restart). A
prepared mechanism is an executable artifact: a patched checkout, helper
scripts, receipts. It is not text in a handoff post. When the preparing host
keeps it in a node-local directory, the executor on another host cannot read
it. The executor then substitutes a mechanism that works from its own host,
and the substitution is silent unless someone compares records.

## When to Use

- A runbook segment is handed to another agent session, operator, or lane that
  runs on a different host from the preparing host.
- The handoff includes prepared executable artifacts (patched checkout, helper
  scripts, environment files, receipts), not only instructions.
- The platform offers two mechanisms to one end state (in-place restart with
  the same allocation, or cold stop and new allocation) and a criterion names
  one of them.
- The receiving lane cannot read a prepared artifact, or the executor must
  start a critical step without the prepared tooling.
- Post-cutover verification must separate "the end state is correct" from
  "the planned mechanism ran".

## Verified Workflow

### Quick Reference

```bash
# Preparing host: put handoff artifacts where every executor host can read them.
handoff_root=<shared path readable on every executor host>

# Receiving host, before step 1 (precondition check from the executor's host):
test -r "$handoff_root/patched-checkout" &&
  PYTHONPATH="$handoff_root/patched-checkout/src" \
    "$handoff_root/patched-checkout/.venv/bin/python" -c 'import patched_module'
# If the check fails: stop and report a blocked precondition. Do not substitute
# a different mechanism while the plan names this one.

# Audit from mechanism records, not from serving state alone:
# in-place restart -> same allocation id, rotated generation, control receipt
# cold restart     -> new allocation id
```

### Suggested Approach

1. **Place the mechanism artifact on storage all executor hosts read.** A
   scratch directory on the preparing host is node-local. The receiving host
   does not see a copy; it sees a missing path. Apply the placement and
   cleanup rules in [slurm-multi-stage-workspace-lifecycle](slurm-multi-stage-workspace-lifecycle.md).
   A detached checkout created with a host-local temporary path is such an
   artifact.

2. **Name exact artifact paths in the handoff record.** The receiver must be
   able to open them without guessing. State which command the artifact
   enables and how a cheap proof shows that the patch is loaded.

3. **Make reachability a step-0 precondition of the receiver.** The receiving
   executor runs the read and import check from its own host before the first
   mutating step, and reports the result. A receiver that cannot reach the
   prepared artifact reports a blocked precondition.

4. **Do not silently substitute a different mechanism.** If the plan's
   mechanism cannot run, the receiver stops and names the blocker. A colder
   path replaces it only with the owner's acceptance of the changed outcome
   (see [bluegreen-reload-candidate-worker-replay](bluegreen-reload-candidate-worker-replay.md)
   for cold-path acceptance). A silent substitution changes a success
   criterion without a decision.

5. **Audit the mechanism from records.** Serving state proves the end state,
   not the path. Compare the planned mechanism's record (same allocation
   identity, rotated generation, activation receipt) with scheduler
   accounting and observation records. Report a mismatch with its records and
   close the item as delivered with a recorded deviation when the owner
   accepts it; see [campaign-handoff-prompt-authoring](campaign-handoff-prompt-authoring.md)
   for keeping the handoff record current.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Leave the prepared mechanism in local scratch | The preparing lane built a patched checkout under the host-local temporary directory and named its path in the handoff post | The receiving lane ran on another host; the path did not exist there. It completed the cutover with its own procedure (cancel and new allocation) | A path in a handoff is not an artifact. Confirm existence and readability from the executor's host. |
| Treat the serving outcome as proof of the mechanism | The closure audit started from "new release serving" and an earlier lane sweep | The end state was green while the executed mechanism was the unaccepted cold path. The deviation surfaced only in scheduler accounting (old allocation cancelled, new allocation created) | Compare allocation and generation records for mechanism claims. |
| Expect the receiver to notice the missing mechanism | The handoff text named the in-place mechanism, but no receiver-side readback was required | The receiver substituted a working path without flagging the planned one as unavailable | Make reachability a receiver-side step-0 check and a stop gate. |

## Results & Parameters

### Configuration

```yaml
handoff:
  artifact_root: <shared storage readable by preparing and executing hosts>
  receiver_precheck:
    - test -r <artifact_root>/<artifact>
    - run the artifact's cheap proof from the executor host
  on_precheck_failure: stop-and-report
  mechanism_proof:
    in_place: [same allocation id, rotated generation, control receipt]
    cold: [new allocation id]
```

### Expected Output

- The receiver's precondition check passes from the executor host.
- The executed mechanism record matches the plan, or the deviation is recorded
  and accepted by the owner.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| N/A (generalized) | Multi-host production handoff | Live handoff across two hosts; see [notes](cross-host-handoff-mechanism-reachability.notes.md). |

## References

- [slurm-multi-stage-workspace-lifecycle](slurm-multi-stage-workspace-lifecycle.md) — the shared-storage placement and cleanup rules that this skill defers to.
- [bluegreen-reload-candidate-worker-replay](bluegreen-reload-candidate-worker-replay.md) — the in-place reload mechanics and the cold-path acceptance rule.
- [campaign-handoff-prompt-authoring](campaign-handoff-prompt-authoring.md) — composing the handoff record and keeping it current.
- [runbook-step-chain-contract-validation](runbook-step-chain-contract-validation.md) — the step-contract rehearsal pattern for ordered runbook scripts.
