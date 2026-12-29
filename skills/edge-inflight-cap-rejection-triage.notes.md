# Notes: edge-inflight-cap-rejection-triage

Supporting detail for [edge-inflight-cap-rejection-triage](edge-inflight-cap-rejection-triage.md).
Source identifiers are withheld per the corpus privacy rules.

## Source case

- A client harness received a typed HTTP 503 while several agent sessions ran concurrently:
  error code `tunnel_busy`, message "this edge serves at most 32 requests at once; retry the
  request after a short wait". The client wrapper added its own retry line ("Retrying in 4s ·
  attempt 3"); that line is client-side display, not part of the edge.
- The edge was a stdlib-only Python HTTP proxy that runs on a cluster login node as one
  account. It bound loopback only, was reached through a local ssh forward, re-resolved the
  published gateway record per request, injected the account key, and capped concurrent
  proxied requests with a `threading.BoundedSemaphore`.
- The cap came from the `--max-in-flight` CLI flag, default 32. The launcher started the edge
  in a tmux session with only the record and listen arguments; it never passed `--max-in-flight`.
  The setup pass kills and replaces the session, so a manual restart with the flag does not
  survive the next setup run.
- Each relayed request held its slot for the whole request, including the streaming body, with
  a 900 s upstream timeout. A stuck or slow completion held a slot for up to that window.
- The upstream gateway had its own admission limits far above 32, so the edge was the binding
  constraint, not the backend.

## Value-provenance search (executed December 2026)

Searched, and found no derivation for 32:

- the introducing commit message and diff (the flag appeared with `default=32` and no rationale);
- the originating issue body and comments;
- the pull-request threads: one implementation review comment and zero formal reviews;
- the operator docs page for the laptop tunnel (the cap is not documented there).

Sibling concurrency defaults in the same codebase were 64, 100, 512, and 768. The 32 matched
none of them. The test fixture mirrored the default; the refusal test used 1 to exercise the
rejection path. Conclusion: an arbitrary round default.

## Remedies offered

1. Lower client concurrency below the cap.
2. Restart the edge with a larger `--max-in-flight` value — temporary; the next setup run
   replaces the session with the default.
3. For a durable raise, change the launcher to pass the flag, or change the default.

## Verification limits

- The diagnosis steps were executed against live source during an active incident: the message
  text located the enforcement site; the semaphore and slot-hold were read from source; the
  derivation search was executed; the launcher wiring was read.
- The remedy was not exercised. No post-raise load test was run, and no client was re-measured
  after a concurrency change.