# Notes: Serving Default Recipe Switch

Supporting evidence for `serving-default-recipe-switch.md`. Repository, model,
cluster, engine, host, issue, job, and path identifiers are generalized.

## Source context

A multi-cluster serving control plane had a measured alternate engine variant
declared in its cookbooks. The request changed cluster selection pins for two
models across two clusters so the measured variant became the default. The base
engine recipe stayed declared with its cache flags and explicit selection path.

The first change set had to correct three coupled details:

- The variant cluster override replaced the base cluster block. One model had a
  protected base floor of one, while the variant override still had floor zero.
  The fix copied the protected floor into the variant cluster override.
- The resolved resource shape changed for both models. Per-replica slot cost,
  packed replica count, checked-in production facts, and derived replica
  ceilings were updated across the tree.
- Tests and tools that intentionally used the base engine failed or changed
  target under the new default. The fix made those consumers resolve the
  explicit base view instead of moving their expected values to the new
  default.

## Validation and merge sequence

The default-selection gate compared the previous default engine, rendered with
an explicit baseline engine, against the new cluster-default engine. The first
validation run used an older image binding. After rebuilt images merged into
the cookbooks, the specs and records were refreshed and the gate reran on all
four model-and-cluster cells. The report was updated to the final job
identifiers and hash prefixes.

Main advanced while required CI ran, and the pull request became conflicting.
The shared expected digest was computed from cookbook launch content, so both
branches had changed the expected value. The resolution recomputed the digest
from the merged inputs instead of keeping either side. A generated dynamic-load
table was stale after the merge and was regenerated. A later main movement
repeated the same digest conflict resolution and document regeneration.

Review found one low-severity report error: the prompts-file hash was labelled
as the prompt-set hash. The report now states both hashes separately. The
delivery merged after all required hosted checks passed, and the worktree and
feature branch were removed by the standard cleanup procedure.

## Validation evidence

Focused checks covered default and explicit engine selection, base-specific
port and node-shape tests, recipe and derived-document rendering, floor and
capacity checks, profile export, model-load document generation,
the environment-surface allowlist, and formatter and linter checks. The hosted
CI run passed all required checks. Exact commands, counts, names, and
identifiers are omitted because they identify the source repository.
