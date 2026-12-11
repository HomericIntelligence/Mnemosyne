# Quoted literal is the spec — supporting notes

Privacy-safe supporting detail for [quoted-literal-is-the-spec.md](./quoted-literal-is-the-spec.md).
This file carries no product names, repository names, issue identifiers, or
internal paths.

## Source evidence

- Trigger: a user asked for a display name in a model picker to read with a
  space-separated size token, and asked to drop the deployment details from the
  rendered name. The request quoted the exact target string.
- First change: mapped the served identifier to a base identifier and re-ran the
  title-case rule. The rule rejoined the numeric tokens with a version dot, so
  the rendered name did not match the quoted name. The user corrected the value
  after the change merged.
- Corrected change: keyed a literal-title override on the canonical served
  identifier and used the title directly in place of the title-case rule. The
  rendered name matched the quote, and every other identifier still rendered
  through the grammar.
- Keying evidence: a retired deployment-variant identifier appeared
  transiently in one session, but the producer's converged target was the
  canonical identifier. The override keys on the canonical identifier, because
  the variant record drains.

## Verification

- Re-rendered the derived value for the mapped identifier and several unchanged
  identifiers. Compared the mapped value to the quoted string character for
  character. The mapped value matched; the unchanged identifiers were unchanged.
- Confirmed that the served identifier, routing, and records were untouched;
  only the rendered name changed.
- Ran the corpus validator and the personal-data check on the delivery revision.
  Results are recorded in the delivery pull request.
