---
name: nats-py-pull-subscription-drain-hang
description: "Fix shutdown hangs in Python NATS clients that use JetStream pull subscriptions. Use when nc.drain(), a subscriber-thread stop, or process shutdown times out, when an event-loop thread stays alive after stop, or when teardown output contains nats-py reconnect and connection-refused errors."
category: debugging
date: 2026-12-18
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - nats
  - nats-py
  - jetstream
  - pull-consumer
  - pull-subscription
  - drain
  - drain-timeout
  - shutdown-hang
  - shutdown-timeout
  - asyncio
  - pending-queue
  - queue-join
  - task-done
  - faulthandler
  - unsubscribe
  - reconnect-loop
  - live-broker-test
---

# Pull-Subscription Drain Hang in nats-py

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-18 |
| **Objective** | Stop a Python NATS client with JetStream pull subscriptions from hanging during graceful shutdown. |
| **Outcome** | Operational. The root cause is verified in the nats-py source and by a thread stack dump; unsubscribe pull subscriptions before drain and bound the shutdown wait. |

In nats-py, `Client.drain()` starts a `_drain()` task for each subscription
and waits for all tasks, bounded by `drain_timeout`. The default
`drain_timeout` is 30 seconds. `Subscription._drain()` sends `UNSUB`, flushes,
and then awaits `self._pending_queue.join()`.

The `join()` completes only when the number of `task_done()` calls matches the
number of queued items. A callback subscription runs the `_wait_for_msgs`
task, which marks each processed item done. A JetStream pull subscription
(`js.pull_subscribe(...)`) has no callback task. Its consumer calls `fetch()`.
In nats-py 2.16.0, the `queue.get_nowait()` paths in `JetStreamContext.fetch`
take messages from `_pending_queue` without `task_done()`. Unconsumed
deliveries also stay queued. The unfinished count therefore does not reach
zero, and `join()` waits for the full drain timeout.

When the caller's stop timeout is shorter than `drain_timeout`, the thread
join expires first. The subscriber thread stays alive with an open connection.
If a test fixture then stops the broker, the leaked nats-py client continues
its reconnect loop and prints `ConnectionRefusedError` from
`_select_next_server`. That error is a secondary symptom, not the cause of
the hang.

## When to Use

- A Python NATS JetStream subscriber hangs in `nc.drain()`, in a thread
  `stop()`/`join()`, or at process exit.
- A shutdown log reports a timeout, or `Thread.is_alive()` is true after
  `stop(timeout=...)` returns.
- A stack dump of the stuck thread shows the event loop in `select()` under
  `run_until_complete`.
- Test output fills with `ConnectionRefusedError` after the broker or fixture
  stops.
- The subscriber uses `pull_subscribe()` or a pull consumer instead of a
  callback subscription.

## Verified Workflow

### Quick Reference

Stop the fetch loop, unsubscribe the pull subscriptions, and bound the drain:

```python
# Run after the fetch loop exits.
for subscription in pull_subscriptions:
    await subscription.unsubscribe()   # does not call Queue.join()

try:
    await asyncio.wait_for(connection.drain(), timeout=5.0)
except Exception:
    if not connection.is_closed:
        await connection.close()
```

`unsubscribe()` removes the subscription immediately and sends `UNSUB`. When
no subscriptions remain, `drain()` creates no `_drain()` tasks. The bounded
drain and the `close()` fallback keep shutdown finite if the connection is in
another state.

### Suggested Approach

1. **Identify the stuck thread before the transport.** A stack dump of the
   hanging process shows the event loop inside `selectors.select` →
   `base_events._run_once` → `run_forever` → `run_until_complete`. This shape
   means the loop is idle and waits on a future that does not resolve. It
   does not indicate a busy loop.
2. **Read the shutdown path of the installed client.** Find `Client.drain()`
   and `Subscription._drain()`. Check whether `_drain()` calls
   `_pending_queue.join()`. Compare `drain_timeout` (default 30 s) with the
   caller's join or health deadline (for example, 15 s).
3. **Check pending-queue accounting for the subscription type.** For pull
   subscriptions, examine each path that takes a message from
   `_pending_queue`. In nats-py 2.16.0, `next_msg()` and the callback loop
   call `task_done()`, but the `get_nowait()` paths in `JetStreamContext.fetch`
   do not. One unmatched item keeps `join()` blocked.
4. **Remove the cause before draining.** Call `await subscription.unsubscribe()`
   for each pull subscription after the fetch loop exits. Do not wait for
   `drain()` to finish first. Keep pending acknowledgements and handlers
   complete before you close the connection.
5. **Bound the shutdown.** Wrap `drain()` in `asyncio.wait_for(...)` with a
   small timeout, and call `await connection.close()` if the connection is
   still open. As an alternative, set a small `drain_timeout` in
   `nats.connect(...)`; this shortens the delay but does not remove the join
   wait.
6. **Confirm the fix.** Stop returns in a short time, `thread.is_alive()` is
   false, and the logs contain no reconnect loop after the broker stops.

Notes:

- Callback subscriptions are different: their `_wait_for_msgs` task marks
  items done, so they normally drain. The stall belongs to subscriptions
  without a consumer task, such as JetStream pull subscriptions.
- If the code does not need to process in-flight messages at shutdown,
  `await connection.close()` alone is sufficient. Drain is for graceful
  per-subscription completion.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Chase the connection-refused errors | Checked broker liveness and broker logs for the `ConnectionRefusedError` traces. | The broker was listening during the test. The refusals came from the hung thread's client after the test broker stopped. | Find the thread that fails to exit before you inspect the transport. |
| Treat the failure as a broker provisioning limit | Raised the test broker store limit to fit the declared stream reservations; this removed a separate opaque `ServerError()` provisioning failure. | The subscriber thread still hit the shutdown timeout and hung after it processed its message. | Keep provisioning failures separate from the shutdown hang. Reproduce the hang alone. |
| Call `nc.drain()` with live pull subscriptions | Used the normal graceful drain as the final shutdown step. | `Subscription._drain()` waited in `_pending_queue.join()` because the pull-subscription fetch does not mark each dequeued item done; drain consumed the full 30 s timeout. | Unsubscribe pull subscriptions before drain, or close the connection after the fetch loop stops. |

## Results & Parameters

### Configuration

- nats-py client: version 2.16.0. Verify the pending-queue code in the
  installed version.
- Broker used for reproduction: nats-server 2.15.1 with JetStream.
- Relevant nats-py default: `DEFAULT_DRAIN_TIMEOUT = 30` seconds.
- Observed failure: `stop(timeout=15)` returned while the subscriber thread
  stayed alive; the thread log reported `shutdown timed out`.
- Fix parameters: unsubscribe each pull subscription first; bound the drain
  to about 5 s; call `close()` as the fallback.

### Expected Output

- Shutdown: `stop()` returns before its timeout and `thread.is_alive()` is
  false.
- Logs: no repeated `nats: encountered error` or `ConnectionRefusedError`
  after the broker stops.
- Message processing: the handler receives each message once; an idle poll
  exits at the next fetch timeout (for example, 0.5 s).

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| An internal Python service | Live nats-server 2.15.1 and nats-py 2.16.0 integration test | A subscriber thread processed one message, then `stop(timeout=15)` timed out with the thread alive. A faulthandler dump showed the event loop in `select()`. The nats-py 2.16.0 source showed `_pending_queue.join()` in `_drain()` and `get_nowait()` paths without `task_done()` in JetStream `fetch()`. See [notes](nats-py-pull-subscription-drain-hang.notes.md). |

## References

- [nats-py source repository](https://github.com/nats-io/nats.py)
- [NATS subscriber at-most-once design](nats-subscriber-ack-atmost-once-design.md)
- [JetStream flaky stream state leak](testing-jetstream-flaky-stream-state-leak.md)
