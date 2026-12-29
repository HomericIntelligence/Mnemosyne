---
name: reported-artifact-digest-mismatch-triage
description: "Triage a reported sha256 mismatch between a live artifact body and a stored receipt digest before you conclude tampering or restore content. Use when: (1) a peer report says a live comment, document, or record body no longer matches a receipt digest prefix and calls the difference an illegal mutation, (2) you must choose between stopping as an anomaly, restoring the artifact, or continuing a sanctioned update, (3) the reported digest comes from another tool, script, or session instead of your own raw-byte read, or (4) the live length equals the receipt length although the digests differ."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - digest-mismatch
  - sha256
  - trailing-newline
  - hashing-convention
  - tamper-triage
  - receipt-verification
  - edit-evidence
  - artifact-provenance
---

# Reported Artifact Digest Mismatch Triage

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide if a reported digest mismatch on a live artifact is a hashing-convention difference or an unauthorized content change, before you overwrite or stop work. |
| **Outcome** | Successful. A reported prefix mismatch that implied an illegal mutation matched body-plus-newline exactly; the live artifact matched its receipt on raw bytes, edit metadata was clean, and no overwrite occurred. |

A digest comparison binds one exact byte sequence. A report that hashes another framing of the same
text (most often the body with a trailing newline added by a serializer, shell write, or text tool)
reports a different digest for identical content. Treat the reported value as evidence to reproduce,
not as a mutation finding.

## When to Use

- A peer report says a live comment, document, or record body no longer matches a stored receipt
  digest and classifies the difference as an unexplained or illegal change.
- You must choose between stopping as an anomaly, restoring the artifact, or continuing a sanctioned
  update.
- The reported digest comes from another tool, script, or session instead of your own read of the
  live raw bytes.
- The live body length equals the length that the receipt or staged snapshot recorded, although the
  digests differ.
- You compare a digest that a receipt computed over raw bytes with one that a helper computed over a
  file or string that adds a terminator.

## Verified Workflow

### Quick Reference

```bash
# Own read + candidate framings of one live body (provider API returns the raw body string).
python3 - <<'EOF'
import hashlib, json
body = json.load(open('live_artifact.json'))['body']
for name, text in {
    'raw': body,
    'lf': body + '\n',
    'crlf': body.replace('\n', '\r\n'),
}.items():
    print(name, len(text), hashlib.sha256(text.encode()).hexdigest())
EOF
```

```text
Edit evidence check:
  created_at == updated_at  and  event log shows no edit entry
    -> no provider-visible edit happened since creation
  updated_at > created_at  or  edit event present
    -> a real edit happened; investigate the new content
```

### Suggested Approach

1. Read the live artifact yourself through the provider API and hash the exact returned body. Do not
   start from the reported digest.
2. Compute candidate framings of the same live body: raw, with a trailing line feed, with CRLF line
   endings, and inside a JSON serialization. Compare each candidate with the reported digest. When
   one candidate matches, the reporter hashed a different byte sequence for the same content. Record
   the matching framing and the raw digest side by side.
3. Check the provider edit metadata as independent evidence. For comment-like records, `updated_at`
   equal to `created_at`, plus an event list without edit events, shows that no provider-visible edit
   occurred since creation. A real body edit advances `updated_at`. Use the metadata with the hash
   reproduction; if the live raw hash equals the receipt, the body is intact.
4. Compare with any stored body copy from the receipt or staged snapshot: byte length first, then
   tail bytes. Equal length with different digests almost always means a terminator or encoding
   difference. A length change needs the edit-evidence check.
5. Select the conclusion:
   - A reproduced framing plus clean edit metadata: the artifact is intact. Record the reconciliation
     (raw digest, matched framing, metadata result) in the report and continue the authorized work.
   - An unexplained mismatch with edit evidence: treat it as a real mutation. Stop, do not overwrite,
     preserve the evidence, and report the finding to the coordinator.
   - An unexplained mismatch with no edit evidence: do not overwrite. Report the open question.
6. Do not hand-edit or restore the artifact to correct a mismatch that raw-byte reproduction
   explains. Repair writes belong to the owning role and its protocol helper.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Accept the reported digest as proof that the live artifact had mutated off-carrier, and prepare an anomaly stop or an overwrite. | The reported sha256 equaled the digest of the live body plus one newline terminator; the receipt digest equaled the digest of the raw live body. The content never changed. | Reproduce the reported digest over raw live bytes and common framings before you accept a mutation finding. |
| Attempt 2 | Compare only digest prefixes from the receipt and the report. | Prefixes hid which byte sequence each side hashed and hid that both sides described one intact body. | Compare lengths and tail bytes, and print every candidate framing with its digest. |

## Results & Parameters

### Configuration

```python
import hashlib, json

body = json.load(open("live_artifact.json"))["body"]
framings = {
    "raw": body,
    "lf": body + "\n",
    "crlf": body.replace("\n", "\r\n"),
}
for name, text in framings.items():
    print(f"{name:5s} len={len(text)} sha256={hashlib.sha256(text.encode()).hexdigest()}")
```

### Expected Output

- The raw framing digest equals the receipt digest.
- One other framing digest equals the reported digest; the report names the framing that matched.
- Provider metadata shows `updated_at == created_at` and no edit event.
- The report carries a one-line reconciliation and no overwrite of the intact artifact.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private automation monorepo (privacy-generalized) | Planning-specialist follow-up: a peer report of a mutated canonical comment reduced to a body-plus-newline digest; publication and readback continued with no restore write | [notes.md](./reported-artifact-digest-mismatch-triage.notes.md) |

## References

- Related write-path rule, different intent: [forge-exact-byte-comment-publication.md](./forge-exact-byte-comment-publication.md) — prevent a terminator during exact-byte publication; this entry triages a reported mismatch on the read side.
- Related report-verification rule: [verify-completion-report-against-forge.md](./verify-completion-report-against-forge.md) — verify a delegated lane's artifact claims against forge readback.
- Related exchange-identity rule: [review-exchange-plan-only-requirements-rebind.md](./review-exchange-plan-only-requirements-rebind.md) — identity digests and snapshot normalization in review exchanges.
