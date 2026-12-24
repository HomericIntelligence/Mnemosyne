# Supporting evidence: URL path parameter with an embedded slash

## Observed failure

A rendered detail page linked an opaque identifier in a path segment. The real
identifier joined a name, a shard identifier, and an embedded HTTP endpoint with
`|`, and contained `:` and `/`. The client percent-encoded the path segment. The
reverse proxy and ASGI application decoded `%2F` before routing, so the
single-segment route did not match and returned the framework default 404.

## Repair and verification

- Added a static-suffix route with the identifier in a required query parameter
  and shared the existing detail handler between both routes.
- Kept the legacy single-segment route for simple identifiers.
- A page test extracted the rendered query link for a value containing `|`, `:`,
  and `http://`, parsed the query, and asserted that the detail page returned 200
  with the exact identifier.
- A direct legacy route test returned 200. A request without the query parameter
  returned 422.
- The behavior suite and real-database integration passed in CI. The test values
  and service names are generalized here.

## Scope and limits

This pattern applies to HTTP routing over an intermediary that decodes percent
escapes or normalizes slashes. An opaque identifier without reserved characters
can stay in a path parameter. Do not use this pattern to bypass request-time
authorization or input validation: validate the decoded identifier in the
handler before any read.
