# NATS Pull-Subscription Drain Hang — Source Session Notes

## Verification Status

Root cause verified locally on 2026-12-18 against `nats-py` 2.16.0 and
`nats-server` 2.15.1:

- the subscriber thread reproduced the shutdown timeout and stayed alive;
- a faulthandler dump showed the event loop thread stack;
- the nats-py source contains the blocking `join()` and the unmatched
  pending-queue items.

The shutdown fix was prepared from this diagnosis. The post-fix integration
suite re-run was not observed in the capture session; this note does not claim
an unobserved test result.

## Evidence from the nats-py 2.16.0 Source

- `nats/aio/client.py`: `DEFAULT_DRAIN_TIMEOUT = 30`; `Client.drain()` creates
  one `sub._drain()` task per subscription and waits with
  `asyncio.wait_for(drain_is_done, self.options["drain_timeout"])`. On timeout
  it cancels the gather and runs `flush()` and `_close(CLOSED)`.
- `nats/aio/subscription.py`: `Subscription._drain()` sends UNSUB, calls
  `flush()`, then runs `await self._pending_queue.join()`.
- `nats/aio/subscription.py`: `_wait_for_msgs` (callback path) and `next_msg()`
  call `task_done()`.
- `nats/js/client.py`: `JetStreamContext.fetch` consumes `_pending_queue` with
  `queue.get_nowait()` in its fast paths and does not call `task_done()`.
- `nats/aio/client.py`: the message dispatcher adds deliveries with
  `put_nowait()`.

## Reproduction Shape

1. Start a subscriber thread with one JetStream pull subscription.
2. Publish one message and confirm the handler received it.
3. Call `stop(timeout=15)` (sets the stop event and joins).
4. The thread remains alive. The log reports
   `NATS subscriber shutdown timed out after 15s`.
5. faulthandler sample of the subscriber thread:

```text
File "selectors.py", line 452 in select
File "asyncio/base_events.py", line 2012 in _run_once
File "asyncio/base_events.py", line 683 in run_forever
File "asyncio/base_events.py", line 712 in run_until_complete
File ".../subscriber.py", ... in _run_subscribe_once
```

Coroutine frames do not appear in a thread stack dump. The loop thread sits in
`select()` while `run_until_complete` awaits the shutdown path.

## Secondary Symptom in Test Output

After the fixture stops the broker, the thread's still-open nats-py client
runs its reconnect loop and prints:

```text
nats: encountered error
nats.errors.UnexpectedEOF: nats: unexpected EOF
ConnectionRefusedError: [Errno 111] Connect call failed ...
```

The trace passes through `nats/aio/client.py _select_next_server`. These
messages appear after the primary stop timeout and do not show the cause of
the hang.

## Separate Failure Seen in the Same Session

With a test broker `max_file_store` below the total declared `max_bytes` of the
provisioned streams, stream creation failed with a bare `ServerError()` (HTTP
500, no repr detail). Raising the test broker store limit fixed that failure
class, but the subscriber shutdown hang remained. Keep the two classes
separate when you diagnose.

## Generalization Boundaries

- Pending-queue accounting is internal to nats-py. Re-check the source for the
  installed version; if a version marks fetch-dequeued items done, the join
  may complete.
- The rule applies to subscriptions without a callback consumer task (pull
  subscriptions). Callback subscriptions have `_wait_for_msgs`, which calls
  `task_done()`.
- If shutdown does not need to process in-flight messages, `close()` is
  sufficient. Drain is only for graceful per-subscription completion.
