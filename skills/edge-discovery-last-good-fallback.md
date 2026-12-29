---
name: edge-discovery-last-good-fallback
license: BSD-3-Clause
description: "Keep a local relay or tunnel edge discovery listing fast and complete when the upstream service is slow, hung, or refused. Use when: (1) clients lose a model or resource list after a short timeout, (2) the edge health route stays green while the listing route hangs, (3) the edge re-reads a published record and must survive a temporary read failure, or (4) you design a last-good cache for a listing endpoint."
category: architecture
date: 2026-12-26
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - relay-edge
  - discovery-listing
  - model-list
  - last-good-cache
  - bounded-probe
  - fallback
  - health-probe
  - deployment-scope
---

# Keep a Relay Edge Listing Fast with a Scoped Last-Good Cache

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-26 |
| **Objective** | Keep a local relay edge discovery listing fast and complete when its upstream service is slow, hung, or refused, without hiding models or masking client errors. |
| **Outcome** | Operational. A relay edge gained a bounded listing probe, an in-memory last-good record and listing cache, a merge of published live-status models, and local-only health fields. Focused behavior tests passed; independent review corrected root refresh, deployment cache scope, same-thread deadlines, body caps, and health cache flags. |

## When to Use

- A local relay or tunnel edge serves a discovery or inventory listing endpoint to a client with a shorter timeout than the upstream service can meet.
- Clients register zero models or an empty resource list after one slow or refused listing request, and recovery needs a reconnect or reload.
- The edge health route reads only local files and reports green while the listing relay is wedged.
- The edge re-reads a published discovery record for each request and must not fail a request when that file is temporarily missing, unreadable, or invalid.
- You design a last-good cache that must also include live entries from another published JSON record.
- You review code that uses a per-request worker thread for a timed HTTP probe, caches a listing across record changes, or validates record identity with only a non-empty string check.

Do not use this entry for large streaming request or response bodies. Keep streaming routes unchanged; apply this design only to a small, bounded listing endpoint.

## Verified Workflow

### Quick Reference

```text
Listing route:
  budget = client timeout (for example 5 s) minus a small write margin
  deadline = now + budget
  one same-thread connection; set socket timeout to remaining time before each step
  read the complete response body with read1() until EOF or deadline
  enforce one documented size cap on every response status
  timely HTTP answer, including 4xx/5xx -> relay unchanged (store only 200 body verbatim)
  timeout or transport failure -> 200 cached body + cache marker header + Date
  merge published live entries; preserve cached order and metadata; never prune by latency

Record:
  validate the exact schema fields and patterns, not only non-empty strings
  keep the last validated record in memory on any read or validation failure
  explicit path wins; if the cached record came from a discovery root, rescan roots each request
  no cached record -> keep the typed refusal code and detail

Health:
  local reads only; never call upstream
  report record source, record readiness, cached-record use, and last listing cache use
```

### Suggested Approach

1. **Give the listing route its own total wall-clock budget.** Match the client timeout and reserve a small margin for the fallback response. Leave all other routes on the existing streaming relay and normal upstream timeout. Do not shorten the normal timeout for production traffic.
2. **Buffer only the bounded listing body.** Once response headers are sent, the edge cannot replace a mid-body timeout with a cached 200. Read the complete listing within the budget and cap its bytes before sending anything. Send it with the existing chunked framing after validation. Keep all other response bodies streaming.
3. **Enforce the deadline in one thread.** Set the socket timeout to the remaining budget before connect, request, response headers, and each read step. Use `read1()` in a loop so a trickled response cannot reset a per-operation timeout past the total deadline. Do not start one daemon worker thread per request: a DNS lookup, connect wait, or slow drip can outlive the budget, a cross-thread socket close is unsafe, and abandoned threads accumulate under repeated failures. If name resolution is outside the socket timeout, bound it or document that limit.
4. **Fall back only on timeout or transport failure.** A timely HTTP answer wins outright, including 4xx and 5xx responses. Masking an authentication or query error with a cached 200 makes clients trust a response the upstream rejected. Store only a 200 body verbatim as the last-good listing. Apply one documented body cap to every status; a cap that applies only to 200 can turn an oversized or stalled error response into a false cached 200.
5. **Keep the fallback body complete and deployment-scoped.** Key the last-good listing by the deployment or identity from the resolved record. When the record changes deployment, never serve the previous deployment's cached listing. On fallback, merge entries that the local published live-status record marks live using the real listing row shape. Update matching rows, append missing live rows, and preserve cached order, metadata, and every cached row. Never prune an entry because a probe was slow or because its live count is unknown.
6. **Keep a last-good discovery record with exact validation.** Validate the record fields with the publisher's actual schema patterns, not only non-empty strings. Keep the last validated record in memory so a temporary missing file, bad JSON, or invalid field does not fail a request. Return the existing typed refusal only when no good record exists. Remember where the cached record came from: a cache populated from a discovery root must rescan roots each request so a moved record is followed; a cache populated from an explicit path can serve the cached record until that path is valid again. A fresh valid explicit record always wins. Treat all discovery roots as read-only and log which root won.
7. **Keep health local-only and its cache flag accurate.** Never contact upstream from health. Report the record source, record readiness, whether the record came from cache, and whether the last listing came from cache. A body synthesized only from the live-status record is not a cache hit. Clear the cache-hit flag when fallback fails with a typed error.
8. **Test behavior on the real request path.** Use in-process stubs for a held response, connection refusal, oversized bodies, and timely 4xx/5xx. Test record loss after a valid read, invalid identity with and without a cached record, root record movement after discovery, symlink and validation failures, live-status merging, deployment cache scope, health local-only behavior, and unchanged chunked streaming on non-listing routes. Use a small test budget so focused tests stay fast.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Per-request daemon worker thread for the timed probe | Started a thread for each listing request, waited to a timeout, then closed the connection from the handler thread | A slow DNS lookup, connect wait, or slow body could outlive the budget; cross-thread close was unsafe; repeated failures could accumulate threads | Enforce one total deadline in the same thread with per-step socket timeouts and a `read1()` loop |
| Apply the body cap only to 200 responses | Capped the model-list body only after checking for status 200 | An oversized or stalled 4xx/5xx body became a probe failure and was masked by a cached 200 body | Enforce one documented cap on every status, or stream non-200 errors under an explicit bound |
| Return the cached 200 for any non-200 upstream | Treated every error response as a probe failure | Masked authentication, authorization, and query errors; clients trusted a response upstream rejected | Relay every timely HTTP answer unchanged; fall back only on timeout or transport failure |
| Cache one listing globally in the edge | Kept one last-good body with no deployment key | After the record changed deployment, fallback served the old deployment's listing and merged the new deployment's live models | Scope the last-good listing to the resolved deployment or identity |
| Cache a root-discovered record as a normal fallback | Found a record through a discovery root, then returned the cache whenever the explicit path stayed unopenable | Root reads stopped after the first hit, so a moved record at the root was never followed | Remember the source kind; rescan roots each request when the cached record came from a root |
| Validate record identity as a non-empty string | Accepted any non-empty deployment identifier | A schema-invalid identifier reached credential lookup, returned a typed credential refusal, and skipped the cached fallback | Validate the publisher's schema pattern and test invalid identity with and without a cached record |
| Prune slow entries from the listing or cache | Dropped entries that did not answer within the probe or whose live state was slow | Hid published models and violated the complete-list contract | Preserve every row; merge published live entries; forbid any policy keyed on response time |
| Mark a status-only fallback as a cache hit | Reported cached-listing true whenever fallback answered 200 | Health claimed a cache hit even when no cached body existed and the body came from the live-status record | Track the answer source; set the cache-hit field only when the cached body was used |
| Stream headers before the bounded listing body completed | Sent upstream headers immediately, then tried to detect a hung body | Once headers were sent, a hung body could not be replaced with the cached 200 | Buffer only the bounded listing body within budget and keep other routes streaming |

## Results & Parameters

### Configuration

```yaml
listing_probe:
  budget_s: 5.0                 # match the client timeout
  write_margin_s: 0.05          # reserve time for the fallback write
  max_body_bytes: 2097152       # one cap for every response status
  deadline: total wall clock per request
  body_read: remaining-budget socket timeout plus read1 loop
  thread_model: same-thread probe; no per-request worker thread
  fallback_on: [timeout, connection_refused, transport_error]
  relay_unchanged: all timely HTTP statuses
  cache_store: 200 body verbatim
  fallback_response:
    status: 200
    headers: [cache-marker header with value last-good, Date]
  no_cache_or_live_status: typed 502 upstream error
record_cache:
  validation: base_url full pattern plus deployment_id schema pattern
  cache: in-memory last validated record
  explicit_path: preferred; fresh valid record wins
  discovered_root_cache: rescan roots each request
  roots: read-only; log the winning root
  no_cache: existing typed record-unavailable refusal
status_merge:
  source: published live-status record beside the resolved discovery record
  row_shape: match the listing row shape exactly
  live_predicate: live_replicas > 0 or state is serving
  preserve: cached row order, metadata, and every cached row
  prune_by_latency: false
health:
  local_only: true
  fields: record ready, record source, record cached, last listing cached
```

### Expected Output

- A slow, hung, or refused listing request returns HTTP 200 inside the budget with the cached body, a cache-marker header, and a valid `Date`.
- A timely 200 listing updates the last-good body and is relayed unchanged; timely 4xx/5xx responses are relayed unchanged and do not update the cache.
- Live entries from the published status record appear in the fallback body; cached metadata and order stay intact; no entry is removed because of latency.
- A missing or invalid discovery record still serves requests while a valid cached record exists; no cached record returns the existing typed error.
- A gateway move at a discovery root is followed on the next request while cached root fallback stays used during a temporary read failure.
- Health stays local-only and reports accurate record and listing cache state.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Self-hosted discovery relay edge | Implementation, focused behavior tests, and review corrections, 2026-12-26 | Focused suite passed with in-process upstream stubs; no live upstream smoke was available. Verified local; production exercise pending. |

## References

- [Provider host serves stale model registrations after a tunnel outage](provider-host-stale-after-tunnel-outage.md) — diagnose and recover a tunnel outage; this entry covers edge design before an outage.
- [A serving-set-unavailable 503 means a gateway outage](serving-set-unavailable-means-gateway-outage.md) — a health route or model list is not a serving proof.
- [Timeout hierarchy: one arbiter plus margin steps](timeout-hierarchy-arbiter-margin-ladder.md) — total arbiter budgets and outer margins.
- [Unbounded primary request, bounded diagnostic requests](unbounded-request-diagnostic-timeouts.md) — separate operation timeout policies.
- [Control-loop listing: measure, stream, degrade](bounded-listing-cap-control-loop-degrade.md) — keep last-good state on listing errors.
- [Runtime component checks degrade, they do not stop](runtime-component-checks-degrade-not-stop.md) — post-launch checks report degraded state without stopping the component.
