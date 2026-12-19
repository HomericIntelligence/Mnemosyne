---
name: url-path-parameter-embedded-slash
license: BSD-3-Clause
description: "Route opaque identifiers that can contain '/' through a query parameter instead of one path segment. Use when a percent-encoded identifier with an embedded URL returns 404 or a route fails after proxy decoding."
category: architecture
date: 2026-12-19
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags: [http, routing, url-encoding, query-parameter, fastapi, proxy]
---

# URL Path Parameter With an Embedded Slash

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-19 |
| **Objective** | Make route links for opaque identifiers that contain `/`, `|`, and `:` resolve reliably through an HTTP proxy. |
| **Outcome** | Operational. The query-parameter route resolved the real identifier, the legacy path route stayed compatible for simple identifiers, and missing query input returned a validation error. |

An opaque identifier can contain a slash, a pipe-delimited field, and an embedded URL. A normal URL encoder writes those characters into a path segment, but the HTTP proxy or ASGI server decodes `%2F` into `/` before route matching. A single-segment path parameter then does not match the request, and the framework returns its default 404.

## When to Use

- A detail link returns a generic 404 for identifiers that contain an embedded URL, `|`, `:`, or another reserved character.
- An identifier comes from an external system and must remain unchanged as one identity.
- A route uses one path parameter for an identifier whose real values include `/`, but works for simple test values such as `item-1`.
- A reverse proxy decodes or normalizes path segments before the application sees the request.
- An old simple path link must continue to work while new links become URL-safe.

## Verified Workflow

### Quick Reference

```text
# Route the arbitrary identifier as a query parameter
GET /resource/{resource_id}/subresource?target=<URL-encoded-value>

# Keep the old single-segment route for simple identifiers only
GET /resource/{resource_id}/subresource/{target}

# Both routes call one shared handler with the exact decoded identifier
```

### Suggested Approach

1. Confirm the failure boundary before changing the route. Send the generated URL, check the server log or response format, and inspect the decoded path. A handler that never ran and the framework's default 404 confirm that routing, not the query, failed. Do not remove or replace delimiters from the identifier: the upstream identity is authoritative.
2. Add a route with a static path suffix and a required query parameter for the opaque identifier. URL-encode the complete identifier in the query string. Reject an empty value with the framework's normal validation error.
3. Keep the existing single-segment path route for simple identifiers and call one shared handler from both routes. A `:path` wildcard can capture a slash in direct ASGI tests, but a reverse proxy may merge duplicate slashes or normalize the path; do not rely on it when the identifier embeds a URL.
4. Use one link builder that encodes the query value. A test must generate the link from the page, extract it, request the extracted target, and assert that the handler receives the exact identifier. Include a value with `|`, `:`, and an embedded `http://` fragment. Also assert that a missing query parameter returns the validation status and that the legacy simple path still returns 200.
5. Migrate callers to the query route before removing the legacy path route. Keep the old route until its callers have no simple path links left.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| One path segment only | Encoded the whole identifier into a path parameter | The proxy or ASGI server decoded `%2F`; the route received extra path segments and returned 404 | Use a query parameter for an identifier that can contain `/` |
| Escaping delimiters inside the identifier | Replaced `|` or `/` with a separator or stripped the embedded URL | The route key no longer matched the authoritative upstream identity | Keep the identifier exact and change its transport |
| Path wildcard as the only fix | Used a `:path` or regex route to capture slashes | Direct application tests passed, but proxy slash normalization can still rewrite an embedded URL | Test through the real proxy path or use a query parameter |
| Testing only a simple value | Used `item-1` in the route test | The test never exercised percent-decoded slashes or embedded URLs | Extract the rendered link and test a real-shaped identifier |

## Results & Parameters

### Configuration

```yaml
identifier_transport: query_parameter
route_shape: /resource/{resource_id}/subresource?target=<encoded>
legacy_route: /resource/{resource_id}/subresource/{target}
legacy_scope: simple identifiers only
missing_query_parameter: 422
encoding: URL-encode the complete identifier once
```

### Expected Output

- The generated detail link places the identifier in a query parameter.
- The query route returns 200 and passes the exact identifier to the handler.
- The old single-segment route returns 200 for a simple identifier.
- A request without the required query parameter returns 422.
- A request with an encoded slash never falls through to the framework default 404.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| General HTTP routing pattern | A detail page linked an opaque identifier with pipe fields and an embedded HTTP URL | Extracted link resolved 200; legacy simple path resolved 200; missing query parameter returned 422; CI route and database tests passed. The identifier and service names are generalized for privacy. |

## References

- [HTTP response rewrap: decoded body double-decodes](http-response-rewrap-double-decode.md)
- [HTTP client wrapper lifetime equals object, not per call](cpp-http-client-wrapper-lifetime-equals-object-not-per-call.md)
