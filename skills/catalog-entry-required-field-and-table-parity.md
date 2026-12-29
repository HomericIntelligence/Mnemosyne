---
name: catalog-entry-required-field-and-table-parity
description: "Add entries to a glob-enumerated configuration catalog only after satisfying its directory-wide tests and updating every shipped table keyed by the same entries. Use when: (1) a new catalog file passes schema validation but a directory-wide test rejects a missing field, (2) a shipped script or operator table duplicates a per-entry value and a parity test compares it to the catalog, or (3) a comment or sibling entry claims a source field is absent."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - catalog-wide-test
  - glob-enumerated
  - optional-schema-field
  - required-field
  - consumer-table
  - parity-test
  - new-entry
  - pinned-metadata
  - nested-config
---

# Catalog Entry Required Fields and Consumer-Table Parity

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Add a new catalog entry that satisfies the catalog's cross-file tests and every shipped table keyed by the same entries, in one change. |
| **Outcome** | Successful. The first hosted run failed one directory-wide field test and one parity test for missing table rows; the corrected head passed both and merged. |

A catalog is a directory of per-entry files, for example recipes, profiles, or
manifests. A per-file schema checks one file at a time. Consistency lives in
tests that enumerate the whole directory. Those tests can require a field that
the schema marks optional, enforce unique keys, or compare the catalog against
a shipped table that maps each entry to a value. A schema-valid entry can
still fail these tests.

## When to Use

- You add one or more files to a directory that a test enumerates with a glob.
- A directory-wide test fails with `<entry> names no <field>`, although the
  schema accepts the file.
- A shipped script, template, or operator table maps catalog entries to values
  and a test compares that table with the catalog.
- You must fill a field from the source artifact that the entry pins.

## Verified Workflow

### Quick Reference

```bash
# 1. Find directory-wide tests before you write the entry.
rg -n '<catalog-dir>|glob\("\*\.(yaml|json)"\)' tests/

# 2. Run the catalog test file. It names the entry and the missing field.
<test-runner> <catalog-test-file>

# 3. Find every shipped table keyed by the catalog entries.
rg -n '<entry-key-or-field>' scripts/ src/ templates/

# 4. Read the value from the pinned artifact, including nested blocks.
<fetch the config at the pinned revision>   # search the whole document
```

### Suggested Approach

1. Read the catalog contract as a set, not per file. Locate the tests that
   mention the catalog directory or a glob pattern. List the requirements they
   add beyond the schema: fields that are optional in the schema, key
   uniqueness, label conventions, and parity with external tables. Run those
   tests before the push.
2. Treat `names no <field>` as a required field. A schema marks a field
   optional when old entries can omit it. A directory-wide test can still
   require the field on every entry, and its assertion names the missing field.
   Do not relax the test and do not copy an older entry that lacks the field.
   Fill the field.
3. Read the value from the artifact that the entry pins. Use the pinned
   revision, not an older sibling entry and not a comment. The value can live
   in a nested block of the source config; search the whole config document for
   the field name. Verify any comment that says the field is absent, because a
   stale comment can state the opposite of the pinned config.
4. Update every shipped table keyed by the entries in the same change. Search
   scripts, templates, generated documentation, and operator tables for the
   entry names or the per-entry field. A shipped table can repeat the value or
   map each entry to a limit, flag, or path. A directory-wide parity test
   compares the table with the catalog. Add one row per new entry, keep the
   table's existing order and format, and run the parity test. Do not edit
   generated tables by hand; run their exporter.
5. Regenerate derived artifacts in the same change. When the new field feeds a
   JSON schema, documentation table, or client file, run the exporter and its
   check mode; see
   [model-change-requires-generated-artifact-regeneration](model-change-requires-generated-artifact-regeneration.md).
6. Run the catalog test file and the parity test after the edits. Report the
   commands and the results. If a test fails on an unchanged entry, classify
   that failure before you change the entry.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Add only schema-valid fields | Wrote new catalog files that passed schema validation, with the optional field omitted | A directory-wide test failed with `<entry> names no <field>`; the schema contract did not include the set-level requirement | Find and run directory-wide tests before the push; schema optionality is not the catalog contract |
| Trust the sibling comment | Kept the field out because an older recipe comment said the source declares no such value | The pinned source config declared the value in a nested block, so the comment was wrong and the field was required | Read the pinned source artifact directly, including nested blocks; verify comments that claim absence |
| Update only the catalog files | Added the new entries and left the shipped table unchanged | The parity test failed with every new key missing from the table | Search for tables keyed by the catalog entries and update them in the same change |

## Results & Parameters

### Configuration

```yaml
# Catalog entry. The field is optional in the schema but required by the
# directory-wide test. The value comes from the pinned source artifact.
entry: example-model
context_length: 1048576
```

```text
# Shipped consumer table: one row per catalog entry, in the catalog's order.
example-model=1048576
```

### Expected Output

- The directory-wide test passes for every new entry.
- The consumer-table parity test passes with one new row per entry.
- Derived schema or documentation outputs are current and the exporter check
  exits 0.
- New entries carry the required field; no older entry is edited to accept the
  new entry.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python serving-configuration repository | 13 new entries; a directory test required a per-entry field and a shipped installer table needed 13 rows. The first hosted run failed both; the corrected head passed and merged. | Counts, commands, and generalized outputs in [notes](catalog-entry-required-field-and-table-parity.notes.md) |

## References

- [model-change-requires-generated-artifact-regeneration](model-change-requires-generated-artifact-regeneration.md) — exporter and check-mode workflow for a changed model field
- [ci-test-partition-new-modules](ci-test-partition-new-modules.md) — another directory-wide inventory gate that rejects an unclassified file
- [retired-config-key-silent-drop-resurrection](retired-config-key-silent-drop-resurrection.md) — sibling lesson from the same change about a key that the loader drops