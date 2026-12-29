---
name: provenance-absence-warns-when-digest-check-remains
description: "Register, admit, or release an artifact whose optional provenance record is absent, unverifiable, or names a different revision with a warning instead of a refusal, when independent content-digest verification remains. Record the observed label in the durable record, and resolve a catalog pin per cluster. Classify optional-record gaps by producer-owned exception type or structured reason, not message text. Keep required trust-receipt mismatches, unreadable artifact bytes, and unrelated verification failures on their failure paths. Use when an admission, adoption, or release-authoring gate refuses a present-but-different provenance label or a typed trace gap, when a test must prove a decision warning without counting an unrelated ambient drift warning, or when a required signed release must be authenticated independently of its own manifest and asset directory."
category: architecture
date: 2026-11-17
version: "1.5.0"
user-invocable: false
tags:
  - provenance
  - admission
  - digest
  - fail-open
  - fail-closed
  - warning
  - traceability
  - gate-classification
  - degraded-mode
  - release-authoring
  - revision-label
  - per-cluster
  - test-isolation
  - warning-count
  - temporary-root
  - signature-verification
  - independent-trust-policy
  - canonical-manifest
---

# Provenance Absence Warns When Digest Check Remains

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-11-17 |
| **Objective** | Stop an admission, adoption, or release-authoring gate from refusing an artifact only because optional provenance is missing, unverifiable, or names a different revision, while independent content-digest verification still protects every use. Record the observed label. Prevent message text from selecting that degraded path for an unrelated failure. |
| **Outcome** | Operational. A producer-owned optional-record gap type or a present-but-different optional label selects digest-only admission, records the gap or the observed label, and prints one warning. An unrelated error with the same message keeps its failure outcome and causes no durable adoption or registration change. Required trust-receipt mismatches and unreadable artifact bytes still refuse. Focused negative and positive regressions pass. |

## When to Use

Use this skill when:

- An admission, adoption, or registration step refuses an input because a
  provenance artifact is absent, unreadable, or fails schema checks. Examples
  of such artifacts: a build record embedded in a disk image, a sidecar
  receipt, a signature block, a dependency lock digest.
- A release-authoring, adoption, or admission gate compares a staged
  artifact's optional provenance label (for example, a source revision) with a
  catalog pin and refuses when they differ, although the artifact's content
  digest verifies. Different clusters can legitimately stage different
  revisions of one artifact.
- The same artifact passes the later trust check. A digest that is pinned at
  registration and re-verified against the bytes at each use is such a check.
- A deployment lane or offline environment cannot obtain artifacts that carry
  the provenance record, so the gate blocks all serving or builds there.
- One error message serves both the refusal and the warning, so callers and
  tests cannot tell an integrity failure from a missing record.
- A consumer searches exception text for an optional-record marker. An
  unrelated exception can contain that text and incorrectly select adoption.
- The producer already has an exception type or structured reason for an
  optional-record gap, but the adoption boundary does not use it.
- A release or admission boundary requires publisher authentication, but the
  release manifest or asset directory supplies the signer identity, signature
  metadata, or trusted root that the boundary treats as approval.

Do not apply this rule when the record is itself required trust evidence. A
signature that authenticates the publisher, an entitlement that authorizes the
use, or a receipt whose digest defines the required artifact identity is not
optional traceability. Its absence or mismatch stays a refusal. Unreadable
artifact bytes and unrelated verification failures also keep their failure
outcomes. A present-but-different optional revision label is not required trust
evidence when the content digest remains the authority; record the observed
label, not the expected pin. A required signed release has the same refusal
rule when its signature metadata is only self-consistent. Self-declared fields
do not authenticate the publisher.

## Verified Workflow

### Quick Reference

Classify the evidence role and failure before you choose the outcome:

| Case | Outcome |
| ----- | ------- |
| Optional trace record absent, unreadable, or schema-invalid, identified by a producer-owned type or reason | Register or admit on the independently verified content digest alone. Record the gap. Emit one warning. |
| Optional trace record has a typed mismatch (for example, a different source revision), while independent required content verification succeeds | Same as absent: digest-only with a warning. Record the observed label as the artifact provenance; do not copy the expected pin. Do not apply this row to a required trust receipt. |
| One catalog pin covers several clusters, and one cluster stages a different revision | Treat the pin as a default, not one global content identity. Resolve the pin per cluster. Admit the staged revision on its verified content, record the observed label, and emit one warning. |
| A replica registers with an identity, release, or capacity fingerprint that differs from the runtime record, and it serves correctly | Warn and accept. Log both values. Refusing keeps a healthy serving replica out of the pool. Refuse only when continuing gives broken software, such as an incompatible interface. |
| Required trust receipt is absent, invalid, or pins different bytes than the artifact | Refuse. This is a trust failure, not an optional gap. |
| A required signed release supplies its own signer fields, signature digests, or trust-root approval | Refuse self-approval. Verify the retained signature over the exact canonical unsigned manifest against an independently approved signer, issuer, and trust root before durable mutation or admission. |
| Unrelated verification exception, even when its message contains an optional-record marker | Keep its existing failure outcome. Do not adopt, register, or change durable state. |
| Artifact bytes cannot be hashed or read | Refuse. |

### Suggested Approach

1. Classify the evidence role. A record that explains who built an artifact
   and from which inputs can be optional traceability. A digest or signature
   that the runtime requires to establish content identity or authority is
   trust evidence. Name this role in the contract; the same record format can
   have different roles at different boundaries. A catalog pin that is not
   cluster-specific is a default, not one global content identity. When
   clusters stage different revisions, resolve the pin per cluster; do not
   treat one cluster's pin as evidence that another cluster's staged artifact
   is wrong.
2. Classify the failure at its producer. Use the exception type or structured
   reason raised where the record is read, parsed, or compared. Do not infer
   the failure family from message text. If a lower boundary erases the type,
   preserve the cause there instead of adding a text classifier at the
   consumer.
3. Find the independent verification points. A required check must compare
   the artifact bytes against the pinned digest before adoption, and every
   later use must repeat that comparison. Add either missing check before you
   relax the gate. Without continuing verification, a changed artifact serves
   silently. For a required signed release, treat signer identities, signature
   digests, trusted-root digests, and trusted-root bytes in release-controlled
   storage as claims, not approval. Keep the approved signer, issuer, and trust
   root outside release-controlled inputs. Verify the retained signature over
   the exact canonical unsigned manifest. Check the supplied signature bundle
   and trust root against the independent pins before installation state
   changes, and repeat the verification before consumer admission.
4. Split the messages. Give the warning and the refusal different text. A
   warning names the missing record and the command that restores it. A
   refusal names the integrity failure. Messages are diagnostics, not branch
   discriminators.
5. Record the gap or the observed label in the durable record, not only in the
   log. Put a provenance mode (for example, `receipt-verified` or
   `digest-only`) and the gap reason in the same record that carries the
   pinned digest. When the record is present but names a different label,
   record the observed label as the artifact provenance; do not copy the
   expected pin. A later process then reads what is actually staged without a
   log search.
6. Emit one warning per decision, through the same channel as other drift
   events. Do not add a second warning at each later use; the record already
   carries the mode.
7. Keep the refuse set exact. A mismatch in required trust evidence is
   tampering evidence. Unreadable or unhashable artifact bytes are a refusal.
   Authentication, path, malformed-evidence, and unrelated verification
   failures keep their existing failure outcomes. Do not convert these cases
   into optional-record gaps to make adoption succeed. A different optional
   revision label is not required trust evidence; keep the content-digest
   check and continue with one warning.
8. Test both classifier directions. An unrelated exception containing the
   optional-record marker must keep its failure outcome and leave registration
   unchanged. Typed absent and mismatched optional records must adopt only
   after independent content verification succeeds. Retain required-receipt
   refusal and unreadable-byte tests. For a required signed release, change
   the manifest and recompute every manifest-owned digest. The self-consistent
   forgery must still refuse before durable mutation or admission. Also test
   an unapproved signer, an unapproved trust root, and the valid signed case.
   After the split, re-check that each test reaches the branch it names; a
   refusal wrapper can mask coverage.
9. Isolate the warning stream before you assert warning evidence. A host
   temporary root can exceed a runtime socket path bound and emit an unrelated
   fallback drift warning before the decision under test. Use a short
   node-local temporary root, or select the structured decision event. Do not
   treat a raw stderr line count, or a raw stderr absence check, as proof that
   the decision emitted one warning or no warning.

If the downstream re-verification point is unavailable and cannot be added,
keep the refusal. Report that condition instead of degrading silently.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| 1 | One refusal message wrapped every verification failure, including a byte mismatch against the receipt. | A byte-mismatch test passed through the refusal branch while its fixture was not even readable in the intended way. The test never reached the digest check it claimed to test. | A wrapper message masks test coverage. Split the messages first, then repair the fixture so it reaches the branch the test names. |
| 2 | Treating every verification error as one failure family. | The missing-record case and the mismatch case then share one outcome. A caller cannot tell a gap from tampering, and the operator reads the same text for both. | Classify before the outcome. The failure family, not the command result, decides warn versus refuse. |
| 3 | Classifying optional-record gaps with message substrings at the consumer. | An unrelated verification exception contained the marker and incorrectly selected digest-only adoption. The positive gap cases passed, so they did not expose the false-positive branch. | Preserve a producer-owned type or structured reason. Add a marker-lookalike regression that asserts refusal and unchanged durable state, in addition to typed positive adoption cases. |
| 5 | A registration-time check rejected a replica whose identity or capacity fingerprint differed from the runtime record. | The replica was healthy and serving; the fingerprint is traceability, not a safety property. The pool lost capacity. | A mismatch of identity, digest, release, or fingerprint warns and accepts. Request-time authentication and pre-launch trust-boundary checks stay strict. |
| 4 | Refuse a release because the staged artifact names a different revision than the catalog pin. | The content digest passed and the artifact was valid; the gate treated an optional label as required trust evidence and blocked a legitimate cluster revision. | Warn, record the observed revision, keep the content-digest check, and resolve the pin per cluster. |
| 6 | Count raw stderr lines in an admission warning test. | A long default temporary root emitted an unrelated fallback drift warning before the decision. One-warning and no-warning assertions then failed. | Isolate the temporary root or assert the structured decision event. Do not treat raw stderr volume as decision evidence. |
| 7 | Accept a required signed release after rejecting only an unsigned marker and zero digests. | A modified release could recompute its manifest and signature fields, supply its own trust root, and pass self-consistency checks without publisher authentication. | Treat release-controlled signature metadata as untrusted claims. Verify the canonical bytes against an independent signer and trust policy before durable mutation or admission. Test a recomputed self-consistent forgery. |

## Results & Parameters

### Expected Output

A digest-only decision produces three artifacts:

- The record carries the pinned digest plus a provenance mode and the gap
  reason.
- The decision path prints one warning that names the missing record and the
  builder command that restores it.
- The later trust check runs unchanged and compares the bytes against the
  pinned digest at every use.

A present-but-different label produces three artifacts:

- The record carries the verified content digest, the provenance mode, and the
  observed label. It does not copy the expected pin.
- The decision path prints one warning that names the observed and expected
  labels.
- The later trust check runs unchanged and compares the bytes against the
  pinned digest at every use.

The release or admission continues when the content check succeeds. A catalog
pin that covers several clusters is resolved per cluster; one cluster's pin
does not decide another cluster's staged artifact.

A required signed release produces these authentication results:

- The approved signer, issuer, and trust root come from independent inputs.
- The retained signature verifies over the exact canonical unsigned manifest.
- A self-consistent forgery refuses before durable mutation or consumer
  admission.

An unrelated exception with the optional-record marker produces no adoption,
registration, or other durable state change. Its original failure remains
visible to the caller.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An inference-serving control plane | An admission verb that registers a serving image for one model | The image lacked an embedded build record and sidecar receipt; registration moved from refusal to digest-only with a warning, and the launch walk re-verified the digest at each submission. See [notes](./provenance-absence-warns-when-digest-check-remains.notes.md). |
| An inference-serving control plane | Optional embedded-record classification at adoption | A marker-lookalike regression exposed text-based false-positive adoption. Producer-owned exception identity restored refusal for unrelated errors while typed optional gaps retained digest-only adoption. See [notes](./provenance-absence-warns-when-digest-check-remains.notes.md). |
| An inference-serving control plane | Multi-cluster release authoring | A staged model checkpoint named a measured revision while a catalog pinned a newer sealed revision. The authoring gate refused; the content digest remained authoritative. The gate now warns and records the staged revision. See [notes](./provenance-absence-warns-when-digest-check-remains.notes.md). |
| A release installation and admission boundary | Required publisher authentication | Review found that self-declared signature fields did not authenticate a modified release. The correction added independent trust approval and canonical signature verification, with behavior tests inspected during knowledge capture but not rerun. See [notes](./provenance-absence-warns-when-digest-check-remains.notes.md). |

## References

- [Supporting evidence](./provenance-absence-warns-when-digest-check-remains.notes.md)
- Related skill: [derived-artifact-gate-non-vacuity](./derived-artifact-gate-non-vacuity.md) —
  the complement: make a gate fail closed when a derived artifact degrades
  silently.
