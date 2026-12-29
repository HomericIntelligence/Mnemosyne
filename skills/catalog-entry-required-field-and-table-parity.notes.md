# Notes: Catalog Entry Required Fields and Consumer-Table Parity

Supporting evidence for
[catalog-entry-required-field-and-table-parity](catalog-entry-required-field-and-table-parity.md).
The main entry holds the rule; this file holds measurements, commands, and
generalized outputs.

## Source case

A change added 13 entries to a serving-configuration catalog that is a
directory of YAML files. Two of the new entries omitted a per-entry field that
the schema marks optional. The repository also had a shipped installer script
with a literal table that maps each served model name to a per-model limit.
Several tests read the whole catalog:

- one test loaded every catalog file and asserted that each entry names a
  context length;
- one test extracted the per-model limit table from the installer script and
  compared it with the catalog, so the table and the catalog had to agree in
  both directions;
- a pre-existing test family checked generated schemas exported from the
  config model.

Schema validation passed for all 13 files because the missing field was
optional in the schema. The first hosted run failed in a test shard with:

```
FAILED <catalog-test>::<test_name> - AssertionError: <entry>.yaml names no context_length
```

The field was added to the two entries. The same test then failed on the
table comparison, which reported 13 keys present in the catalog and absent
from the script table. The script table also needed one row per entry.

## Where the value came from

The recipe comments in the two entries claimed that the source checkpoint
declared no maximum context length, so the field was omitted. The pinned
checkpoint config did declare the value:

```json
{
  "text_config": {
    "model_max_length": 1048576
  }
}
```

The value was nested under `text_config` at the top level of the config. A
search for a top-level key alone would have missed it. Reading the config at
the pinned revision showed that both comments were stale and that the field
was present.

## Measurements

| Fact | Value |
| --- | --- |
| Catalog files in the tree after the change | 35 |
| New entries added by the change | 13 |
| New entries that omitted the catalog-wide required field | 2 |
| Missing rows in the shipped consumer table after the catalog fix | 13 |
| Hosted test shards failing from the catalog-wide test in the first run | 1 |
| Derived schema outputs needing regeneration | 0 |

## Commands that found the contract

```bash
# Find directory-wide tests: a test that opens the catalog directory or globs it.
rg -n '<catalog-dir>|glob\("\*\.yaml"\)' tests/

# Run the catalog test file and read the first assertion message.
<test-runner> <catalog-test-file>

# Find shipped tables keyed by catalog entries.
rg -n '<entry_name_or_shared_field>' scripts/ src/ templates/

# Read the pinned source config and search the whole document for the field.
<fetch the config at the pinned revision> | grep -n '<field>'
```

## Repair steps from the source case

1. Add the required field to the two entries using the value from the pinned
   checkpoint config.
2. Add one row for each of the 13 new entries to the shipped table in the
   installer script, in the table's sorted order and format.
3. Correct the two recipe comments so that they state the pinned value instead
   of claiming absence.
4. Re-run the catalog test file and the installer test file.

## Companion checks to run

The same change also had two other failure families that were separate causes:

- the test-tier inventory rejected a new test module as unclassified (covered
  by [ci-test-partition-new-modules](ci-test-partition-new-modules.md));
- the lint gate failed because the new guard read a retired config key through
  the model (covered by
  [retired-config-key-silent-drop-resurrection](retired-config-key-silent-drop-resurrection.md)).

They share the trigger (adding catalog files or a test for them) but not this
failure mode. Record each root cause separately.

## Privacy screen

No repository, organization, product, model name, internal path, or issue
identifier is copied here. The field name `context_length` and the value
`1048576` are kept because they show the nested-config and optional-schema
branch. The commands and outputs use placeholders for the catalog paths,
script names, and test names.