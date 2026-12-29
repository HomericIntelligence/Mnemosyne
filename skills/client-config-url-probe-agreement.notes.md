# Notes: client-config-url-probe-agreement

## Generalized supporting evidence

- Observed in a plan review of a multi-client install wizard. The round-1 plan
  flagged the external client's configuration shape as an unverified upstream
  assumption. It derived the base-URL rule from a documentation summary and
  stripped the version segment.
- The reviewer fetched the upstream client source on the default branch and
  read two sites: the constructor passes the written value unchanged as the
  HTTP client base URL, and the resource call appends a bare resource path
  (`client.<resource>.create(...)`). The repository route table lists only the
  versioned route. The written value must therefore include the version
  segment.
- The round-2 plan set the written value to the resolved origin plus the
  version segment and changed the verify probe to POST
  `<written value>/<resource>` — the same URL the client will call. A new
  behavior-first test asserts the written suffix and that the stub gateway
  records the probe path at the registered route.
- A sibling plan for a different client against the same server writes the
  origin only, because that client appends the full versioned path itself.
  Both shapes are correct for their client because each follows the client's
  own join rule.

## Decision branches

| Client join rule | Written value |
| --- | --- |
| Appends the full versioned path (for example `/v1/messages`) | Origin only |
| Appends a bare resource path (for example `/chat/completions`) to the configured base | Origin plus the version segment |

## Repository-convention check

If the repository's discovery layer returns an unversioned base value and the
existing commands append the version segment themselves, the installer uses
that same unversioned base as its input, then composes the client-specific
written value by the join rule above.
