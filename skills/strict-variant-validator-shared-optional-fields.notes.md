# Notes: strict-variant-validator-shared-optional-fields

Supporting evidence for the main entry. The evidence comes from one review-remediation
session. Project, repository, path, and issue identifiers are withheld.

## Observed defect

- The shared event family had a sibling validator that accepted an optional string field
  conditionally. The field entered the allowed-key set only when the input contained it.
- A new derived variant validator used its own exact allowed-key set. The set omitted the
  optional field, although the interface document said that the variant has the fields of
  the base event plus its required additions.
- A valid input that carried the optional field was rejected with an unknown-field error.
- The caller caught the validation error and raised a new error. The new message named a
  derivation invariant, not the unknown field. The operator saw the outer error first.
- The failure occurred at the last permitted review round, which is the recovery path most
  likely to need the variant.

## Fix and verification

- The variant validator now adds the optional field to its allowed set only when the input
  contains the field, as the sibling validator does.
- The normalized event keeps the value.
- Tests:
  - a request with the optional field is accepted;
  - a request with an unknown field is still rejected;
  - the existing tests cover the request without the optional field.
- Mutation check: with the allowed-set fix removed, the with-field test fails with the
  validation error. With the fix restored, the test passes.

## Boundary

This entry covers strict variant validators in one process. For a strict reader in an older
running release, use [credential-change-older-strict-readers](../skills/credential-change-older-strict-readers.md).
For validation error fan-out across schema variants, use
[pydantic-discriminator-multi-variant-state](../skills/pydantic-discriminator-multi-variant-state.md).
