# Notes: reported-artifact-digest-mismatch-triage

Source: one planning-specialist follow-up on a published issue-plan artifact. Identifiers are
generalized; no repository, issue, account, or internal digest values are recorded.

## Evidence sequence

1. A peer report said the single canonical plan comment had a current raw sha256 prefix that did
   not match the stored publication receipt prefix, and concluded that the content had changed at
   some point. The hand-off treated that state as a possible illegal mutation or tamper pending
   inspection, with a do-not-overwrite rule.
2. The live provider read returned one comment whose raw body sha256 equaled the stored receipt
   digest exactly, and whose `updated_at` equaled `created_at` (no edit since creation). The issue
   event feed held only an older label event and no edit event.
3. Framing comparison: `sha256(body + "\n")` equaled the reported digest exactly; `sha256(body)`
   equaled the receipt digest; CRLF and full-JSON variants matched neither. Raw length was one byte
   less than the framed length.
4. Staged readback artifacts from an earlier session matched the live raw body byte for byte.
   No artifact mutation had occurred; the mismatch was a hashing-convention artifact of the
   reporting step.
5. Outcome: the sanctioned pre-review revision path ran normally (requirements append, prepare,
   publish, verify) under the intact single comment; no restore or overwrite write was made. Final
   readback showed one comment, unchanged labels, and the exact verified body digest.

## Privacy and generalization

- Digest values, comment identifiers, issue numbers, repository names, and account names are
  omitted.
- The rule depends only on byte framing and provider metadata fields.

## Retrieval hints

reported digest mismatch, sha256 prefix, trailing newline, newline terminator, hashing convention,
tampered comment, illegal mutation triage, updated_at created_at, edit evidence, receipt
verification, exact byte.
