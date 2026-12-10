---
name: live-record-hand-fix-typed-remediation
license: BSD-3-Clause
description: "Recover a live release that was hand-edited (for example, a pool removed from the live release record) without bypassing the service check. Use when: (1) the admin service refuses a request with a context-mismatch error whose expected and observed values are identical while the pool set underneath changed, (2) the supervisor reports the record changed while keeping the old identities, (3) a protected-tier pool shows a floor shortfall with no replica job submitted after a record edit, (4) a release cut was run for a candidate that prod has since superseded."
category: debugging
date: 2026-12-10
version: "1.0.0"
user-invocable: false
tags: [release, hand-fix, live-record, context-drift, operator-restart, gateway-restart, pool-floor, donation-holder, typed-verbs, stale-evidence]
---

# Hand-Edited Live Release Record: Typed Remediation

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-10 |
| **Objective** | Make a hand-edited live release record take effect through the typed release path, without hand-editing records past the refusal or bypassing the check. |
| **Outcome** | Operational. A live release record edited by hand (one pool removed) made every admin request refuse with identical expected/observed values; the typed operator relaunch and the gateway generation roll re-adopted the record, and the protected-tier pool then launched through its donation lane. |

A long-lived service (operator, gateway, supervisor) keeps the release identity it bound at startup. A hand-edit of the live release record changes the derived runtime identity. The service refuses or drifts on every request. The refusal is correct behavior; the edit is not.

## When to Use

- An admin request is refused with a context-mismatch error whose expected and observed context ids, release ids, and scheduler namespaces are identical, while the pool set underneath changed. The printed identity fields do not move; the derived runtime identity does.
- A submitted pool shows a floor shortfall with no replica job submitted, right after a record edit.
- The supervisor logs a context-stale or root-drift line and the health record reports the reconcile loop stalled, after the record changed underneath it.
- A release cut was run for a candidate that prod has since advanced past, and the done markers and evidence directory must not be treated as current state.

## Verified Workflow

### Quick Reference

```bash
# 1. Relaunch the operator onto the candidate tree with the hand-edited record
<release-cut CLI> run --only=<operator-step>
# 2. Roll the gateway generation so the supervisor re-binds it
<admin CLI> gateway restart
# 3. Confirm the service accepts requests again, then re-read the pool state
<admin CLI> status
```

### Suggested Approach

1. **Verify the edit on the record that the live service reads.** A hand-edit to one file (or a pool directory) is not complete. Re-load the release record with the typed loader, check the derived identity fields against the printed ones, and keep a copy of the pre-edit record somewhere outside the deployment tree.
2. **Do not retry or hand-edit around the refusal.** The service's refusal is the designed behavior. Bypassing it, re-editing the record, or inventing an identity are not remediation.
3. **Relaunch the operator onto the candidate tree with the hand-fixed record.** Use the typed release step (operator start with replace). This re-binds the service to the current record. An in-allocation restart does not re-bind the supervisor's retained context; only the relaunch does.
4. **Roll the gateway generation.** Use the typed gateway restart (in-allocation). The supervisor is part of the gateway job. The restart re-launches the supervisor processes from the current record, which is the recovery the drift line itself names.
5. **Confirm acceptance again.** After the restart, an admin status call must answer. Read the pool state only after that confirmation, not before.
6. **Expect a floor-1 pool to stay degraded until its donation lane serves.** The pool autoscaler does not submit a replica job directly for a protected tier. The floor replica goes through the donation holder lane. A `floor_shortfall` with zero `live` replicas and no queued job is the designed state until the donation lane serves, not a defect to retry.
7. **Treat a release-cut for a superseded candidate as stale.** Prod can advance (a merge, a squash) while the evidence, done markers, plan, and gateway generation still describe the older candidate. Verify `venv current` and the gateway generation against the current prod before treating release-cut evidence as live state. Re-derive setup, plan, and run for the current prod instead of reusing the stale evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ---------------- |
| Retry the pool or re-edit the record | The service refuses every request; the edit does not become live | The refusal is designed behavior and the edit is outside the typed path | Re-bind the service to the edited record, not the record to the service |
| In-allocation gateway restart alone | The supervisor keeps the retained context from startup | The supervisor re-resolves only on the bounded fingerprint and adopts only on a release-id change | Relaunch the operator first; restart the gateway after |
| Direct replica submit for the floor | The autoscaler does not submit replicas for protected tiers | The floor replica goes through the donation lane; the status never shows a job | Wait on the donation lane, then read status |
| Treat the stale release-cut evidence as current | Prod advanced past the cut; the done markers and generation still show the older tree | The evidence was for the older candidate, not the current prod | Re-derive the cut against current prod |

## Results & Parameters

### Configuration

```yaml
hand_fix:
  scope: "one file: the live release record (never pool directories, replicas, or historical artifacts)"
  scope_note: "Historical audit logs and prior evidence are not editable"
  pre_edit_backup: "a verified copy of the record outside the deployment tree"
operator_relaunch:
  mechanism: "typed release step (operator start --replace)"
  timing: "after the hand-edit, before the gateway roll"
gateway_roll:
  mechanism: "typed gateway restart (in-allocation)"
  timing: "after the operator relaunch"
floor_pool:
  launch_mode: "donation holder lane (no direct replica submit)"
  verify: "status: floor_shortfall == 0, live >= 1, gateway registration"
```

### Expected Output

- The admin service accepts requests again; an operator restart receipt confirms the candidate tree and the hand-fixed record digest.
- The supervisor health record reports healthy and current, with no stalled state.
- For a protected tier, the pool follows the donation lane: a floor shortfall clears, `live` reaches the floor, and the gateway registration count rises. A floor-1 pool at zero with `degraded` is reported honestly, not retried.

## Verified On

| Project | Context | Details |
| --------- | ------- | ------- |
| A shared LLM-serving release of a multi-node deployment | A live record was hand-edited to remove one protected pool; the service refused, the operator was relaunched, the gateway generation rolled, and the donation-lane-protected remaining pool served only after the holder served | A full typed operator relaunch and in-allocation gateway roll; no direct replica submit |

## References

- [release-swap-restart-rendering-workers](release-swap-restart-rendering-workers.md) — restart standing workers after a release-pointer swap
- [release-context-change-prior-client-before-cutover](release-context-change-prior-client-before-cutover.md) — prior-client vs. new-context mismatch in release steps
- [serving-replica-floor-enablement](serving-replica-floor-enablement.md) — floor change, start paths, and sealed-record rotation
