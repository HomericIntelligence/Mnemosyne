---
name: verify-user-premises-claim-by-claim
description: "Verify a user-supplied premise about an external-world event claim by claim against primary sources before you build on it. Use when a user states that a product, incident, feature, or public record has a stated property and you are about to research, analyze, or implement based on that statement. Decompose the premise into atomic claims, verify each claim in the claim's own domain, mark each claim verified, contradicted, or untraceable, and treat each new specific added in a later turn as a new unverified claim."
category: debugging
date: 2026-12-31
version: "1.0.0"
user-invocable: false
tags:
  - premise-verification
  - user-claims
  - external-world
  - claim-decomposition
  - primary-source
  - claim-drift
  - untraceable-identifier
  - verify-before-building
---

# Verify User Premises Claim by Claim Before Building on Them

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-31 |
| **Objective** | Stop work that is built on a user premise that is partly false, partly unsupported, or untraceable. |
| **Outcome** | Operational. A bundled premise about an external product event was decomposed into atomic claims. Primary-source checks marked each claim verified, contradicted, or untraceable. Each later turn's new specifics were re-verified as new claims. |

## When to Use

- A user states a premise about the external world — a product behavior, a public incident, a feature, or a social post — and expects research, analysis, or implementation built on it.
- The premise bundles several assertions (attribution, existence, capability, mechanism, identifier, timing), and you are tempted to treat it as one claim.
- One fragment of the premise checks out, and you are about to extend trust to the whole premise.
- The user adds a more specific claim in a later turn, and you are about to reuse an earlier turn's verification.
- You are about to confirm a user-supplied identifier (a flag name, a key name, a file name) that no source you can reach names.

## Verified Workflow

### Quick Reference

```text
for each turn:
  1. decompose the premise into atomic claims
  2. verify each claim against a primary source in the claim's own domain
  3. mark each claim: verified | contradicted | untraceable (with the scope searched)
  4. build only on verified claims; correct contradicted claims with the source cited;
     leave untraceable claims open with the scope stated
  5. treat every new specific in the new turn as a new unverified claim
```

### Suggested Approach

1. **Decompose before you trust.** Split the premise into atomic claims: which product or surface, which component, which capability, which mechanism, which identifier, which timing. Write the claims down. A premise is a bundle, not a claim.
2. **Verify each claim in its own domain.** The authority for an external-world claim is the external record: the vendor's documentation, public reporting, an issue tracker, or the shipped artifact itself. A local scan proves only local absence. Vary the query form before you conclude absence: a quoted multi-word phrase can return only noise, while a hyphenated or single-token form returns the real record.
3. **One verified fragment does not validate the bundle.** Mark each claim separately: verified (a source was found and matches), contradicted (a source was found and differs), or untraceable (no source exists in any domain searched; state the scope you searched). Report the per-claim table before you build.
4. **Never confirm an untraceable identifier.** A plausible-looking identifier that fits a family's naming pattern is still untraceable until a source names it. Do not confirm it, and do not escalate it to "fabricated". Report it as untraceable, state the scope searched, and ask for the source. Confirming it would turn a guess into a stated fact.
5. **Re-verify each turn's specifics.** As a conversation proceeds, the premise often grows more specific while drifting from the sources. Each new specific is a new claim. Do not let an early turn's verification silently validate a later turn's additions. Re-run the decomposition for each new turn.
6. **Derive values with tools, not memory.** The same discipline covers your own intermediate values: a timestamp decoded by mental arithmetic can be wrong. Compute with a tool and report the tool's output.
7. **Build only on the verified set.** The work proceeds on the verified claims. Correct each contradicted claim with the source cited in the same message. Keep each untraceable claim open.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Accepted a bundled premise because one fragment matched | Verified that a component and a published decryption of its payload existed, then planned work on the whole premise | The attribution fragment was wrong (the component shipped in a different product surface), and the capability fragment was overstated | Decompose first. One verified fragment is not whole-premise verification. |
| Confirmed a plausible identifier | Treated a user-supplied flag name as real because it fit the family's naming pattern | An exhaustive sweep of every checked source found no trace of the name | An identifier with no traceable source is untraceable, not confirmed. Report the scope searched. |
| Reused an earlier verification for a later claim | An earlier turn's claims had been checked; a later turn added more specific claims | The later specifics were never covered by the earlier check, and they diverged from the sources | Each new specific is a new claim. Re-verify per turn. |
| Decoded an identifier timestamp by mental arithmetic | Computed a timestamp from an identifier in memory | The mental result was wrong; a tool check corrected it | Derive values with tools, not memory. |

## Results & Parameters

### Configuration

The output is a per-claim status table, not a configuration. For each atomic claim, record the claim, the status, and the source citation or the domains searched:

| Claim | Status | Source or scope |
| ------- | -------- | ---------------- |
| The component shipped in the stated surface | verified | Vendor documentation |
| The component provides the stated capability | contradicted | Vendor changelog |
| The stated identifier names the mechanism | untraceable | No source in the searched domains |

### Expected Output

- A per-claim table: each atomic claim marked verified, contradicted, or untraceable, with the source or the searched scope named.
- A corrected statement for each contradicted claim, with the source cited.
- Work scoped to the verified claims only; each untraceable claim listed as open with its scope.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Local research session (identifiers withheld) | A user premise about an external product event bundled attribution, capability, and identifier claims. | Primary-source checks marked the attribution and capability claims contradicted, the identifier claim untraceable, and one payload-decryption claim verified. Later turns added more specific claims; each was re-verified per turn. |

## References

- `planning-verify-issue-premise-before-implementing.md` — verifies issue and plan premises against repository and forge sources before implementation. THIS skill covers a different trigger: a user-supplied premise about an external-world event, verified against external primary records.
- `verify-issue-premise-against-code-before-planning.md` — verifies an issue's cited coordinates against the current code. THIS skill's claims are conversational, external, and re-verified per turn.
- Denial-direction boundary: a scan whose domain is narrower than the claim's domain must not be escalated into a "fabricated" verdict. Report "not found in the searched domain; unverified" and ask for a source. THIS skill governs the acceptance direction; the denial direction is a separate discipline.
