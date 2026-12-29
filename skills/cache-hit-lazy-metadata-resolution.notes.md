# Notes: Cache-Hit Lazy Metadata Resolution

## Source Incident

A production inference gateway showed fast health responses while its model-list route timed out for clients. Direct upstream probes failed the same way, which ruled out the client tunnel as the root cause. Workers showed sustained CPU use, high read syscall rates, multi-second event-loop stalls, and socket pressure. A hot replacement generation repeated the same behavior under ordinary traffic.

The source defect was an eager resolver argument on a cache-hit path. Discovery and inference called a model-variant resolver before entering the cookbook caches. Each call re-read deployment configuration and could emit the same warning from the event loop. A worker pool multiplied that cost across concurrent requests.

The fix changed the cache interface to accept a lazy variant resolver. The cache now calls it only on a miss or expiry, uses the bound deployment context instead of the ambient runtime, and scopes shared metadata cache entries by deployment root. Explicit variant queries remain separate from lazy variant resolution.

## Supporting Evidence

- Before the change, model discovery could exceed a 20-second client limit, while one discovery response could coincide with tens of thousands of repeated warning lines.
- After the lazy resolution change was deployed, repeated direct model-list requests returned HTTP 200 in about 1.3 to 1.4 seconds, and each request added no new bytes to the proxy log. Health route latency stayed in milliseconds.
- A long-running evaluation is a separate load factor. The cache fix removed the per-request config and warning work; it does not prove that capacity under every workload is unlimited.

## Verification Boundary

- Source review confirmed the lazy resolver, bound-context use, and context-scoped cache keys.
- The source change included regression tests for cache-hit resolver call counts and separate deployment contexts. Those tests were not re-run during this learning write.
- Live verification covered the direct upstream discovery route. Login-node tunnel edges and the second cluster were not independently probed in that environment.
- Legacy log files still contain the earlier warning burst. Check new log growth during a fresh request; do not use old tail contents as current evidence.

## Relationship to Existing Entries

- `architecture-defer-env-coercion-lazy-resolver.md` covers eager environment coercion at module import. This intent is cache-hit metadata work on request paths.
- `architecture-threadsafe-cache-per-key-locks.md` covers locking and testing per-key caches. This entry covers keeping expensive metadata resolution off hits and scoping shared entries by deployment context.
- `log-invariant-once-per-process.md` covers warning deduplication. Warning cleanup is secondary here; the required fix is to stop the eager resolver and config read.
- `fallback-lookup-must-not-reenter-caller.md` covers a recursion loop with repeated warnings. It does not cover eager resolver arguments or shared context caching.
