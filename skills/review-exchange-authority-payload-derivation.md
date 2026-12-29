---
name: review-exchange-authority-payload-derivation
description: "Derive the exact human authority payload for a review exchange from live records and pre-validate candidate reframe records before a person publishes one, with zero forge writes. Use when: (1) a derivation-only task must prove the current exchange state digest and classify the next lawful transition, (2) a candidate reframe authority record must be checked against the reducer and the action-context authority check, (3) candidate requirement selections must be enumerated with their live digests, (4) a closed issue is proposed as a requirement binding, or (5) a carrier's visible-content digest does not reproduce under trailing-newline stripping."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - pr-review
  - review-exchange
  - authority-record
  - reframe
  - derivation
  - payload
  - dry-run
  - requirements-digest
  - visible-content-digest
  - exact-readback
  - gating
  - action-context
---

# Review Exchange Authority Payload Derivation

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Produce exact, pre-validated review-exchange authority payloads and gating facts from live records, with zero forge writes. |
| **Outcome** | Operational rule from one derivation-only pass on an open pull-request exchange: the state digest reproduced byte-exact from the genesis replay, the gating was proven with dry-run reducer probes and verbatim rejections, three candidate reframe records each reduced and passed the action-context check, and candidate selections with a closed issue were rejected by the strict collector. |

A review exchange that needs a human authority event accepts one exact canonical record. A
rejected record can fork the state graph or block delivery permanently, and a derivation-only
task must not write to the forge. Prove the candidate record against the reducer and the
action-context check before a person publishes it.

## When to Use

- A derivation-only task must extract and verify a carrier chain, reduce it, and report the
  current logical state without a forge write.
- You must tell a person the exact reframe authority record to publish, or check a candidate
  record before publication.
- You must decide whether an ordinary author response is lawful or a human authority event is
  required.
- Candidate requirement selections must be enumerated and compared with the retained digest.
- You recompute a carrier's visible-content digest for verification and it does not match.

## Verified Workflow

### Quick Reference

```text
Body bytes:      raw forge JSON response -> body field -> write verbatim (no formatter, no newline translation)
State proof:     verify envelope; reduce(previous=null, genesis event) == published state digest; replay == replayed
Visible content: document[:marker][:-2]  (drop exactly the "\n\n" separator; visible content can end in a line feed)
Gating:          phase awaiting_author + next_action author_response -> ordinary author response is lawful default
Decision gate:   fires only in phase decision_required; refresh hatch needs recorded stop_reason replacement_blocker
Candidate sets:  strict collector once per selection; closed issue -> "GitHub returned incomplete linked issue requirements."
Reframe record:  action reframe | prior null | decisions [] | supersedes = current state digest |
                 requirements = candidate live digest (different from retained) | fresh exchange id | exact target
Pre-validate:    dry-run reduce exit 0; then verify_authority_record_for_state(record body, receipt, resulting envelope) pass
```

### Suggested Approach

1. **Extract from exact body bytes.** Parse the raw forge JSON response and take the review body
   field verbatim. Do not pipe the body through a CLI JSON field formatter: the formatter appends
   one trailing line feed, and a valid carrier already ends with the closing fence plus one line
   feed. The added byte makes the strict parser reject the document with `The review-exchange JSON
   fence is malformed or not final`. The stored carrier is valid; re-read the raw response and do
   not edit or repair the published body. Run the helper's verify command on the envelope.
2. **Prove the chain and state digest before binding anything.** Replay the genesis event with
   previous null; the reduced envelope digest must equal the published state digest. Replay the
   state's own latest accepted event against the state; an idempotent replay reports `replayed`
   with the same digest. Recompute the visible-content digest: the renderer emits the visible
   content, then `"\n\n"` when the visible content is non-empty, then the marker line. Recover the
   visible content as the bytes before the marker with exactly those two separator line feeds
   removed. Do not strip every trailing line feed: the visible content can end with its own line
   feed, and a full strip then removes a content byte and yields a mismatching digest. Verify the
   recomputation against the published carrier's bound value before you use it for a candidate.
3. **Classify the gating with dry-run reducer probes.** Read `phase` and `next_action` from the
   derived state.
   - `awaiting_author` with `next_action=author_response`: an ordinary author response is the
     lawful default (the round stays and the phase becomes `awaiting_reviewer`). Do not produce a
     human authority event when the ordinary route is open.
   - The decision-required gate fires only while `phase` is `decision_required`. The pre-round-5
     author-refresh hatch requires `phase=decision_required` and the latest accepted reviewer
     assessment to record the literal `stop_reason=replacement_blocker`. A recorded `null` or a
     reducer-derived reason does not qualify, and a state outside `decision_required` never
     enters that gate.
   - `select_closure` can reduce before `decision_required` and returns the exchange to
     `awaiting_author`. At the surface workflow, a human decision needs the retained artifact
     revision to equal the current head and the retained artifact digest to equal the live
     reviewed-scope digest. Both equal makes it lawful; a stale value stops before reduction.
   - Record verbatim rejections as the proof. Observed diagnostics include `The exchange is not
     awaiting a reviewer assessment.`, `A reframe must bind a new requirements identity.`, and
     `Risk acceptance must answer an author risk request.`
4. **Enumerate candidate requirement selections from the live collector.** Run the strict evidence
   collector once per candidate selection with the expected base and head OIDs: no requirement
   flag for the empty set, and one requirement-issue flag for each candidate issue. Compare each
   live requirements digest with the state's retained digest. A selection whose digest equals the
   retained digest cannot support a reframe; the reducer rejects it with `A reframe must bind a
   new requirements identity.` A closed issue cannot be a live requirement binding: every
   selection that contains it fails with `GitHub returned incomplete linked issue requirements.`
   Exclude it and report the rejection; list only open issues. Recompute every digest live and
   compare the newest timestamp of every record stream (reviews, issue comments, inline comments,
   timeline and labels, check runs, refs) with a stated freshness cutoff.
5. **Pre-validate each candidate reframe record.** Build the canonical version-1 record:
   `schema_id` `athena.review-exchange.authority`, `schema_version` 1, `action` `reframe`, exact
   `target`, a fresh `exchange_id` absent from the superseded identifiers, `requirements_sha256`
   equal to the candidate live digest, `prior_state_sha256` null, `supersedes_state_sha256` equal
   to the current logical state digest, and `decisions` empty. Compute the canonical body bytes
   and their SHA-256. Build the reframe event with `prior_state_sha256` and
   `supersedes_state_sha256` equal to the current state digest, round 1, the same surface and
   target, the candidate requirements digest, the live artifact binding (head revision, live
   reviewed-scope digest, a placeholder visible-content digest for the probe), the live
   changed-path scope set, empty responses, null stop reason, `superseded_exchange_ids` equal to
   the exact ordered ancestry plus the prior exchange identifier, and a receipt whose reference is
   a clear placeholder and whose `sha256` is the canonical body digest. Dry-run the reduce request
   and require an accepted result. Then call the helper module's action-context check
   `verify_authority_record_for_state(record_body, receipt, resulting_envelope)` (import the
   script as a Python module; it is not a CLI subcommand) and require a pass. The check compares
   the record context with the resulting state, so a record that carries the retained requirements
   digest fails with `The authority record does not match its action context.` Save the canonical
   record body and report which candidates pass. The real receipt reference is the published
   record identity used later; a placeholder receipt cannot authorize a forge write.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Pipe the review body through a CLI JSON field extractor before extraction | Used the forge CLI `--jq .body` output as the carrier document | The formatter appended one line feed to a valid body that already ended with the closing fence and its final line feed; extraction exited 1 with `The review-exchange JSON fence is malformed or not final` | Read the raw JSON response and take the body field verbatim; do not repair a valid stored carrier |
| Strip all trailing line feeds to recompute the visible-content digest | Hashed the text before the marker after removing every trailing line-feed byte | The visible content ended with its own line feed, so the strip removed a content byte and the digest mismatched the bound value; removing exactly the two-line-feed separator matched | Remove exactly the separator; verify the recipe against a published carrier |
| Propose the retained requirement set for a reframe | Candidate selection whose live digest equaled the retained digest | Reducer exit 1 with `A reframe must bind a new requirements identity.` | A reframe needs a live requirements delta; report the unchanged identity |
| Include a closed issue in a candidate requirement selection | Ran the collector with that issue as a requirement binding | Collector exit 1 with `GitHub returned incomplete linked issue requirements.`; every selection containing the closed issue failed | Bind only open issues; report the rejection |
| Probe a human risk acceptance with no author request | Dry-ran a human decision with `accept_risk` | Reducer exit 1 with `Risk acceptance must answer an author risk request.` | Risk acceptance answers an author `risk_acceptance` answer; it is not available before one exists |

## Results & Parameters

### Configuration

```text
body extraction     -> raw JSON response; take the body field; write verbatim (no formatter, no newline translation)
visible content     -> bytes before the marker; drop exactly the final "\n\n" separator when non-empty
state proof         -> verify; reduce(previous=null, genesis) == published state digest
record fields       -> schema_id athena.review-exchange.authority; schema_version 1; action reframe; target;
                       exchange_id fresh; requirements_sha256 candidate live; prior_state_sha256 null;
                       supersedes_state_sha256 current state digest; decisions []
receipt for probe   -> {reference: placeholder, sha256: sha256(canonical record body)}
pre-validation      -> dry-run reduce exit 0; verify_authority_record_for_state(record_body, receipt, envelope) pass
```

### Expected Output

- The derived logical state digest, phase, next action, findings, and artifact binding.
- Verbatim reducer rejections and accepted probe results for the gating classification.
- For each candidate requirement selection: its live digest, whether it differs from the retained
  digest, and whether the collector accepted the selection.
- For each passing candidate: the canonical authority record body, its SHA-256, and the
  action-context check result.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Pull-request review-exchange campaign drill (privacy-generalized) | Derivation-only pass on an open pull-request exchange: state digest reproduced byte-exact from the genesis replay, gating proven with dry-run probes, three candidate reframe records pre-validated against the reducer and the action-context check, a closed-issue selection rejected by the collector, and zero forge writes | See [notes](review-exchange-authority-payload-derivation.notes.md). |

## References

- [Review exchange head refresh and carrier repair](review-exchange-head-refresh-carrier-repair.md) — field recovery branches for moved heads, decision-required exchanges, and carrier repair.
- [Resolve an authority receipt to one forge record](github-authority-receipt-resolution.md) — where the published record must live and how the receipt reference resolves.
- [Forge exact-byte comment publication](forge-exact-byte-comment-publication.md) — exact-byte write and readback discipline.
