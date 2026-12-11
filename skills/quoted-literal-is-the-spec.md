---
name: quoted-literal-is-the-spec
description: "Treat a value that a user quotes exactly as a literal specification, and bypass any formatting rule that would rewrite it. Use when: (1) a user quotes an exact display name, label, or output string and a title-case, slug, or version-dot rule renders a different value, (2) a derived visible value must match a quoted target character for character, (3) a shared grammar is correct for other entities but conflicts with one quoted value."
category: architecture
date: "2026-12-10"
version: "1.0.0"
user-invocable: false
tags: [literal-override, display-name, derivation-grammar, requirement-interpretation, version-dot, identity-keying, user-quote]
---

# Quoted literal is the spec

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-10 |
| **Objective** | Deliver a value that the user quoted exactly, so that no derivation layer rewrites it. |
| **Outcome** | Successful after one correction round: a first change reinterpreted the quote through a title-case grammar and missed the quoted value; a corrected change used a literal override keyed to the canonical emitted identifier. |

## When to Use

- A user quotes an exact string as a required value (for example, "it needs to be X" or "not Y, make it X"), and a display pipeline derives the value from an identifier.
- A formatting rule (title case, version-dot join, token join) renders a value that differs from the quoted string.
- A shared grammar is correct for other entities, so changing the grammar would break them.
- A display override must choose the identifier to key on, and a retired or variant identifier can still appear transiently.

## Verified Workflow

### Quick Reference

```text
1. Copy the quoted string as the literal target. Do not derive it.
2. Render the current derived value. Compare it to the quote character for character.
3. If the values differ, add a per-entity literal override that the formatter does not transform.
4. Key the override on the identifier the producer emits at the target revision.
5. State the conflict in the delivery text. Resolve ambiguity before you deliver.
```

### Suggested Approach

- Separate authority from derivation. The user's quoted value is the authority on the visible surface. The formatter stays internal and unchanged for every other entity.
- Do not repair a shared grammar for one entity. A grammar that joins numeric tokens with version dots is correct for identifiers that carry a decimal version. Widen or disable that grammar to fit one quote, and you corrupt the other identifiers.
- Implement the override as a direct map lookup that short-circuits the grammar: `overrides.get(id) ?? grammar(id)`. The override supplies the title directly. The grammar still renders every other value.
- Key the override on the canonical identifier that the producer actually emits and converges on. Verify the emitted value at the target revision before you key. A retired or variant identifier can appear transiently, but it is not the target, and its record drains.
- Keep the served identifier unchanged. A display override changes only the rendered name, not routing or records.
- When a request reads as "remove X from the current name" and also quotes an exact target, the quote wins. Deliver the quoted value, not an interpreted approximation.
- If the request is ambiguous between "derive by transformation" and "literal", resolve the ambiguity before you deliver. Do not deliver an interpreted approximation with a confirmation note after the fact.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Reinterpret the quote through the grammar | Map the served identifier to a base identifier and re-run the title-case rule to drop a deployment suffix. | The grammar rejoined the numeric tokens with a version dot, so the rendered value did not match the quoted value. A correction round followed the merge. | A quoted value is the literal specification. When the grammar rewrites it, bypass the grammar with a per-entity literal override. |
| Key the override on a variant identifier | Key the display override on a retired deployment-variant identifier. | The retired variant drains, and the producer converges on the canonical identifier. The override stops matching and the canonical identifier never receives it. | Verify the canonical identifier that the producer emits at the target revision before you key an override. A transient variant is not the target. |

## Results & Parameters

### Configuration

```text
# Per-entity literal override that short-circuits the grammar.
# Key on the canonical identifier that the producer emits.
# The value is the quoted title, used directly in place of the grammar.
display_title_overrides = {
    "<canonical-emitted-id>": "<quoted title>",
}
rendered = display_title_overrides.get(id) ?? grammar(id)
```

### Expected Output

- The rendered value matches the quoted string character for character.
- Every other identifier still renders through the grammar, unchanged.
- The served identifier, routing, and records are unchanged. Only the rendered name changes.

## Notes

Supporting detail and the verification account live in [quoted-literal-is-the-spec.notes.md](./quoted-literal-is-the-spec.notes.md).

## References

- [canonical-visible-naming](canonical-visible-naming.md) — the adjacent branch. Use that entry when a derivation grammar mangles the canonical upstream identity, and repair the grammar there. Use this entry when the authority is a user quote and the grammar is correct for other entities.
