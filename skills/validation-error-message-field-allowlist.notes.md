# Notes: validation-error-message-field-allowlist

Supporting evidence for the main entry. Privacy screened: no repository,
organization, user, issue, or internal path identifiers.

## Trigger evidence

A service accepted a JSONL batch file and validated each line into a strict
schema model. The rejection contract promised that the public message carries
no input data. The schema error handler built the public field label from the
joined location path of the first error. For a line with an unknown extra key,
the location held the extra key name itself. The public rejection echoed that
user text. The detailed message kept the location and the parser text for the
server log.

## Reproduction detail

Use a strict schema model with unknown fields forbidden and one required field.
Validate a line with the required field plus one extra key whose name is a
unique marker, then read the first error location.

```python
from pydantic import BaseModel, ConfigDict, ValidationError


class Line(BaseModel):
    model_config = ConfigDict(extra="forbid")
    id: str


try:
    Line.model_validate({"id": "a", "marker_key": "x"})
except ValidationError as error:
    print(error.errors()[0]["loc"])  # ('marker_key',)
```

The same property holds for a schema library that reports an input key path.
Confirm the shape on the installed version before you add a test.

## What the repair changed

- The public branch names a field only when the joined location exactly matches
  an allowlisted schema field.
- Every other location uses one nameless failed-validation message that names
  the line number only.
- The detailed message keeps the location and the parser text for the server
  log.
- The same rule applies to invalid JSON, model mismatch, and duplicate-id
  branches: the public message drops the parser text, the submitted model text,
  and the duplicate value.
- The tests assert the absent user string and the present known field on the
  public message. Route tests assert that a submitted path and a submitted
  model value are absent from the response body.

## Test evidence

At the reviewed head, one test asserted the exact nameless public message for an
extra key, and one test asserted the named message for an allowlisted field. The
focused validation and command-line suites passed at that head.

## Relation to other entries

- [Coded rejection boundary catch completeness](../skills/coded-rejection-boundary-catch-completeness.md)
  covers which exception types and fault causes map to a client status. This
  entry covers what text a validation error may put in the public message.
- [Parse boundary error context safe access](../skills/parse-boundary-error-context-safe-access.md)
  covers safe mapping access in an error path to avoid a `KeyError`. This entry
  covers the content of the public message.
- [Security escape untrusted values in logs](../skills/security-escape-untrusted-values-in-logs.md)
  covers escaping control characters at a log or terminal render site. This
  entry covers removing input-derived field names from a client validation
  message.
- [Communication redaction avoid internal leaks](../skills/communication-redaction-avoid-internal-leaks.md)
  covers internal infrastructure identifiers in durable artifacts. This entry
  covers user-supplied input text in API error responses.
