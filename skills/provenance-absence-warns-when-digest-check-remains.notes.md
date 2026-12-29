# Notes: provenance-absence-warns-when-digest-check-remains

Supporting evidence for the main entry. Generalized; no internal identifiers.

## Source case

An inference-serving control plane had two admission paths for one model
serving image:

- A launch-time walk: verifies the image magic, hashes the bytes, and
  compares the digest against the value pinned at registration. A missing or
  unverifiable embedded build record was already a warning there; the image
  admitted on its digest alone.
- A registration verb: refused every image whose byte walk touched the
  embedded build record, with one message for all failures.

Because the registration verb refused, a deployment lane whose images carried
no build record could not serve a model, although the identical image passed
the launch walk. The record was traceability, not a gate.

## Change shape

The registration verb moved to the launch contract:

| Case | Before | After |
| --- | --- | --- |
| Receipt exists and verifies | registers | registers, provenance mode `receipt-verified` |
| Receipt pins different image bytes | refuses | refuses |
| No receipt, or record absent, unreadable, or schema-invalid | refuses | registers, provenance mode `digest-only`, gap reason recorded, one warning |
| Bytes unhashable or unreadable | refuses | refuses |

The receipt option became optional; omitting it selects the digest-only
path. The registered digest stays the trust check: the launch walk compares
the bytes against it at every submission.

## Verification evidence

Focused test suites for the change, all green unless stated:

- Registration and rollback contract suite: 8 passed, 0 failed.
- Admission walk suite: 69 passed, 0 failed, including the grant
  re-validation test.
- Operator service suite: 231 passed, 1 failed. The failure is
  environment-specific: the container's `/tmp` is mode `1777` and owned by
  the service user, so an ancestor-mode check that expects a root-owned
  sticky directory refuses. Unrelated to the change.
- Render, registrar, and admin-verb suites: 837 passed with the one fixture
  defect fixed (see below).

## Findings that shaped the rule

1. One wrapper message for all verification failures masked a test. The
   byte-mismatch test passed while the walk refused at a read-only mode
   check before it reached the digest comparison. The fixture needed its
   intended precondition (the forged image had to be read-only) before the
   test exercised its named branch.
2. The provenance gap belongs in the durable record. The gap reason and the
   provenance mode travel with the pinned digest, so a later process reads
   them without a log search. A log-only warning does not survive a process
   restart.

## Follow-up source case: typed optional-record gaps

A later adoption boundary identified optional embedded-record gaps by searching
exception messages for marker text. The producer already raised a dedicated
exception type for an absent, unreadable, schema-invalid, or differently pinned
optional record. The consumer discarded that identity and reconstructed the
classification from strings.

An unrelated verification exception containing the same marker then selected
digest-only adoption. The independently verified content digest was valid, but
the unrelated failure was not an optional-record gap and the adoption should
have left registration unchanged.

The correction used the producer-owned exception type at the adoption boundary.
It did not add a second artifact walk or wrap unrelated errors in the optional
record type. The resulting contract was:

| Case | Outcome |
| --- | --- |
| Typed optional record absent or differently pinned, with independent content-digest verification | Adopt digest-only and record the gap |
| Unrelated verification exception containing the optional-record marker | Refuse and leave registration unchanged |
| Required receipt pins different content bytes | Refuse |
| Artifact bytes unreadable or unhashable | Refuse |

This distinction depends on the evidence role. A differently pinned optional
trace record is a provenance gap only when the independent required content
check still succeeds. A mismatch in a required trust receipt remains fatal.

## Follow-up verification evidence

The marker-lookalike regression first ran against message classification:

- Focused adoption suite: 10 passed, 1 failed. The failure was the expected
  missing refusal: the unrelated lookalike incorrectly adopted.

After the classifier changed to producer-owned exception identity:

- Focused adoption suite: 11 passed, 0 failed.
- Related admission, receipt, and registration suites: 115 passed, 0 failed.
- Independent review confirmed that typed optional gaps still adopt, unrelated
  and required-trust failures still refuse, and no second artifact walk was
  introduced.

## Follow-up source case: a present-but-different optional label

A multi-cluster inference-serving control plane prepared a release of a new
model. The staged checkpoint named a measured source revision. The model
catalog pinned a newer sealed revision. The release-authoring gate compared
the two labels and refused, although the checkpoint file digests matched the
staged bytes.

The revision label was traceability. It did not establish content identity:
the staged checkpoint manifest carries per-file digests, and the launch check
re-verifies the bytes. The two clusters staged different revisions of the same
model, and each revision was legitimate for its cluster. The gate treated one
catalog pin as one global content identity.

The correction:

- classify the source revision as an optional provenance label, not required
  trust evidence;
- warn and continue when the staged label differs, and keep the content-digest
  check;
- record the observed staged revision in the durable model record, not the
  catalog pin;
- resolve the catalog pin per cluster for future releases.

The release completed with the staged revision in the record. The serving
generation did not restart the model replicas, and the release verification
passed. No request failed.

This case extends the existing optional-provenance rule to a record that is
present but different. It does not relax the required trust-receipt or
unreadable-byte refusals.

## Test-environment caveat

A default temp directory that exceeds a unix socket path bound emitted one
extra drift note per test and shifted index-based drift assertions in the
admission suite. A short node-local temp directory gave a clean verdict on
this host. This is a test-harness condition, not part of the rule.

A later bounded qualification and release-authoring run reproduced the same
condition on a host with a long default temporary root. Tests that counted
drift-warning lines, or required their absence, failed when a
temporary-root fallback warning entered the captured stream before the
decision under test. The warning assertions therefore measured the host
temporary path, not the admission decision.

Use one of these test conditions before you assert a warning count or warning
absence:

- give the test a short node-local temporary root; or
- select the structured decision event instead of counting raw stderr lines.

Do not change the provenance classification rule to accommodate the harness
condition. The unrelated warning does not make an optional-record gap, and it
does not turn a required trust failure into a warning.

## Follow-up source case: release-controlled signature approval

A release installation and admission path rejected a literal unsigned signer
and all-zero signature digests. It did not verify a signature over the release
manifest or compare the signer and trust root with independent approval.
Review showed that a modified release could recompute its manifest and artifact
digests, invent self-consistent signature fields, and reach consumer import.

The correction separated release evidence from trust approval:

- Retain the signature bundle and trust root as release evidence, but do not
  let their presence or self-declared digests establish approval.
- Read the approved signer identity, issuer, and trust root from independent
  inputs outside release-controlled asset and installation directories.
- Verify the retained signature over the exact canonical unsigned manifest.
  Bind the bundle, trust root, and transparency-log identity to the approved
  verification result.
- Verify before installation state mutation and again before consumer import.
  Preserve the verified approval in the deployment record.

The inspected source tests cover these decision branches:

- exact canonical payload and approved-signer verification;
- rejection after a manifest change;
- verification before consumer import;
- refusal when the approved trust root comes from release-controlled storage;
- refusal before installation state mutation when signature verification
  fails.

Knowledge capture inspected the implementation and tests. It did not rerun the
source project's tests or its real release lane. The lesson therefore records
reviewed behavior and test design, not a new execution result.
