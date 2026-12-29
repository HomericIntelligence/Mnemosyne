---
name: edge-inflight-cap-rejection-triage
description: "Triage a typed concurrency-cap rejection from an edge or proxy layer. Use when a client receives a busy rejection that names a request count, when you must decide whether the cap is an OS limit, an upstream limit, or a component cap, when someone asks why the cap has its value, or before you recommend raising a cap through an override flag."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - debugging
  - admission-control
  - in-flight-cap
  - edge-proxy
  - "503"
  - rate-limit
  - deployment-wiring
---

# Edge In-Flight Cap Rejection Triage

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Attribute a "serves at most N requests at once" rejection to the component that enforces it, and choose the correct remedy. |
| **Outcome** | Operational. In the source case the cap was an in-flight semaphore in a per-account edge proxy; the value was an arbitrary default; an override flag existed, but the launcher never passed it. |

A client behind an edge, proxy, or gateway can receive a typed busy rejection that names a
request count. The message does not say which layer owns the cap. It can be an OS limit, an
upstream service limit, or a local component cap. Guessing the layer sends you to tune the
wrong knob. Attribute the cap by its message text, read how the cap holds its slots, separate
the reason the cap exists from the reason it has its value, and check the deploy path before
you advise a raise.

## When to Use

- A client behind an edge, proxy, or gateway receives HTTP 503, or a similar typed rejection,
  with a message that names a request count, for example "serves at most N requests at once",
  or a typed busy code.
- The rejection appears under concurrent load and disappears at low concurrency.
- Someone asks why the cap has its value.
- You are about to advise raising a cap through an override flag or a restart.

## Verified Workflow

### Quick Reference

```bash
# 1. Attribute the cap: find the component that emits the message text or the error code.
grep -rn "<message fragment or error code>" <service-source>

# 2. Read the enforcement site: find the slot counter or semaphore. Note what holds a slot.

# 3. Check the value's provenance: the introducing commit, the operator docs, the review threads.

# 4. Check the override wiring before you advise a raise: does the launcher pass the flag?
grep -rn "<cap-flag>" <deploy-scripts>
```

### Suggested Approach

1. **Attribute the cap by message text.** Search the exact rejection message or the typed error
   code in the service source. The component that emits the message owns the cap. Do not
   attribute the cap to an OS limit, such as file descriptors or connection backlog, or to an
   upstream service, until the text search rules them out. A message formatted with the cap
   value leads to the format string and the enforcement site in one search.

2. **Read the slot semantics.** An in-flight cap is usually a semaphore or slot counter,
   acquired per request and released when the request completes. Note what holds a slot. A
   streaming response holds its slot for the whole stream. Long generations consume effective
   concurrency for far longer than short requests. A modest client fan-out, such as several
   agent sessions or subagents, can exhaust a small cap without high request rates.

3. **Separate the existence rationale from the value rationale.** Check the operator docs, the
   introducing commit, and the review threads for both. The existence rationale is usually
   documented: a shared-host citizenship rule, for example one workload must not stop the edge
   or other workloads on a login node. The value is often an arbitrary round default. If no
   derivation is recorded, say the value is arbitrary and tunable. Do not invent a derivation.

4. **Verify the override wiring before you advise a raise.** An override flag on the binary does
   not mean the deployment uses it. Read the launcher and the setup path. If they never pass the
   flag, the default applies on every restart. A manual restart with the flag is lost on the
   next deploy, because setup scripts often kill and replace the service session. A durable
   raise changes the launcher or the default, not a manual restart.

5. **Choose the remedy and state it.** Options: lower the client concurrency below the cap;
   raise the cap durably through the launcher or the default; or accept the cap when the
   workload fits. Retry with backoff helps only while slots free. Say which option applies and
   what holds the slot.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Retry through a saturated cap | The client retried with backoff after the first rejection | Every new request is rejected until a slot frees; long streaming responses hold slots for their whole duration, so the wait can outlast the retry budget | Attribute the cap and check the slot-hold semantics before you retry |
| Search for a documented cap derivation | The introducing commit, the originating issue, the pull-request review threads, and the operator docs were searched | No derivation was recorded; the value was an arbitrary round default | Separate the existence rationale from the value rationale; report the absence, do not invent a derivation |

## Results & Parameters

### Configuration

```yaml
cap:
  enforcement: a slot semaphore or counter at the edge component; non-blocking acquire, typed rejection when full
  default_value: arbitrary round number; check for a recorded derivation before you quote one
  slot_hold: the whole request lifetime, including the streaming body
  override: a CLI flag on the edge binary; verify the launcher and the setup path pass it
```

### Expected Output

- The named component and file that own the cap, found by the message text or the error code.
- The existence rationale with its source, and the value provenance, or an explicit statement
  that the value is arbitrary with no recorded derivation.
- The override-wiring verdict and the remedy: lower concurrency, durable raise, or accept.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| A private inference-serving platform | One live triage session, December 2026 | A client received a typed 503, "serves at most 32 requests at once", from a stdlib-only per-account edge proxy on a shared login host. The message text located the edge in-flight semaphore. The introducing commit, the issue, the review threads, and the docs recorded no value derivation. The launcher never passed the override flag. See [notes](../skills/edge-inflight-cap-rejection-triage.notes.md). |

## References

- [cpp-httplib-inflight-cap-planning-assumptions](cpp-httplib-inflight-cap-planning-assumptions.md) — designing and reviewing an in-flight cap; the complement when you build the cap, not when you triage its rejection.
- [inference-gateway-backlog-low-engine-load-diagnosis](inference-gateway-backlog-low-engine-load-diagnosis.md) — fleet-level backlog and admission triage when dashboards show low load.
- [cli-rate-limit-deferral-safe-retry](cli-rate-limit-deferral-safe-retry.md) — bounded retries after a deferral, once the cap source is known.