# Notes: Streaming Response In-Flight Slot Lifetime

## Evidence source

- Implementation and focused tests of a worker-local per-user in-flight limit
  in an async HTTP proxy with streaming responses.
- The main skill generalizes the rule. Internal repository names, issue IDs,
  paths, and deployment details are omitted.

## Verified behavior

- A request over the user limit received HTTP 429 with a bounded
  `Retry-After` before the request body read. The refusal created no upstream
  request and no usage event.
- Another user's request completed while the first user's request stayed held.
- A ticket released once after validation refusal, upstream error, stream end,
  and task cancellation.
- Streaming responses deferred release to the relay and abandon release path.
  A never-started stream used the abandon path.
- A policy read failure kept the last good limit and reported degraded policy
  state while the health route stayed HTTP 200.
- Focused behavior tests, the related route suite, policy/config tests,
  compatibility probes, the type checker, the linter, the formatter check, and
  the diff check passed.

## Observed test mistakes

- A test held one request while the shared upstream admission capacity was 1,
  then expected another user's request to complete. The shared admission pool
  blocked every user, and the test hung until the 10-minute pytest timeout.
  Raising the shared capacity to 4 and holding only the first upstream request
  fixed the test.
- A per-user override total of 2 produced a per-worker limit of 1 because the
  limiter used the configured deployment worker count of 2:
  `ceil(2 / 2) = 1`. The test expected 2. The test then used override total 4
  for a per-worker limit of 2 and the rule was to compute expected values from
  the limiter's worker count.

## Knowledge checkout limits

- Delivery base revision: `5967e6fd983a8476431f3c3fa3720f7d2eab3d46`.
- Upstream freshness could not be verified; the helper reported that the local
  revision is not an ancestor of the upstream revision.
- The duplicate check used the local checkout and the open pull request list for
  the knowledge repository.
