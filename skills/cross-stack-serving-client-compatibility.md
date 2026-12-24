---
name: cross-stack-serving-client-compatibility
description: "Make one benchmark client valid across two serving front ends. Use when: (1) a shared client shows request errors or stream parse errors on one stack and not the other, (2) a request contains a no-op field such as best_of with streaming, (3) a stream mixes SSE comment keepalives with data frames, (4) health endpoints report success before the served model is ready, or (5) a wrapper exits zero after a client error or a result file records failed requests."
category: optimization
date: 2026-12-23
version: "1.0.0"
user-invocable: false
tags: [benchmarking, serving, router, sse, readiness, client-compatibility]
---

# Cross-Stack Serving Client Compatibility

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-23 |
| **Objective** | Make one benchmark client valid for two serving front ends so that measured differences come from serving behavior, not client incompatibility. |
| **Outcome** | Operational. A shared client failed on one front end for a no-op streaming request field and failed at higher concurrency on SSE keepalive comment frames. Symmetric client patches, served-model readiness, and result-file validation removed the false failures and false passes. |

## When to Use

- You compare two serving routers or front ends with one shared benchmark client and one matched engine backend.
- One stack rejects a request field that the other stack accepts, especially when streaming is enabled.
- A stream contains SSE comment keepalives, blank lines, or non-data fields, and the client expects pure JSON frames.
- A health route or model-list route returns success before the target model is ready.
- A worker wrapper rejects a launch option that the front end owns.
- A wrapper prints an error but its exit status appears successful, or a result file exists with failed requests.
- Failures appear only at higher concurrency and look like a serving regression.

## Verified Workflow

### Quick Reference

| Question | Rule |
| ------ | ------ |
| Which request shape? | Send the intersection that both stacks accept. Remove a field only when it equals the server default and does not change output. Apply one client patch to both arms and record its digest. |
| When is an endpoint ready? | When the target model identity appears in the model-list route and the worker process is alive. HTTP 200 on a health route is not enough. |
| How to read a stream? | Parse standard SSE: process `data:` payloads, ignore comment lines that start with `:`, blank lines, and non-data fields, and stop at the terminal sentinel. |
| What counts as a valid row? | The result file shows the expected prompt count, zero failed requests, positive output tokens, the exact shape, and a passed outcome status. Do not trust the wrapper exit code alone. |
| What about failed rows? | Keep them with a failed status and cause, exclude them from means, and rerun only after the client or readiness gate is fixed. |

### Suggested Approach

1. **Freeze both stacks and the shared client version.** Run a small smoke cell on both arms before any full level. Save the raw HTTP status, headers, body fragments, and server logs. A result file alone can hide a protocol error.
2. **Diff request fields across the stacks.** Remove or neutralize a no-op field only when its value equals the server default. For example, `best_of: 1` equals the default completion count; omitting it preserves behavior when one stack rejects it with streaming. Apply the same client patch to both arms and record the patch file and digest.
3. **Make the stream parser follow standard SSE.** Skip comment lines that start with `:` (keepalive comments), blank lines, and fields other than `data:`. Handle frame boundaries and the terminal sentinel. Prefer a client parser fix over disabling server keepalives that production uses. If you change a server setting, record it as a stack difference.
4. **Assign each launch option to its owning layer.** A worker wrapper can reject an engine option that the front end owns. Move that option to the front end for that stack and keep the engine arguments matched. Do not remove the option from both arms unless both stacks truly do not support it.
5. **Gate readiness on model identity.** Poll the model-list route until the target model ID is present, and confirm the worker process is alive. Continue polling to a bounded timeout. A health route that returns 200 before a worker registers, or a model-list route that returns 200 with an empty worker set, is not ready.
6. **Validate each result file before you accept a row.** Require the completed prompt count to equal the requested count, the failed count to be zero, positive output tokens, expected input and output lengths, and a passed outcome status. Count only non-empty entries in an error list when the schema puts empty strings in successful rows; prefer an explicit failed count or outcome block when present. Treat wrapper error text as a failure even when the exit status is zero.
7. **Retain failure history and patch versions.** When a client fix lands after some arms ran, keep the earlier rows and the failed attempts. Label each row or arm with the client patch digest. Rerun invalid rows only. Do not include failed rows in means, and do not compare rows from different client builds without that label.
8. **State the comparison scope.** If both arms use one worker, router worker selection is not exercised. Report paired seeds, run-to-run spread, engine or image differences, and uninstrumented policy features separately. See [serving-benchmark-evidence-profile-validity.md](serving-benchmark-evidence-profile-validity.md), [inference-benchmark-warmup-regime.md](inference-benchmark-warmup-regime.md), and [external-benchmark-config-match-adoption.md](external-benchmark-config-match-adoption.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Trust the wrapper exit status | Checked the driver exit code after a client failure. | The wrapper printed an error while the driver path appeared successful, and a result file existed. | Validate the result JSON fields before accepting a row. |
| Count all error-list entries | Treated the error list length as the failure count. | Successful results contained an error list of empty strings, so the validator rejected a passed row. | Count only non-empty error entries or read the explicit failed count. |
| Send one payload unchanged to both stacks | Used the benchmark client's default request body on both arms. | One router rejected a no-op field only when streaming was enabled; the other accepted the field. | Remove a no-op default field on both arms, pin the client patch, and verify the effective behavior is unchanged. |
| JSON-decode every non-empty stream chunk | Stripped the data prefix and decoded every chunk as JSON. | A keepalive SSE comment caused a JSON decode error at higher concurrency, which looked like request failure. | Skip SSE comment lines and non-data fields, keep server keepalives, and rerun with the fixed client. |
| Start after health or an empty model list | Waited only for HTTP 200 from a health or model-list route. | The worker model was not registered yet, so the first smoke traffic hit an empty worker set. | Wait for the target model identity in the model list and confirm the worker is alive. |
| Let a worker wrapper consume a front-end option | Passed a chat-template option to the engine worker wrapper. | The wrapper rejected the option because the front end owns that responsibility. | Move the option to the front end and record the stack difference. |

## Results & Parameters

### Configuration

```yaml
shared_client_patch:
  apply_to_both_arms: true
  record_sha256: true
  request_schema: common_accepted_fields
  noop_field_rule: remove_only_when_equal_to_server_default
  sse_parser: skip_comment_and_non_data_lines
readiness:
  require_model_id_in_model_list: true
  require_worker_alive: true
  health_200_is_not_enough: true
result_validation:
  completed_equals_requested: true
  failed_equals_zero: true
  count_only_nonempty_errors: true
  output_tokens_positive: true
  outcome_status: passed
  failed_rows_retained: true
```

### Expected Output

- One shared client artifact and digest used by both arms, with any stack-specific server difference recorded.
- A smoke gate result for both arms, with raw status and stream evidence when a protocol error occurs.
- Result rows that carry passed or failed status, failure cause, and client patch version.
- A separate failed-attempt record; failed rows stay out of means and are rerun only after a client or readiness fix.
- A report section that states the compatibility fix, the patch version per row or arm, the readiness gate, and the scope limits such as single-worker routing.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Serving-router benchmark | Cross-stack router comparison with one shared benchmark client and one matched engine worker | [notes.md](../skills/cross-stack-serving-client-compatibility.notes.md) |

## References

- [Technical English policy](../docs/asd-ste100.md)
- [Serving benchmark evidence and profile validity](serving-benchmark-evidence-profile-validity.md)
- [Inference benchmark warmup regime](inference-benchmark-warmup-regime.md)
- [External benchmark configuration match for adoption](external-benchmark-config-match-adoption.md)
