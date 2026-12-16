# Notes: fleet-model-smoke-validation

Privacy-safe supporting evidence for the main entry. Project, cluster, model,
account, host, and path identifiers are generalized away. No credential,
endpoint, or internal address is retained here.

## Source evidence

- The sweep ran on two clusters. Each cluster's model-list route returned the
  registered rows with a per-row state and live-replica count; the route needed
  no credential.
- One cluster registered 14 rows: 8 live, 4 starting, 1 floor-breach, and
  1 retired-spelling alias row in `unknown` state with a null replica count.
- The other cluster registered 32 rows: 7 live, 15 starting, 6 off, and
  4 `unknown`, including the retired-spelling alias row.
- 15 smoke attempts ran against the live rows: 12 returned HTTP 200 with the
  expected short answer. Three attempts failed:
  - One model returned a serving-set refusal. Its row had moved from `live` to
    `starting` with zero replicas and pending scale-out jobs between
    enumeration and request. The state recheck classified the refusal as a pool
    transition.
  - The same model failed on the second cluster: every bounded attempt ended in
    a read timeout at the client deadline, then a remote-protocol error, while
    the inventory kept reporting one live replica. The mismatch was reported as
    the finding, not as a confirmed root cause.
  - A second model failed on the first cluster only: the inventory kept
    reporting one live replica while every bounded attempt returned a
    serving-set refusal. The same model passed on the second cluster, so the
    report pointed at the local pool, not the shared artifact.
- Two passing models spent most of their completion budget on reasoning tokens;
  their visible content was still the expected short answer. They pass the gate.
- Sixteen recipe-catalog entries were registered on neither production gateway;
  they were reported as coverage gaps, not failures.

## Run shape

```bash
# Per cluster, from a login node with the published client and a saved key:
for m in <live-model-ids>; do
  timeout 180 <client> smoke "$m" > "$artifact/$m.out" 2>&1
  # classify from the full output file, never from a single line position
done
```

- One bounded completion per model; the client's own request timeout applies.
- State rechecks between attempts used the same read-only model-list route.
- Retry budget: two retries per model, then classify and report.

## Evidence boundary

A pass proves that one bounded completion traversed the full stack for one
model on one cluster at one time. It does not prove quality, throughput,
context handling, batch behavior, or production readiness. A failure proves the
request path did not complete; the state recheck and cross-cluster pattern
narrow the suspicion class but do not confirm a root cause.

## Decision delta from adjacent guidance

- [containerized-serving-smoke-verification](containerized-serving-smoke-verification.md)
  proves one sealed image inside a scheduler container step and excludes routed
  or gateway serving. This entry covers the opposite surface: the production
  gateway fleet, via the public client.
- [live-evaluator-smoke-evidence](live-evaluator-smoke-evidence.md) filters the
  catalog to live rows to select one model for an evaluator run. This entry
  scopes a whole sweep and classifies failures.
- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md)
  supplies the declared/published/served distinction and the single serving-set
  probe. This entry adds sweep scoping, state-drift rechecks, bounded retries,
  and cross-cluster attribution.