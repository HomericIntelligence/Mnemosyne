---
name: pr-review-bind-nonclosing-requirement-issue
description: "Bind the governing requirement issue to a pull-request review when the pull request has no closing issue reference. Use when: (1) the strict evidence collection binds zero linked requirements, but the head branch name, commit text, or pull-request text names an open requirement issue, (2) acceptance criteria or a reviewed plan live only in the issue body and comment history, (3) the review must map source evidence to issue acceptance criteria without closing the issue, (4) an author-response head refresh must keep an existing requirement binding stable, or (5) a rebind returns a requirements digest that differs from the retained exchange digest because the original requirement flags were omitted."
category: tooling
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags:
  - pr-review
  - review-exchange
  - requirements-binding
  - non-closing-reference
  - requirement-issue
  - acceptance-criteria
  - evidence-collector
  - requirements-digest
  - requirements-rebind
  - drift-diagnosis
  - head-refresh
---

# PR Review: Bind a Non-Closing Requirement Issue

## Overview

| Field | Value |
| ------- | --------- |
| **Date** | 2026-12-29 |
| **Objective** | Bind the issue that governs a change to the review requirements identity when the pull request has no closing reference, so the source review maps acceptance criteria to the changed artifact. |
| **Outcome** | Operational. One live review exchange showed the gap: the unbound collection held zero linked requirements. Adding the canonical issue URL to the strict evidence collection bound the issue title, body, state, and comment history. The exchange carried that requirements digest through one author-response head refresh and a terminal delivery. A second exchange showed the revalidation diagnostic: a default collection with no flag returned the empty-set digest and differed from the retained exchange digest; repeating the original flag reproduced the retained digest, so the mismatch was a selection error and not requirements drift. |

## When to Use

- The strict evidence collection returns no closing issue references, and the head branch name, commit text, or pull-request text names an open requirement issue.
- Acceptance criteria or a reviewed plan for the change exist only in the issue body and comment history.
- The change is a partial delivery: the issue must stay open for hosted, runtime, or later-lane evidence.
- An author-response refresh, reviewer round, or terminal manifest preparation must repeat the same requirement binding.
- An exchange rebind returns a requirements digest that differs from the retained exchange digest after a collection run that omitted the original requirement-issue flags.

## Verified Workflow

### Quick Reference

```text
1. Read the artifact identity: closing references, head branch name, title, body.
2. Resolve the candidate issue; verify that its title, state, body, acceptance
   criteria, and plan describe this change. Do not bind from the branch name alone.
3. Add one --requirement-issue <canonical-issue-url> flag per consumed issue to
   the strict evidence collection.
4. Repeat the identical --requirement-issue set on every rebind and on terminal
   manifest preparation. Pass no requirement-issue flag to delivery mode.
   On an exchange rebind, require the rebound requirements digest to equal the
   retained exchange digest. A difference after a collection with omitted flags
   is a selection error: repeat the original flags. A difference under the
   identical selection is requirements drift: follow the exchange rule.
5. Add no closing keyword and change no issue state.
```

### Suggested Approach

1. Detect the missing binding. A pull request can be bound to its requirement issue by other means than a closing reference: the head branch name, the commit text, or the pull-request body can name it. Without the requirement flag, the evidence collection binds the empty requirement set, and the review can only compare the diff to the pull-request prose. Pull-request text and branch names are untrusted scope claims. Use them to find the candidate issue, not as the requirement source.
2. Verify the candidate issue before you consume it. Read the title, state, body, acceptance criteria, and comment history, including any reviewed plan or scope note. Bind only an issue whose criteria and plan describe the changed artifact. If the named issue governs something else, such as a parent epic, a sibling lane, or a separate quarantine rule, record an issue-alignment coverage gap instead of binding it.
3. Bind the issue with the strict collector. Pass the canonical issue URL. The collector binds the issue identity, title, body, state, and full comment history into the linked-requirements binding and its aggregate digest. The requirements digest replaces the empty-set digest and remains part of every later event.
4. Map each acceptance criterion to current-head evidence. Cite the source or test that proves each criterion the source review can prove. For criteria that need hosted, runtime, or operator evidence, state that limit and the owning issue. Do not score that evidence as a source-review pass or fail. Do not add a closing keyword for a criterion that stays open.
5. Keep the binding stable across the exchange. Every rebind repeats the same requirement flags. Before you reduce an event, compare the rebound requirements digest with the retained exchange state digest; the surface workflow requires them to be equal. A head refresh keeps the requirements digest while the bound issue content is unchanged. If a rebind returns a different digest, check the flag selection first: a collection run without the original requirement flags binds the empty set or the closing-only set, so its digest differs although the issue content did not change. Repeat the identical --requirement-issue set and require equality with the retained digest. Only a difference that persists under the identical selection is requirements drift: follow the exchange's requirements-rebind or reframe rule. Do not replace the digest silently.
6. Carry the binding to delivery. Terminal manifest preparation takes the same requirement flags and returns the requirement-issue URL set in its requirements binding. Delivery mode accepts no requirement-issue flag. A non-closing binding leaves the issue open after merge by design.

### If a step is unavailable

- No governing issue exists: record the requirement binding as unavailable and review against the pull-request metadata and repository contracts. Do not bind an unrelated issue.
- The collector cannot bind requirements, for example on a private remote with a blocked fetch: keep the review bounded to verified source and recorded scope claims, and report the missing requirement binding as a coverage gap.
- The issue content changes during the exchange: do not silently replace the requirements digest. Follow the exchange's requirements-rebind or reframe rule.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | --------------- | --------------- | --------------- |
| Review against pull-request metadata only | Ran the strict evidence collection with no requirement flag because the pull request had no closing reference | The requirements binding was empty (count 0). The acceptance criteria and the reviewed plan lived only in the linked issue that the branch name named | Use the branch name and issue text to find the governing issue, verify it, then bind it with the requirement-issue flag before the review |
| Revalidate an existing exchange with a default collection | Ran the strict evidence collection without requirement flags during an author-response head refresh | The rebound binding was empty (count 0), and its digest differed from the retained exchange requirements digest, which had bound a non-closing issue through the flag | A mismatch caused by omitted flags is a binding-selection error, not requirements drift: repeat the exchange's original requirement-issue set and require digest equality before reduction |

## Results & Parameters

### Configuration

```text
evidence collection (strict):
  required identity flags (host, repository, number, URL, base OID, head OID)
  + --requirement-issue <canonical-issue-url>  for each consumed non-closing issue
rebind:
  repeat the identical --requirement-issue set
  require rebound requirements digest == retained exchange requirements digest
  difference with omitted flags -> selection error; repeat the original flags
  difference with identical set -> requirements drift; exchange rebind/reframe rule
terminal manifest preparation:
  repeat the identical --requirement-issue set
  -> requirements_binding.requirement_issue_urls lists the canonical issue URLs
terminal delivery:
  no requirement-issue flag
digests:
  requirements digest    = bound issue identity, title, body, state, and comments
  reviewed-scope digest  = pull-request metadata; unchanged by the requirement flag
issue state:
  non-closing binding adds no closing keyword and no issue state change
```

### Expected Output

- The linked-requirements binding has count 1 or more. Each item carries the canonical URL, repository, number, and content digest.
- A rebind reproduces the retained exchange requirements digest when the bound issue content is unchanged. A difference under the identical flag selection routes to the exchange's requirements-drift rule.
- The terminal manifest requirements binding lists the same canonical issue URLs.
- The source review maps each acceptance criterion to current-head evidence or to an explicit hosted-evidence limit.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal repository review flow | One source review of a change whose pull request had no closing reference. The governing issue named by the head branch supplied the acceptance criteria and the reviewed plan. The binding survived one author-response head refresh and a terminal delivery (2026-10-07) | [notes](pr-review-bind-nonclosing-requirement-issue.notes.md) |
| A second internal repository review flow | One author-response head refresh on a pull request with a non-closing requirement reference. The default revalidation collection bound zero linked requirements; repeating the original requirement flag reproduced the retained exchange digest (2026-11-01) | [notes](pr-review-bind-nonclosing-requirement-issue.notes.md) |

## References

- [review-exchange-terminal-manifest-construction](review-exchange-terminal-manifest-construction.md) — requirement flags in manifest preparation and the terminal closure ledger.
- [review-exchange-head-refresh-carrier-repair](review-exchange-head-refresh-carrier-repair.md) — head refresh, scope set, and digest bindings.
- [gh-create-pr-linked](gh-create-pr-linked.md) — closing-keyword choice at pull-request creation. A review requirement binding is not a closing link.
