# Notes: forge published-body digest binding

Supporting evidence for `forge-published-body-digest-binding.md`. The rules stay in the main file; this file holds the session evidence and the test matrix.

## Source evidence (privacy-generalized)

A finalization helper prepared an issue body from candidate text and one generated marker line. The marker line ended with a final line feed. The helper calculated three values from that body:

- `F`: the digest of the marker template with the placeholder value;
- `body_sha256`: the digest of the rendered body;
- `operation_sha256`: the digest of the operation fields, including the body and `body_sha256`.

The exact readback compared the stored issue body with `operation["body"]` byte for byte. GitHub removed the final line feed when it stored the issue body. The stored body and the prepared body differed by one byte. The readback returned `unknown_outcome` with the readback-mismatch diagnostic. The helper kept the sealed source comments and the empty deletion allowlist.

## Decision record

- Fix location: the preparation boundary. One provider-aware function removes one final line feed for GitHub and returns other providers unchanged.
- Digest binding: the marker template, the rendered body, the body digest, and the operation digest all use the same publication form.
- Readback: no change. Whitespace normalization and `rstrip()` on the live body are not permitted.
- Marker self-check: valid for both forms. The rebuilt template uses the template form of the marker, and the body tail supplies the final line feed for the terminated form.
- Source derivation: unchanged. The prepared body still splits at the blank line before the marker.
- Contracts: each document that states the digest binding form names the provider-published body form.

## Focused test matrix

| Case | Expected result |
| --- | --- |
| Prepared GitHub body | No final line feed; ends with the marker |
| Marker self-check on the live body | Valid; `R`, `P`, `V`, and `F` match the prepared sources and digest |
| Simulated GitHub stored body | Equal to the prepared body and the prepared body digest |
| Exact readback | `verified`; deletion allowlist equals the two sealed source comments |
| One changed content byte | `unknown_outcome`; readback-mismatch diagnostic; no operation; empty allowlist |
| One added final line feed | `unknown_outcome`; readback-mismatch diagnostic; no operation; empty allowlist |
| Two added final line feeds | `unknown_outcome`; readback-mismatch diagnostic; no operation; empty allowlist |
| Removed non-terminal blank line | `unknown_outcome`; readback-mismatch diagnostic; no operation; empty allowlist |
| Other provider | Final line feed stays; exact readback returns `verified` |
| Fix removed | The GitHub-form test fails at the final-line-feed assertion |

## Verification evidence

- Focused module tests: 91 passed and 134 subtests passed.
- Regression-before-repair: with the helper change removed, the new GitHub-form test failed. The other-provider test passed before and after the change.
- Static checks: Ruff check and format checks passed. Strict type checking passed over 78 source files.
- Full suite: 1356 passed, 2 skipped. Two unrelated tests failed on both the changed and unchanged trees.

## Test-selection caution

A short `-k` substring is a match, not a word match. In the source session, `-k finalize` selected existing tests and did not select the new tests whose names contain `finalization`. Confirm the collected set, or use exact test names.

## Related mechanism boundaries

- [forge-exact-byte-comment-publication](../skills/forge-exact-byte-comment-publication.md): the local write path changes the bytes before the forge receives them. The fix stays at the write path.
- [review-exchange-head-refresh-carrier-repair](../skills/review-exchange-head-refresh-carrier-repair.md): a parse step removes one extra final line feed that a forge read returns on a comment carrier. The stored bytes stay unchanged.
- This entry: the forge changes the stored bytes. The fix is at the preparation boundary and includes every digest input.
