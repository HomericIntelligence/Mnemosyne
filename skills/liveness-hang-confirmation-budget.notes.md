# Notes: Liveness Hang Confirmation Budget

Privacy-safe supporting evidence for `skills/liveness-hang-confirmation-budget.md`.
All coordinates are generalized. No project names, product names, model names,
node names, job identifiers, issue identifiers, or internal paths are recorded
here.

## Source incident shape

A multi-layer serving system registered a donated compute node's engine with a
central router. The engine's service plane stopped answering; the compute
plane was dead. Three layers each had the same blind spot:

1. Agent-side step wrapper: the liveness loop confirmed death after three
   consecutive definite failures. Timeouts were "unknown" and never counted.
2. Supervisor route pass: three consecutive definite failures removed the
   route and tore the group down. Timeouts returned "no answer" and never
   counted.
3. Central router: the deployed image had no probe-eviction feature. The
   feature existed as a reviewed source patch stack, but the deployed artifact
   predated it (see the provenance caution below).

Result: the hung engine held its route, a multi-GPU allocation, and its
registration for over 20 hours. The router kept sending requests into it. The
pool advertised one more replica than it could serve. Scheduler accounting
showed the job RUNNING; the node itself was healthy. The failure was in the
engine, not the host.

## Why the budgets stay separate

- Merging timeouts into the definite budget causes false kills: a healthy but
  busy component can time out under load (long prefill, queued event loop).
  This is the original design rationale for "a timeout is not evidence of
  death."
- Discarding timeouts leaves the hang class unbounded: a hung component
  produces no definite failure, so every definite-failure budget stays at
  zero.
- Separate streaks with cross-reset bound every failure pattern:
  - alternating ok/timeout: the unknown streak resets on ok; never confirms;
    correct, because the component answers sometimes.
  - alternating ok/definite: the definite counter resets on ok; never
    confirms; correct, because the component answers successfully.
  - sustained timeouts: the unknown streak reaches the budget; confirms hung.
  - sustained definite failures: the definite counter reaches its budget;
    confirms dead.
  - mixed timeout/definite: the definite counter still grows (it is not reset
    by unknowns); the component confirms dead on its own schedule.

## Deployment provenance caution

The router-side half of the fix (probe eviction) existed as a reviewed source
patch stack for weeks while the deployed router image predated it. A
repo-state check ("the code is merged") did not prove the running system had
the feature. Before concluding that a gap is fixed, compare the running
artifact's provenance — build date or digest versus the feature's merge date —
and record the rebuild path when the artifact lags. In the source work, this
check is what turned "the eviction code exists" into "the eviction code is not
running."

## Test shape that worked

- Wrapper level: run the real step lifecycle in a child process against a
  local health server that can hang (sleep past the probe timeout) or refuse.
  Shrink the interval, timeout, and budget constants in the child so the test
  runs in seconds. Assert termination within budget plus one interval; assert
  survival when a good answer resets the streak; assert the sibling process is
  never signalled.
- Supervisor level: drive the real route-pass function with an injected probe
  verdict. Assert route removal and group teardown at the budget; assert reset
  on a healthy answer; assert reset on a definite failure.
- Keep the definite-failure tests unchanged. They prove the new budgets did
  not alter existing semantics.
- Do not assert log prose; assert the recovery effect (termination, route
  removal, replacement). One bounded log line per confirmation is the evidence
  channel for operators.

## Parameters from the validated implementation

- Wrapper: probe interval 15 s, probe timeout 5 s, definite threshold 3, hang
  threshold 20. Detection bound about 6.7 minutes.
- Supervisor route pass: pass-based streak of 20 no-answer passes. Detection
  bound about 10 minutes or more at the fleet-loop period.
- Both streaks are memory-only. A supervisor restart re-arms the count; this
  is conservative — detection takes longer after a restart, and a false kill
  is never the result.
- The streak map is pruned each pass to the heads the pass evaluated, so the
  map stays bounded by fleet size and stale counts cannot confirm a hang for
  a row that stopped being probed.

## Residual risk

A healthy engine whose liveness handler blocks for every probe across the
whole unknown budget (about 6.7 minutes on a local probe) would be terminated.
The budget is deliberately generous for this reason. The single confirmation
log line lets operators correlate a restart with a probe outage.