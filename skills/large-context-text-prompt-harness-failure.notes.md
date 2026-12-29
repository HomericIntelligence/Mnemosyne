# Notes: Large-Context Text-Prompt Harness Failure

Supporting detail for [large-context-text-prompt-harness-failure.md](large-context-text-prompt-harness-failure.md).

## Failed first attempt

One 1M-context benchmark used a text-prompt harness (random token IDs decoded to text, sent through a completions-style streaming endpoint) at a
~1,048,000-token input shape. Every level request was HTTP 400 Bad Request before generation began; the result JSON recorded the failed shape with
zero completed requests and zero throughput. The smoke gate at the small shape passed (10/10, the same engine and page).

A second attempt with the validated max-context shape (matching the previously validated exact-token-ID ladder) failed the same way — every request
HTTP 400 again. No throughput cell was claimed.

## Remediation

The failed campaign was excluded from the record; the recipe was recorded using the already-measured small-context throughput. 1M-context serving support
was bound to the exact-token-ID validation record (single requests through the boundary that passed on the same image and checkpoint), not to the
text-prompt harness.

Project, model, host, job, and identifier details are withheld under the privacy rules.
