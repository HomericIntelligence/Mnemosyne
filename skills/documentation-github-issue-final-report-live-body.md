---
name: documentation-github-issue-final-report-live-body
license: BSD-3-Clause
description: "Rewrite live issue, pull-request, comment, and evidence artifacts into one coherent public report without stale overwrites, provenance loss, or disclosure. Use when: (1) an issue contains incremental notes or obsolete detours, (2) an exact implementation plan has a terminal GO review and must become a reader-first handoff, (3) publication must preserve concurrent edits and source identities, (4) public artifacts may contain sensitive operator or environment details, or (5) a GO-reviewed plan is finalized after the issue closed or after the installed contract retired its carrier helper."
category: documentation
date: 2026-12-29
version: "1.3.0"
user-invocable: false
verification: verified-ci
tags: [github, issues, pull-requests, comments, final-report, implementation-plan, go-review, provenance, live-body, redaction, concurrent-edits, finalize-after-closure, cleanup-authorization, installed-contract-precedence, acceptance-heading, exact-byte-readback]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/documentation-github-issue-final-report-live-body.history"
history-cleanup-date: "2026-09-20"
---

# GitHub Issue Final Report Live Body

## Overview

| Field | Value |
| --- | --- |
| **Objective** | Convert incremental public artifacts into a coherent final report or implementation handoff while preserving live edits, exact source provenance, and public-artifact hygiene. |
| **Outcome** | Successful. The workflow binds the live sources, composes from their accepted decisions, revalidates immediately before one authorized write, and verifies the published artifact. |
| **Verification** | The general live-body workflow is CI-verified. The reviewed-plan extension was verified through an exact plan-plus-GO read, one guarded issue-body rewrite, and live readback. A later post-review-closure finalization verified the installed-contract path and exact-byte readback. |

## When to Use

- An issue body reads like a chronological investigation rather than a final report.
- A canonical implementation plan and its terminal GO review must become the issue's readable implementation handoff.
- A rewrite must preserve user edits made after an earlier draft was prepared.
- The public artifact must retain decisions and evidence while removing stale, sensitive, or operator-local details.
- Durable evidence is spread across a body, comments, review comments, or automation mirrors.
- A terminal GO review exists, the issue closed through another merged change before finalization, and the handoff still needs the body rewrite.
- Finalization resumes after an installed tool or skill upgrade removed the carrier helper or finalization marker that the earlier steps used.
- The issue body lists acceptance items under a heading that a snapshot or extraction helper does not recognize, so the extracted list is empty.
- Finalization must decide whether the actor-owned plan and review comments stay or are deleted.

Do not use this workflow to turn a NO-GO review into an implementation handoff, to invent missing
requirements, or to hide unresolved findings. Material requirement changes start a new planning and
review epoch.

## Verified Workflow

### Quick Reference

```text
1. Fetch the live destination and every authoritative source artifact.
2. Bind source identities, normalized content digests, actors, and update timestamps.
3. Require one canonical plan and one terminal GO review bound to that exact plan.
4. Compose a complete reader-first artifact from requirements and accepted plan decisions.
5. Re-fetch and compare all bindings immediately before publication.
6. Publish once through the authorized mutation boundary.
7. Read back the live artifact and verify presence, absence, provenance, and privacy.
```

### 1. Bind the authoritative source set

For an ordinary final report, bind the current live body and every comment or evidence mirror that
contains a conclusion still needed in the result. For a reviewed-plan handoff, bind all three inputs:

| Input | Required identity |
| --- | --- |
| Requirements | Issue identity, normalized pre-publication body digest, and update timestamp |
| Canonical plan | Unique marker or role, comment identity, author ownership, update timestamp, and normalized content digest |
| Terminal review | Unique marker or role, comment identity, reviewer ownership, update timestamp, terminal status, and the requirements and plan digests it reviewed |

Titles, URLs, comment order, and labels are discovery aids, not identity. Fail closed when a source
is missing, duplicated, foreign-owned, stale, or internally inconsistent.

The review must bind the exact canonical plan digest and the same requirements digest. A GO review is
evidence that the plan is acceptable; it is not permission to add suggestions or new scope that the
plan did not accept.

### 2. Seal the planning epoch before changing the body

Treat the pre-publication requirements, canonical plan, and terminal review as immutable inputs to
one finalization attempt. The final issue body is output from that sealed source set.

This distinction prevents a digest loop: replacing the issue body necessarily changes a digest that
was computed from the old requirements body. Preserve the old requirements digest as provenance for
the completed epoch. Do not claim that it describes the new body, and never define an artifact digest
over bytes that include the digest value itself. If the published body also needs an identity, compute
it after publication or define normalization that excludes its own identity field.

### 3. Compose the reader-first artifact

Preserve the original reason and the accepted plan; remove iteration chatter and duplicated review
prose. For an implementation handoff, prefer this order:

```text
## Why
## System shape                 # only when relationships warrant a diagram
## Architecture breakdown      # decisions, ownership, boundaries, invariants
## Review status               # compact status plus source provenance
## Implementation plan         # behavior-first sequence
## Cutover and rollback
## Acceptance criteria
## Validation
## Dependencies and residuals
```

Use the requirements for the problem and constraints, the plan for the solution, and the review only
for disposition and accepted corrections. Do not replace the plan with a summary, a review recap, a
revision diff, or a list of findings. Do not silently drop non-goals, failure boundaries, tests,
rollback behavior, dependencies, or unresolved operational parameters.

For investigation reports, use the smallest structure that preserves the final finding, environment,
evidence, reproduction, controls, expected behavior, acceptance criteria, and validation. Convert
chronology into final-state language such as `observed`, `not observed`, `verified`, or
`inconclusive`.

### 4. Apply public-artifact hygiene

Before publication, scan the draft and all durable public surfaces. Generalize or remove:

- personal, account, customer, organization, or non-public project identifiers;
- internal hostnames, URLs, repository names, environment names, and infrastructure details;
- absolute paths, local cache or scratch locations, operator names, and allocation identifiers;
- secrets, tokens, proprietary payloads, raw logs, or unneeded operational metrics; and
- obsolete detours or raw reasoning that do not change the final conclusion.

Keep only the request or response shape, relevant controls, conclusions, and safely shareable
evidence needed to execute or verify the result.

### 5. Revalidate immediately before the write

Re-fetch the destination plus every bound source. Compare identities, ownership, timestamps,
normalized digests, plan-review binding, and terminal status. Abort instead of merging implicitly if:

- the destination or any source changed;
- another canonical plan or terminal review appeared;
- the review no longer binds the exact plan and requirements;
- the review is not GO or contains unresolved required findings; or
- the authenticated actor lacks explicit authority to replace the destination body.

If the destination changed only because of a known user edit, restart from the new live source and
merge deliberately. Never publish from an older local draft.

### 6. Publish once and verify the live result

Use one body mutation. Then fetch the live artifact rather than trusting the local file or command
exit code. Verify:

- every required section and accepted decision exists;
- source links or stable identities point to the exact plan and review;
- no new scope, unresolved finding, or stale iteration language was introduced;
- forbidden sensitive details are absent across the body and durable comments; and
- the live body is byte-equivalent to the approved candidate after provider normalization, or its
  normalized digest matches the expected candidate digest.

If readback differs, stop and preserve evidence. Do not retry with another blind overwrite.

### 7. Finalize after closure or a contract change

The sealed planning epoch stays valid when the issue closes after the terminal GO review or when the
installed finalization contract changes. The issue state is not a sealed planning input.

- Verify the plan and review identities, ownership, and digests again. A post-review closure does
  not void the epoch. Finalization must not change state, labels, assignment, or milestone.
- Record an observed post-review closure in the handoff as status: the closing pull request or
  merge identity and date. Do not reopen the issue. Do not treat closure facts as new requirements.
- Preserve the original requirements from the live issue body. A snapshot or extraction helper can
  return an empty acceptance list when the body uses a heading outside its preferred set. Read the
  live body and map its own acceptance items explicitly before you compose.
- Follow the installed contract that runs now. When a newer installed skill dropped the carrier
  helper or finalization marker, prepare the reader-first candidate without a marker, make one
  exact-byte body replacement, and compare the live body bytes with the candidate digest. Do not
  retry a removed helper path. Do not import a retired helper from an older checkout to preserve a
  superseded mechanism. A stored protocol artifact can name the next action (for example,
  finalize); it does not authorize a removed tool.
- Apply the comment-cleanup boundary. Keep the actor-owned plan and review comments unless cleanup
  is authorized. A continuation or finalization request is not a cleanup request. After the
  readback matches, report the retained comment identities and the exact removal commands. Do not
  infer deletion authority from a retired allowlist or from the new body's provenance.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Publish an old local draft | Reused a body prepared before later live edits | It can overwrite user changes or resurrect stale language | Re-read and rebind the live destination immediately before mutation |
| Replace the plan with a summary or review recap | Posted conclusions, findings, or a revision delta as the final artifact | Implementers lose exact steps, tests, rollback, and accepted constraints | The final handoff is the complete accepted plan in reader-first order |
| Hash the mutable destination as both input and output identity | Treated the pre-review requirements digest as if it also identified the rewritten body | Publication changes the bytes and invalidates its own provenance | Seal the source epoch and keep input identity distinct from published-output identity |
| Treat GO as fresh mutation authority | Used review success without rebinding sources and actor authority | GO proves plan quality, not that live artifacts stayed unchanged or that a write is authorized | Revalidate exact artifacts and mutation authority immediately before the write |
| Clean only the latest body | Left sensitive or stale material in older comments and evidence mirrors | The durable public timeline still exposed or contradicted the final report | Scan every durable public surface and verify absence after publication |
| Skip the handoff because the issue already closed after the GO review | Left the issue body unstructured with the plan and review only in comments | Closure is not a sealed planning input, and finalization does not reopen the issue | Run the one body rewrite and record the observed closure status in the handoff |
| Retry the removed carrier helper path from the earlier turn | The helper path did not exist in the updated installed corpus | The newer installed contract had no carrier helper or finalization marker | Follow the installed contract; do not resurrect a retired helper from an older checkout |
| Delete the plan and review comments as part of finalization without a cleanup request | Removed the intermediate review record although the request asked only to complete the pending transition | Cleanup is a separate authorization, and an unstated deletion loses the review record | Keep actor-owned comments unless cleanup is authorized; report identities and exact removal commands |
| Read acceptance items only from the extraction helper output | Extracted an empty acceptance list because the heading missed the helper's preferred set | The body still contained the acceptance bullets, so the draft risked dropping requirements | Read the live body and map its acceptance items explicitly |

## Results & Parameters

### Minimal identity record

```yaml
requirements:
  artifact_id: "<stable-issue-id>"
  content_digest: "<normalized-pre-publication-digest>"
  updated_at: "<timestamp>"
plan:
  artifact_id: "<stable-comment-id>"
  actor_id: "<stable-actor-id>"
  content_digest: "<normalized-plan-digest>"
  updated_at: "<timestamp>"
review:
  artifact_id: "<stable-comment-id>"
  actor_id: "<stable-reviewer-id>"
  status: "GO"
  requirements_digest: "<normalized-pre-publication-digest>"
  plan_digest: "<normalized-plan-digest>"
  updated_at: "<timestamp>"
candidate:
  content_digest: "<normalized-final-body-digest>"
```

### Decision table

| Condition | Result |
| --- | --- |
| One owned canonical plan, exact terminal GO binding, no drift | Compose, revalidate, publish once, and read back |
| Destination or source timestamp/digest changed | Abort and restart from live sources |
| Multiple or foreign canonical artifacts | Abort; resolve authority explicitly |
| NO-GO or unresolved required finding | Do not finalize; return to planning |
| Material requirements change after GO | Start a new planning/review epoch |
| Candidate cannot be generalized safely for public use | Do not publish |
| Issue closed after the terminal GO review | Finalize once; record observed closure status; do not change state or reopen |
| Installed contract retired the carrier helper or marker | Use the installed contract; one exact-byte body rewrite; compare readback bytes |
| No cleanup authorization | Keep actor-owned plan and review comments; report identities and removal commands |
| Snapshot extraction returns zero acceptance items | Read the live body and map its acceptance items explicitly |

### Verification checklist

```text
[ ] Live destination and all authoritative sources were fetched.
[ ] Stable IDs, actors, timestamps, and normalized digests were recorded.
[ ] The terminal GO review binds the exact requirements and canonical plan.
[ ] The candidate begins with the reason and retains the complete accepted plan.
[ ] Diagram, architecture, implementation, tests, rollback, and acceptance are present when applicable.
[ ] Review prose did not introduce unaccepted scope.
[ ] Sensitive identifiers and obsolete detours are absent from every durable surface.
[ ] Every binding was rechecked immediately before the single write.
[ ] The live readback matches the approved candidate after normalization.
[ ] An observed post-review closure is recorded as status without a state or label change.
[ ] Actor-owned plan and review comments stay unless cleanup is authorized.
```

## Verified On

| Surface | Context | Evidence |
| --- | --- | --- |
| Public issue tracker | Final report rewrite after an operational investigation | Live read, guarded single update, public-hygiene scan, and live readback |
| Public issue tracker | Reader-first handoff from an exact canonical plan and terminal GO review | Exact source binding, one body rewrite, preserved provenance, and live readback |
| Public review artifacts | Body, comments, review comments, and evidence mirrors | CI-backed checks for required content and absence of local operator details |
| Public issue tracker | Finalization of an exact plan plus terminal GO review after the issue closed through another merged change and the installed contract retired its carrier helper | Bound plan and review identities, preserved body acceptance items, one guarded body rewrite, exact readback match; plan and review comments retained because cleanup was not authorized; details in [notes](documentation-github-issue-final-report-live-body.notes.md) |
