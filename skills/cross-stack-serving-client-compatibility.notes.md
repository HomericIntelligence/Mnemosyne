# Notes: Cross-Stack Serving Client Compatibility

Supporting detail for [cross-stack-serving-client-compatibility.md](cross-stack-serving-client-compatibility.md).

These notes hold generalized evidence for the rule in the main entry. Product,
organisation, model, host, path, job, and issue identifiers are withheld under
the private and proprietary information rules. No exact benchmark metrics are
reproduced here.

## Observed failure patterns

Two serving front ends used the same engine backend, hardware, model, and shared
benchmark client. The comparison exposed four independent client or launch
compatibility defects before any valid throughput row existed.

1. **No-op request field rejected by one router.** The default completions
   client sends a sampling field that requests one candidate. One router rejected
   that field whenever streaming was enabled and returned a client-error status;
   the other router accepted it. Omitting the field was accepted by both routers.
   The field value equaled the default behavior, so removal did not change
   generation semantics. The client copy used by both arms received the change.

2. **SSE comment keepalive decoded as JSON.** Under long prefill at higher
   concurrency, one router emitted standard SSE comment keepalive lines while
   the connection waited for the first token. The shared client stripped an
   optional data prefix from every non-empty chunk and passed the remainder to a
   JSON decoder. Comment frames caused a decode failure on most requests; a
   single-worker lower-concurrency level did not trigger the keepalive and
   passed. Skipping lines that start with `:` and non-data fields fixed the
   client. The server keepalive stayed enabled, matching production behavior.
   Failed rows from the first attempt were retained and excluded from means; the
   rerun with the client fix completed all prompts.

3. **Health success before model registration.** Health and model-list routes
   returned success before the worker model appeared in the model list. A smoke
   run started too early and sent requests to an empty worker set. Waiting for
   the target model identity in the model-list route, with a liveness check on
   the worker process, fixed readiness.

4. **Front-end-owned launch option rejected by worker wrapper.** A chat-template
   option accepted by a plain engine server was rejected by the wrapped worker,
   because the front end owns template rendering in that stack. Passing the
   option to the front end restored startup; the engine arguments stayed
   matched between the two arms.

## Result validation detail

The result JSON of a successful benchmark level can contain an error list with
one empty string per request. Counting list length as failures rejects a valid
row. The result also carries an explicit outcome block with requested,
completed, failed, and passed or failed status. Validate the outcome block,
completed count, failed count, output token count, and exact input and output
lengths. Do not trust a driver exit status alone: the wrapper in this
engagement printed a client failure while the driver path appeared successful,
and a result file existed on disk with failed requests.

## Verification

- A small smoke cell ran on both arms before each full level.
- One shared patched client copy and a recorded patch digest served both arms.
- Failed attempts stayed in the evidence record; only passed rows entered means.
- The rerun used the fixed client and completed all prompts.
- The report separated measured results from the failed first attempt.
- The report stated scope limits: one worker per arm does not exercise router
  worker selection, the matched engine image was not the production engine
  image, and authentication, policy, and quality gates were outside the
  campaign.
