---
name: provider-host-stale-after-tunnel-outage
license: BSD-3-Clause
description: "Recover tunnel-backed provider models that vanish from a long-lived agent host after an SSH or authentication outage, and confirm that local forwards can serve requests. Use when: (1) the host model list loses a whole provider, or every run reports model-unavailable, after a tunnel flap; (2) all local forwards die together while a supervisor skips repair cycles because the login profile expired; (3) you must split a plugin or registry defect from stale in-memory host state before you edit code or restart the wrong process; or (4) a forward listens and its health route returns an ok status, but its readiness subfields are false and end-to-end requests fail with a published-record error."
category: debugging
date: 2026-12-09
version: "1.1.0"
user-invocable: false
verification: verified-live
tags: [ssh-tunnel, provider-models, stale-process-state, watchdog, opencode, outage-recovery, health-probe, readiness, model-unavailable]
---

# Provider Host Serves Stale Model Registrations After a Tunnel Outage

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-09 |
| **Objective** | Restore a tunnel-backed provider's models in a long-lived agent host after a connectivity or login-profile outage, or confirm that local forwards can serve requests, without editing healthy code or restarting the wrong process. |
| **Outcome** | Successful. All local forwards were re-armed by the existing supervisor after re-login, the provider plugin resolved its full model list in isolation, and one restart of the host background service restored every provider entry and a live completion. A later bring-up check added the readiness branch: a listener and an ok health status do not prove serving, and a false readiness subfield points to the published record, not to the tunnel. |

## When to Use

- The agent host's model listing loses every entry of one tunnel-backed provider, or each run
  fails with `Model unavailable: <provider>/<model>`, after an SSH or login-profile outage.
- Every local forward of a tunnel fleet dies at the same time, and the supervisor log shows
  skipped repair cycles while the login profile is expired.
- The provider plugin and its registry are unchanged, so a code regression is unlikely, but the
  running host process still shows the outage state.
- You must decide which process to restart: the tunnel supervisor, the forwards, or the agent
  host service.
- A local forward listens and the tunnel supervisor reports it healthy, but an end-to-end request
  fails with a published-record or credential error.
- A forward's health route returns an ok status while its readiness subfields are false, and you
  must decide whether to repair the tunnel or the published record.

Do not use this entry when exactly one model fails while sibling models on the same provider
work. That is the unserved-entry branch; see
[session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md).

## Verified Workflow

### Quick Reference

```bash
# 1. Prove transport and readiness per forward with real HTTP, not a
#    socket-listing sweep. Require the readiness subfields, not only status.
python3 - <<'PY'
import json, urllib.request
for port in [<forward-port>, ...]:
    with urllib.request.urlopen(f"http://127.0.0.1:{port}/healthz", timeout=10) as r:
        health = json.loads(r.read().decode())
    print(port, health.get("status"), health.get("record_ok"), health.get("credential_ok"))
PY

# 2. Prove serving with one end-to-end request per forward. A listener and an
#    ok health status are not serving proof.
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H 'Authorization: Bearer <placeholder-token>' \
  http://127.0.0.1:<forward-port>/v1/models

# 3. Read the supervisor log: expired profile -> skipped cycles by design;
#    after re-login it must re-arm each dead row.

# 4. Prove the publisher in isolation: run the provider plugin's setup with a
#    mock host context and count the models it registers.

# 5. Restart the long-lived host service, not the tunnel supervisor, then take
#    two receipts: the listing shows the provider again, and one real turn works.
opencode models | grep '^<provider>/'
echo '<probe prompt>' | opencode run --model <provider>/<a-model-with-live-replicas>
```

### Suggested Approach

1. **Classify the transport outage before any restart.** A supervisor that skips repair cycles
   while the login profile is expired is degrading by design: it cannot re-login unattended. The
   cluster then reaps the proxy channels, and every `ssh -L` forward dies together. This is not a
   code regression. After re-login, the same supervisor re-arms each dead row; confirm that from
   its log instead of re-running full setup or killing the forward session.
2. **Use per-port HTTP probes as ground truth, and check readiness subfields.** A bare
   socket-listing sweep (`lsof -iTCP:<range> -sTCP:LISTEN`) can print zero rows while the
   listeners exist. Confirm with per-PID socket inspection (`lsof -a -p <pid> -iTCP`) and a real
   `/healthz` answer per forward. A health route can return `status: ok` while a readiness
   subfield such as `record_ok` or `credential_ok` is false. That response proves the listener
   and edge process are alive, but it does not prove that the forward can serve requests. A
   healthy supervisor cycle has the same limit. Require the readiness subfields to be true, and
   take one end-to-end request per forward, such as an authenticated `/v1/models` read. A
   `/models` read that includes live replica counts doubles as serving proof and as the input
   for the live-model choice in step 5. If a readiness subfield is false, the fault is in the
   published record or credential at its owner, not in the tunnel. Repair the record at its
   owner; do not re-arm the forward. Judge each forward or deployment separately, because
   serving and non-serving forwards can share one fleet and one supervisor cycle.
3. **Split host staleness from a plugin defect.** Run the provider plugin's registration path in
   isolation with a mock host context: call its `setup(ctx)`, capture what it registers, and print
   the model count. If the isolated run resolves the full model list with live counts, the plugin,
   the registry, and the transport are healthy, and the stale state lives in the long-lived host
   process. If the isolated run also fails, repair the registry, plugin, or transport first; a host
   restart will not help.
4. **Restart the host service, not the tunnel.** A host background service that loaded providers
   before or during the outage can hold empty or stale in-memory registrations after transport
   recovers. Restart that service (or let its desktop parent respawn it) so provider setup runs
   again against healthy forwards. Do not restart the tunnel supervisor for this symptom, and do
   not reinstall the plugin.
5. **Require two recovery receipts.** The live listing must contain the provider's entries again,
   including down-but-selectable entries when the plugin is designed to keep them, and one real
   completion through a model with live replicas must succeed. A listing alone is not a recovery
   proof; a successful run alone does not prove the picker is whole.
6. **Verify a suspected spawn or argument defect by direct probe, not by reading.** When a
   supervisor-spawned forward looks wrong, reproduce the exact spawn form on a scratch port and
   observe the listener before you edit working code.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Bare socket-listing sweep as outage proof | Ran `lsof -iTCP:<range> -sTCP:LISTEN` and read zero rows as "all forwards dead" | Per-PID inspection showed the same ssh processes holding listeners, and per-port health probes answered | Use per-port HTTP probes and per-PID socket inspection; a bare sweep can mislead during recovery churn |
| Declared a forward-spawn regression from the command line | Read `ssh -N -T <host> -L <spec>` and concluded the forward could never bind | A direct probe of both argument orders on scratch ports bound listeners in both forms | Test the exact spawn form on a scratch port before editing working spawn code |
| Restarted the tunnel supervisor for missing provider models | Restarted the supervisor while the host still listed no provider entries | Transport and supervisor were healthy; the missing entries were stale registrations in the long-lived host service | Restart the process that owns the stale state: the host service, not the supervisor |
| Re-ran full tunnel setup to heal a flap | Considered re-running setup after all forwards died at once | The supervisor re-arms dead rows after re-login; setup rewrites registry and SSH configuration that was never broken | Let the supervisor repair; reserve setup for registry or topology changes |
| Reported forwards usable from the listener and health status | Confirmed that the local ports listened, the supervisor cycle reported all forwards healthy, and each health route returned `status: ok` | Two of four forwards returned `status: ok` with `record_ok` and `credential_ok` false, and end-to-end requests failed with HTTP 503 because the published discovery record was missing | Require readiness subfields and one end-to-end request per forward; a false readiness subfield points to the published record, not the tunnel |

## Results & Parameters

### Configuration

```yaml
transport_proof:
  probe: "GET http://127.0.0.1:<forward-port>/healthz per row; require status ok and readiness subfields record_ok and credential_ok true"
  models: "GET <forward>/v1/models; require HTTP 200; live_replicas >= 1 selects the verification model"
  readiness_failure: "false record_ok or credential_ok with a live listener points to the published record or credential; repair it at the owner, do not re-arm the tunnel"
  scope: "judge each forward or deployment separately; one healthy supervisor cycle can cover serving and non-serving forwards"
supervisor:
  expired_profile: "skipped repair cycles are designed behavior; re-login is a human action"
  recovery: "after re-login the supervisor re-arms dead rows; watch its unified log"
host_service:
  isolation_check: "run the provider plugin setup with a mock host context; count registered models"
  restart: "restart the host background service only after transport and isolated registration pass"
receipts:
  listing: "every provider entry listed again, including designed down-but-selectable entries"
  live_turn: "one real completion through a model with live replicas"
```

### Expected Output

- Every forward answers its health route with `status: ok` and readiness subfields `record_ok` and
  `credential_ok` true; one end-to-end request per forward succeeds. A forward that returns
  `status: ok` with a false readiness subfield is reported as not serving, with the published
  record named as the fault.
- The supervisor log shows re-arm lines and then healthy cycles, with no setup re-run and no
  killed forward session.
- The isolated plugin run registers the full model list with live counts, proving code and
  registry are healthy before the host restart.
- After the host service restart, the provider appears in the model listing again, and one real
  completion succeeds through the tunnel.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A laptop-mode SSH tunnel fleet (Teleport login profile, tmux forward windows, launchd supervisor) feeding an OpenCode provider plugin | Full fleet collapse during a login-profile expiry, then recovery in the same session | All 12 forwards re-armed by the supervisor after re-login; per-port health probes passed; the isolated plugin registered 25 models; one host-service restart restored 34 provider entries across two providers and a live chat completion succeeded. See [notes](provider-host-stale-after-tunnel-outage.notes.md). |
| A laptop-mode SSH tunnel fleet (Teleport login profile, tmux forward windows, launchd supervisor) with an HTTP edge per forward | Bring-up check of four armed forwards for two gateway deployments | All four listeners and supervisor cycles were healthy. Two forwards reported readiness subfields true and returned HTTP 200 on an authenticated model listing; two reported `status: ok` with readiness subfields false and returned HTTP 503 with a record-unavailable error because the published discovery record was missing. See [notes](provider-host-stale-after-tunnel-outage.notes.md). |

## References

- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md) — the opposite branch: one entry unserved while siblings work; repair the session, not the host.
- [opencode-selectable-provider-models](opencode-selectable-provider-models.md) — static host-config registration; a host restart is also required there, but for config visibility, not post-outage staleness.
- [tooling-opencode-v2-service-health-api](tooling-opencode-v2-service-health-api.md) — read-only API probes to classify a stale server process before any restart, for session and history symptoms.
- [service-down-report-triage](service-down-report-triage.md) — classify the outage report before deep diagnosis.
- [detached-launch-survives-harness-restart](detached-launch-survives-harness-restart.md) — the process-lifetime side: keep long work detached from the host serving process.
