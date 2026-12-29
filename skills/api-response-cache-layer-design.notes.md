# Notes: API Response Cache Layer Design

Support for [api-response-cache-layer-design](api-response-cache-layer-design.md).
This file is not part of normal skill retrieval.

## Evidence source

- A design-only request for a six-section implementation plan (Problem, Design, Files, Steps, Risks, Verification) for adding a caching layer to a Python API.
- The request supplied no repository, code, telemetry, or load measurements.
- The response was a planning document. No code was written, no test ran, and no metric was collected.

## Design decisions recorded in the main skill

- Cache-aside with Redis at the service read boundary, centralized key builders, and a schema-version prefix in keys.
- Per-endpoint TTLs as the correctness backstop; invalidation events as an optimization.
- Version envelope `(value, resource_version)` with a separate version key for bounded staleness.
- Probabilistic early refresh for stampede protection; a circuit breaker for cache-store outages.
- SCAN-based batch invalidation, MessagePack with a documented fallback, a feature-flag rollback, metrics, and a verification matrix.

## Defect found in self-review

The source plan's `set(key, value, ttl, resource)` step said it bumped the version counter when it
wrote a cached value. With that rule, each cache fill increments the version and invalidates every
other entry for that resource. The corrected rule: increment the version only on a source mutation
after its commit; a cache fill writes the current version into the envelope without changing it.

## Evidence limits

- No repository, implementation, test, load test, or metric supports the starter values (TTLs, breaker counts, cooldown).
- Traffic, latency, and pool-saturation figures in the source plan were illustrative because no telemetry existed. The skill requires future plans to label such values as assumptions.
- `verification` stays `unverified` until an implementation exercises the rules.

## Privacy

The notes keep no project, product, host, or personal identifiers from the source session.
