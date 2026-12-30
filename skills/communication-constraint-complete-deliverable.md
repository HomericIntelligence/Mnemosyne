---
name: communication-constraint-complete-deliverable
description: "Apply each explicit include, exclude, and identity constraint to the full deliverable, including adjacent terms and stale role wording. Use when: (1) a collaborator forbids a term or technology from a job posting or report, (2) a document changes employment type, seniority, or audience, or (3) a request asks for source analysis but says not to use the sources in the deliverable."
category: documentation
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - communication
  - deliverable
  - constraints
  - exclusion
  - rewrite
  - documentation
  - request-interpretation
---

# Apply Explicit Constraints to the Complete Deliverable

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Make a written deliverable obey every explicit inclusion, exclusion, and identity constraint in the request, including constraints that the first draft can miss. |
| **Outcome** | Operational. A complete revised deliverable with no forbidden terms, no source leakage, and consistent role identity. |
| **Verification** | unverified. The rule comes from one document-revision session and has no merged delivery yet. |

## When to Use

- A collaborator revises a job posting, announcement, report, or statement with include and exclude constraints.
- A collaborator says to focus on one technology and to not specify another term at all.
- A collaborator changes employment type, seniority, audience, or role title after a draft exists.
- A request asks for an analysis of internal sources but says not to use those sources in the deliverable.
- A public-facing artifact must stay free of internal project names, paths, or measurements.

## Verified Workflow

### Quick Reference

> Treat each constraint as a check over the final deliverable. Remove the named term and the adjacent terms that imply it. Apply a role change to every section. Keep source analysis outside the deliverable unless the collaborator asks to include it. Then scan the deliverable for each excluded term and stale identity word.

### Suggested Approach

1. **Convert each request statement to a check.** Classify the constraint as include, exclude, identity, or source boundary. For example, "do not specify this term at all" means the deliverable has zero occurrences of the term and zero names of ecosystems that imply it.
2. **Remove adjacent terms with the excluded term.** A framework, runtime, or tool name can still specify the excluded concept when the exact word is absent. Remove those names from the deliverable. When the collaborator says "do not specify it at all", keep the term out of the change summary that accompanies the deliverable too.
3. **Rewrite every section for an identity change.** A change from internship to full-time, or from one audience to another, changes the title, summary, responsibilities, qualifications, and verbs. Replace learning or candidate-development language with ownership language. Remove eligibility phrases that name the old identity, such as "currently pursuing a degree".
4. **Separate source analysis from the deliverable.** When the request asks for analysis of internal sources and says not to use them in the deliverable, put the analysis in its own labeled section. Exclude internal project names, paths, records, and measurements from the deliverable. The instruction to analyze the sources does not authorize their names in the deliverable.
5. **Keep the unaffected structure.** Preserve section order, formatting, and valid public details from the source document. Rewrite only the text that a constraint changes.
6. **Scan before delivery.** Search the final deliverable for each excluded term, its adjacent terms, internal source names, and stale role words. Correct every match. Do not claim the constraint is satisfied without that scan.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Keep the original role framing | Left the posting as an internship with learning outcomes and candidate eligibility language. | The collaborator corrected the role to full-time, not an internship. | Apply an identity change to every section and replace learning language with ownership language. |
| Keep the original technology list | Listed one high-level language among the skills and named an adjacent framework. | The collaborator said to focus on the low-level stack and not to specify the excluded language at all. | Remove adjacent terms that imply the excluded concept, not only the exact word. |
| Include the analyzed sources in the deliverable | Used internal repository names and technical details in the posting because the request asked for their analysis. | The collaborator said to write the posting without using those repositories. | Keep source analysis in a separate section and exclude source names and internals from the deliverable. |

## Results & Parameters

### Configuration

```yaml
constraint_checks:
  excluded_terms: exact names plus adjacent terms
  role_identity: every section and qualification phrase
  source_boundary: analysis separate; no internal names or details in deliverable
delivery_check:
  search_for: [excluded terms, adjacent terms, source names, stale role words]
  required_matches: 0
```

### Expected Output

- The complete revised deliverable, ready to use without a follow-up patch.
- A separate analysis section when the request also asks for source analysis.
- Zero matches for the excluded terms, adjacent terms, source names, and stale role words in the deliverable.
- A short change summary that does not repeat a term the collaborator excluded.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Document revision session | One collaborator request for a full-time role posting based on internal source analysis | The deliverable excluded the internal source names, the excluded technology and its adjacent ecosystems, and all internship wording. |

## References

- [Communication redaction: avoid internal leaks](communication-redaction-avoid-internal-leaks.md)
- [Deliver the requested artifact before the decision list](communication-deliverable-before-decision-questions.md)
