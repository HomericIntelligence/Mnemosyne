# Notes: model-change-requires-generated-artifact-regeneration

Supporting evidence for the main entry. All names, hosts, paths, job identifiers, and counts are generalized.

## Source case shape

- A Python service repository commits JSON schemas exported from its pydantic models; a CI lint step runs the exporter in check mode ("check generated schema outputs") and fails on any staleness.
- One additive field was added to a public status model (`unavailable_replicas`-style: an integer count with a lower bound and an exclude-if-zero convention). The source change and its tests were correct and green.
- The CI lint step failed on the stale committed schema. The regeneration was mechanical: run the exporter, exactly one artifact changed (a six-line property block in the public status schema), run the check mode, confirm exit 0, commit the artifact as a companion commit on the same branch.
- The check-mode invocation used locally was identical to the CI step's invocation; no configuration difference existed between the local run and the CI run.

## Why the step is easy to miss

- The model change is self-contained: it compiles, its tests pass, and the service behaves correctly — nothing in the source delivery signals the artifact gap.
- The staleness signal lives in a CI step whose name ("check generated schema outputs") does not mention the model that feeds it, so the failure reads as unrelated to the change under review.
- The exporter is discovered only by reading the CI workflow; nothing in the model's own file or package advertises the committed artifacts it feeds.

## Verification limits

- Observed once, in one repository. The rule applies to any repository that commits exporter output derived from models; the discovery step (grep the workflows for the generated-output check) is repository-specific but mechanical.
- The generator-drift caution (suggested approach step 4) was not exercised in the source case — the regeneration diff was exactly the expected property block. It guards the common variant where an exporter upgrade changes unrelated hunks.