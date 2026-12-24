---
name: replica-routing-proof-by-counter-delta
description: "Prove that a gateway or router sent work to a specific backend replica with per-replica request and token counter deltas. Use when: (1) a model list or pool status reports live replicas and you must confirm a request reached a target replica or node, (2) a successful end-to-end completion proves the pool path but not which replica served it, (3) aggregate or streaming background traffic moves counters during validation, or (4) replicas can restart or rotate while you collect and report final evidence."
category: testing
date: 2026-12-22
version: "1.0.0"
user-invocable: false
verification: verified-runtime
tags:
  - serving
  - routing-verification
  - replica
  - counter-delta
  - metric-evidence
  - end-to-end-validation
  - background-traffic
  - topology-drift
---

# Prove Replica Routing by Counter Delta

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Prove that one request reached a specific serving replica, not only the shared pool path, and keep the proof current while replicas rotate. |
| **Outcome** | Operational. Exact request and token counter deltas on one target replica isolated a routed request from baseline and background traffic. Repeated checks showed that a successful completion does not identify a backend and that replica rotation can invalidate an earlier snapshot. |

## When to Use

- A gateway, router, or pool reports a model live, and you must confirm that traffic reached a target replica, node, or route.
- A successful completion or smoke request proves the service path, but it does not identify the replica that served it.
- Baseline, shared, or background traffic moves aggregate or streaming counters during the validation.
- Replicas can fail, restart, or be replaced between evidence capture and the final report.
- You need separate evidence for an isolated request and for passive production traffic.

Do not use this entry for model quality, latency, throughput, or capacity claims. Use [Fleet Model Smoke Validation](fleet-model-smoke-validation.md) to classify a model-level smoke sweep, [Serving-Pool Replica Outage Diagnosis](serving-pool-replica-outage-diagnosis.md) to classify replica loss, and [Autoscaled Replica Demand Probing](autoscaled-replica-demand-probing.md) when a metadata read must create demand.

## Verified Workflow

### Quick Reference

```text
1. Read the current candidate replica set and each replica's metrics endpoint.
2. Snapshot counters on every candidate endpoint immediately before a request.
3. Send ONE small non-streaming request and save its response usage counts.
4. Snapshot the same counters immediately after the request.
5. Attribute the request only to one candidate where:
     request_count_delta == 1
     prompt_token_delta == response.usage.prompt_tokens
     generated_token_delta == response.usage.completion_tokens
6. For shared or background flow, take two snapshots with zero local requests
   over a fixed window and show target request and token counters increase.
7. Re-read active replicas, live count, routing rows, and listening ports
   immediately before a final claim. If the set changed, rerun the probe.
```

### Suggested Approach

1. **Separate pool availability from target identity.** A health answer, model-list live count, or successful completion proves that some backend served the request. It does not prove that a named replica or node served it. Keep a model-list result as pool state, not as routing proof.
2. **Measure per-replica counters, not aggregate gateway totals.** Take an adjacent before/after snapshot on every candidate replica. Match all three counts against the response usage: one request, the returned prompt tokens, and the returned completion tokens. Ignore unrelated health or metrics scrape increments, queue-depth changes, and background streaming counters. A matching non-streaming token delta is stronger than an aggregate request counter alone.
3. **Run one probe at a time.** Do not send owner, shared, private, or retry probes concurrently while you snapshot the same candidate ports. Two overlapping requests add deltas to the same counters and make attribution ambiguous. Use one request at a time and take fresh before/after snapshots for each attempt.
4. **Separate successful service work from target routing.** A shared request can return a valid completion while it lands on baseline capacity. A target port with no matching delta means only that the request did not reach that target; it is not proof that target routing is broken. Retry when the route is shared, record the attempts, and accept attribution only from the exact delta match.
5. **Capture passive background evidence separately.** With no local requests from your session, take two snapshots over a fixed short window. Growth in target request and token counters shows production traffic reached the target. Do not combine this passive observation with an isolated-request claim; label each one.
6. **Check the served model and protect credentials.** Query the target's model endpoint with its authorized client and keep access keys out of logs and evidence files. A target that serves only the expected model prevents a routing match on the wrong workload.
7. **Recheck topology before the final claim.** Replicas can exit and be replaced while a validation waits. Read the running replicas, live replica count, routing metadata, and listening ports again immediately before reporting. If the target set changed, mark the old snapshot historical and rerun the exact-delta probe against the current target.
8. **Classify partial or starting capacity correctly.** A connection refusal on one candidate port while another candidate serves can mean that the missing slot is starting or has failed, not that routing failed. Read the active replica list and other candidate ports before you report a verdict.
9. **Save a compact evidence bundle.** Keep the response usage, before and after counter summaries, exact delta match, replica identifier, port, model identity, and timestamp. Redact credentials and internal keys. Report the observed delta, not only "HTTP 200".

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Attempt 1 | Used the model-list live replica count and a healthy completion as proof that a specific target replica served the request. | Both observations prove only that the pool path works. Shared routing can choose baseline capacity, so the target may serve nothing. | Measure per-replica counters around the request and match exact request and token deltas before you claim target routing. |
| Attempt 2 | Ran two different routing probes at the same time while measuring the same candidate ports. | Both non-streaming requests changed counters at once, so both ports looked active and attribution was ambiguous. | Run one probe at a time and snapshot before and after each request. |
| Attempt 3 | Treated one successful shared request with no target-port delta as a target routing failure. | The request landed on baseline capacity while the target was healthy; a retry landed on the target and matched exactly. | Separate HTTP success from target attribution. Retry when the route is shared and accept only an exact match. |
| Attempt 4 | Used an earlier healthy replica snapshot as the current proof after a long wait. | Target replicas exited and replacements started during the wait, so the old identifiers and ports no longer matched the live topology. | Re-read live replicas and routing state immediately before the final claim; rerun the probe and mark old snapshots historical. |
| Attempt 5 | Treated one connection-refused candidate port as proof that routing to the target failed while another port was still serving. | One target slot was starting or had failed, while another target replica served production traffic. | Read the active replica list and all candidate ports before you distinguish starting capacity from routing loss. |

## Results & Parameters

### Configuration

```yaml
attribution_probe:
  concurrent_requests: 1
  request_style: non_streaming
  snapshots: before_and_after_each_request
  candidate_scope: all_target_replica_endpoints
  match:
    request_count_delta: 1
    prompt_token_delta: response.usage.prompt_tokens
    generated_token_delta: response.usage.completion_tokens
  ignore_unmatched_counters:
    - background_streaming
    - health_scrape
    - queue_depth
shared_background_check:
  local_requests: 0
  window_s: fixed_short_window
  evidence: target_request_and_token_counters_increase
topology_check:
  before_final_claim:
    - active_replicas
    - live_replica_count
    - routing_metadata
    - listening_ports
  action_on_change: rerun_probe_and_label_old_snapshot_historical
evidence:
  save:
    - response_usage
    - before_snapshot
    - after_snapshot
    - delta_match
    - replica_id
    - port
    - timestamp
  redact: [credentials, keys]
```

### Expected Output

- One target replica shows `request_count_delta == 1`, `prompt_token_delta == response.usage.prompt_tokens`, and `generated_token_delta == response.usage.completion_tokens`.
- Other candidate replicas show no matching request and token delta. Ignore unrelated background streaming or scrape increments.
- A passive background window shows target request and token counters increase with no local request, or reports that no target traffic was observed.
- The final report names the current target replica, port, timestamp, and live replica set. Earlier snapshots are marked historical when the topology changed.
- A starting or refused candidate slot is reported as capacity state, not as routing failure.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A private multi-replica serving deployment | Live validation of affinity and shared routing to target replicas among baseline capacity on 2026-12-22 | Sanitized evidence in [notes.md](replica-routing-proof-by-counter-delta.notes.md). |

## References

- [Fleet Model Smoke Validation](fleet-model-smoke-validation.md) — classifies a model-level smoke sweep; this entry identifies the serving replica.
- [Serving-Pool Replica Outage Diagnosis](serving-pool-replica-outage-diagnosis.md) — classifies replica loss and recovery placement.
- [Validate Both Sides of a Before/After Comparison](before-after-comparison-baseline-validation.md) — both snapshots must be valid evidence.
- [Autoscaled Replica Demand Probing](autoscaled-replica-demand-probing.md) — demand probes and pool status checks.
- [Report Metric: Consume the Number Before Trusting It](report-metric-consume-before-trusting.md) — metric meaning, source, and denominator checks.
