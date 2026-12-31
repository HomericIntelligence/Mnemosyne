---
name: post-redaction-output-bound-refuse-overflow
description: "Bound a returned service response by UTF-8 bytes after credential redaction and refuse output that exceeds the limit instead of truncating it. Use when: (1) a service captures command, warning, or error output and returns it under a byte limit, (2) a credential redactor replaces a matched token with a fixed marker that can be longer than the token, (3) warning or refusal text must stay complete or become an explicit refusal, or (4) an oversize response can become a generic protocol error."
category: architecture
date: 2026-12-31
version: "1.0.0"
user-invocable: false
tags:
  - output-bound
  - redaction
  - credentials
  - response-limit
  - fail-closed
  - service-boundary
  - utf-8
  - overflow
  - python
---

# Bound Service Output After Credential Redaction

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-31 |
| **Objective** | Keep a returned service response within its byte limit without a credential leak, silent truncation, or an ambiguous size failure. |
| **Outcome** | Operational in the source. The service captured warning and refusal output, redacted credentials, then measured UTF-8 bytes. A short credential token that expanded into a longer marker crossed the limit after redaction. The service refused the response and returned no partial record. |

## When to Use

- A service captures standard output, standard error, warnings, or error text and returns it to a caller under a byte limit.
- A credential redactor replaces a matched token with a fixed marker, such as `[credential removed]` or `<redacted>`, and that marker can be longer than a short token.
- The response carries a result record plus readable output, and a caller must not receive a truncated warning or refusal as if it were complete.
- A size failure becomes a generic protocol or operation error, so the caller cannot tell that the response exceeded its limit.
- A character count is compared with a limit that the transport, schema, or caller counts in UTF-8 bytes.

## Verified Workflow

### Quick Reference

```text
1. Capture the complete output and record whether the capture overflowed.
2. Redact credentials on the captured text.
3. Measure the UTF-8 byte length of the redacted text.
4. If the capture overflowed or the redacted bytes exceed the limit, refuse the whole response with one stable message and no result record.
5. Otherwise, return the full redacted text and the result record.
```

```python
captured = redact_output_credentials(stream.getvalue())
if stream.overflowed or len(captured.encode("utf-8")) > MAX_OUTPUT_BYTES:
    raise OutputTooLarge("The response exceeds the size limit.")
```

### Suggested Approach

1. **Set the limit in bytes.** Use UTF-8 bytes when the transport, schema, or caller counts bytes. A character capture cap can bound memory, but keep a separate overflow flag. Do not treat a character count as proof that the UTF-8 byte count fits.
2. **Bound the capture without losing the overflow signal.** A capture stream can stop storing after the limit and set `overflowed`. Never return that stored prefix as the response. The flag tells the boundary to refuse.
3. **Redact before the final measurement.** Budget for expansion: a replacement marker can be longer than the matched token, so redaction can increase text size. Check both the capture overflow flag and the UTF-8 byte length of the redacted text.
4. **Refuse oversize output as a whole.** Write one stable, non-secret message to the error channel, return a nonzero status, and leave the result record and output artifact absent. Do not cut the text to fit, return a prefix, or convert the condition into a generic operation or protocol error.
5. **Redact warning and refusal output too.** A refusal path can echo a path, argument, or upstream error that contains a token. Capture success and failure output through the same redaction step before any return.
6. **Keep captured text out of the oversize refusal.** Use a fixed message. Do not include captured text or a redaction marker in the refusal.
7. **Test the expansion branch with synthetic tokens.** Use an input below the limit before redaction and above the limit after redaction. Assert the refusal message, nonzero status, absent result and output file, and absence of both the token and the marker from the response. Also test an accepted input below the post-redaction limit, the pre-redaction overflow branch, and a refusal path that contains a token.

## Failed Attempts

The rows below are failure modes that the source regression tests reject. The source did not record separate historical attempts for each row.

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ------- | ------- | ------- |
| Bound the raw captured output only | Checked the pre-redaction character count or capture flag and then returned the redacted text | Short tokens can expand into a longer fixed marker, so raw output below the limit exceeded the byte limit after redaction | Measure the post-redaction UTF-8 byte length, and keep the pre-redaction overflow flag |
| Truncate the redacted text to fit | Cut output at the response limit so the response would pass the size check | The caller received incomplete warning or refusal text as if it were complete | Refuse the whole response on overflow; return no partial record or truncated text |
| Let the protocol layer report the size failure | Returned the oversize response through the generic dispatcher or operation error path | The refusal became indistinguishable from an operation failure and invited retries | Return one explicit response-limit refusal from the service boundary |
| Measure characters against a byte limit | Compared the string length with the response cap | UTF-8 text can use more bytes than characters, so a non-ASCII payload can pass a character check and exceed the byte limit | Encode to UTF-8 and compare bytes at the transport boundary |
| Redact only successful output | Applied redaction only before the success return | Warning and refusal paths could echo a credential-bearing path or error | Capture and redact warning and refusal output before return |

## Results & Parameters

### Configuration

```yaml
response_output:
  capture_limit: at most the response byte limit
  capture_overflow_flag: true
  redact_before_measure: true
  measure: utf-8-bytes
  on_overflow:
    result_record: absent
    output_file: absent
    exit_code: nonzero
    message_stream: error
    message_includes_captured_text: false
  redaction_scope: success, warning, and refusal output
```

### Parameters

| Parameter | Rule |
| ------- | ------- |
| Size unit | UTF-8 bytes at the transport or schema boundary. |
| Check order | Redact the complete output, then measure its byte length. Keep the capture overflow flag. |
| Overflow action | Refuse the whole response. Return no partial text and no result record. |
| Refusal message | One stable non-secret message. Do not include captured text or a redaction marker. |
| Failure paths | Use the same redaction on warning and refusal output as on success output. |

### Expansion Example

```text
limit: 240000 bytes
raw:      "tok " * 12000                    -> 48000 bytes (below limit)
redacted: "[credential removed] " * 12000   -> 252000 bytes (above limit)
result:   explicit refusal, no partial output
```

### Expected Output

- Input below the post-redaction byte limit returns the complete redacted text and the result record.
- Input above the post-redaction byte limit returns one stable refusal, a nonzero status, and no result record or output file.
- The token does not appear in the response. The refusal message does not contain the redaction marker.
- Warning and refusal output are redacted by the same rule as success output.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| General service boundary | Typed service response with captured warning and refusal text under a byte limit | Focused tests cover pre-redaction overflow, post-redaction expansion, accepted output, and credential redaction on warning and refusal paths. Private identifiers are omitted. See [notes](post-redaction-output-bound-refuse-overflow.notes.md). |

## References

- [Preserve Primary Failure Diagnostics](preserve-primary-failure-diagnostics.md)
- [Redact Path-Normalized Credential URLs](security-redact-path-normalized-credential-urls.md)
- [Bounded Startup Log Must Keep Head and Tail](bounded-startup-log-head-and-tail.md)
