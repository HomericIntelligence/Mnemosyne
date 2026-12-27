# Candidate-Source Deployment Validation — Supporting Notes

## Evidence

On 2026-12-27, merged candidate source was validated from temporary node-local copies on two cluster login nodes. The checked source was the exact merged candidate commit, extracted with `git archive` and synchronized with the locked environment tool. The temporary copies and outputs were removed after validation. No production state was changed.

- The first partial archive omitted readme and forced-include asset directories. The package build failed first on the readme and then on a forced-include path. Including the metadata and every build forced-include asset let the environment build.
- One cluster login node accepted the explicit deployment-context render for every changed selection: engine defaults, a named variant and its explicit selection, and an explicit alternate-engine selection. Every render exited 0 and passed shell syntax checking; the rendered outputs showed the expected engines, parallelism, context length, and image digests.
- Static model readiness passed every check for every selection on both cluster image stores, including configuration validity, source revision, and image digest pins. The unavailable render on the second cluster did not block this static check.
- The second cluster login node refused every context render with a public deployment root mismatch. Its public root lacked the gateway record, while a different registered lane root had one. The client refused instead of selecting the other root. No public record was created or edited.
- Live smoke was not attempted. Automatic lane selection refused because the public client link was absent or not a symbolic link. The available account had no usable lane credential; one lane credential record was not yet active and the other credential store held only a different lane's credential. No production credential was reused.

## Boundary

These checks cover candidate configuration rendering, shell syntax, image and source pins, and static readiness on the matching cluster hosts. They do not cover a live load, serving response, model quality, or performance. The remaining operator actions are to publish the missing gateway record, publish the client link, and provide a usable lane credential before running live load and smoke.
