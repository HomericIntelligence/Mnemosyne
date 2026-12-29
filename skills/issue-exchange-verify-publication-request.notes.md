# Notes: issue-exchange verify-publication request

Supporting evidence for `issue-exchange-verify-publication-request.md`. Main-file rules stay in the main file; this file holds session-grade detail, privacy-generalized.

## Source session (privacy-generalized)

A bounded plan-and-review batch agent drove the issue-exchange helper over several issue plan/review exchanges. For one plan publication, the publish call succeeded and the author then constructed the publication-verification request by hand as `{"snapshot": <fresh snapshot>, "publication": {"comment_id": <new id>}}`. The helper invocation exited non-zero and emitted no JSON result; a JSON reader on the merged capture reported `Expecting value: line 1 column 1 (char 0)`.

Recovery: the request shape was read from a previously verified request file in the same scratch directory, rebuilt from the saved prepare result and a fresh snapshot, and re-run. The result was `status: verified` with a non-null `state_sha256` and empty diagnostics. The rejected request call performed no forge write; only the verifier was re-run.

## Helper interface facts (read from the helper source at the time of learning)

- Signature entry: the `verify-publication` command calls `verify_publication(value)`.
- It validates the request object against the exact field set `{"prepared", "snapshot"}`. A wrong field set raises a protocol error. A request with `snapshot` and `publication` fails with: `publication verification has invalid fields: missing prepared; unknown publication.`
- `prepared` is validated by `_validate_prepared_publication`: it must be the complete ready prepare result (schema id, schema version, status `ready`, requirements digest, precondition digest, target, actor id, peer, state, state digest, authority receipts, next action, operation, diagnostics) with its internal digests and carrier re-checked.
- Command exit behavior: protocol errors print one diagnostic line to standard error and return 1 with empty standard output; operational and OS errors print one diagnostic line to standard error and return 2; success writes canonical JSON to standard output and returns 0.
- Verified result fields: `schema_id`, `schema_version`, `status` (`verified` or `unknown_outcome`), `state`, `state_sha256`, `receipt`, `diagnostics`. The receipt carries `operation_sha256`, `action`, `artifact`, `comment_id`, `url`, `body_sha256`, `verified_precondition_sha256`. An `unknown_outcome` result has `receipt: null` and a diagnostic such as `publication_identity_conflict` or `publication_not_proven`.

## Local reproduction of the rejection (safe, no forge write)

The request `{"snapshot": {"x": 1}, "publication": {"comment_id": "123"}}` was passed to the helper's `verify-publication` command. Observed: exit status 1, empty standard output, standard error `publication verification has invalid fields: missing prepared; unknown publication.`. No network or forge call occurred.

## Verification limits

- Single live case: one rejected stub request and one verified rebuilt request in one round-1 plan publication. The five-issue batch also verified the same rebuilt request shape on every plan and review publication.
- The helper corpus evolves; the field names above describe the helper version inspected during learning. If the helper rejects a request, read its one-line diagnostic and the helper's interface reference before changing the request.
- The external process and forge state were not modified by the local reproduction.
