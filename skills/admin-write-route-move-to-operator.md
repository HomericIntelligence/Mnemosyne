---
name: admin-write-route-move-to-operator
description: "Move an administrator write from the request-serving gateway to the operator while the previous release may still call the route. Use when an administrator operation (quota, pool, release, credential, schema, lifecycle) is implemented on the request-serving surface and must move to a privileged service: (1) publish a typed refusal on the kept route instead of a 404/5xx, (2) keep the route registered until the last N-1 client is gone, (3) record the shim-removal condition, and (4) add a guard test so a new surface write route cannot slip in."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [routing, gateway, operator, n1, typed-refusal, guard, compatibility, shim-removal]
---

# Admin Write Route Move to the Operator

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Move an administrator-change write route from the request-serving gateway to the operator without breaking the clients that call it in the N-1 window. |
| **Outcome** | Successful. One session moved two administrator-change routes from the gateway to the operator, kept both routes registered with a typed 403 refusal naming the operator operation, shipped the operator path in the same change, and added a route-class guard test that fails on any unclassified write route. Focused behavior tests passed; CI is pending. |

A request-serving surface that also accepts administrator changes gives an
administrator a way to act without the privileged service, and gives the
whole system an ambiguity about where an admin change lives. The move is a
coordination problem across the wire: the routes must stay registered so
the previous release's clients parse a stable answer, the refusal must
precede any store work, and a new unclassified write route must not slip in.

## When to Use

- An administrator operation (quota, pool, release, credential, schema, or
  gateway lifecycle change) is implemented on the request-serving surface and
  must move to the operator.
- A server that serves user work also serves administrator changes, and the
  host's rule is that user requests never need the operator.
- The previous release still registers the route and must still get a stable,
  parseable answer during the compatibility window.
- A new write route is added to the request-serving surface and its class
  (user work vs. refusal) must be decided explicitly.

## Verified Workflow

### Quick Reference

```text
keep the route registered (N-1 window)
  -> body: HTTP 403, nested error object:
       {"error": {"code": "<stable-code>", "message": "<one sentence>",
                  "operator_operation": "<operator.intent>"}}
  -> refusal comes BEFORE any validation, store read, or store write
  -> every credential class gets the same answer, including administrators
  -> no retry hint, no Retry-After
  -> record the removal condition (last N-1 client or gateway retired)
  -> walk app.routes with a guard; only user-work routes and the named
     refusals may be write routes
```

### Suggested Approach

1. **Enumerate every write route first.** Grep the route decorators, then walk
   the built app's `routes` to confirm the full set. Classify each route as
   user work (inference, batch execution, fair-share credits, reads) or as an
   administrator change. The classification is the deliverable of the audit.
2. **Keep the routes registered.** An N-1 client or gateway must get a typed
   answer, not a missing route. The route's decorator, path, and body schema
   stay. Only the body changes.
3. **Replace the body with a typed refusal.** Use the same status the
   existing administrator refusals use and the same nested
   `{"error": {"code", "message"}}` shape. Use the shape of the existing
   typed temporary answers (a nested `error` object) so a client can parse
   the code. Choose the code deliberately: a permanent refusal is 403 with a
   stable code, not 503 (which means retry) and not 404/410 (which reads as a
   missing route). Refusal before any store work, any validation, or any
   charge.
4. **Name the operator operation in the answer.** The body carries the
   operator intent name (for example `<domain>.<operation>`) so a client can
   build the operator call without guessing. The same answer applies to
   every credential class, including administrators.
5. **Move the logic to the operator in the same change.** Add the typed
   intent (frozen, strict, closed), map it in the dispatch table, and make the
   handler act on the authoritative store directly — not through the gateway.
   The operator path needs the same safety gates (confirmation tokens,
   registry-link proof, owner checks) and the same bounded lookups. Ship the
   refusal and the operator path in one change so no release has a gateway
   that refuses without the operator being reachable.
6. **Record the shim-removal condition.** Note in the owning page that the two
   routes stay registered until the last N-1 client or gateway is retired.
   Remove the route registration only when the window closes.
7. **Add a route-class guard test.** Walk `app.routes` for every non-GET
   method. Every write route must appear in an allowlist of user-work routes
   or of named administrator-change routes; anything else fails the test and
   forces a class decision. The guard must assert set equality, not only
   membership, so a route that disappears also fails.
8. **Behavior tests.** A N-1 client calling the old route gets 403 with the
   stable code, a parseable body, and an unchanged store. The operator path
   works with no gateway running. A detach or equivalent with an invalid token
   or an ambiguous registry-link state is denied.
9. **Name the one lifecycle exception.** If the surface is allowed to submit
   its own lifecycle job (for example a respawn of the control plane), record
   the exception in the owning doc and review it for no ambient
   configuration and no shared-storage lock.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Delete the route and return 404 | The route disappears from the surface | An N-1 client gets a missing route instead of the typed refusal; the cross-release rule requires the old answer to stay parseable | Keep the route registered until the N-1 window closes |
| Return 503 with a retry hint | Reuse the typed temporary-state machinery | 503 means "wait and retry" in the existing answers; the refusal is permanent, and a retry loop must not follow it | Use 403 with a stable code and no retry hint |
| Ship the refusal without the operator path | Replace the body and call the move done | An administrator loses the change path entirely; the operator was never reachable | The operator path and the refusal land in the same change |
| Put the refusal after validation | Keep the existing body, then refuse | The N-1 call would validate and then refuse with different causes for different credential classes | The refusal comes before any validation, store read, or store write |
| Guard against only new routes | Write an allowlist that checks every existing write route is present, not absent | A write route that disappears leaves the table claiming coverage it does not have | Assert set equality: the observed write-route set equals the allowlist |

## Results & Parameters

### Configuration

```yaml
# Gateway route body (refusal)
status: 403
headers: {}                   # no Retry-After
body:
  error:
    code: "<stable-code>"     # e.g. admin_change_on_operator
    message: "<one sentence naming the operator operation>"
    operator_operation: "<domain>.<intent>"
# Guard test (pytest, in-process app)
assert {(m, p) for route in app.routes for m in route.methods if m not in {"GET","HEAD","OPTIONS"} for p in [route.path]} == USER_WORK | REFUSALS
```

### Expected Output

- The guard test fails on a new unclassified write route.
- The N-1 client receives 403 with a parseable typed body.
- The operator operation succeeds with no gateway running.
- The store is unchanged by the refusal.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Local implementation session | Route move of two administrator-change routes from one gateway to one operator, with an in-process route-class guard and behavior tests | Focused tests passed (refusal, operator path, cold start); CI is pending. |
