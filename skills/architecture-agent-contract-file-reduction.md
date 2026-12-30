---
name: architecture-agent-contract-file-reduction
license: BSD-3-Clause
description: "Reduce an overgrown agent-contract file to the contract and move reference material to dedicated docs. Use when a repository's agent contract file has grown past the contract (setup, commands, catalogs, philosophy, design notes)."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: unverified
tags:
  - agents-md
  - agent-contract
  - documentation
  - single-source-of-truth
  - reduction
---

# Reduce an Overgrown Agent-Contract File to the Contract

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Reduce a repository's agent-contract file that has grown past its contract to a lean contract plus dedicated docs. |
| **Outcome** | One repository reduced its contract file substantially and moved reference material into dedicated docs (README, contributor setup, architecture reference). Links from the contract were re-checked against files that exist. |
| **Verification** | unverified — the reduction ran on one repository. The pattern is generalized but has not been validated end-to-end on other repositories yet. |
| **Category** | architecture |

An agent contract file (for example `AGENTS.md`) is the single authoritative statement of what a repository requires of every agent. When it accumulates reference material, it stops being read. Reduce it. Keep the contract. Route the reference material to the document that owns it.

## When to Use

- The agent contract file has grown past the contract: it carries environment setup, common commands, skill catalogs, design philosophy, key files, or troubleshooting instead of contract rules.
- A review finds rules duplicated between the contract file and dedicated docs (README, contributor guide, architecture reference).
- A contributor or agent misses a fact because it lives in the contract instead of the document that owns it.

Do NOT use this skill when the contract file is too thin — authoring a new contract is a different operation. Do NOT move contract rules out just because moving them is tempting; only reference material moves.

## Verified Workflow

### Quick Reference

```text
1. Inventory the contract file by section.
2. Keep the contract: goals, boundaries, authority, policies, safety, topology summary.
3. Move the reference material: setup, commands, catalogs, philosophy, key files, troubleshooting.
4. Put the moved material in the dedicated doc that owns it (README, contributor guide, architecture reference).
5. Replace the moved prose in the contract with one-line links to the dedicated docs.
6. Re-check every link from the contract against the file it targets.
7. Confirm no rule is duplicated between the contract and the dedicated docs.
```

### Suggested Approach

1. **List every section of the contract file.** Classify each section as contract substance (authority, scope, goals, boundaries, error policy, security, contribution sequence, commit/PR policy, safety checkpoints) or reference material (setup, commands, catalogs, philosophy, key files, troubleshooting).
2. **Keep the contract concise.** Keep each genuine rule exactly once. Do not delete a contract rule to make the file smaller.
3. **Route each moved section to the doc that owns it.** README owns installation and common commands. The contributor guide owns development setup and contribution flow. The architecture reference owns the topology and design rationale. Keep each reference in exactly one document.
4. **Link, don't repeat.** Replace each moved section with one line that names the dedicated doc. State at the top of the contract that the contract is the sole authority and that reference material lives in the dedicated docs.
5. **Verify.** Confirm the linked files exist on disk. Confirm no moved rule reappears elsewhere. Confirm the contract still declares its authority. Do not make a file shorter by silently dropping a rule; record the move.
6. **Make the change atomically.** The contract edit, the dedicated-doc edit, and any link retargeting move together in one commit. A split state (reference gone, contract silent, link broken) is worse than a fat file.

## Failed Attempts

The source evidence shows a direct successful reduction with no recorded failure events. I record no failure from that source and do not invent one.

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | ---------------- |
| N/A | The reduction was applied directly and succeeded. | No failure was recorded in the source evidence. | State the limit: one repository ran this; failures and duration are unknown. |

## Results & Parameters

### Expected Output

- A contract file that states authority, goals, boundaries, policies, and topology in its own words and links reference material instead of embedding it.
- Dedicated docs own setup, commands, contribution flow, and architecture with no duplicate rules in the contract.
- Every relative link in the contract resolves to a file that exists.
- No contract rule is lost; each moved section has exactly one owner.

### Parameters

| Content moved | Dedicated doc |
| ------------- | ------------- |
| Installation and common commands | README |
| Development setup and contribution flow | Contributor guide (e.g., CONTRIBUTING) |
| Architecture and topology | Architecture reference (e.g., docs/architecture.md) |
| Release process | Release guide |

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| One repository | Reduced a bloated agent-contract file to the contract | Reference material was moved to README, contributor guide, and architecture reference; contract links were re-checked against files that exist |

## References

- [architecture-agents-md-contract-from-codebase](architecture-agents-md-contract-from-codebase.md) — authoring a contract from repository behavior
- [architecture-claude-md-agents-md-single-source-ecosystem-migration](architecture-claude-md-agents-md-single-source-ecosystem-migration.md) — consolidating guidance documents and pointer conversion
- Template used for this entry: `templates/skill-template.md`
