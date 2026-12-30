---
name: serving-fleet-alert-triage
license: BSD-3-Clause
description: "Triage a multi-cluster model-serving alert list into per-model classifications before deep diagnosis. Use when: (1) a pasted or reported alert list mixes models from several clusters, (2) an alert reports no ready replicas, stale capacity, throttled accelerators, or hardware errors, (3) a model is absent from a cluster, deliberately off, blocked by scheduler capacity, or failing the same launch, or (4) alert values are windowed rollups or cumulative counters."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - serving
  - fleet
  - alert
  - triage
  - multi-cluster
  - desired-state
  - capacity
  - telemetry
  - rollup
  - stale
  - launch-failure
  - scheduler
---

# Serving Fleet Alert Triage

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-30 |
| **Objective** | Classify each row of a multi-cluster model-serving alert list by cluster, desired state, current evidence, and failure class before deep diagnosis or recovery. |
| **Outcome** | Operational. A two-cluster alert list was separated into models absent from the inspected cluster, deliberate zero state, scheduler-blocked capacity, a deterministic launch defect, status-projection mismatch, and stale telemetry. Only current evidence supported the remaining serving losses. |

An alert list is a starting point, not a diagnosis. Alert rows can name models that another cluster
hosts, pools that are intentionally off, scheduler-blocked capacity, repeated launch failures, or
telemetry that is stale or aggregated over a different window. Attribute every row to a cluster and
recheck current evidence before you report a service outage.

## When to Use

- An alert list spans multiple clusters, or it names models that are not present on the cluster
  inspected first.
- An alert reports no ready replicas, stale capacity, draining queue state, throttled accelerators,
  or accelerator error events.
- A model may be intentionally off (`desired=0` or not in service), absent from the cluster, blocked
  in the scheduler, or failing the same launch.
- Alert values come from a windowed rollup or a cumulative counter and may not match current state.
- You must produce a concise triage summary without changing production state.

## Verified Workflow

### Quick Reference

```text
1. Attribute every alert row to a cluster before reading capacity.
2. Read desired state, in-service state, current ready count, and scheduler state together.
3. Recheck current public status and raw samples; do not repeat a rollup value as current.
4. Classify each row as absent, intentional off, capacity blocked, launch defect, telemetry
   mismatch, or serving loss.
5. If the rollup source is unavailable, report the exact rate as unknown.
```

### Suggested Approach

1. **Build per-cluster inventory first.** For each cluster, list the models that exist there and
   their desired count, in-service flag, ready count, and serving status. An alert for a model that
   is absent from this cluster belongs to another cluster or a retired entry. Do not evaluate its
   capacity threshold on this cluster, and do not call it down here.
2. **Classify each present model from state, not from the alert label.** Use this order:
   - `desired=0`, `in_service=false`, or another deliberate stop marker: report intentional off or
     decommissioned, not an outage. Check the desired-state record before the pool file.
   - Desired greater than zero with zero ready replicas and pending, requeued, or preempted jobs:
     report capacity or placement block. Read the scheduler reason (`Priority`, group node limit,
     partition or QoS cap, preemption) before attributing the loss to the service.
   - Desired greater than zero with repeated failed starts and the same earliest initialization
     error: report a deterministic launch or recipe defect. A refusal that names the only supported
     weight format or checkpoint layout belongs here. Do not call it a capacity block, and do not
     resubmit the unchanged launch.
   - Desired greater than zero with no job created: report a control-plane refusal and follow the
     no-job-created branch of [serving-pool-replica-outage-diagnosis](serving-pool-replica-outage-diagnosis.md).
   - Ready replicas greater than zero: report degraded capacity or stale alert. A nonzero ready
     count refutes a whole-pool outage claim.
   - Only a demonstrated loss of ready replicas with current serving evidence becomes a serving
     loss.
3. **Reconcile status surfaces before you report a counter mismatch.** Compare the pool status
   file, public status, worker or replica registry, and scheduler records. A pool file can show
   zero ready and a nonzero served count while public status and the gateway show ready replicas.
   Treat that disagreement as a projection or telemetry defect, not as service loss, and name the
   surface that proves actual serving.
4. **Use current samples and correct units for telemetry alerts.** Alert values are windowed
   rollups. Re-read current public state and raw per-node samples. A peak count of throttled
   accelerators or accelerator error events can be historical while the current sample is clean.
   Report "historically true, stale now" or "not confirmed by the current sample". Do not present a
   cumulative rejection or queue-full counter as a current error rate.
5. **State unknown values as unknown.** If the rollup database or source times out or is
   unreachable, the exact error rate is unknown. Report only the raw window samples that you did
   read and the time range they cover. Do not infer zero errors from an unavailable rollup.
6. **Check hardware alerts against node and pool ownership.** Read raw accelerator error events,
   throttle counts, node states, and drain reasons in the current window. Distinguish an event
   count from a count of affected devices or nodes. A healthy pool can contain a node with an old
   event count, and a draining node can belong to another pool.
7. **Report one compact row per model and cluster.** Include model, cluster, desired count, ready
   count, classification, strongest current evidence, and any evidence limit. Separate owner action
   from observation. Do not propose restarts, cancellations, or capacity changes until the
   classification is complete. Use [fleet-model-smoke-validation](fleet-model-smoke-validation.md)
   when a live smoke sweep is requested, and [service-down-report-triage](service-down-report-triage.md)
   for a single service-down report.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|-----------------|---------------|----------------|
| Treated the alert list as one cluster's inventory | Read capacity and thresholds for every listed model on the first cluster | Several listed models were not deployed on that cluster; they belonged to the other cluster | Build per-cluster inventory first and route absent models to their owning cluster |
| Counted intentionally off models as outages | Compared every zero ready count with a serving target | Several pools had `desired=0` or were not in service, so no replica was expected | Read desired state and the in-service flag before the ready count |
| Repeated rollup values as current state | Reported the alert's ready fraction, throttled count, and accelerator error count as current | Current public state and raw samples showed a different ready fraction, more throttled devices, and no error events in the current window | Recheck current state and raw samples; label stale or unconfirmed rollup values |
| Treated cumulative counters as a rate | Tried to derive the current error rate from large cumulative rejection and queue-full counters | The rollup query timed out, and the final raw window showed no new rejections; the cumulative total did not give a rate | Do not divide or compare cumulative counters as a rate; report the exact rate as unknown when the rollup source is unavailable |
| Trusted one status projection | Read `ready=0` from the pool status file as proof that no replica served | Public status and the gateway showed ready replicas, while the pool file also showed a nonzero served count | Reconcile pool files, public status, worker registry, and serving evidence before calling a pool down |
| Read a repeated launch refusal as capacity loss | Waited for capacity after a model with a positive desired count stayed at zero ready replicas | Jobs were starting and failing with the same earliest weight-format refusal on every attempt | Read the earliest initialization error across starts; classify a deterministic refusal as a launch or recipe defect |

## Results & Parameters

### Configuration

Inputs for the triage:

```yaml
cluster_inventory:
  - cluster: <cluster-name-or-label>
    deployed_models: <models configured or registered on this cluster>
per_model_state:
  desired_replicas: <declared desired count>
  in_service: <true or false>
  ready_replicas: <current ready or serving count>
  scheduler_state: <pending, running, preempted, or failed plus reason>
  launch_evidence: <earliest initialization error for failed starts>
telemetry:
  rollup_window: <alert window>
  current_sample: <raw public status, device, and node samples>
  rollup_available: <true or false>
```

### Expected Output

- Each alert row has a cluster attribution, desired and ready counts, one classification, and the
  current evidence source.
- Intentional off, absent, capacity-blocked, launch-defect, and telemetry-mismatch rows are not
  reported as service outages.
- Stale rollup values are marked stale or unconfirmed, and an unavailable rollup source makes the
  exact rate unknown.
- No production state changes occur during triage.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| Multi-cluster accelerator model-serving fleet | Two-cluster serving alert list inspected from a read-only session | Resolved alert rows against inventory, desired state, scheduler records, launch logs, status projections, and raw samples. See [notes](../skills/serving-fleet-alert-triage.notes.md). |
| Single-cluster cross-reference | Alert list from one cluster compared with the other cluster's inventory | Most rows matched the second cluster's deployed model set; absent models were not treated as local losses. See [notes](../skills/serving-fleet-alert-triage.notes.md). |

## References

- [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md) — deep single-pool diagnosis after triage.
- [Service-down report triage](service-down-report-triage.md) — single service-down report classification.
- [Fleet model smoke validation](fleet-model-smoke-validation.md) — bounded live smoke sweep across clusters.
- [Dashboard health evidence completeness](dashboard-health-evidence-completeness.md) — missing or stale evidence as unknown.
- [Autoscaled replica demand probing](autoscaled-replica-demand-probing.md) — client-side scale-out probing when operator state is unavailable.
- [Slurm QoS group cap regression diagnosis](slurm-qos-group-cap-regression-diagnosis.md) — group cap and pending-job capacity branch.
- [Report metric consume before trusting](report-metric-consume-before-trusting.md) — rate windows, denominators, and unknown metrics.
