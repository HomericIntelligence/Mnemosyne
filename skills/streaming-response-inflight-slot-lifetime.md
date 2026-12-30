---
name: streaming-response-inflight-slot-lifetime
description: "Release a per-request in-flight slot after a streaming HTTP response ends. Use when a concurrency limit or ticket wraps a handler that can return a streaming response, or when a concurrency-limit test hangs while it holds a shared admission slot."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [inflight-limit, concurrency, streaming-response, slot-release, idempotent-release, admission-test, asgi]
---

# Streaming Response In-Flight Slot Lifetime

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep a per-request concurrency slot held for the full life of a streaming HTTP response, and release it exactly once on every exit. |
| **Outcome** | Verified locally: a handler wrapper releases ordinary responses, and a deferred release path owns streaming responses until stream end, abandon, cancellation, or error. |

## When to Use

- A per-user, per-key, or global in-flight limit wraps an HTTP handler that can return a streaming response.
- A concurrency limit must apply before the request body read, or it must cover validation, validation failures, upstream errors, cancellation, and client disconnect.
- A route wrapper uses `try/finally` around a handler, but the handler returns a stream object before the response body is sent.
- A concurrency-limit test hangs after it holds one request and expects another user or request to proceed.
- A worker-local limit divides a gateway total by a configured worker count, and an in-process test expects a per-worker value.

## Verified Workflow

### Quick Reference

```python
# Acquire before the body read. The ticket release is idempotent.
ticket = limiter.try_acquire(user)
if ticket is None:
    return over_limit_response()  # 429 with bounded Retry-After, no body read
request.state.inflight_ticket = ticket
request.state.inflight_deferred = False


async def route_wrapper(request, handler):
    try:
        return await handler(request)
    finally:
        # Handles ordinary returns, validation errors, and exceptions.
        # Skip only when a streaming response owns the release.
        if not request.state.inflight_deferred:
            release_ticket(request)


def release_ticket(request):
    ticket = getattr(request.state, "inflight_ticket", None)
    if ticket is not None:
        ticket.release()  # repeat calls do nothing


def release_stream_slot(request):
    try:
        release_upstream_slot()
    finally:
        release_ticket(request)


# Mark the handoff only when the handler returns a streaming response.
request.state.inflight_deferred = True
return streaming_response(relay, abandon=lambda: release_stream_slot(request))
```

The stream relay's `finally` block and the never-started abandon path must both call
`release_stream_slot`.

### Suggested Approach

1. **Acquire after identity resolution and before expensive work.** If the limit
   must protect request-body buffering, acquire after authentication and
   attribution and before the body read. Refuse without reading the body, and do
   not create an accepted identity, usage event, or upstream request.
2. **Use an idempotent ticket.** Each ticket has a released flag so a second
   `release()` call does nothing. Several exits can call the shared release
   helper without a double decrement.
3. **Separate handler scope from response scope.** A route wrapper `finally`
   runs when the handler returns the response object. For an ordinary response,
   that is the end of the request. For a streaming response, the framework sends
   the body after the handler returns. Releasing in the handler scope lets a new
   request take the slot while the old stream still runs.
4. **Transfer ownership at stream handoff.** Set a deferred flag on the request
   only when the handler returns the streaming response. Put the release in the
   existing stream/upstream release path: the relay generator's `finally`, the
   abandon path for a stream that never starts, cancellation, disconnect, and
   errors before the relay starts. If no release path exists, wrap the body
   iterator in a generator with `finally` release, or attach a response task
   that runs on full send and close.
5. **Release on all pre-stream exits.** Body read failure, validation refusal,
   model or input rejection, upstream connect error, cancellation, and wait
   timeout must release the ticket. A wrapper covers these paths when the
   streaming flag is still false. A shared release helper covers paths that
   already release an upstream slot.
6. **Keep the ticket reachable until final release.** Do not clear the ticket
   state in the wrapper when the streaming flag is true. The later relay or
   abandon call must still find the ticket, or hold a direct closure reference
   to it.
7. **Prove the behavior with controlled concurrency.** Hold the first request at
   the upstream boundary and send a second request from the same user; assert
   the second gets 429 before its body read. Send another user's request at the
   same time; size the shared upstream admission pool above the held requests
   so only the limit under test blocks the second request. Release the first
   request and assert the same user is admitted again. Test stream completion,
   never-started abandon, cancellation, validation error, and upstream error.
8. **Derive per-worker expectations from the limiter's worker count.** A
   gateway-total limit divided per worker uses `ceil(total / workers)`. An
   in-process test app can still use the deployment policy worker count greater
   than 1. Pass an explicit worker count to the limiter in a unit test or
   compute the expected value from the configured worker count.

### Failure Modes to Check in Review

| Case | Risk | Required release owner |
| --- | --- | --- |
| Ordinary JSON response | Early exit or exception leaks the slot | Route wrapper `finally` |
| Streaming response completes | Handler wrapper releases before the body drains | Relay generator `finally` |
| Streaming response never starts | Constructor or framework aborts before the relay runs | Abandon callback |
| Client disconnect or cancellation | No normal return runs | Relay `finally` and upstream error handler |
| Validation error after acquire | No upstream or stream exists | Route wrapper or explicit release helper |
| Worker-local limit in a test | Wrong worker count produces a wrong expected limit | Limiter configuration and test setup |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Handler-scope release only | Put the ticket release in one wrapper `finally` for all routes. | The handler returns a streaming response before the body is sent, so the wrapper frees the slot while the stream is still active. | Transfer release ownership to the stream lifecycle for streaming responses. |
| Clear the ticket in the wrapper for all exits | Cleared request state in the wrapper so no stale reference remained. | The deferred stream finalizer then found no ticket and leaked the slot. | Keep the ticket reachable until the stream finalizer releases it. |
| Hold one request with shared admission capacity of 1 | A concurrency test held one request, then expected another user's request to be served while the first was held. | The shared upstream admission pool had one slot, so every user waited on the held request. The test hung until the 10-minute pytest timeout. | Size the shared pool above the held requests and hold only the layer that the limit under test protects. |
| Single-process app assumed one worker | A test expected an override total of 2 to give a per-worker limit of 2. | The limiter used the deployment policy worker count of 2, so `ceil(2 / 2) = 1`. | Compute the expected per-worker limit from the limiter's configured worker count, or create the limiter with `workers=1` in the test. |

## Results & Parameters

### Configuration

```yaml
inflight_slot:
  acquire_point: after_authentication_before_body_read
  release_points:
    - validation_exit
    - upstream_error
    - stream_end
    - stream_abandon
    - cancellation
    - disconnect
  ticket_release: idempotent
  streaming_release_owner: stream_lifecycle
  test_shared_admission_capacity: ">= held_requests + 1"
```

### Expected Output

- Over-limit requests answer 429 with a bounded `Retry-After` before the body read.
- Another user's request completes while one user's request is held by the limit.
- Every acquired ticket returns to zero after validation refusal, upstream error, stream end, abandon, or cancellation.
- Stream slots stay held while bytes continue to send, and release once when the stream ends.
- The proxy or server stays healthy during a policy read failure; the failure reports degraded policy state and keeps the last good limit.

## Verified On

| Project | Context | Details |
| ---------- | --------- | --------- |
| Generic async HTTP proxy | Local behavior tests for per-user in-flight limits and streaming release | [notes.md](./streaming-response-inflight-slot-lifetime.notes.md) |

## References

- [HTTP in-flight request cap planning assumptions](cpp-httplib-inflight-cap-planning-assumptions.md)
- [Producer-side congestion window](producer-side-congestion-window.md)
- [Pipeline auxiliary lane capacity isolation](pipeline-auxiliary-lane-capacity-isolation.md)
