# Job Scripts Must Fail Closed on Placement Flags — Notes

Supporting evidence for the main entry. These notes are not part of normal retrieval.

## Source case (generalized)

A scheduler-backed image build pipeline submitted CPU stages through a caller
tool. The tool passed the placement record to the submit command as scheduler
options. While the reviewed path was correct, a manual `sbatch` invocation
without those options ran silently on the submitter's default placement,
because the job scripts carried no placement guard and the submit command
never displayed them. A large build could land on the wrong partition, QoS,
or account.

The fix placed the same three placement values in two positions:

1. as submit options, which place the job; and
2. as leading script flags, which the script parses and validates before any
   statement that writes state.

The script refuses a run that omits the flags (exit 2) or that carries values
that are not plain scheduler names (exit 2). The caller passes both positions
from the same record. The documentation now shows both positions, so an
operator who runs the script by hand gets the same failure the main path
would fail with, before hours of compute.

## Discussion details (generalized identifiers)

| Point | Detail |
| --- | --- |
| Reviewed failure mode | Manual submit without the options landed on the submitter's default placement, which was smaller than the request. |
| Reviewed safeguard pattern | Probe scripts parsed the flags and refused missing values (exit 2). Build scripts lacked the equivalent check. |
| Fix landed | 7 build scripts require the three flags; the caller passes them alongside the submit options. `bash -n` and the refusal path were verified for each script. |
| Companion guard | A probe readiness check runs before a long base stage: a sentinel image path with the flags, a short timeout, and an expected refusal message. A stale or pre-placement probe fails in seconds instead of after the long stage. |
| Schema coupling | The placement key in the profile is absent from the exported schema if the profile declares a new placement field. Regenerate the schema when adding a field. |
| Per-command roles | A command that consumes only one placement record refuses only on that record. The command that consumes both records refuses on both. |

## Pitfall: a guard in the wrong place

The submit command consumes its placement options before it launches the
script. A check on the caller side cannot be observed by the script, so a
caller-side validation is insufficient for manual runs. The guard must
live in the script itself, and the script must fail closed rather than warn.

## Pitfall: usage-vs-error exit codes

Use exit 2 for the argument-contract refusal (missing or malformed flags) and
exit 1 for a build failure, so a usage error is distinguishable from a stage
failure. Keep the argument parser in the script before any statement that
writes files or logs.
