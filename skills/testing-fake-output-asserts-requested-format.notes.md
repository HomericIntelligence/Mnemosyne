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

## Wrapper-injected flag rejected by a subcommand (generalized; identifiers removed)

A second source session found the same class of defect in a repository-scoped
adapter. The adapter routed commands through a transport helper that appended
`--repo <owner>/<repo>` to every command. The branch-head read used the raw API
subcommand, which rejects `--repo`; the command exited 1 with empty stdout. The
helper called the runner with `check=False`, then parsed the empty stdout as
"no branch". The caller compared the absent value with the expected revision and
rejected every completed result.

Unit tests used a command-runner fake that accepted any argv and any keyword
arguments and returned a valid head. No test called the real adapter.

## Fix shipped in the same session

1. Call the raw transport directly for the raw API subcommand and put the full
   repository path in the endpoint: `repos/<owner>/<repo>/branches/<branch>`.
2. Check `returncode != 0` and return the failure value with a warning. A missing
   branch and a failed read both return the failure value; the caller fails closed.
3. Add three regressions against the real adapter: the exact argv has no `--repo`;
   a non-zero exit returns the failure value; invalid stdout returns the failure value.
4. Probe the real adapter with a read-only live call: a known branch head, a missing
   branch, and an invalid name.

## Verification

- The three new regressions passed against the real adapter.
- The real adapter returned the live head for the known branch and the failure
  value for the missing and invalid inputs.
- A read-only call with the old argv form exited 1 with `unknown flag: --repo`.
- The old transport path appended `--repo`, so the exact-argv assertion fails
  against the prior implementation.
