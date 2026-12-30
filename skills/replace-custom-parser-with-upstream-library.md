---
name: replace-custom-parser-with-upstream-library
description: "Replace a hand-rolled parser, tokenizer, or external-command transport with an upstream library while keeping public errors, return shapes, and compatibility exports. Use when a custom parser or subprocess wrapper has a maintained replacement, when a library swap can change accepted input, or when you must prove old and new behavior agree on real input files."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags: [parser-replacement, upstream-library, characterization, contract-preservation, tokenizer, adapter, fail-closed, native-resource, migration]
---

# Replace a Hand-Rolled Parser or Transport With an Upstream Library

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Remove a hand-rolled parser, tokenizer, or external-command transport and use a maintained upstream library without changing caller contracts. |
| **Outcome** | Successful: six parser and transport replacements kept named errors, compatibility exports, return shapes, file modes, and output schemas. A characterization run over every existing input file showed zero differences; one stricter rejection was documented as a fail-closed behavior change. |
| **Verification** | verified-ci: focused local contract tests and a corpus comparison passed; hosted CI passed all required checks. |

## When to Use

- A hand-written parser, tokenizer, label grammar, certificate decoder, hardware sampler, or subprocess wrapper has a maintained upstream replacement.
- The new library can change accepted input, exception type, return shape, normalization, or resource handling even when its behavior is correct.
- You need evidence that every existing input file parses the same way before you delete the old path.
- Public errors, compatibility exports, output schemas, or file modes must stay stable for existing callers.
- An external command path must move to an in-process library API.

## Verified Workflow

### Quick Reference

Keep library types and errors inside one thin adapter:

```python
def parse(value: str) -> ExistingResult:
    """Preserve the existing result shape and error contract."""
    try:
        parsed = LibraryParser().parse(value)
    except LibraryError as exc:
        raise ExistingParseError(existing_code) from exc
    return ExistingResult(parsed.fields)
```

Compare old and new behavior over the complete input corpus before removing the old path:

```python
from pathlib import Path

for path in sorted(Path("migrations").glob("*.sql")):
    text = path.read_text()
    old = old_split(text)
    new = new_split(text)
    assert old == new, f"difference in {path}"
```

### Suggested Approach

1. **Freeze the current contract first.** List the named error messages and codes, exception classes, return shapes (empty container versus `None`, tuple order, stripped text), output schema fields, compatibility exports, file modes, and side effects. Read callers and tests to find what they depend on.
2. **Put the new library behind one thin adapter.** Keep library exceptions and types inside the adapter. Map them to the existing errors and return values. Do not leak a library-specific exception unless the caller contract explicitly requires it or the project records a behavior change.
3. **Characterize real inputs before you delete the old path.** Run old and new implementations over every existing corpus file, such as all migration SQL files. Compare outputs and errors. Inspect each difference and decide whether it is the intended result or a regression. Record the zero-difference count. Sample tests are not enough when the corpus is available.
4. **Treat newly rejected input as a behavior change, not a hidden fix.** A stricter library can raise on malformed input that the old code accepted or ignored. Decide whether fail-closed is required. If yes, document the behavior change in the pull request body and add a test for it. Do not swallow the error or weaken validation to preserve accidental behavior. If not, reproduce the old tolerance in the adapter and test it.
5. **Keep library-specific edge rules in the adapter.** Examples: reserved names in a shared grammar that must stay parseable so a later layer returns the documented label error; absent optional fields that must return an empty tuple; IPv6 text normalization; case folding; quoted identifiers that contain comment markers. Add a test for each rule that changes output.
6. **Manage native resources on success and failure.** If the library allocates sample buffers, handles, or pointers, release them in a `finally` path or a context manager. Test the success path and each early-return failure path. Prefer pointer-free APIs when the library supplies them.
7. **Replace the external command path in one step.** Keep one active pointer to the implementation. Remove the old subprocess or parser path when no caller contract requires it.
8. **Validate changed behavior with focused tests.** Test the adapter contract, each preserved edge rule, the failure mapping, resource cleanup, and the corpus comparison. Run the repository formatter and type checker on touched files. Record the exact commands and results. Leave the complete test profile to CI.
9. **Bound new direct dependencies.** Declare a supported version range in the manifest, update the lockfile, and test against the resolved version. Do not rely on an unbounded dependency.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Map only the success path | Returned the library result directly and let library exceptions escape. | Callers asserted on existing error strings and caught existing exception classes; the swap broke those contracts. | Map every exception path in the adapter and test each error contract. |
| Keep only unit tests | Replaced the parser and ran the existing sample tests. | Differences on real input files stayed invisible, including quoted identifiers that contained a comment marker. | Compare old and new behavior across the complete input corpus before removing the old path. |
| Suppress a new parse error to preserve old tolerance | Caught the library error and returned the old accepted result for malformed input. | Invalid input stayed silently accepted and the stricter validation never took effect. | Decide fail-closed explicitly, document the behavior change, and test it. |
| Add an unbounded direct dependency | Declared the new package without an upper bound. | A future major release can change the API or the accepted grammar. | Declare a bounded version range and test the resolved lockfile version. |
| Release native buffers only on success | Freed sampler buffers after a successful capture. | Early-return failure paths leaked the allocated buffers. | Release native resources on all exit paths and test the failure paths. |
| Leave the old subprocess path in place as a fallback | Kept both implementations after the library adapters passed. | Two active paths can diverge on behavior and hide which one callers use. | Keep one active pointer and delete the old path in the same change. |

## Results & Parameters

### Configuration

- Use the resolved, official library APIs: for example, an x509 library for certificate fields and issuance, a SQL parser for dialect-aware tokenization and comment spans, and a device-management API for GPU sampling and identity probes.
- Keep parser intervals, metric identifiers, and field names as explicit constants next to the adapter. Verify them against the library documentation at the pinned version.
- Put the adapter in the existing shared module when another consumer can use the same grammar or contract. Do not add a new abstraction layer when one adapter function is sufficient.

### Expected Output

- Zero differences between old and new output on every file in the input corpus.
- Each documented fail-closed change has a test and a pull request note.
- Existing named errors, compatibility exports, output schemas, and file modes stay unchanged.
- Native buffers and handles are released on success and failure paths.
- One active implementation pointer remains after the old path is removed.
- Focused tests, formatter, and type checker pass on the changed files.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Multi-component Python service | Six parser and transport replacements in one change set: shared label grammar, GPU sampling, certificate fields, device identity, certificate issuance, and SQL migration splitting. | Verified with focused contract tests, a comparison over 158 migration SQL files with zero differences, and hosted CI. See [notes.md](./replace-custom-parser-with-upstream-library.notes.md). |

## References

- Related skill: [Replace Regex Package Validation with PEP 508 Parser](security-pep508-parser-replaces-regex.md)
- Related skill: [Pydantic BaseModel to Stdlib Dataclass Behavioral Parity](pydantic-basemodel-to-dataclass-behavioral-parity.md)
- Related skill: [Replace a Forked Dependency With Upstream](replace-forked-dependency-with-upstream.md)
- Related skill: [Python Module Decomposition and Refactor Patterns](python-module-decomposition-and-refactor-patterns.md)
