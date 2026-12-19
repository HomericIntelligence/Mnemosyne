---
name: outbound-port-exhaustion-close-wait-leak
description: "Diagnose and recover a proxy or gateway that fails every request with outbound connect error EADDRNOTAVAIL (Cannot assign requested address) while its health endpoint returns 200. Use when: (1) many outbound connects fail at once, (2) the socket table holds many CLOSE-WAIT sockets, (3) a streaming reverse proxy relays upstream response bodies, or (4) an in-place reload fails on the same node."
category: debugging
date: 2026-12-18
version: "1.0.0"
user-invocable: false
verification: verified-live
tags: [ephemeral-ports, EADDRNOTAVAIL, close-wait, socket-leak, reverse-proxy, streaming, async-generator, connection-pool, health-check, outage-diagnosis]
---

# Outbound Port Exhaustion From Leaked CLOSE-WAIT Sockets

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Find why a proxy refuses every request with "Cannot assign requested address". Recover the service. Remove the leak. |
| **Outcome** | Operational. The leak was upstream responses that stayed open after a client left. A replacement of the node process set cleared it. |
| **Verification** | verified-live on one incident. All names, hosts, paths, and counts are generalized. |

## When to Use

- Every outbound `connect` fails with EADDRNOTAVAIL, but the health endpoint still returns 200.
- Failures start suddenly and a plain restart helps only for a short time.
- `ss` shows a very large number of CLOSE-WAIT sockets on the node.
- The service is a streaming reverse proxy in an async framework.
- A graceful in-place reload fails on the exhausted node.

## Verified Workflow

### Quick Reference

```bash
ss -s
ss -tan | awk '{print $1}' | sort | uniq -c            # count by state
cat /proc/sys/net/ipv4/ip_local_port_range             # about 28k ports by default
ss -tan -H state close-wait | awk '{print $5}' | sort | uniq -c | sort -rn | head   # group by peer
ss -tanp state close-wait | grep -o 'pid=[0-9]*' | sort | uniq -c | sort -rn      # group by process
```

### Suggested Approach

1. Count socket states. Compare the total with the ephemeral port range. A count close to the range confirms exhaustion.
2. Group CLOSE-WAIT sockets by peer address and port, and by process. This names the leaking process and its peer.
3. Read the state. CLOSE-WAIT with Recv-Q 0 means the peer closed its side and the local process never closed its side.
4. Find the cause. An HTTP client pool reaps closed idle connections on the next request. A very large CLOSE-WAIT count therefore means connections that are still marked in use. Suspect streamed upstream responses that were never closed.
5. Estimate the time to failure: port range divided by leak rate. A restart only resets this clock.
6. Recover with a cold replacement of the gateway allocation, so the leaking processes die. Do not use an in-place reload. A graceful reload that first needs a new outbound connection on the same node (for example, to read the router worker list) fails with a typed rejection. The reload path then depends on the exhausted resource.
7. After the replacement, check that the CLOSE-WAIT count falls to near zero. Check that the discovery record is published again. A replacement can time out while it waits for the record. Reconcile the record by hand if so.
8. Fix the code. Keep the repair behind a behavior test.

### Root-cause pattern in a streaming proxy

The upstream response is closed only in the `finally` of the async generator that relays the body. Calling `aclose()` on a generator that never started does not run its `finally`. Two paths then leak the upstream response and its concurrency slot:

- The client disconnects or cancels before the first body iteration.
- An exception occurs between the upstream send and the return of the response wrapper.

Repair:

- Let the response wrapper own the upstream close through an idempotent abandon callback.
- Call that callback from the stream method, and from the call method when the generator never started.
- Wrap the setup code between send and return in `try/except BaseException` that runs the same abandon path, then re-raises.
- Test the behavior: make setup fail before the relay starts. Assert that the upstream response is closed and the slot is released. Do not test by scanning source text.

### Monitoring

A health endpoint that returns 200 does not detect port exhaustion. Add a socket-count or CLOSE-WAIT check to the health gate or alert rules. Before you trust a status field, check which counter feeds it. A pool counter can count only the replicas that one subsystem launched. It then reads zero when another subsystem serves the traffic.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Health check | Trust the 200 health endpoint. | Health does not open a new outbound connection per request. | Add a socket-state check. |
| Restart only | Restart the process. | The leak returns and exhausts the range again. | Fix the close path. |
| In-place reload | Use the graceful reload on the exhausted node. | The reload needs a new outbound connection and is rejected. | Replace the allocation cold. |
| Idle-pool theory | Blame idle pool entries. | The pool reaps closed idle connections on the next request. | A large count means in-use connections. |

## Results & Parameters

- Ephemeral range: `/proc/sys/net/ipv4/ip_local_port_range` (about 28k ports by default).
- Time to exhaustion = range / leak rate.
- Success: CLOSE-WAIT count near zero after replacement, discovery record published, outbound connects succeed.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Generalized | One streaming gateway incident | Cold replacement cleared the leak. The close path was repaired with an abandon callback. |

## References

- [Idle service stall from a lock and pool](db-lock-pool-exhaustion-idle-service-stall.md)
