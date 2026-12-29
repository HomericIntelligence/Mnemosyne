# Notes: tunnel-health-probe-restart-timeout-storm

Supporting evidence for the main entry. Environment-specific identifiers are generalized.

## Incident measurements

- A tunnel supervisor log held two forward-health-restart events in about 20 minutes:
  the SSLRequest health probe got no answer, the forward restarted, the next start
  failed with `exit=none`, and the restart backoff moved from 5 s to 10 s. Later
  restarts over about 3.5 hours raised the total to 8.
- The timeout burst started at the first restart: the supervisor logged 313
  `connect step timed out` lines during the roughly 3-minute incident window.
  All model scrapes and the fleet report failed with that reason. A status poll
  from a control daemon received HTTP 503 during the same window.
- Direct probes from the gateway host ran with a fresh tunnel and answered fine:
  - 30 sequential SSLRequest probes: min 0.154 s, median 0.159 s, max 0.323 s,
    0 failures, 0 probes over 1 s.
  - Database connection count: 75 of 838 (55 idle, 1 active, 1 idle in
    transaction, 18 with no state shown).
  - 5 fresh full connections: 0.74 s, then 0.63 s, 0.62 s, 0.62 s, 0.62 s.
  - Layer probe with a 2 s bound: 0.39 s, 0.50 s, 0.51 s (all returned `ok`).

## Recurrence before the fix was deployed

A later timeout storm ran on the same production path before the fix reached
the active release. The fix commit was on the default and promotion branches,
but the active release source revision and the newest point-release tag did not
contain it. Over about 33 hours, the pre-fix supervisor log had 67 forward
restarts and about 9,955 database timeout lines. The path recovered after the
burst ended; the health route stayed green while database-backed holder passes
failed. The next action was a release cut from the promotion branch that
contained the fix, not a new timeout change.

Lesson: bind the active release source revision from the runtime record for the
ancestry check. Do not use the newest release tag as proof that the fix is
running; a tag can be cut before the promotion branch receives the fix. The
fixed build was not active during this recurrence, so it does not verify the
revised probe and timeout values in production.

## Worst-path timeout budget

With connect 10 s, operation 15 s, layer probe 5 s, close 1 s, and at most 8
idle connections:

- Connect path: up to 8 s to discard stale idle connections + 10 s connect +
  5 s layer probe = 23 s (no idle connections remain to drop).
- Query path: up to 8 s stale discard + 15 s operation + 1 s discard of the
  timed-out connection + 5 s layer probe + 1 s concurrent idle drop = 30 s.
- Outer bound: 10 + 15 + 5 + 8 * 1 + 5 = 43 s. It covers both paths with margin.

Failure ordering matters: if the fail-fast window is opened after awaiting the
idle drop, a slow close can push the call past the outer bound. Set the layer
and window first, then drop idle connections together.

## Verification limits

- The incident evidence is from live logs and live probe measurements.
- The revised timeout and probe values are validated by local behavior tests and
  code review. They have not yet run in a production restart.
- The restart reason at the network layer (why the probe answer was late) was
  not recorded beyond the missed-probe log lines. The lesson applies to a
  probe-induced restart cascade; it does not prove that the tunnel was healthy at
  the exact millisecond of the missed probe.

## Slow-but-live client route and a short probe budget (verified live)

- A healthy gateway answered its readiness route in milliseconds and an
  identity check with the saved credential completed in seconds. A short
  client-side model-list probe used a fixed 5 s budget. That probe missed its
  deadline on every attempt.
- A repeated identical request with the same credential answered in about
  9.7 s. The saved credential authenticated, the gateway health route was
  fresh, the key sync was fresh, and the published record pointed at the live
  endpoint.
- The client plugin fell back to its last and install-time registrations
  instead of the live model list. That is a probe-budget defect, not proof of
  a bad key, an outage, or a stale record.
- Decision: measure the actual client-facing route with the same credential
  and record its latency before blaming anything. If the route answers slower
  than the budget, size the budget above the measured latency or accept the
  documented stale fallback. A timeout on a healthy route is a probe-budget
  failure, not a reason to rotate credentials or restart the service.
- Verification limits: the precise server-side reason for the slow route
  (route load, model-list breadth, or client overhead) was not inspected.
  The measurements are general and are not tied to one deployment, host or
  environment.
- Privacy screening applied: no account, host, cluster, deployment, path or
  key identifier is recorded.
