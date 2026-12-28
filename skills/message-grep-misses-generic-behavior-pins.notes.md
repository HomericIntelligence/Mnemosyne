# Notes: message-grep-misses-generic-behavior-pins

Supporting evidence for the main entry. All names, hosts, paths, job identifiers, and counts are generalized.

## Source case shape

- An internal platform's scheduler-observer component raised one specific error for a class of scheduler records. A fix changed that raise into a normalization of the stale fields.
- Discovery sequence: a grep for the distinctive error message found two literal pins; both were rewritten as normalization contracts.
- A full-file run of the owning test file then failed on a third pin: a parametrized rejection test that asserted a generic prefix match. It pinned the same old behavior (reject records carrying allocation evidence) without ever containing the distinctive message string.
- The parametrized pin held ten record shapes; two were the old behavior (well-formed allocation fields on a pending record) and eight were genuinely malformed shapes that still raised. The two stale cases were pruned; the eight valid ones stayed.
- The test file's registry keys measured durations by test identity, including parametrized indices; the prune shifted indices, so the registry keys were remapped in the same change with per-case values preserved.

## Why the message grep under-reported

- The stale pin's assertion matched a common prefix shared by many errors from the module, not the distinctive phrase of the specific raise being changed.
- The pin's name described the rejection contract ("rejects incomplete or conflicting evidence"), not the message; neither a message grep nor a title grep surfaced it.
- Only running the whole owning file enumerated it: the run exercises every assertion, whatever index the test was written against.

## Verification limits

- Observed once, in one repository. The rule generalizes to any repository whose tests pin errors with generic matches, parametrized cases, or contract-describing names rather than message strings.
- The raise-site grep (step 2 of the workflow) was not exercised in the source case — the full-file run was the discovery path that worked; the grep remains a cheaper pre-filter for larger repositories.