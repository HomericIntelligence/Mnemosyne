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

## Live-reader compatibility during a rolling upgrade

A later release sync could write a changed default engine into a live
configuration while an older serving gateway still read that configuration at
request time and used the previous selection rule. The new release added
engine-specific request exclusion, but the older running gateway did not have
it. A live default change before every serving gateway had the new rule could
route or refuse live requests incorrectly.

The accepted policy was warn and continue. Preparation still wrote the synced
configuration, added a warning marker with the old and new engines to the sync
record, and logged a warning that named the model and both engines when a
running replica existed. It emitted no warning when the model had no running
replica. Detection resolved cluster pins and the default variant through the
runtime tolerant model. Review found that strict validation failed on a
supported predecessor compatibility field and suppressed the warning. The fix
used the tolerant validation path and added a regression test for that field.
Malformed, invalid UTF-8, and unreadable live or release input did not stop the
sync. The warning remains until no supported gateway release lacks the
selection fix. The fleet rule remains to keep the live default unchanged while
an older gateway runs.

## Validation evidence

Focused checks covered default and explicit engine selection, base-specific
port and node-shape tests, recipe and derived-document rendering, floor and
capacity checks, profile export, model-load document generation,
the environment-surface allowlist, and formatter and linter checks. The hosted
CI run passed all required checks. Exact commands, counts, names, and
identifiers are omitted because they identify the source repository.

## Prepare-time default-engine outage and recovery

A later prepare-time configuration sync changed the default engine of three
live cookbooks before cutover while the previous gateway continued to serve.
The pool pins, running replicas, gateway generation, and active release stayed
unchanged. Default-route inference for the affected models returned
`model_starting` or `model_start_unavailable`, while sibling models continued
to serve. The gateway selected the new default engine and excluded the healthy
previous-engine workers from its routable set. Holder-managed replicas still
served, so zero classic `live`, `ready`, and `jobs` counters were not outage
evidence.

Recovery restored only the previous engine values. It did not adopt the pool
config, restart a pool or gateway, alter model JSON owned by an administrator,
change a pin, or cancel a job. Default-route probes then returned HTTP 200 for
all affected models, and the no-replica refusal counter stopped increasing.
The restored files did not match the full predecessor hashes because unrelated
candidate edits remained; the effective default engine was the recovery
condition, not full-file rollback. A subsequent prepare with the same
candidate would reapply the bad default and must wait for the corrected
candidate and validation.
