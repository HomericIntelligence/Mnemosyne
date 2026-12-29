---
name: parse-boundary-default-defeats-handler-derivation
license: BSD-3-Clause
description: "Keep an omitted command option absent through a typed command or intent schema so a handler can derive its default. Use when: (1) a command option changes from a literal default to an absent-means-derive default, (2) the option passes through a typed request or intent model that a dispatcher re-parses, (3) the schema field has a legacy literal default or rejects a null value, or (4) handler unit tests pass but the full command still sends the old default."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [cli, default-value, typed-intent, parse-boundary, dispatch, derivation, absent-value, none-sentinel, schema-default]
---

# Parse-Boundary Default Defeats Handler Derivation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep an omitted command option absent through a typed command schema so a handler can derive its default from the other request fields. |
| **Outcome** | Successful. The typed intent field became optional with a null default, and the end-to-end command then applied the derived default while an explicit value stayed an override. |

A command that sends a typed request or intent model does not preserve "absent". The parse step fills every field that has a schema default. The dispatcher then reads each model field and passes the value to the handler. While the schema field keeps its old literal default, the handler receives that literal as an explicit value. The handler branch "if absent, derive" never runs.

## When to Use

- You change a command option from a literal default to "absent means derive a value from the other inputs".
- The option passes through a typed command, request, or intent model that a parser validates and a dispatcher forwards field by field.
- The typed model gives the field a literal default, or its type rejects a null value, so the caller cannot send "absent".
- Handler tests pass when they call the handler directly, but the full command still emits the old default or a validation error.
- You review a change that updates the command option default and the handler fallback, but not the typed schema field.

Do not use this entry for a schema field that intentionally owns the one canonical default. Prefer one owner of the default.

## Verified Workflow

### Quick Reference

```text
omitted option  -> caller sends null -> schema field is optional, default null -> handler derives
explicit option -> caller sends value -> schema keeps the value -> handler uses the override
schema outside your write scope -> caller derives the concrete value before it builds the intent
test the full path: command -> parse -> dispatch -> handler
```

### Suggested Approach

1. **Make the typed field optional with a null default.** Change the schema field to accept null and set its default to null. An omitted option must parse to null. Do not keep a literal default "for compatibility" while the handler treats null as absent. The schema default is the value that the handler effectively receives.
2. **Keep the derivation in the handler that owns the rule.** The handler derives the value from the other request fields when its input is null. An explicit value stays an override, including an explicit value that equals the old literal default.
3. **Do not pass null to a required field.** If the schema type still says "string" and not "string or null", a null value fails validation before dispatch, and an omitted key fills the schema default. Change the field type and the default together.
4. **Derive in the caller only when the schema is outside your scope.** When you cannot change the shared schema, compute the derived concrete value in the caller before it builds the intent. Omitting the key restores the schema default; sending null fails validation.
5. **Test the full path, not only the handler.** Add a parse-level test that an omitted field parses to null and that an explicit value stays intact. Add a command-level test that the omitted option reaches the handler as null and produces the derived value. A handler unit test with null bypasses the parse boundary and cannot show the defect.
6. **Check the other consumers of the typed model.** A second command or service entry point that parses the same model inherits the field default. Confirm that each path either passes null or supplies an explicit value.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ------- | ------- | ------- |
| Change only the command option default and the handler fallback (observed) | Set the caller option default to null and added handler derivation, but left the shared schema field default as the legacy literal | The parse step replaced the omitted option with the legacy literal, so the command arrived at the handler with an explicit value and the derived default never applied | Change the schema field default at the parse boundary; the caller signature alone does not control what the handler receives |
| Send null while the schema field stays required (analyzed, not executed) | Kept the field type non-optional to avoid a schema change | The schema type rejects null before dispatch | Make the schema field optional and defaulted to null before you send null |
| Treat the old literal as the absent marker (analyzed, not executed) | Rewrote the handler to derive when the value equals the old default | An explicit request for the old default value is silently rewritten, so the override is lost | Use a true null default at the parse boundary; do not overload a valid value as the absent sentinel |
| Test only the handler with null (observed) | Handler unit tests covered derivation and override | The tests bypass the parse boundary, so the full command still sent the legacy default | Add parse-level and full-path tests alongside the handler tests |

## Results & Parameters

### Configuration

```yaml
typed_intent_field:
  type: string_or_null
  default: null
handler:
  null_input: derive_from_other_request_fields
  explicit_input: keep_as_override
caller_when_schema_is_fixed:
  derive_before_intent_construction: true
tests:
  parse_boundary: [omitted_field_is_null, explicit_value_preserved]
  full_path: [omitted_option_derives, explicit_option_overrides]
```

### Expected Output

- An omitted option parses to null at the typed boundary.
- The handler receives null for the omitted option and returns the derived value.
- An explicit option value stays unchanged, including the former default value.
- The full command, from option parse through dispatch, shows the derived value.
- A second entry point that shares the typed model gives the same result.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private service repository | One command-default change with a follow-up fix at the typed parse boundary | The initial change derived in the handler and in the caller; review found that the shared typed intent still defaulted the field to the legacy literal. The follow-up set the intent field to optional with a null default and added parse-level contract tests. See [notes](../skills/parse-boundary-default-defeats-handler-derivation.notes.md). |

## References

- [planning-env-var-to-typed-cli-option-migration](planning-env-var-to-typed-cli-option-migration.md) — the related branch where a null-sentinel option intentionally defers to a typed field default that already holds the correct value.
- [review-worker-defaults-options-alignment](review-worker-defaults-options-alignment.md) — keep CLI parser defaults and typed-model defaults aligned.
- [planning-required-config-key-removal](planning-required-config-key-removal.md) — the converse branch: an optional schema default makes a "required" field optional.
