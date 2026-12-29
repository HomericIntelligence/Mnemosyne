---
name: api-response-cache-layer-design
license: BSD-3-Clause
description: "Design a response-cache layer for read-heavy Python API endpoints that share a cache store. Use when a plan adds Redis or another shared cache in front of HTTP reads and must define keys, per-endpoint TTLs, bounded staleness, stampede protection, fail-open behavior, invalidation, rollout, and verification."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: unverified
tags:
  - api-caching
  - response-cache
  - cache-aside
  - redis
  - ttl
  - invalidation
  - stampede-protection
  - fail-open
  - rollout
  - verification
---

# API Response Cache Layer: Design and Verification

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Produce a concrete response-cache plan for read-heavy Python API endpoints that use a shared cache store. |
| **Outcome** | Operational planning guidance. The source is a design-only session: no implementation, load test, or measurement ran. Keep `verification: unverified` until an implementation proves the rules below. |

The source plan used cache-aside with Redis and contained one defect found in self-review: it
incremented the resource version on every cache fill. Rule 3 corrects that defect.

## When to Use

- A plan adds a shared response cache, such as Redis, in front of read-heavy Python HTTP API endpoints.
- You must choose cache keys, per-endpoint TTLs, invalidation triggers, or a bounded-staleness contract.
- A cache plan must handle TTL-expiry stampedes, cache-store outages, serialization failures, rollout, or rollback.
- A plan claims correctness from pub/sub invalidation, uses one global TTL, or cites baseline traffic and latency numbers with no telemetry evidence.

Do not use this entry for these cases:

- An in-process `dict` cache with per-key thread locks: use [architecture-threadsafe-cache-per-key-locks](architecture-threadsafe-cache-per-key-locks.md).
- A read-through cache for one external API client: use [github-graphql-read-cache-mutation-invalidation](github-graphql-read-cache-mutation-invalidation.md) for boundary, allow-list, and invalidation scope.
- A decision about whether a cache tier pays off: measure reuse shape first; see [cache-tier-verdict-depends-on-reuse-shape](cache-tier-verdict-depends-on-reuse-shape.md).

## Verified Workflow

### Quick Reference

```text
Placement   cache-aside at the service read boundary; one key-builder module
Key         api:{schema_version}:{resource}:{id_or_query_digest}
Envelope    (value, resource_version); version key api:{schema_version}:version:{resource}
Version     bump on source mutation only, after commit; a cache fill stores the current version
TTL         per endpoint; TTL is the correctness backstop, invalidation events are best effort
Stampede    probabilistic early refresh; prewarm hot keys after deploy
Outage      cache error is a miss; breaker after 3 errors in 10 s opens for 30 s
Rollout     CACHE_ENABLED=false makes the decorator a pass-through; canary, then full
Verify      hit == source; write invalidates; version mismatch is a miss; N-way miss bound
```

### Suggested Approach

1. **Place cache-aside at the read boundary and centralize key construction.** Put the lookup in the service or query function that defines the read, not in each route handler. Keep every key builder in one module. Build keys from stable identity: resource name, identifier or normalized query digest, and a schema version prefix. Normalize filter, sort, and pagination inputs before a digest. Do not put raw tokens, credentials, or personal data in a key.

2. **Set TTLs per endpoint and treat TTL as the correctness backstop.** Write one TTL row for each cached read, with its invalidation trigger. A list or aggregate read can use a longer TTL only when the endpoint accepts that staleness. Do not make pub/sub or event invalidation the correctness mechanism: a lost message or an offline instance leaves stale data with no expiry. Set the TTL at or below the maximum staleness that the endpoint accepts.

3. **Bound staleness with a resource version envelope.** Store `(value, resource_version)` in the entry and compare it with a separate version key on read. A mismatch is a miss. The source write path increments the version after its commit. A cache fill writes the current version into the envelope and must not increment it. A fill that increments the version invalidates every sibling entry for that resource and collapses the hit rate. Read the entry and version key in one round trip when the client supports it.

   ```python
   # Correct: mutate the source, commit, then bump the resource version.
   db.commit()
   cache.incr_version(resource)

   # A cache fill copies the current version; it never changes it.
   version = cache.get_version(resource)
   cache.set(f"api:v1:{resource}:{key_id}", (value, version), ttl=ttl)
   ```

4. **Prevent stampedes without a lock on every read.** Use probabilistic early refresh. As the remaining TTL falls, increase the probability that one caller refreshes the entry before expiry; the other callers keep reading the current value. Use a per-key lock only for an in-process cache that needs one. Prewarm hot keys after a deploy or flush to avoid a cold-cache herd.

5. **Make the cache fail open.** Wrap every cache operation. A connection error or timeout becomes a miss, and the request continues to the source. Add a circuit breaker: after a small number of consecutive errors (for example, 3 in 10 s), skip cache calls for a cooldown (for example, 30 s) and log a warning. Do not return a server error because the cache is down. Do not block a write on a cache failure.

6. **Invalidate from write paths through the same key builders.** After a successful source commit, delete the single-resource key and the affected list keys. Invalidate in a `finally` block around the write when the outcome can be unknown. Use SCAN-based deletion or a generation counter for pattern invalidation; do not use KEYS in production. Publish invalidation events for other instances, and accept that the TTL covers lost events.

7. **Encode the entry explicitly and define a fallback.** Use a compact encoding such as MessagePack or JSON for the envelope. If the value cannot be encoded, log a warning and skip caching or use a documented fallback; do not fail the request. Keep a schema version in the key or envelope so an old payload cannot decode as a new shape. Write the entry with `NX` and `EX` or an atomic pipeline. Never serve an entry whose version does not match the current schema.

8. **Ship behind a flag and expose the cache state.** Default `CACHE_ENABLED` to off or a small canary percentage. The flag turns the decorator into a pass-through for rollback. Emit hit, miss, eviction, invalidation, and operation-duration counters per endpoint. Add a health route that pings the store and a response header such as `X-Cache: HIT|MISS` for tests. Support a bypass header such as `Cache-Control: no-cache` that skips the cache read and write.

9. **Define the verification contract before implementation.** Include tests for these cases: a hit equals the source response; a write invalidates the affected read; a version mismatch is a miss; a cache-store error falls through to the source; N concurrent misses call the source at most a small bound; a TTL-expiry load test holds its P99 target. Give explicit targets for P95 latency, hit rate, and source QPS. Check the health route, metrics, breaker, prewarm, and rollback flag. Label a baseline as measured only when telemetry supplies it; otherwise mark it as an assumed target.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | ------------- |
| Bump the resource version on every cache set | The source plan bumped the version counter inside the cache `set` operation | Every fill changes the version for all other entries of that resource, so sibling reads miss and the hit rate collapses | Increment the version only on source mutation; a cache fill copies the current version into the envelope |
| Use event invalidation as the correctness guarantee | Pub/sub deletion events would clear entries while TTL was treated as a fallback | A lost message or disconnected instance leaves stale data with no expiry bound | Set TTL at or below the accepted staleness; treat invalidation events as an optimization |
| Cite baseline traffic and latency numbers as measurements | The plan stated traffic share, latency, and pool saturation as facts from the past 30 days although no telemetry was supplied | The reader cannot verify the baseline, and the problem statement looks measured when it is assumed | Mark unsupplied baselines as assumed targets; report only telemetry-backed values as measurements |

## Results & Parameters

### Configuration

```text
key prefix       api:{schema_version}:{resource}:
entry            (value, resource_version)
version key      api:{schema_version}:version:{resource}
version bump     source write path only, after commit; cache fill stores the current version
TTL starters     60 s for list reads; 120-300 s for single-resource and aggregate reads
breaker          3 consecutive errors in 10 s -> 30 s cooldown; open state means miss
flags            CACHE_ENABLED=false or canary percent; Cache-Control: no-cache skips read and write
metrics          cache_hits_total, cache_misses_total, cache_invalidations_total, cache_duration_seconds
verify targets   hit equals source; version mismatch is a miss; store error is a miss; concurrent misses <= bound; explicit P95, hit-rate, and source-QPS targets
```

### Expected Output

- A plan with one key-builder module, a per-endpoint TTL and invalidation table, a service-boundary cache-aside decorator, fail-open error handling with a breaker, metrics, and a rollback flag.
- Tests and load checks that prove hit correctness, invalidation, version mismatch, outage fallback, and bounded concurrent source calls.
- Baseline numbers that are either measured from telemetry or labeled as assumptions.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Design-only planning session | A six-section implementation plan for an API caching layer, with no repository or telemetry supplied | [notes](api-response-cache-layer-design.notes.md) — source decisions and the version-bump defect found in self-review; no implementation or measurement ran. |

## References

- [GitHub GraphQL read cache: boundary, key, and mutation invalidation](github-graphql-read-cache-mutation-invalidation.md)
- [Thread-safe per-key cache with lock guards and TTL](architecture-threadsafe-cache-per-key-locks.md)
- [Cache tier verdict depends on reuse shape](cache-tier-verdict-depends-on-reuse-shape.md)
- [Resolve cache metadata only on a cache miss](cache-hit-lazy-metadata-resolution.md)
