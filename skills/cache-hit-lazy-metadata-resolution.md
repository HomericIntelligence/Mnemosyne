---
name: cache-hit-lazy-metadata-resolution
description: "Resolve expensive cache metadata only after a cache miss. Use when a cache lookup evaluates a resolver or config read before the cache is checked, hot discovery or request paths reload files and repeat warnings, a shared cache serves multiple deployment contexts, or workers show high CPU, read syscalls, and event-loop stalls while basic health checks stay fast."
category: architecture
date: 2026-12-27
version: "1.0.0"
user-invocable: false
verification: verified-live
tags: [cache, cache-hit, cache-miss, lazy-evaluation, eager-arguments, python, hot-path, event-loop, config-reload, warning-storm, shared-filesystem, deployment-context]
---

# Resolve Cache Metadata Only on a Cache Miss

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-27 |
| **Objective** | Keep expensive metadata resolution, config reads, and invariant warnings off cache-hit paths. |
| **Outcome** | Operational. The cache resolves its cookbook variant only on a miss or expiry, scopes metadata by deployment context, and removes the per-request config and warning load. |

## When to Use

- A cache exists, but a function or process evaluates a resolver, config read, policy validation, or warning-producing lookup before the cache can return a hit.
- A cheap health route stays green while a richer route or model-list call takes seconds or times out.
- Worker CPU, read syscalls, log growth, or event-loop lag rises with repeated identical warnings on a hot path.
- A module-global cache serves more than one deployment context and cached metadata can differ by context.
- A restart gives short relief, but the same latency and warning pattern returns under normal traffic.

## Verified Workflow

### Quick Reference

```python
# Wrong: Python evaluates resolve_variant(key) before cache.get sees the key.
value = cache.get(key, resolve_variant(key))

# Correct: the cache calls the resolver only after a miss or expiry.
value = cache.get(key, lambda: resolve_variant(key))


# Cache contract:
# - key identifies stable inputs: item id, bound context or root, file identity.
# - a hit returns before the resolver runs.
# - a miss resolves once, stores the value, and scopes it to the context.
```

### Suggested Approach

1. **Separate basic liveness from the slow path.** Compare a cheap health route with the slow request or discovery route. A green health response proves only that route. Measure the slow route against the direct upstream before you blame a tunnel, client, or worker pool.
2. **Look for eager work at the cache call site.** In Python, all call arguments run before the cache function body. A call such as `cache.get(item, load_variant(item))` does the expensive work on every hit. Check loops over models, requests, or stream chunks for the same pattern.
3. **Check whether the cache key forces the expensive read.** Do not resolve a full recipe, variant, or policy value only to build a lookup key. Key the cache on stable inputs such as item id, bound context or root, and file identity. Store variant-dependent metadata in a versioned or TTL entry resolved on a miss.
4. **Use the bound context.** Pass the deployment context already owned by the request path into the cache and cookbook resolver. Do not re-resolve an ambient runtime environment once per item or request.
5. **Scope shared module caches by context.** If recipe or policy metadata depends on a deployment context, include the context root or identity in the key. Keep explicit variant requests separate from lazy variant entries so one caller cannot return another context's recipe.
6. **Treat warning floods as a symptom and a load source.** A repeated invariant warning can add synchronous log writes to the hot path. Remove the expensive call from the hit path. If the warning still has value, emit it once per distinct configuration value; see [log-invariant-once-per-process](log-invariant-once-per-process.md).
7. **Test cache hits directly.** Use a spy resolver that raises or records a call. Assert zero resolver calls on a hit, one on a miss or expiry, and separate entries for two contexts that share a file path. Also test that request metadata reuses the cache.
8. **Verify the actual failure path.** Send a normal request and compare route latency with the direct upstream, log growth, worker CPU, and event-loop telemetry. Expect zero or bounded log growth on hits and normal latency on both health and the previously slow route.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ---------- | ---------------- | --------------- | --------------- |
| Treat repeated warnings as only a logging problem | Lowered or rate-limited the warning | The resolver and config read still ran on every cache hit, so CPU, filesystem reads, and event-loop stalls continued | Suppress or deduplicate the warning only after removing the expensive hit-path work |
| Restart the worker pool or gateway | Restarted the service or rolled to a new generation | In-flight work was cleared briefly, but the same hit path started the load again under normal traffic | Restart is mitigation, not the root fix; repair the cache-hit contract |
| Cache by item id only | Shared a module-global metadata cache across deployment contexts | A hit from one context could return cookbook metadata for another context | Include the deployment context or root in the shared cache key |
| Resolve the variant just to form the key | Called the variant resolver before lookup because the entry keyed on the resolved value | The resolver still ran on every hit, so the cache saved only file parsing | Key on stable identity and hold lazy or versioned variant metadata separately |
| Test only that the cached result is correct | Sent two requests and compared results | The result stayed correct while the resolver still ran on cache hits | Assert resolver call count on hits and misses, not only the returned value |

## Results & Parameters

### Configuration

```yaml
cache_metadata:
  key: [item_id, bound_context_root, file_identity]
  hit_path_resolver_calls: 0
  miss_path_resolver_calls: 1
  variant_resolution: lazy_or_ttl_on_miss
  shared_cache_scope: deployment_context
diagnostic_probe:
  fast_route: health
  slow_route: model_discovery
  compare_with: direct_upstream
  observe: [route_latency, log_growth, cpu_pct, read_syscalls, event_loop_lag]
test_contract:
  hit: resolver_not_called
  miss_or_expiry: resolver_called_once
  two_contexts_same_path: separate_entries
```

### Expected Output

- A cache hit returns without running the expensive resolver or reading config files.
- A miss or expiry runs the resolver once and stores a context-scoped result.
- A normal request adds no repeated invariant warnings and causes no background loop stall.
- The previously slow route and the basic health route both answer in normal time.
- Regression tests fail if the resolver runs on a hit or if two contexts share one metadata entry.

## Verified On

| Project | Context | Details |
| ----------- | --------- | --------- |
| Inference gateway | Live proxy rollout and source review of cache-hit behavior | Repeated model discovery stopped adding warning lines per request; discovery endpoint latency and worker CPU returned to normal. See [notes](cache-hit-lazy-metadata-resolution.notes.md). |

## References

- [Defer env coercion with a lazy resolver](architecture-defer-env-coercion-lazy-resolver.md) — import-time coercion case; this entry owns cache-hit metadata work.
- [Thread-safe cache per-key locks](architecture-threadsafe-cache-per-key-locks.md) — concurrency and cache-hit testing patterns.
- [Log an invariant once per process](log-invariant-once-per-process.md) — keep a useful invariant warning without hot-path spam.
- [A fallback must not re-enter its caller](fallback-lookup-must-not-reenter-caller.md) — a different repeated-warning and full-CPU loop branch.
- [Shared-filesystem hang diagnosis from allocation](shared-fs-hang-diagnosis-from-allocation.md) — separate a storage stall from eager resolver work.
