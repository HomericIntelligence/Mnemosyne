---
name: plan-evidence-claims-verified-at-base
license: BSD-3-Clause
description: "Verify a plan's own code-evidence claims at the pinned base in the production composition before publication or a review response. Use when a plan, a reproduction table, or a review answer cites a closed site enumeration, a reused existing constant or set, a live probe, a quoted message, or a test oracle's injected value."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - planning
  - plan-review
  - review-exchange
  - evidence-discipline
  - site-enumeration
  - enumerate-all-sites
  - premise-token
  - constant-reuse
  - strict-subset
  - live-probe
  - production-composition
  - reproduction-evidence
  - verbatim-evidence
  - test-oracle
---

# Plan Evidence Claims Verified at the Base

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Make every code-evidence claim in a plan, or in an author review-exchange answer, a fact that a reviewer can re-derive from the pinned base in the same composition as the production code path. |
| **Outcome** | Operational. Derived from a plan-review exchange in which a round-1 NO-GO refuted five evidence claims of a security-contract flip plan; the round-2 repairs closed them and the exchange reached GO. |
| **Verification** | verified-local — the round-1 findings and the round-2 repairs were verified against the pinned base with source reads and live probes on the affected filesystem; the advice has not yet been applied to a later exchange. |

## When to Use

- You are about to publish or update a plan whose evidence block claims:
  - a closed population: "the sites to change are these N"; "no other call site exists";
  - reuse of an existing constant or set: "the mapping reuses the existing errno set";
  - live reproduction: "verified live on this host, the behavior is unchanged";
  - a quoted error message or display string, or a reproduction table;
  - what a behavior-oracle test injects.
- A review finding says that an enumeration is incomplete, a mapped call family still fails, a reused set contradicts the plan's own rule, a live claim is refuted by a re-run, or quoted text is not verbatim.
- You are writing an author response to a required finding in a review exchange, and the response must name the evidence that closes the closure condition.

## Verified Workflow

### Quick Reference

```text
Before publication, for each evidence claim:
  1. Closed sweep: grep every spelling of the API family across every tree in scope
     (direct calls, wrapped descriptor objects, list AND get variants); classify each
     hit as in-scope or as a ratified exclusion with its evidence.
  2. Per-site sweep: inside each in-scope function, map every call of that API family
     (both the list probe and the fixed-pair read loop), not only the first call.
  3. Constant reuse: open the named constant at the pinned base and enumerate its
     literal members. Strict subset => define one new named constant for the subset
     and leave the broad constant unchanged for the branch it already selects.
  4. Live probe: reproduce the production composition (affected filesystem/object,
     real call-site arguments). A probe on another composition proves nothing about
     the affected one. When the fix flips behavior, record the delta and an
     acceptance node.
  5. Verbatim evidence: quote production display strings; label rows that emulate a
     probe statement; state each oracle's exact injected value.
```

### Suggested Approach

1. **Close the site enumeration over every spelling of the premise token.** A site
   table is complete only when its sweep matches the token as declared in the table
   heading. If code also reaches the API through a wrapper object, an attribute call,
   or a sibling verb (a get call beside the list call), each spelling needs its own
   grep across all in-scope trees, not only the files the issue cites or the first
   module family you sampled. Give every hit a disposition: in scope with the
   behavior that fails and its consumer path; or excluded with the live evidence that
   shows it cannot gate the requirement on the affected system.

2. **Map every call of the family inside an in-scope site.** When a fix maps a
   failure mode of an API family (for example, "the capability-absent errno means
   the attribute cannot exist"), apply it to every call of that family in the
   changed function. A probe that maps the list call but leaves a fixed-pair read
   loop re-raising the same errno keeps the site broken, and the plan's stated
   purpose for the site is not achieved. Name the acceptance node so its injection
   covers every call.

3. **Enumerate a reused constant's literal members at the pinned base.** "Reuses the
   existing set X" is a claim to prove by opening X. When X holds a superset of the
   rule and includes values that the plan itself promises to keep fail-closed, the
   reuse contradicts the plan. Define one new exact constant for the subset and
   leave X byte-identical for the branch it already selects. State the fate of the
   remaining members.

4. **Run every live probe in the production composition.** An idiom probe that
   reproduces a code statement on another context (a probe parent on a different
   filesystem or mount; a harness-invented helper argument such as a display label)
   proves the behavior of the wrong object. Re-run it against the affected
   filesystem or object with real call-site arguments. When the correct probe shows
   that the fix flips the check (fail to accept) on the affected composition, record
   that delta by design, keep the guards that still hold, and name an acceptance
   node for the path. Remove the wrong "behavior is unchanged" claim.

5. **Quote evidence verbatim and label what is emulated.** A reproduction row that
   calls the real function states the production display strings. A harness-invented
   display argument is not evidence. Mark a row that emulates only the probe
   statement instead of calling the real function. Describe a test oracle by its
   actual injected object: a bare error with no errno is not an errno-bearing error.
   List the fail-closed oracles that the change flips to a retained fail-closed
   value, and the generic oracles whose injected failure stays unchanged.

6. **Answer review findings with base-verified evidence, in the required set.** In a
   review-exchange round, answer each required finding with a `fix` response that
   names the corrected artifact text and the base verification (source lines, live
   probe output). A nonblocking suggestion needs no response; repair its substance
   in the visible artifact when cheap. Press the same repairs into the visible plan
   text, not only into the response prose, because the reviewer re-reviews the
   artifact.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | --------------- |
| Enumerated sites from the issue citations plus one API spelling | Listed the issue-cited probes and a few sibling modules; omitted a probe reached through a wrapped descriptor object and a get call in a repair script | A reviewer grep for all spellings found omitted probe sites in an in-scope module; one omitted site was a fail-closed gate that hard-fails every entry on the affected filesystem | Close the sweep over every spelling of the API family across every tree in scope, and ratify exclusions with live evidence |
| Applied the capability mapping to the probe's list call only | Mapped the list call to an empty name list and left the fixed-pair read loop | The read loop still raised the capability errno, so the repair script still failed on the affected filesystem and the plan's stated purpose was not achieved | Map every call of the API family inside each in-scope function; the acceptance node injects the condition for every call |
| Claimed the mapping "reuses the exact errno set" of an existing constant | Did not open the constant; stated that it matched the two-member rule | The constant held four members, including two that the plan promised to keep fail-closed, so the plan contradicted itself | Open the constant at the pinned base and enumerate its literal members; a strict subset gets a new named constant |
| Claimed "verified live: unchanged on this host" from an idiom probe | The idiom probe parent sat on a different, attribute-capable filesystem than the affected one | On the affected filesystem the probe raises the capability errno, so the check flips fail to accept by design; a reviewer re-ran the production composition and refuted the claim | Reproduce the production composition; record the corrected delta and an acceptance node |
| Quoted reproduction messages from harness arguments | The harness passed invented display labels and emulated two probe statements | The quoted text does not exist at the base; the reviewer showed that production display strings differ and that one oracle test injects a bare error without an errno | Quote production strings verbatim; label emulated rows; describe each oracle's exact injected value |

## Results & Parameters

- Site sweep: record the `git grep -n` command per spelling at the pinned base and the
  hit count. Each hit gets a disposition: in scope with its failure, or excluded with
  the live evidence that it cannot gate the requirement.
- Constant check: list the opened constant's literal members next to the plan's
  rule. Equal set: reuse is valid. Strict subset: new named constant, old constant
  unchanged for its branch.
- Probe check: record the composition (affected filesystem or mount, object path or
  descriptor, real arguments), the observed errno or output, and the behavior delta
  on the affected composition.
- Oracle update list: for each behavior oracle that the change flips, record the old
  injection, the new injection (a retained fail-closed value), and the new
  acceptance node. Keep generic oracles that inject an arbitrary failure.
- Review-exchange answer: one `fix` response per required finding with evidence that
  names the corrected plan text plus the base verification. Keep nonblocking
  suggestions out of the response list and repair their substance in the artifact.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| `<private service repository>` | Two-round plan-review exchange for a fresh-installation failure on a filesystem without extended-attribute support | [notes.md](./plan-evidence-claims-verified-at-base.notes.md) — the round-1 review raised four required findings and one nonblocking suggestion across enumeration, per-site mapping, constant reuse, probe composition, and verbatim evidence; the round-2 author responses repaired them with base reads and live probes; the exchange reached GO in round 2. |

## References

- `verify-issue-premise-against-code-before-planning` — verify an issue's claims against code and enumerate matching sites before scoping.
- `plan-review-strict-rubric-iteration` — prove cited locators before a review verdict.
- `planning-verify-issue-premise-before-implementing` — review the plan's own count, range, and "only" claims before a verdict.
- `planning-self-identified-defects-must-be-fixed-not-noted` — correct a self-identified defect in the actionable text instead of adding a caveat.
