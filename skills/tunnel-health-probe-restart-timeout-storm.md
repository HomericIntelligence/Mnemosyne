---
name: tunnel-health-probe-restart-timeout-storm
license: BSD-3-Clause
description: "Diagnose and fix a timeout storm or false negative that starts when a supervised tunnel health probe restarts the tunnel after short timeouts, or when a client probe times out on a healthy but slow route. Use when: (1) many callers log connect timeouts while direct probes of the tunnel and database answer quickly; (2) the tunnel supervisor log shows probe misses and a forward restart near the start of the timeout burst; (3) clients keep pooled connections behind the tunnel and a fresh connection takes several round trips; (4) you must choose health-probe, close and outer timeouts for a shared tunnel-backed database; (5) the timeout storm returns after a fix merged, and the active release may still predate that fix; or (6) a client probe misses its short timeout on a live route that still answers, and the client registers stale state or blames the service, key, or record."
category: debugging
date: 2026-12-29
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [ssh-tunnel, health-probe, timeout-storm, connection-pool, fail-fast, database, restart-backoff, false-positive, client-probe, slow-route, latency-margin]
---

# Tunnel Health-Probe Restart Timeout Storm

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Stop a shared tunnel health probe from restarting the tunnel on a short latency blip, and size client timeouts so a restart cannot cause a timeout storm. |
| **Outcome** | Operational. A tunnel supervisor restarted its SSH forward twice in 20 minutes after 1 s health probes missed twice. Each restart dropped every pooled database connection. 313 connect-timeout lines followed while a fresh probe answered in 0.15-0.32 s. A later client-side probe missed its 5 s budget on a healthy but slow route that answered in about 9.7 s; the saved credential authenticated, health was fresh, and the gateway record pointed to the live endpoint. The fix was to measure the actual route latency before blaming anything, not to rotate the credential or restart the service. |

## When to Use

- Many callers report connect timeouts at the same time across different services or tenants, while direct probes of the tunnel and database answer quickly.
- The tunnel supervisor log shows a health-probe miss and a forward restart near the start of the error burst.
- Callers keep pooled database connections behind a supervised SSH forward, and one new connection needs several round trips through the tunnel.
- The health-probe timeout is close to normal round-trip latency (for example 1 s against 0.2-0.4 s), and a few misses kill the tunnel.
- You are choosing the health-probe timeout, retry policy, miss threshold, close bound or outer operation timeout for a tunnel-backed pool.
- The timeout storm returns after a probe fix merged. The active release may still predate the fix.

## Verified Workflow

### Quick Reference

```text
A burst of connect timeouts is not a database outage until a direct probe
answers.

A recurrence after the fix merge is a delivery question first:
  - read the active release source revision from its runtime record
  - test whether the fix commit is an ancestor of that revision
  - if the build predates the fix, route the artifact to release delivery

  1. Probe through the tunnel from the gateway host: TCP connect, SSLRequest,
     then a short query. Record min, median and max time.
  2. Read the tunnel supervisor log for probe misses and forward restarts near
     the start of the burst.
  3. Check database connections against the server limit.
  4. Count forward restarts and timeout lines over the incident window.

For a client-side probe that misses its budget on a healthy route:
  - measure the actual client-facing route with the same credential and record latency
  - compare the measured answer time with the client's timeout
  - if the route answers slower than the budget, size the budget above the
    measured latency (or accept and document a stale fallback) instead of
    rotating credentials, restarting the service or calling the route failed

Fix the probe and the timeout budget together:
  - probe timeout >= several times the measured answer time
  - retry inside one probe run; count one miss per failed run
  - raise the consecutive-miss threshold before a restart
  - keep the close bound separate from the connect bound
  - close all idle connections at the same time
  - set the fail-fast state before closing pooled connections
  - outer timeout = connect + operation + layer probe
    + idle_connections * close_bound + margin
```

### Suggested Approach

1. **Separate a backend outage from a tunnel restart.** Run a direct TCP connect, SSLRequest and short query through the forward from the same host. In one case 30 probes took 0.154 s minimum, 0.159 s median and 0.323 s maximum with no failure, and the database used 75 of 838 connections. A healthy direct probe shows that the timeout burst came from the tunnel supervision path, not the database.
2. **Find the restart in the logs.** A supervisor line that reports that the forward did not answer and then restarts it, followed by a forward failure with `exit=none`, places the tunnel kill at the start of the burst. Each restart closes every pooled connection. All callers then reconnect together and pay the full TLS and authentication cost again.
3. **Size the budget from measured latency with margin.** A fresh connection through the tunnel measured 0.62 s (about eight round trips), and a layer probe measured 0.4-0.5 s. Use a connect timeout and a probe timeout that keep several times the measured value (for example 10 s connect and 5 s probe). Set the outer operation timeout to cover the full worst path: connect timeout plus operation timeout plus layer probe timeout plus one close bound for each pooled connection plus a margin (43 s for 10 + 15 + 5 + 8 * 1 + 5). A smaller outer timeout fires first and reports the caller stage instead of the true failing layer.
4. **Do not reuse the connect timeout for closing connections.** A graceful close waits for the peer, and on a dead tunnel it waits to the full bound. Give close its own small bound (for example 1 s), and close all idle connections together so the bound is paid once, not once for each connection.
5. **Set the fail-fast state before closing pooled connections.** Record the failing layer and open the fail-fast window before you await the idle close. Otherwise a slow close holds the caller until the outer timeout and the error names the wrong layer. Prefetch and set the window first, then close.
6. **Tolerate a short health-probe blip.** Try the SSLRequest twice inside one probe run and count one missed run only when both attempts fail. Restart the forward after three missed runs, not after two. With a 15 s interval between runs, a dead tunnel is still found in about 45 s, and one slow answer does not kill a working tunnel.
7. **Test the race cases.** Test that a failed attempt followed by success resets the miss count, that all attempts failing adds one miss per run, that an exception is retried, that a slow layer probe or idle close does not move the fail-fast state or the reported layer, and that the outer timeout covers the whole path including close.
8. **Check the running build before you treat a recurrence as a new probe defect.** Read the active release source revision from the runtime record, then test whether the fix commit is an ancestor of that revision. A recurrence on a build before the fix is a deployment gap: route the artifact to the release path and do not change the probe values again. A point-release tag can also predate the branch that holds the fix, so bind the running build, not the newest tag. Use the general disposition check in [defect-disposition-implement-vs-release](defect-disposition-implement-vs-release.md).
9. **Measure the actual route before blaming anything.** A short client probe times out on a live route that answers slower than the budget: health, key acceptance and the published record can all be fresh. Run the exact client-facing route with the same credential and record the latency. If the route answers in about 9.7 s while the budget is 5 s, the probe-budget finding is the defect, not the key. Rotate a credential only after the saved key is proven invalid and `whoami` or the route is the evidence, not the first failed probe.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Read the timeout burst as a database outage | Counted 313 connect-timeout lines and assumed the database was down | Direct probes answered in 0.15-0.32 s and the database had 75 of 838 connections | Probe the tunnel and the database before you blame the backend |
| Sized the outer timeout from connect and operation only | Raised connect to 10 s and the layer probe to 5 s, but kept a 35 s outer timeout and reused the connect timeout for close | The worst path also waits for close and idle drop; the outer timeout fired first and named the caller stage, not the probe layer | Cover the full path in the outer timeout, decouple the close bound, and set the fail-fast state before closing connections |
| Restart the tunnel after any two health-probe misses | Used one 1 s probe attempt and restarted after two failed runs | Two restarts in 20 minutes dropped every pooled connection twice and caused 313 connect timeouts | Retry inside one probe run, allow more time for the answer, and raise the miss threshold before a restart |
| Treated a recurrence on an older build as a new probe defect | The fix was merged to the default and promotion branches, but the active release and a point-release tag predated it; the storm recurred | The active release source revision did not contain the fix commit | Compare the active release source revision with the fix before you change the probe or open a new defect; a merged fix on another branch is delivery work until the running build contains it |
| Treated a 5 s client probe miss as a credential rejection or a service failure | A short model-list probe missed its fixed timeout while the saved credential authenticated and health, key sync and the published record were all fresh | The route actually answered in about 9.7 s; the budget was too tight, not the route or the key | Measure the actual client-facing route with the same credential first. A timeout on a healthy route is a budget failure, not proof of a bad key, an outage or a stale record. Size the budget above the measured latency; do not rotate credentials or restart the service from the probe miss |

## Results & Parameters

### Configuration

```yaml
tunnel_health_probe:
  answer_timeout_s: 3.0          # measured answer 0.15-0.32 s
  attempts_per_run: 2
  interval_s: 15.0
  misses_to_restart: 3
connection_pool:
  connect_timeout_s: 10.0        # measured fresh connect 0.62 s; about eight tunnel round trips
  operation_timeout_s: 15.0
  layer_probe_timeout_s: 5.0     # measured probe 0.4-0.5 s
  close_timeout_s: 1.0           # separate from the connect timeout
  idle_close: all idle connections together
  fail_fast_window_s: 30.0
  outer_timeout_s: "connect + operation + layer_probe + max_idle * close + 5 margin (43 s for these values)"
client_route_probe:
  answer_time_s: "measured with the same credential and route"
  budget_s: "several times the measured answer (for example 5 s budget is too tight for a ~10 s route)"
```

### Expected Output

- After a forward restart, a direct SSLRequest probe answers within the measured range and the database connection count stays below its limit.
- One failed probe attempt does not restart the tunnel; three failed runs in a row do.
- An outer timeout does not fire before the layer is recorded; the error names the true failing layer.
- A slow close or layer probe cannot hold the fail-fast state or add one bound for each idle connection.
- A client probe on a healthy route that answers slower than its budget is reported as a budget failure, not as a credential or service failure.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A production inference gateway that reaches a shared database through a supervised SSH forward | Live incident, Dec 2026; probe measurements, restart count and timeout burst | Two forward restarts in 20 minutes and 313 connect-timeout lines; direct probes 0.15-0.32 s, fresh connect 0.62 s, database at 75 of 838 connections. A later recurrence ran on a release that predated the merged fix. The revised timeout values are validated by local behavior tests, not yet by a production run. See [notes](tunnel-health-probe-restart-timeout-storm.notes.md). |

## References

- [defect-disposition-implement-vs-release](defect-disposition-implement-vs-release.md) — route a recurrence on a build before the fix to release delivery, not new probe tuning.
- [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md) — a different branch: stale provider model entries after an SSH outage.
- [db-lock-pool-exhaustion-idle-service-stall](db-lock-pool-exhaustion-idle-service-stall.md) — a pool wait caused by a database lock, not a tunnel restart.
- [readiness-probe-over-log-watcher](readiness-probe-over-log-watcher.md) — use a service readiness probe instead of a capped startup log.
