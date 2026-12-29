# Generated Child Explicit Args Not Environment — Notes

## Evidence summary

A rendered scheduler job exported two per-run values for its fixed payload command. A repository environment-surface check rejected both new literals. The change replaced the exports with two quoted positional arguments, updated the help text and task guide, and removed all allowlist rows for the retired names.

The source module regenerated the script. A test asserted the payload command received the two values in order. The changed tests, type check, surface check, and required CI checks passed.

## Verification commands

Use the repository's own test and validation entry points. The generic sequence is:

```bash
pytest -q <focused-child-job-tests>
<linter> check <changed-paths>
<type-checker> check <changed-paths>
python3 <environment-surface-check> --repository-root .
```

A surface check that scans literals fails in both directions:

- a new occurrence without an allowlist row fails;
- a row whose occurrence is gone fails as stale.

Remove all rows for a retired name and path pair in the same change. Then run the check.

## Compatibility boundary

The rendered artifact text is the contract for an in-flight job. This change affects only a new render. An older artifact that is already queued or running keeps its exported values and its old behavior. No live artifact is rewritten or stopped to force the new interface.

## Cross-release child context

A rendered launcher probes a child command from a different release. The first
implementation passed the launcher's absolute registry path. Each supported
older release refused it: a release reads only the registry that it packages.

The corrected launcher passes a stable context name. The child interpreter
resolves its own package data root and joins the name. The launcher refuses an
empty or missing result before it starts the probe. This keeps the parent from
assuming the child's install layout and gives one actionable failure.

The first peer test supplied a synthetic path. It proved option parsing and
missed the production failure. The corrected test resolves the packaged file
from each peer's own tree, then asserts that the command reaches a later
refusal. A service-start test is not necessary for this contract.

## Cross-release deployment identity

A later case showed that resolving the child's path is not the only safe
selector. The renderer passed the rendering installation's absolute context
path to a control-release CLI. The child refused it at startup because it reads
only the registry that it packages.

Omitting the selector also failed. The child CLI did not read the exported
deployment identity. It used its default lane, so the job selected the wrong
deployment or none.

The corrected renderer passes the deployment identity as an explicit selector.
The child resolves the identity in its own registry. The identity comes from
the validated context that the renderer already used. A read-only check with the
pinned control release confirmed that the identity resolves in that release's
registry. The behavior test asserts the selector argument, and a fake child
records the identity that it receives. Already-rendered jobs keep their baked
selector.

## Nested child shell and caller parity

A reviewed probe shell script runs its inner check through a launcher that wraps the command in a child shell. The outer script computed two expected runtime identities. It passed the first identity and an optional interpreter as positional arguments, but the inner `bash -euo pipefail -c` body read the second identity from the environment. The value was never exported. The inner shell exited with `unbound variable` before the import check, and the qualification record had an empty import set.

The probe also accepted the second identity as an optional positional argument after the optional interpreter. The build path already passed an empty interpreter placeholder and the identity. The standalone qualification path passed only the first value and omitted the identity. The build record did not carry the identity, so the operator had to supply it.

The fix did three things:

- Pass the identity into the inner shell after `--` as a positional argument.
- Add the identity to the standalone qualification caller and its command-line option, and pass an empty placeholder when the interpreter is absent.
- Reject the option for an engine whose probe declares no such input, so the option is not silently ignored.

The derived command-surface policy row for the command listed only the old options. A review caught that the policy check failed until the new option row was added. Focused projection tests and the surface check passed after the update. The failed job log was discarded by the qualification runner, so the diagnosis came from the probe body and a stub-run reproduction of the inner shell error.

## Privacy note

This note records the general pattern only. It omits project, repository, host, account, and issue identifiers.
