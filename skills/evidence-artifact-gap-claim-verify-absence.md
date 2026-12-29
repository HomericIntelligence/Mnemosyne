---
name: evidence-artifact-gap-claim-verify-absence
description: "Prove that an evidence artifact is absent before a plan, review, or closeout records an artifact gap. Use when a query for a CI run artifact, uploaded log, or report returns no rows, when the query suppresses stderr or ignores its exit status, when a successful listing reads only the default first page of a paginated endpoint, or when an artifact retention window or expiry boundary applies."
category: ci-cd
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags: [evidence, artifact, absence, false-gap, query-failure, retention, expiry, ci-artifact, claims, verification, pagination, complete-listing]
---

# Evidence Artifact Gap Claims Need Positive Proof of Absence

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Stop a false "artifact absent" gap claim in a plan, review, or closeout record. |
| **Outcome** | Operational. A published plan stated that two CI runs had no evidence artifact. Both artifacts existed with `expired=false` and passing test results. The reviewer refuted the claim and the plan received NO-GO. |

## When to Use

- A plan, review comment, or closeout record is about to state that a CI run, job, or report has no evidence artifact, log, or uploaded record.
- A shell loop queries artifact lists for several runs, and the wrapper discards stderr, ignores exit status, or treats empty output as absence.
- A listing call succeeds and returns rows, but you read only its default first page and the target row is not in that page.
- A retention window or expiry rule could have removed a stored artifact, and you plan to call the evidence lost or unverifiable.
- A reviewer or teammate corrects an earlier "missing artifact" statement.

Do not use this rule for a local file that the same command just created: check the command status and the filesystem directly. For an operation-completion diagnosis from a missing log line or state file, see [debugging-absence-of-evidence-verify-with-authority.md](debugging-absence-of-evidence-verify-with-authority.md).

## Verified Workflow

### Quick Reference

```text
List returned empty          -> check exit status and stderr first; empty is not absent.
List returned rows           -> read every page; the default page can omit the target row.
Claim an artifact is absent  -> look up the artifact or job by exact identity and read expired and expiry fields.
Query failed or timed out    -> report "unverified", not "absent"; do not publish a gap claim.
Absence proven               -> record the query, identity, status, expiry boundary, and query time.
Artifact content required    -> download the artifact and inspect its files before a verdict.
```

```bash
# Complete listing: follow every page and compare rows read with total_count
gh api "repos/<owner>/<repo>/actions/runs/<run-id>/artifacts?per_page=100" --paginate \
  --jq '[.artifacts[] | select(.name == "<artifact-name>")] | .[]'
```

### Suggested Approach

1. Separate the query result from the existence claim. "The list query returned no rows" is a statement about the query. "The artifact is absent" is a claim about external storage. Do not publish the second from the first.
2. Keep failure and emptiness distinct in the query. Check the exit status, keep stderr visible, and keep machine-readable stdout separate from diagnostics. A command substitution or loop that ignores exit status turns an API error or transient failure into an empty string with no record.
3. Use a positive lookup by identity. Query the artifact or job record by its exact numeric ID or name, and read the explicit status and retention fields (`expired`, `created_at`, `expires_at` or the platform equivalent). A complete listing must cover all pages and must not filter the row by a narrow pattern before the status check. A REST list endpoint returns one bounded page by default (the GitHub Actions artifacts listing returns 30 rows). A successful page with rows that omits the target is not proof of absence: read the reported total (`total_count` or the page metadata), follow every page (for example with `per_page=100` and `--paginate`, or with `Link` headers), and compare the rows read with the total before you claim absence.
4. Treat a failed, unauthorized, throttled, or timed-out query as unverified. Report unverified separately from absent. A gap claim is not a synonym for a failed query.
5. Write the absent claim only with positive proof: a direct lookup that returns not-found, an explicit `expired=true`, or a complete successful listing whose expiry boundary has passed. Include the identity queried, the status value, the expiry boundary, and the observation time.
6. Download and inspect the artifact content before you record per-case results. An artifact archive can contain a test report (for example JUnit XML) that proves the exact case results.
7. When a refuted claim is found, correct the affected text only: replace the gap statement with the verified result, cite the artifact identity and content, and keep unrelated text unchanged.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Treat an empty list as absence | A loop listed artifacts for each run, discarded stderr, and read empty output as "no artifact". A plan then published a gap claim for two runs. | The listing call failed for those two runs. Both artifacts existed, were not expired, and showed the case passed. The reviewer refuted the claim and the plan received NO-GO. | A list query whose status or stderr was discarded proves nothing. Look up the artifact by identity before a gap claim. |
| Treat a successful default page as the complete listing | Read the first default page of an artifact list for a sharded run, saw no target row, and recorded an artifact gap. | The call succeeded and returned 30 of 34 rows (`total_count=34`); the target row can sit on a later page. A non-empty partial page is indistinguishable from a complete negative result unless you compare against the total and follow the pages. | Follow every page and compare the rows read with the reported total (or look up the artifact by identity) before an absence claim. |
| Infer expiry from elapsed time | Assumed a run from some weeks earlier had lost its artifact because retention is finite. | The artifact record carried explicit creation and expiry fields with `expired=false`; the retention window had not passed. | Read the explicit expiry status; do not infer it from elapsed time. |
| Publish "cannot verify" as "absent" | Recorded a missing artifact as a verified gap in durable plan text. | The statement was false in forge records and needed a second author round to retract. | Report unverified when the query did not succeed. Absence needs positive proof. |

## Results & Parameters

### Positive-Absence Proof Checklist

Write "artifact absent" only when all items hold:

```text
- the query completed with a success status, and stderr stayed visible
- the query used the exact identity (artifact ID, job ID, or record name)
- for a listing, every page was read and the rows read equal the reported total
- the result is not-found, expired=true, or a complete multi-page listing shows the expiry passed
- the record includes created_at and expires_at (or the platform equivalent) and the query time
```

If any item is missing, write "unverified" and name the failed or incomplete step.

### Expected Output

- A gap claim cites the proof: identity, status, expiry boundary, and query time.
- A listing-based absence claim cites the page traversal and the reported total.
- A failed or incomplete query is reported as unverified with the error text, not as absence.
- Corrected evidence cites the artifact identity and the inspected content.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private repository CI exchange (identifiers withheld) | Plan-review exchange on nightly CI evidence | Two runs were first recorded as missing artifacts, then verified present with `expired=false` and passing test results after an independent re-query. See [notes.md](evidence-artifact-gap-claim-verify-absence.notes.md). |

## References

- [debugging-absence-of-evidence-verify-with-authority.md](debugging-absence-of-evidence-verify-with-authority.md) — absence of evidence is not proof of operation state.
- [verification-evidence-audit.md](verification-evidence-audit.md) — accepted evidence for completion claims.
- [acceptance-check-receipt-requires-explicit-success.md](acceptance-check-receipt-requires-explicit-success.md) — empty check output must not pass a procedure.
- [bash-script-and-jq-failure-modes.md](bash-script-and-jq-failure-modes.md) — keep API errors separate from machine-readable output.
