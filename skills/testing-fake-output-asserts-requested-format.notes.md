# Notes: testing-fake-output-asserts-requested-format

## Session evidence (generalized; identifiers removed)

A background-service keeper asked a scheduler CLI for the node of a running job.
The lookup helper built the query with a single-field output format, but the row
parser expected `(id, value)` pairs and read the value from the field after the
separator. With one requested field, every real output line had no separator, so
the parser always returned an empty value and the caller treated the node as
unknown. The consumer of the lookup submitted a background job with no placement
constraint, and the scheduler placed it on a different host than the one the
resource plan required.

Unit tests did not catch this: the test doubles returned hand-shaped
`id|value` lines, so the fake and the parser agreed on a shape the real command
never produced. The suite stayed green through the whole defect window.

## Fix shipped in the same session

1. The lookup now requests a two-field output format and reads the value column,
   matching the parser's row shape. A regression test pins the exact format
   string in the argv and feeds rows rendered from that format.
2. A second regression test feeds the old single-field shape and asserts the
   lookup returns "unknown" instead of a node name.
3. The calling component stops acting when the lookup yields no value: it skips
   the action, reports a degraded outcome, and retries on the next pass. It logs
   the resolved value together with the action when the lookup succeeds.

## Related undelivered lesson (kept out of this entry)

A best-effort lookup feeding a placement or binding decision must not silently
degrade to unconstrained behavior. When the value cannot be resolved, the action
should be skipped, the degraded state reported, and the retry left to the normal
pass loop. The resolution should be logged with the action. This session applied
that rule; it deserves its own entry.

## Verification

- The rebuilt contract tests fail against the pre-fix client: the fake asserts
  the requested format, and the mismatched-shape test returns empty for the old
  parser.
- The full focused test module passed after the fix; the defect is not reachable
  through the new fakes because they reject the wrong argv.
