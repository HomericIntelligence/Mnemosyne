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

## Shared-runner flag injection (generalized; identifiers removed)

A new read method on an external-command adapter built a path-addressed API
command and sent it through the adapter's shared command runner. The runner
appended a global scope-selector flag to every command. The path-addressed API
subcommand accepts the scope in its endpoint path and rejects that flag, so the
real command exited with status 1 and printed "unknown flag".

The read method requested that the process runner not raise on a nonzero exit,
did not test the return code, read the empty stdout, and returned its failure
sentinel (`None`). It did not log a warning. The caller treated `None` as a
failed external read and failed closed. As a result, every completed stage in
the new verification path was held for reconciliation, and the feature could
not succeed.

All unit tests passed. The stage tests used a domain-level fake that returned a
valid branch head and never called the real adapter. The adapter tests covered
only a sibling read that used a command family which accepts the scope flag.
No test called the new method through the real adapter.

## Repair pattern for the shared-runner case

Review found this defect before merge and required these repairs:

1. Use a command form that does not receive the unsupported flag on the
   path-addressed API subcommand. Invoke the endpoint path directly, without
   the shared scope selector.
2. Add a real-adapter test that intercepts the process runner, asserts the
   exact complete argv, and returns a valid head. Add a second test that
   returns a nonzero exit and proves that the method returns `None` and the
   caller holds its item.
3. Log the nonzero exit. A sentinel return alone is not a diagnostic.

## Verification

- The rebuilt contract tests fail against the pre-fix client: the fake asserts
  the requested format, and the mismatched-shape test returns empty for the old
  parser.
- The full focused test module passed after the fix; the defect is not reachable
  through the new fakes because they reject the wrong argv.
- For the shared-runner case, the pre-fix adapter call was run against the live
  external service and failed with status 1 and "unknown flag". The sibling
  read that used a command family which accepts the scope flag returned the
  expected parsed data on the same service. That confirmed the runner and the
  credentials worked. A test that asserts the valid composed argv rejects the
  pre-fix composition, because that argv contains the rejected flag.
