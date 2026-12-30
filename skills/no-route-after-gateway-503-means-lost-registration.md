---
name: no-route-after-gateway-503-means-lost-registration
description: "Classify a provider.no-route or Model unavailable failure that starts after a transient HTTP 503 from a model gateway as lost provider registration, not a dead model. Use when: (1) a provider discovery query to the gateway fails with HTTP 503 during a capacity outage, (2) model calls in one directory fail immediately with a no-route or model-unavailable error after the gateway recovers, (3) the same model answers a content probe from a fresh empty directory, or (4) a batch automation run fails items with provider_unavailable during the 503 window and you must decide whether to restart a host service, reconfigure the provider, or wait for the host to re-register it."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - provider-registration
  - no-route
  - model-unavailable
  - gateway-outage
  - "503"
  - discovery-query
  - self-healing
  - batch-retry
  - automation-loop
---

# A No-Route Failure After a Gateway 503 Means Lost Provider Registration

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Classify a `provider.no-route` or `Model unavailable` failure that starts after a transient gateway HTTP 503 as a lost provider registration, prove the model serves again, and recover the batch items that failed during the outage. |
| **Outcome** | Operational. A capacity 503 outage dropped the provider from the affected directories. The no-route failures were stale-registration symptoms, not a dead model. The host re-registered the provider on its periodic re-query. A content probe from a fresh directory proved serving, and one retry pass recovered the failed items with the same models. |

## When to Use

- A provider discovery query to a model gateway fails with HTTP 503 during a capacity outage. The response body names capacity, for example `front door capacity exhausted; retry later`.
- Model calls in one directory or worktree fail immediately with `provider.no-route: Model unavailable` or a `provider_unavailable` error after the gateway recovers, while the same model answers a probe from another directory.
- A batch automation run fails items with `provider_unavailable` or `Model unavailable` during the 503 window, and the items show no task defect.
- You must decide whether to restart a host service, reconfigure the provider, rotate credentials, or wait for the host to re-register the provider.

Do not use this entry when:

- One model is refused while sibling models on the same provider work. That is an unserved-entry branch; see [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md).
- The provider models vanished after an SSH tunnel or login-profile outage. That is the stale-host branch; see [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md). Its repair is a host-service restart; this branch does not need it.
- An inference request fails with HTTP 503 code `serving_set_unavailable` during the outage itself. That is an admission outage; see [serving-set-unavailable-means-gateway-outage](serving-set-unavailable-means-gateway-outage.md).
- The 503 names one model as having no ready replica and says the model is starting. That is a cold-start admission failure; wait for the replica and retry that request.
- A retry no-route error follows a planner or review timeout, and the named model probed live during the run. Read the first failure, not the retry error; see [hephaestus-automation-loop-branch-sync-drive-green](hephaestus-automation-loop-branch-sync-drive-green.md).

## Verified Workflow

### Quick Reference

```text
1. Read the 503 body, not only the status code. A capacity failure during a
   provider discovery query can drop the provider from that directory.
2. Read no-route failures after the outage as lost registration, not a dead model.
3. Do not restart the host, edit the session model record, or rotate credentials.
4. Wait for the provider plugin to re-query discovery on its periodic timer.
   One observed interval was about 15 minutes.
5. Prove the model with one content probe from a fresh empty directory.
   Pass = the expected token in the output and exit status 0.
6. Confirm the provider re-registered in every affected worktree directory.
7. Recover the batch with one retry pass: same scope, same models, no substitution.
```

### Suggested Approach

1. **Classify the gateway failure by its response body.** HTTP 503 alone does not name the fault. A capacity failure during a provider discovery query, for example `front door capacity exhausted; retry later`, can drop the provider from that directory's provider set. An inference request that fails with the same status is a different branch.
2. **Read the immediate no-route failures as lost registration.** After the discovery failure, model calls in the affected directory fail fast with `provider.no-route: Model unavailable`. They fail even after the gateway recovers. The failure is a stale registration in that directory, not evidence that the model is down.
3. **Apply no client-side repair.** Do not restart the host service, do not edit the session model record, and do not rotate credentials. The host provider plugin re-queries discovery on a periodic timer and re-registers the provider. One observed interval was about 15 minutes. Treat the interval as host-specific and confirm it from the host log.
4. **Verify serving with a fresh-directory content probe.** Run one minimal agent call in a fresh empty directory with the pinned model. Require the exact expected token in the output and exit status 0. A probe from the affected directory can still fail while its registration is stale; the fresh directory separates serving state from registration state.
5. **Read a probe failure inside the outage window as expected.** During the outage the discovery query itself fails, so even a fresh-directory probe can return `Model unavailable`. One observed reproduction failed 1 of 4 fresh probes during the window. Re-probe after the re-query window before you judge the model.
6. **Confirm re-registration in every affected directory.** Read the host log for the provider registration lines of each affected worktree directory. In the recorded run, all five affected worktree directories re-registered before the retry pass started.
7. **Recover the failed items with one retry pass.** After re-registration, run one retry pass on the same scope with the same pinned models. Do not substitute models and do not drop the failed items; the same models serve them after re-registration. A detached watcher can wait for the main loop to exit and then start the retry pass with a reduced worker count and a separate log. Keep an explicit operator opt-out marker so a person can cancel the retry before it starts.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Substitute the model for items that failed during the outage | Planned to re-run the failed items on a different model after the no-route errors | The original models served again after the host re-registered the provider; the items had no task defect | The failures were registration symptoms. Retry the same scope with the same pinned models after re-registration |
| Restart the host service for lost provider models | Applied the stale-host recipe from the tunnel-outage branch | The provider plugin re-queries discovery on its own timer and re-registered every affected directory; no restart was needed | Wait for the periodic re-query and verify with a fresh-directory probe. Reserve a restart for the stale-process branch |
| Treat no-route failures as proof that the deployment is dead | Read `provider.no-route: Model unavailable` as a dead model and planned to stop the run | A content probe from a fresh empty directory proved the model served; only the affected directory lost its provider | Separate registration state from serving state with a fresh-directory probe |
| Judge the model from a probe failure inside the outage window | A fresh-directory probe failed with `Model unavailable` during the outage | The discovery query itself failed during the outage, so the probe failure named registration, not serving | Re-probe after the re-query window before you classify a model as unserved |

## Results & Parameters

### Configuration

```yaml
error_signatures:
  discovery_503: "HTTP 503 with a capacity message, for example 'front door capacity exhausted; retry later'"
  stale_registration: "provider.no-route: Model unavailable"
  batch_items: "provider_unavailable or Model unavailable on planning or review jobs"
verification_probe:
  location: fresh empty directory, one minimal agent call per role model
  pass: exact expected token in the output and exit status 0
  outage_window: a probe can fail during the outage; re-probe after the re-query window
recovery:
  mechanism: the provider plugin re-queries discovery on a periodic timer, about 15 minutes observed
  client_repairs: none; do not restart, reconfigure, or rotate credentials
  batch: one retry pass on the failed scope after every affected directory re-registered
  cancel: an operator opt-out marker before the retry pass starts
```

### Expected Output

- The provider appears again in the model listing of every affected directory after the re-query window.
- One content probe per role model returns the expected token with exit status 0.
- The retry pass completes the items that failed during the outage with the same pinned models.
- No host restart, model substitution, or credential change is part of the recovery.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Issue-automation loop over a self-hosted model gateway with per-directory provider discovery | A capacity 503 outage window dropped the provider; batch items failed with provider_unavailable and no-route errors; every affected worktree directory re-registered before the retry pass; a detached retry watcher was armed for the same scope | Verified live: probe artifacts, loop log, and launch record from one session, 2026-12-22. See [notes](no-route-after-gateway-503-means-lost-registration.notes.md) |

## References

- [serving-set-unavailable-means-gateway-outage](serving-set-unavailable-means-gateway-outage.md) — admission 503 during a gateway outage; no registration loss.
- [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md) — provider models lost after a tunnel outage; the repair is a host-service restart.
- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md) — one unserved entry while sibling models work.
- [automation-loop-saturation-launch-gating](automation-loop-saturation-launch-gating.md) — capacity gating before a launch; this entry recovers a run that already failed.
- [automation-loop-random-model-pool-operation](automation-loop-random-model-pool-operation.md) — the content-probe contract for liveness.
- [hephaestus-automation-loop-branch-sync-drive-green](hephaestus-automation-loop-branch-sync-drive-green.md) — a no-route retry error that is a planner-timeout budget defect.