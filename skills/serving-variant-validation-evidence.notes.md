# Notes: Serving Variant Validation Evidence Binding

Supporting evidence for `serving-variant-validation-evidence.md`. The main
entry carries the decision rules. These notes carry privacy-safe campaign and
review evidence. Cluster names, model names, host names, repository names,
issue identifiers, job identifiers, and internal paths are generalized.

## Campaign matrix

A validation campaign covered four configured serving views: two clusters
times two engines. Each view was resolved from a production cookbook or recipe
resolver and an engine adapter, then compared with the live launch and the
production rendered launch. Every cell passed launch checks, chat, tool-call,
prompt rendering, and a bounded smoke request.

The initial records were insufficient for a full validation claim in three
ways found in review:

- The launch records did not yet separate the specification command from the
  applied command in a way that made port substitutions visible.
- One cell selected a free port because the specification port was occupied on
  a shared node. The report still described the port assignment as fixed.
- The active-speculation cells did not all carry per-run measured acceptance.
  One cell was described as not scraped or was compared against a reference
  value from another run.

A follow-up updated the records and report:

- Specification and applied launch fields were separated. Three cells had
  applied argv and environment equal to the specification. The cell with the
  occupied specification port recorded both ports, the free-port assignment
  mode, and an exact-match flag of false; its applied argv differed only at
  the port token.
- Two active-speculation cells scraped an engine acceptance counter before and
  after the benchmark window and recorded the delta formula, overall value,
  and per-engine values.
- One active-speculation cell parsed decode-batch log entries in the window
  and recorded the overall mean and per-rank means. The follow-up added
  per-rank entry counts so the weighted overall mean was reproducible; the
  unweighted mean of the rank means did not match the overall value because
  the counts differed.
- One cell ran a cluster-limited view that omitted speculation at validation
  time. The record marked acceptance as not applicable, named the
  validation-time limitation, and noted that separate work restored the flags
  on that cluster after the job. The old job was not presented as evidence for
  the restored view.

## Review findings resolved

- The first follow-up review found a stale sibling qualification field that
  still said speculation was omitted without the validation-time and later-
  restore qualifiers used in the record note and report. The next revision
  updated the qualification field.
- A reviewer noted that the overall mean from unequal per-rank samples was not
  reproducible from the committed record. The next revision stored the
  per-rank counts.
- The review environment did not mount raw cluster artifacts. It verified
  arithmetic, schema, record consistency, and cross-document references from
  the committed records; raw artifact verification stayed a stated limit.

## Validation in the delivery session

- `uv run --locked --offline python scripts/validate_plugins.py`: `Valid:
  1289/1289`.
- `uv run --locked --offline python scripts/check_pii.py`: no direct PII
  patterns in tracked text files.
- Focused policy, validator, schema, frontmatter, consolidation, and PII tests:
  `131 passed`.
- `npx markdownlint-cli2` on the new main file and notes: `0 issues`.
- Limit: the delivery session did not mount raw cluster artifacts and ran no
  live cluster job. The entry is generic guidance, and CI owns the full test
  suite.

## Privacy screening applied

- Cluster, engine, model, host, repository, issue, and job identifiers removed.
- No internal paths, credentials, addresses, or raw benchmark values copied.
- Measurements generalized to the comparison shape and the weighted-mean
  failure, not the private operating point.
