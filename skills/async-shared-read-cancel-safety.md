---
name: async-shared-read-cancel-safety
license: BSD-3-Clause
description: "Share one in-flight async read among concurrent callers without caller cancellation poisoning the cache. Use when: (1) a map keeps one asyncio task per key so concurrent callers share a slow read such as an HTTP metrics probe or a metadata read, (2) a caller can be cancelled by a client disconnect, timeout, or gather cancellation while the read is in flight, (3) a cancelled shared task leaves later callers failing or the dead task in the map, (4) a cancellation test still passes when the shield is removed."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - asyncio
  - cancellation
  - shield
  - single-flight
  - in-flight-dedupe
  - cache
  - done-callback
  - test-vacuity
---

# Async Shared In-Flight Read: Shield Cancellation and Clean Up in a Done Callback

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Share one slow async read among concurrent callers, and keep the shared entry usable when one caller is cancelled. |
| **Outcome** | Successful. The shared read is awaited through `asyncio.shield`, a done callback removes the in-flight map entry, and a cancellation test that fails without the shield proves the behavior. |
| **Verification** | verified-local. Focused tests passed with the fix. The cancellation test failed when the shield was removed and passed again when the shield was restored. |

## When to Use

- A map stores one `asyncio.Task` or future per key so concurrent callers share one slow read, such as a replica metrics or capacity probe, an HTTP metadata read, or a file read.
- A caller can be cancelled while the shared read is in flight: a client disconnect, a request timeout, or cancellation of a parent `asyncio.gather`.
- Later callers raise `CancelledError` from a cached in-flight task, or the map keeps an entry after the task has finished or was cancelled.
- A cancellation test passes with the shield removed, so it does not prove cancellation isolation.

Do not use this entry for a plain value cache without shared in-flight work.

## Verified Workflow

### Quick Reference

```python
task = self._inflight.get(key)
if task is None:
    task = asyncio.ensure_future(self._read(key))
    self._inflight[key] = task
    task.add_done_callback(lambda t, k=key: self._finish(k, t))

try:
    value = await asyncio.shield(task)
except asyncio.CancelledError:
    raise
except Exception:
    value = fallback

def _finish(self, key, task):
    if self._inflight.get(key) is task:
        self._inflight.pop(key, None)
```

```text
await shared task   -> asyncio.shield(task)
cancel path         -> except asyncio.CancelledError: raise
cleanup             -> done callback; compare task identity before pop
cache write         -> after the shared answer, or inside the shared read
test order          -> cold cache, wait for read start and waiter join, cancel one caller
test proof          -> fails with plain await task, passes with asyncio.shield(task)
```

### Suggested Approach

1. **Store one shared task per key and remove the map entry in a done callback.** Do not put the `pop` after the `try` block. `asyncio.CancelledError` derives from `BaseException`, not `Exception`, so a direct `await task` can raise it past an `except Exception` handler and skip code after the `try` block. The dead task stays in the map for every later caller. In the callback, pop the entry only if the map still maps that key to that exact task, so a newer task is not removed.

2. **Await the shared task through `asyncio.shield`.** A direct `await task` lets one cancelled waiter cancel the shared task for all other waiters. With `shield`, the cancellation applies only to the cancelled waiter. The read continues for the other waiters, and the callback clears the entry when the read finishes.

3. **Re-raise cancellation and convert only `Exception` to the fallback answer.** Keep cancellation semantics for the cancelled caller. The shared read handles its own timeout or failure, and each waiter converts an `Exception` to the fallback answer.

4. **Write the cache result in the path that runs for every waiter.** Put the bounded cache write after the shielded await, or inside the shared read. A rewrite can lose the cache write while the read still works; the TTL and cache-hit tests then fail. Remove duplicate definitions of the helper so the intended one runs, and rerun the focused tests after each rewrite.

5. **Make the cancellation test load-bearing.** Set up the test so the cancel lands while the read is shared:
   - clear the result cache so the burst starts from a cold miss; a cached answer returns before any shared task exists;
   - wait for an event that the reader sets after it starts;
   - start the other waiters and let them join the same in-flight task before you cancel one caller;
   - assert that the other callers get the normal answer, that the map is empty after the read finishes, and that a later call still answers;
   - temporarily replace `asyncio.shield(task)` with `await task` and run the test. It must fail. If it passes, the waiters did not share the read or the cancel arrived before the read started.

6. **Test the dedupe bound and the cache expiry too.** Start a cold burst of several concurrent callers (for example, eight) and assert that the reader ran once and all callers received the same answer. Assert that a cached answer expires after its TTL and the reader runs again.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Direct `await task` with cleanup after the `try` block | Stored the shared task in a map, awaited it directly, and popped the map entry on the line after the `try`/`except Exception` block | A cancelled caller cancelled the shared task. The other waiters got `CancelledError`, a `BaseException` that `except Exception` does not catch. The `pop` line did not run, so the cancelled task stayed in the map and every later call raised `CancelledError` | Await through `asyncio.shield` and remove the entry in a done callback or `finally`. Re-raise `CancelledError` explicitly |
| Cancel after `await asyncio.sleep(0)` with a primed cache entry | The cancellation test primed the snapshot and cancelled the caller after one event-loop turn | The test passed with the shield removed. The cached answer short-circuited the shared read, or the child tasks had not started, so the cancellation never reached a shared task | Clear the result cache, wait for the reader to signal its start, and wait for the other waiters to join before the cancel. Prove the test fails without the shield |
| Rewrite the helper during review remediation and drop the cache write | The helper was rewritten to add the shared task; the new version returned the shielded answer without updating the time-bounded cache map | The read and routing tests passed, but the TTL test failed because the cache map stayed empty | Keep the cache write in the code path under test. Rerun the focused tests after each rewrite, and remove duplicate definitions of the same helper |

## Results & Parameters

### Configuration

```text
map key            resource identifier (URL or path)
shared task        asyncio.ensure_future(read(key))
await              asyncio.shield(task)
cleanup            done callback: pop key only if map[key] is task
cancelled path     except asyncio.CancelledError: raise
failure path       except Exception: fallback value
cache write        after the shared result on every waiter, or inside the shared read
dedupe test        N concurrent cold callers -> 1 reader call
cancel test        cold cache + waiters joined + cancel one caller -> others answer; map empty
proof              test fails with plain await task, passes with asyncio.shield(task)
```

### Expected Output

- A cold burst of concurrent callers runs the reader one time, and every caller receives the same answer.
- One cancelled caller does not change the answer for the other callers, does not cancel the shared read, and leaves no entry in the in-flight map.
- A later call still answers after the cancelled read completes.
- With the shield removed, the cancellation test fails while the read is shared.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Local focused test suite | Cancellation, dedupe, and TTL contracts for one shared async read helper | Verified with the shield removed (test fails) and restored (test passes); see [notes](async-shared-read-cancel-safety.notes.md). |

## References

- [Concurrency and process reliability patterns](concurrency-and-process-reliability-patterns.md)
- [Thread-safe per-key cache with lock guards and TTL](architecture-threadsafe-cache-per-key-locks.md)
- [Probe mutation restore verification](probe-mutation-restore-verification.md)
