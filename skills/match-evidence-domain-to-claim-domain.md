---
name: match-evidence-domain-to-claim-domain
description: "Match the evidence domain to the claim's domain before you judge a claim false. A scan, search, or check that covers only one domain (a local filesystem, one repository, one host) proves absence only in that domain; it never proves that an external-world claim (a public incident, a third-party or upstream behavior, a vendor disclosure) is false, fabricated, or social engineering. Use when you are about to tell a user a premise is wrong, fake, or made up from a negative result of a scan that did not cover the claim's own domain."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - evidence-domain
  - claim-domain
  - external-claim
  - negative-result
  - domain-mismatch
  - premise-verification
  - fabrication-accusation
  - unverified-vs-false
  - local-scan
  - web-search
---

# Match Evidence Domain to Claim Domain

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a wrong negative verdict: a scan that covers one domain must not be recorded as proof that a claim anchored in a different domain is false. |
| **Outcome** | Operational. An agent dismissed a user premise about a publicly documented external event as "fabricated" after a local-only scan. A web search in the claim's own domain confirmed the event was real, and the verdict was withdrawn. |

## When to Use

- A user or source presents a premise about the external world — a public incident, a product behavior, a third-party or upstream fact — and you are about to call it false, fake, fabricated, or social engineering.
- Your only negative evidence is a scan, search, or check whose domain is narrower than the claim: a local filesystem, one repository, one host, or one tool index.
- You are about to write "X does not exist", "that never happened", or "this is made up" from a zero-result search.
- The claim spans a boundary you have not queried: public documentation, an issue tracker, a vendor disclosure, or the web.

## Verified Workflow

### Quick Reference

```text
claim domain    = where the claim says the thing lives (public record? upstream? this host?)
evidence domain = where your scan actually looked

if evidence domain is narrower than claim domain:
    a negative result proves ONLY "not found in <evidence domain>"
    it does NOT prove "false", "does not exist", or "fabricated"
    -> gather evidence from the claim domain (web search, official docs,
       issue tracker, vendor disclosure), or report the bounded result:
       "not found in <scanned domain>; <external claim> unverified"
```

### Suggested Approach

1. Name the claim's domain before you judge it. "Did this public incident happen?" is a public-record claim. "Is this file on this machine?" is a local claim. The two need different evidence.
2. Match the evidence to the domain. A local scan answers only local questions. For an external-world claim, the authority is the external record: a web search, official documentation, the project's issue tracker, or the vendor's own disclosure.
3. Treat a non-finding as a non-finding. "Not found" supports "not found in the domain I scanned". It never supports "false", "does not exist", or "fabricated". Escalating a bounded non-finding into an unbounded denial is the failure this skill prevents.
4. When you cannot reach the claim's domain, report the bounded result and ask for a source: "I found nothing locally, and I cannot confirm or deny the external claim from here. Can you share the source?" Do not fill the gap with a denial.
5. Declare a premise false only after domain-matched evidence refutes it, and cite that evidence in the same message.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Dismissed a user premise about a publicly documented external event as "fabricated / social engineering" | Ran a local-only scan (filesystem, application bundles, package caches), found no trace, and concluded the event did not exist | The scan covered the local domain, but the claim was anchored in the public record. Local silence said nothing about the external world. A web search against the claim's own domain confirmed the event was real and documented. | A scan proves absence only in the domain it scanned. Match the evidence domain to the claim domain, verify external-world claims against external records, and never escalate a non-finding into a denial. |

## Results & Parameters

### Decision Rule

```text
verdict scope = evidence scope
  refuted (in claim domain)  -> "false", with the domain-matched evidence cited
  not found (scanned domain) -> "not found in <domain>; unverified", ask for a source
  never                      -> "fabricated" from a domain that is not the claim's domain
```

### Expected Output

- A verdict whose scope matches its evidence. "False" only from domain-matched refutation; otherwise "not found in <domain>; unverified".
- For an external-world claim, the verification step names the external authority consulted (a web-search result, an official document, or an issue-tracker record).

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Local research session (identifiers withheld) | An agent called a user premise about a publicly documented external event "fabricated" after a local-only scan found no trace. | A web search against the claim's own domain confirmed the event was real and publicly documented; the dismissal was withdrawn and corrected. |

## References

- `debugging-absence-of-evidence-verify-with-authority` — do not infer an operation's state (completed or failed) from a missing artifact; verify with the authority. THIS skill: do not infer that an external-world claim is false from a scan whose domain does not cover the claim.
- `negative-scan-coverage-attestation` — a negative scan is evidence only if it mechanically covered the intended inputs (no mis-expanded path, no unconditional success fallback). THIS skill assumes coverage was correct and addresses the epistemic domain mismatch: the scan read its domain perfectly, but that domain is not the claim's domain.
- `planning-verify-issue-premise-before-implementing` — verify a premise you are about to trust (an issue or plan assumes an artifact exists); a zero-hit grep may be temporal, overtaken by events, so date the removal. THIS skill addresses the opposite direction: do not dismiss a true external-world premise, and the mismatch is domain (local versus external), not time.