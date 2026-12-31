# Post-Redaction Output Bound: Supporting Evidence

## Source Evidence

A service operation captured warnings and refusals from a typed request handler. It bounded the in-memory capture at a fixed character count and recorded an overflow flag. It replaced credential-shaped tokens with a fixed marker, then checked the UTF-8 byte length of the redacted text against the response limit. On overflow, the operation returned one fixed refusal message to standard error with no result record or output file.

The source regression tests covered these cases:

- Raw warning output above the capture limit produced a refusal with no partial warning text, output file, or result record.
- A result record above a separate canonical size limit produced the same refusal and no generic protocol error.
- Short credential tokens below the response limit before redaction and above it after redaction produced a refusal with no token, no marker in the refusal, no output file, and no result record.
- An accepted input below the post-redaction limit produced complete redacted output and a byte-equal result record.
- Credential tokens in warning text and in a refusal path were absent from the response, and one redaction marker was present.
- An unknown-operation refusal stayed a service refusal without a local fallback.

## Accepted Case Measurement

With the same 240,000-byte limit and the marker `[credential removed]`, 8,000 repeats of the 3-character token produced 168,000 UTF-8 bytes after redaction. The accepted response contained all 8,000 markers and a byte-equal result record. The rejected 12,000-repeat case is the expansion example in the main entry.

## Verification and Limits

- Source checks that passed: focused tests for the service operation, lint, import-graph check, schema validation, CLI reference check, and targeted type checks.
- Hosted CI checks did not start in the source session because of a repository quota limit. Local focused checks and an independent review supported the change.
- No live deployment probe was part of the source evidence.
- The source regression tests did not include a separate non-ASCII UTF-8 boundary case; the byte check encodes to UTF-8 directly.
