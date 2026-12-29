---
name: validation-error-message-field-allowlist
description: "Keep user-supplied keys and values out of client-facing validation messages by naming only allowlisted schema fields. Use when: (1) a validator error carries a field location built from input object keys, (2) an extra or unknown key name appears in a public error message, (3) you translate a pydantic or JSON-schema validation error into a client response, or (4) a public error message must not echo submitted paths, values, or field names."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
license: BSD-3-Clause
tags:
  - validation
  - error-messages
  - input-validation
  - pydantic
  - redaction
  - allowlist
  - schema
  - rejection-envelope
---

# Public Validation Messages Name Only Allowlisted Schema Fields

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Keep user-supplied field names and values out of client-facing validation messages when a schema validator reports an input-derived field location. |
| **Outcome** | Successful. A strict per-line validator built its public rejection message from the first validation error's field path. An unknown extra key is stored in that path verbatim, so the response echoed an arbitrary user key name. An allowlist of schema-known fields closed the echo; the detailed path stayed in the server log. |
| **Verification** | verified-local. Behavior tests proved that an extra key name is absent from the public message and that a known field is still named. The focused validation and command-line suites passed after the change. |

## When to Use

- A schema validator raises an error whose field location is a sequence of keys from the input object, and the handler turns that location into a client message.
- The schema rejects unknown keys, or accepts nested maps whose keys are user-chosen.
- An extra or unknown key name appears in a client-facing validation error.
- A public message contract says the message carries no input data: no path, no line content, no value, and no user text.

Do not use this rule for the server log. The log keeps the full field path and the parser message. The rule applies only to the client-facing copy.

## Verified Workflow

### Quick Reference

```text
1. Build the detailed message from the full error path for the server log.
2. Allowlist the exact schema-known field names that a public message can name.
3. If the error path is not in the allowlist, emit a fixed nameless message with the line number only.
4. Never interpolate the raw error location, the input value, or the parser message text into the public message.
5. Test both branches: an extra key must be absent, and a known field must be named.
```

### Suggested Approach

1. Find every branch that turns a validation error into a client message. In a JSONL or object validator, the common source is the first item of the error location (`loc`). Each `loc` item is a key from the input object. For an unknown extra key, the item is the user-supplied key text.
2. Keep two messages. The detailed message carries the line number, the full dotted location, and the parser message for the server log. The public message uses a fixed template and an allowlist of schema-known field names.
3. Join the location and test the exact result against the allowlist. Name the field only on a match. An unknown key, a nested path, or a synthetic location gets a nameless failed-validation message that names the line only.
4. Apply the same rule to sibling branches. An invalid JSON error drops the parser message text from the public copy. A model mismatch drops the submitted model text. A duplicate identifier names the line and not the value.
5. Keep one stable code for every branch of the same fault class so that the code does not become a side channel.
6. Add one test per branch. The extra-key test asserts that the user string is absent from the public message. The known-field test asserts that the field name is present. Assert the full wire response in a route test when a route exists.
7. Keep the detailed exception text for the server log. A test can check that the detailed message still contains the location when that behavior matters.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Interpolate the validator location | Built the public message from the joined `loc` path. | An unknown extra key is an item of `loc`, so the response echoed an attacker-chosen key name. | The validator error path is input data, not schema metadata. Allowlist known fields. |
| Redact only the value | Dropped the value from the message but kept the field path. | The field name is user-controlled for extra keys and nested maps. | The location is untrusted too. Restrict it to schema-known names. |
| Pass the library message through | Put the parser message text in the client response. | Library messages can include the offending value or key. | Keep parser text in the server log. Use a fixed public template. |
| Test only the known-field branch | Checked that a missing required field was named. | The extra-key branch echoed user text while the known-field assertion passed. | Test both branches on the public message. |

## Results & Parameters

### Configuration

```python
ALLOWED_PUBLIC_FIELDS = frozenset({"id", "method", "url"})

first = error.errors()[0]
loc = ".".join(str(part) for part in first["loc"]) or "request"
field = loc if loc in ALLOWED_PUBLIC_FIELDS else None
raise InputError(
    f"line {lineno}: {loc}: {first['msg']}",          # server log only
    code="input_invalid",
    public_message=(
        f"line {lineno}: field {field} failed validation"
        if field is not None
        else f"line {lineno}: the request failed validation"
    ),
) from error
```

| Parameter | Value |
| --- | --- |
| Allowlist | Exact schema-known field names only. No nested or dynamic path. |
| Unlisted location | Fixed nameless message with the line number. |
| Detailed message | Full location and parser text, server log only. |
| Test shape | One extra-key test that asserts absence, and one known-field test that asserts naming. |

### Expected Output

- An unknown extra key produces a public message with no field name and no input text.
- A missing or invalid known field produces a public message that names the field.
- The server log keeps the detailed location and parser text.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal gateway | A path-based batch JSONL validator with a coded rejection envelope | A strict schema rejected unknown keys. Tests proved that an extra key name was absent from the public message and that a known field was named. See [notes](validation-error-message-field-allowlist.notes.md). |

## References

- [Pydantic validation errors](https://docs.pydantic.dev/latest/errors/validation_errors/)
- [Coded rejection boundary catch completeness](coded-rejection-boundary-catch-completeness.md)
- [Parse boundary error context safe access](parse-boundary-error-context-safe-access.md)
- [Communication redaction avoid internal leaks](communication-redaction-avoid-internal-leaks.md)
