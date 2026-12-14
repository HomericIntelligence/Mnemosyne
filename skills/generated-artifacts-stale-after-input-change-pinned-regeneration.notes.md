# Notes: generated-artifacts-stale-after-input-change-pinned-regeneration

Supporting evidence for the main skill. All repository-specific identifiers are generalized.

## Propagation mechanics (why a rename staleness-fans-out)

The repository's audit pipeline binds each report to its inputs by embedding an
input-bindings structure in every emitted artifact. The structure records each input file's
repository-relative path and content digest, for example:

```json
[{"path": "analysis/catalog/format_ledger.json", "role": "format_ledger", "sha256": "48..."}]
```

The rename rewrote strings inside that hashed input file. Its digest changed
(`48d859e5...` to `2579fe72...`), and because the bindings are embedded per record (each CSV
row carries the serialized bindings JSON), one digest change became a change in every row of
every coverage artifact and in the audit summary files. Total: 41 files, 254 lines, all of
them the same digest substitution. Zero metric values changed.

Files whose content does not embed the bindings (per-model detail reports, the summary CSV)
were byte-identical after regeneration, so only 2 of the audit tree's 45 declared streams and
the 39 coverage artifacts actually changed.

## Which trees were stale vs. never stale (the skew A/B)

Local checks were first run under a newer local renderer stack (plotting library 3.11.2 vs.
CI pin 3.10.1). Results, compared against the same checks re-run in a venv pinned to the CI
install set:

| Tree | Failed under unpinned local tools | Failed under CI-pinned tools | Verdict |
| --------- | --------- | --------- | --------- |
| Model-data audit summary | yes | yes | real drift (embedded input digest) |
| Coverage heatmaps (all models) | yes | yes | real drift (embedded input digest) |
| Catalog Pareto report | yes | no | pure skew; regenerates byte-identical under the pin |
| Runtime Pareto reports (11) | yes | no | pure skew; regenerates byte-identical under the pin |
| Rendered infographics (2) | no | no | unaffected |

The three "yes/no" rows are the evidence for the A/B rule: failing freshness checks on a dev
host with non-pinned renderers can be false staleness. Had those trees been regenerated under
the unpinned stack and committed, CI would have recomputed different bytes and failed again.

## Single-pass regeneration driver (pattern)

The audit CLI emits exactly one report stream per invocation from a deterministic build that
takes several minutes (an 8k-record input load and analysis). Regenerating 45 streams serially
was projected at roughly four hours. The `--check` path regenerates all 45 streams in memory
from one load, so the driver loads once and renders each stream:

```python
inputs = load_audit_inputs(catalog, expected_grid, source_root, destination_root)
audit = build_audit(inputs)                      # the expensive part runs once
models = [m["model_id"] for m in summary(audit)["model_summaries"]]
for stream in [None, *models]:                   # repository summary + one per model
    for fmt in ("json", "md", "csv"):
        write(target_path(stream, fmt), render_report(audit, stream, fmt))
# verify afterwards with the stock CLI: audit-model-data --check -> exit 0
```

Time: one multi-minute load plus seconds for all 45 renders. The stock `--check` (still
single-process) confirmed byte equality, so the hand-checked streams are authoritative.

If no single-pass builder exists and the invocations are independent processes, parallelize
them (for example `xargs -P`) instead of serializing.

## Enumeration method for the freshness surface

The workflow was read directly and every check-mode step was listed before fixing anything:

1. a migration-verify step (data-level, exit 0 throughout);
2. the model-data-audit `--check` with three `--fail-on` flags;
3. a coverage-heatmaps `--check`;
4. a catalog Pareto `--check` with a long model-id argument list;
5. a runtime Pareto `--check` over 11 report directories;
6. and 7. two rendered-report `--check` steps.

Fixing only step 2 (what CI reported) would have left step 3 red; the one-pass repair avoided
a second red master run.

## Observed timings

- Single audit render (any stream): several minutes.
- All 45 audit streams via the single-pass driver: one load plus seconds of rendering.
- Coverage heatmap regeneration (13 models, 39 files): a few minutes in the pinned venv.
- Runtime Pareto regeneration (11 reports): minutes; final bytes identical to HEAD.

## Verification record

- Pinned environment: plotting library 3.10.1, numerical stack at the CI pins
  (numpy 2.2.5, pandas 2.2.3), installed from the two requirements files the CI install step
  uses.
- All seven CI freshness/check invocations re-run locally with their exact workflow command
  lines in that environment: every one exited 0.
- The full test suite had already passed in CI on the pre-repair tree, so the repair PR
  changes only artifact bytes.

## Privacy and scope provenance

Captured from one CI-repair session in a Python benchmark-telemetry repository. Repository,
organization, project, path, host, and pull-request identifiers are withheld per the privacy
policy; tool names and public version numbers are retained because they change execution.

A second case came from a weekly report pipeline session in a different repository. It supplied
the no-gate reproduction step and the per-report exclusion list. It is recorded below without
identifiers.

## No-gate case: a one-off figure script is not the source of truth

The report commits 15 figures, one PDF, and the figure generator. Ten figures were revised by a
temporary script that was never committed. The committed generator still used a six-color palette
with solid lines, a two-series area chart, and a registry of 17 figures.

A clean run of the committed generator reproduced the old visuals. It also emitted the two figures
that the report had excluded. The revised images existed only as files, so the next pipeline run
would revert them. A reviewer found this and blocked the change.

Repair steps:

1. Port every rendering rule from the temporary script into the committed generator: a unique
   color, marker, line style, and bar hatch for each series; stacked per-model bars where the
   report shows a model mix; log axes where the report says log; the same population filter that
   the prose states.
2. Add a report-level exclusion list. Keep the legacy figures registered for older reports, and
   skip them only for the report that omits them.
3. Regenerate, then copy the report directory to an empty temporary directory and run the
   generator there. Compare each output with the committed file.

Generalized verification pattern:

```bash
tmp="$(mktemp -d)"
cp -a <report-dir> "$tmp/report"
<generator> --report-dir "$tmp/report"
for file in "$tmp/report/assets"/*; do
  cmp "$file" "<report-dir>/assets/$(basename "$file")"
done
```

Observed result: the clean run produced 15 figures and skipped 3. All 15 PNGs were byte-identical
to the committed assets. A run without the exclusion list produced 17 figures, so the older
report kept its registered figures. The test suite stayed at 16 passing tests.

The same review found a prose label that named one cluster while the mean pooled rows from a
second cluster whose rows were zero. The figure already filtered to the named cluster, so the
figure and the sentence disagreed. The repair filtered the rows where the statistic is computed.
A generator must apply the same population filter that the label states.

## Model-field change branch (added 2026-12-01)

- A change added optional fields to a public status dataclass. The repository
  exports the dataclass's JSON schema as a checked-in generated output.
- The test suite stayed green, and CI failed deterministically at the schema
  freshness step with a message of the form "generated schema outputs are not
  current". The build was otherwise green, which makes this failure class easy
  to misread as flakiness; it is not.
- Recovery followed the main entry: run the export script without `--check`,
  re-run the exact CI check to exit 0, and commit only the regenerated
  outputs. The diff was purely additive: new optional property lines, no
  removals, no type changes.
- The model definition is a generator input, so a field addition is an input
  change even though no data file, digest, or rendered asset is involved.

## Recipe re-pin consumer refresh (generalized)

A reviewed recipe or manifest re-pins a measured upstream source (for example a
measured engine source commit). The consumers that bind the pin are
hand-maintained records — a cookbook's upstream-source binding, embedded
records, and documentation — and they are not generated. The reload discipline
differs from the generated-artifact case:

- The refresh is a tree-wide grep for the old value (for example, the full
  commit SHA), not a generator invocation. Enumerate every consumer before
  the re-pin, then update them all in the same change.
- Then verify the binding check runs clean — the plan-time gate for the
  re-pinned recipe must accept every consumer. A green test suite does not
  exercise that gate.
- A refusal with a clear mismatch message (for example `runtime_revision does
  not match the --source revision`) is the gate working, not drift to bypass:
  fix the consumer, never the gate.
