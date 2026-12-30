# Notes: Async Shared Read Cancellation Safety

## Evidence

- A map held one in-flight task per resource key so concurrent request handlers shared a slow capacity read.
- Source review found that a direct `await task` let one cancelled waiter cancel the shared task. Other waiters then received `CancelledError`. Cleanup after the `try` block did not run, so the cancelled task remained in the map and poisoned later calls.
- The fix used `await asyncio.shield(task)`. A done callback removed the map entry only when it still pointed to that task. Cancellation was re-raised explicitly. Other exceptions returned a false answer. The bounded cache write ran after the shielded await.
- Mutation check: replacing `asyncio.shield(task)` with plain `await task` made the cancellation test fail. Restoring the shield made it pass.
- Test setup that made the cancellation test load-bearing:
  1. Prime the routing snapshot, then clear the result cache so the burst starts cold.
  2. The reader sets an event once it starts.
  3. Start the other concurrent callers, wait until they join the shared in-flight read, then cancel one caller.
  4. Assert that the other callers return the normal answer, that the in-flight map is empty, and that a later call returns the normal answer.
- Dedupe contract: eight concurrent callers on a cold cache produced one reader call and the same answer for all callers.
- A rewrite during review remediation dropped the cache write. The TTL test failed because the cache map stayed empty. Rerunning the focused suite caught it.
- One intermediate edit added a second definition of the helper in the same module. The later definition shadowed the first. Removing the dead definition left one code path.
