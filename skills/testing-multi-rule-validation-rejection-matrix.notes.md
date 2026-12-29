# Notes: Multi-Rule Validation Rejection Matrix

Privacy-safe supporting evidence for
[testing-multi-rule-validation-rejection-matrix.md](testing-multi-rule-validation-rejection-matrix.md).
This file is not part of normal retrieval. Details are generalized and contain no
repository, organization, issue, path, or run identifiers.

## Source session

An issue-plan authoring session bound to a pinned base commit. The issue body stated that an
input-acceptance command stored any string and reported success, with no prefix, length, or
character-class check, and that the consumer rejected the same value later with a strict shape
check.

## Base-state findings that shaped the lesson

- The producer-side shape validation already existed at the base commit in the shared
  publication path. It normalized the value and rejected it before any storage replacement,
  using the same logical rule as the consumer check: fixed prefix, exact length, and allowed
  alphanumeric character class.
- Both accepting entry points (an interactive prompt and a non-interactive SDK call) passed
  through the same shared validator. No bypass path existed.
- The remaining gap was in two places:
  1. The operator-facing rejection message named only the prefix requirement. A wrong-length
     or disallowed-character value got the same message, which named a rule that the value
     already met.
  2. The existing behavior test used one all-invalid sentinel value that violated prefix,
     length, and character class together. A second test covered only the wrong-length class
     on the non-interactive path. No test covered all rejection classes or each entry point.

## Resulting plan (not yet executed)

- Complete the rejection message in both entry points to state the full expected form without
  echoing the value.
- Parameterize the interactive and non-interactive tests over one fixture per rejection class:
  wrong prefix, too short, too long, and one disallowed character.
- Assert that each rejected fixture leaves the stored credential bytes unchanged and that the
  value is absent from output and logs.
- Add a behavioral test that the consumer-side check still rejects a shape-bad value
  independently, following the existing rendered-guard test pattern.
- Keep the consumer-side check unchanged; it stays the independent engine protection.

## Evidence limit

The session read the pinned base source and tests and published the plan. It did not run a
mutation check or a new behavior test. Mark the workflow as locally reasoned until an
executed case supplies the mutation evidence.
