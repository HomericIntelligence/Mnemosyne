# Evidence notes: automation-loop-saturation-launch-gating

Supporting evidence for [automation-loop-saturation-launch-gating](automation-loop-saturation-launch-gating.md). Repository, organization, deployment, host, and issue identifiers are withheld per the learn privacy rules; the patterns and measurements below are the decision-relevant content.

## Context

- A per-issue automation loop (planner, plan-reviewer, implementer, implementation-reviewer, merge-wait, drive-green agent roles) running against a self-hosted model gateway that serves many deployments.
- Each plan-review stage runs a two-participant panel plus an aggregator, so one item can occupy several concurrent agent jobs.
- The operator requested a high worker count for a large issue batch.

## Concurrency-window evidence

The provider-concurrency option is implemented as a warning, not a bound. The
relevant code computes:

```python
work_window = max(1, config.parallel_repos * config.max_workers)
if provider_cap is not None and work_window > provider_cap:
    LOG.warning(
        "Provider concurrency warning: C=%d exceeds N=%d for active providers %s. "
        "Lower --max-workers or --parallel-repos.",
        work_window, provider_cap, ...)
```

The option's own help text reads "Warn when the main work window exceeds this
provider concurrency." It does not resize the worker pool, throttle job dispatch,
or queue agent calls. The window that reaches the gateway is therefore
`parallel_repos * max_workers`, and the only ways to reduce it are lowering
`--max-workers` or `--parallel-repos`.

## Observed saturation signatures

A high-worker run against a shared gateway produced, in order:

- `provider.rate-limit: global request queue is full`
- `provider.internal: timed out waiting for an admission slot`
- `provider.internal: front door capacity exhausted; retry later`
- a shared breaker log: `Circuit breaker 'agent:<provider>' opened after N
  consecutive failures`
- many later items failing fast with `circuit_open`, although they never issued a
  provider request

Standalone probes against the same gateway returned HTTP 429 `scheduler_queue_full`
and HTTP 503 for the saturated role models, while an implementation-only model
still returned the expected token. Repeated probes minutes apart kept returning
429 / 503, so the saturation was sustained, not a single burst.

## Probe and hold method

```bash
# Require the token; an exit code is not liveness.
probe() { timeout 75 <agent-cli> run --model "<provider>/$1" \
  "Reply with exactly: OK" 2>&1 | grep -q OK; }

# Hold the launch when a planning or review role is saturated.
for role_model in <planner> <reviewer> <implementer>; do
  probe "$role_model" || echo "HOLD: $role_model saturated"
done
```

## Decision branches

- All role models probe OK and the window is sized to capacity: launch.
- A planner or reviewer model is saturated: hold, or reduce scope to the healthy
  roles, and re-probe later.
- A run already failed with 429 / 503 / `circuit_open`: re-probe, lower the
  window, and relaunch; do not count `circuit_open` items as separate defects.
- Active manual work exists on the same issues (branches or pull requests created
  during the run): do not launch a competing loop; coordinate or stand down.
