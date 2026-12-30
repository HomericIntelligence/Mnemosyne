---
name: tolerant-reader-cross-version-records
description: "Choose strict or tolerant parsing, path-level versioning, or predecessor-value preservation for a record that crosses release boundaries. Use for additive or breaking schema changes, deployed strict readers, current-reader path selection, deferred relative paths, or a global runtime policy that replaces per-record values while older readers still enforce them, or when a writer starts to send new values in an existing field that an older reader can reject or skip."
category: architecture
date: 2026-12-30
version: "1.5.0"
user-invocable: false
tags:
  - schema-evolution
  - tolerant-reader
  - extra-forbid
  - extra-ignore
  - pydantic
  - rollout-skew
  - schema-version
  - backward-compatibility
---

# Tolerant Reader for Cross-Version Records

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop an additive or breaking record change from breaking older readers, make current readers select the versioned record while a predecessor projection remains, and preserve predecessor runtime semantics when policy authority moves. |
| **Outcome** | Successful. Tolerant parsing handles additive fields. Path-level versioning keeps the predecessor shape at the original path for older strict readers. Current readers select the versioned sibling and anchor deferred paths. A policy migration preserves exact predecessor values, validates shared writes against both generations before publication, and keeps legacy writer scope and atomicity. |

## When to Use

- A client command fails to parse a status or metadata record that a newer service wrote. The error is a strict-schema one, for example "Extra inputs are not permitted" from a model with `extra="forbid"`.
- The failure started after a service added one optional field.
- A new writer removes required fields or adds fields that a strict older reader forbids, and that reader is already deployed and cannot be rebuilt before the writer rolls out.
- A current reader accepts the predecessor path, a symlink alias, or a relative name, and both the predecessor projection and the versioned record exist. The reader must resolve to the versioned record before it selects identity, credentials, or endpoint state.
- A selected record path is stored in a generated helper, plugin, refresher, or scheduled job. That consumer can run later from a different working directory.
- One global runtime policy replaces per-record limits, but a supported older release still reads and enforces the predecessor values. A shared floor, offset, or other dependent field can also change under either release.
- A writer starts to send values that it did not send before in an existing field: a step larger than one, a new enum member, zero, or null. The field names and types do not change.
- You design or review a model that reads a persisted or published record. The writer and the reader ship on different schedules.

Do not use this entry for a record that has one release owner for both sides, or for input from an untrusted caller that must fail closed.

## Verified Workflow

### Quick Reference

```python
class RecordView(BaseModel):          # read side of a cross-version record
    model_config = ConfigDict(extra="ignore")
    ...                               # keep identity and integrity validators
```

```text
predecessor path or alias
  -> resolve one symlink level
  -> prefer a regular versioned sibling beside the target
  -> else keep the predecessor path
  -> anchor the selected path before a deferred consumer stores it
```

### Suggested Approach

1. Find the cause. A closed model (`extra="forbid"`) sits on the read side of a record that other versions share. The writer and the reader roll out separately, so each added field breaks every older reader.
2. Decide by the kind of change:
   - Additive field, existing meaning unchanged: set `extra="ignore"` on the read model.
   - Meaning, type, or unit of an existing field changes: ignoring is not safe. Bump `schema_version` and make the reader reject or branch on versions it does not know.
   - New values in an existing field, meaning unchanged: "same fields" does not prove compatibility. Read the value checks of each reader. See "New Values in an Existing Field".
   - A breaking change meets deployed strict readers that cannot be rebuilt: keep the predecessor shape at the original path, publish the new schema under a distinct versioned path, and make current readers use the new path. Tolerance in a future reader does not repair an older deployed reader. Path-level versioning needs both a writer rule and a reader rule.
3. Keep strict models for writes. Keep strict models for records that have no cross-version reader.
4. Keep the identity and integrity validators on the tolerant model (record identity, digest, required fields, value ranges). Tolerance applies to unknown names only.
5. Add one behavior test: a record with an unknown field parses, and every known field keeps its value. When you use path-level versioning, parse the predecessor projection with a strict older reader and the new record with the current reader. Also publish both records for every current reader, select the predecessor path and its alias, and assert that identity resolution uses the versioned record. Assert that the predecessor bytes do not change when no shared field changes. For additive-field tolerance, do not pin a preferred configuration value; the predecessor-policy tests below assert preservation behavior instead.
6. State the rollout limit. A reader that is already deployed keeps failing until it is rebuilt or replaced. The fix protects only later releases.

If the writer owner can delay the new field, that is an optional extra step. It does not replace the read-side fix.

### New Values in an Existing Field

A reader can enforce a value rule that the schema does not show, such as a rule between two fields.

1. Find each reader of the field, also the deployed releases. Read its value checks, not only its model.
2. Find what the reader does with a rejected item. The worst case is a skip with no log inside a batch that still gets a success answer: the writer deletes its queued copy, and the data is lost with no signal.
3. Choose one: send only values that every supported reader accepts, or upgrade every reader before the writer.
4. If you split one large change into several small records, give each record its own identity. A queue or a store that removes duplicates by an identity taken from the parent change keeps only the first one.
5. Test the writer output against the rule of the older reader: each record passes the rule, and the identities are unique.

```python
# Deployed reader: skips the item, and still answers success for the batch.
if action == "up" and to != start + 1:
    continue
# Writer: record one large step as unit steps, each with its own identity.
for count in range(start, target):
    emit(event_id=next_id(), action="up", start=count, to=count + 1)
```

### Predecessor Values and Shared Writes

A predecessor projection preserves more than a schema when an older reader still enforces the values. A new global default, conversion, or limit is not a source for those values.

1. Capture the exact accepted predecessor values from the predecessor record or its installed source before the first current-generation write. Keep those values unchanged in later compatibility projections. Never derive them from the new global policy.
2. Keep the authorities separate. Current readers ignore predecessor policy fields. Older readers never receive the current policy as a replacement value. A fresh current-only deployment emits no predecessor projection.
3. Validate every shared-field write against both the current contract and the exact predecessor contract before one atomic publication. Include direct writes, unset operations, and changes to dependent floors or offsets. A refusal publishes nothing and leaves both generations on the previous valid record. Do not silently remove one member of a required pair or clamp a predecessor constraint.
4. If the current contract permits a value that the predecessor contract cannot represent, either refuse a shared write before side effects or use an explicitly versioned separate field. Do not force the predecessor projection to represent the current value. Current-only zero, sub-unit, and below-floor policy values do not rewrite predecessor records.
5. Start each later compatibility write from the actual record, including changes made by an older writer. Preserve the predecessor policy values while applying a valid shared-field change. Current readers use their tolerant last-good behavior for an invalid current candidate; they do not modify the old record to make it acceptable.
6. Keep a deprecated writer or command record-scoped, with its predecessor validation and atomic grouped write. Do not translate a record-scoped operation into a write to the new global authority. For a new record that an older release must consume, initialize its compatibility values under the predecessor contract and validate them before any publication or other side effect.

Test both real generations in each direction. Cover older and current writers, intermediate publication states, exact preserved values, zero and sub-unit current values, dependent floors above preserved limits, and rejected writes with no side effects. Assert unchanged predecessor bytes when no shared field changes. For an authorized shared-field write, assert that the structured diff contains only that shared change and the preserved policy values.

### Reader Path Selection

A writer-side projection is not sufficient. A current reader that still selects the predecessor path reads a record without the current identity fields. The reader then fails, or it selects the wrong credentials.

Apply these rules at every current reader boundary:

1. Treat the predecessor path, its symlink alias, and a bare relative name as selectors for the same logical record.
2. Resolve a selected predecessor path to a regular versioned sibling beside the predecessor target when that sibling exists. Resolve one symlink level without a canonical-path utility that the host may not provide.
3. Keep the selected predecessor path when the versioned sibling is absent. This preserves a predecessor-only deployment.
4. Anchor a selected path that can outlive the reader process. Make it absolute, or resolve it at read time against a stable base. A filename rewrite that keeps a relative path is not a stable canonical value. Generated helpers, plugins, refreshers, and scheduled jobs are deferred consumers.
5. Apply the selection and the anchor before selector conflict checks and after every lazy path assignment, including refresh and fallback writers. Apply the anchor before a deferred consumer stores the path.
6. Compare the resolved paths in conflict guards. Equivalent predecessor and versioned selectors must agree. An unrelated path must still fail before side effects.
7. Do not infer identity from a cluster, environment, status record, or the only available credential profile. Selection changes the path. Identity still comes from the selected record.
8. Test every reader boundary with both records, the alias, a custom name, a predecessor-only deployment, and unchanged predecessor bytes. Execute each generated consumer from a working directory other than the selection directory.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Keep forbid on both sides | Treat the strict error as proof that the writer is wrong. | Every additive field repeats the failure for each older reader. | Strictness belongs on the write side. |
| Call a record compatible because its fields did not change | A writer began to send steps larger than one; the change was described as "readers use the values only". | The deployed reader accepted a step of exactly one, skipped larger steps with no log, answered success, and the writer deleted its queued copies. Review of the reader code found it before release. | Read the value checks of each reader before you state compatibility. |
| Ignore on a changed field | Rely on `extra="ignore"` after a field changed meaning. | The old reader parses the value and uses the wrong meaning without an error. | Bump `schema_version` for meaning changes. |
| Expect an immediate cure | Fix the model and assume that all clients recover. | Deployed readers still contain the closed model. | Report the rollout limit and the rebuild need. |
| Publish a breaking record at the original path | Replace the record with a new schema and expect older strict readers to adapt. | Missing required fields and forbidden extra fields make the deployed client fail at startup. | Keep a predecessor projection at the original path and publish the new schema under a versioned path. |
| Derive predecessor values from the new policy | Recompute old per-record limits from one global runtime budget. | The older reader accepted different values. The projection caused unintended scale-in or rejection, and some current values had no valid predecessor representation. | Preserve exact accepted predecessor values and keep the two policy authorities separate. |
| Validate a shared write only for the current reader | Accept a floor change or unset that was valid under the global policy, then publish it beside a preserved predecessor limit. | The older reader rejected an unpaired record or a dependent floor above its preserved limit. An intermediate document exposed the invalid state. | Validate both generation contracts before one atomic publication; a refusal publishes nothing. |
| Translate a legacy record write into a global write | Route a deprecated record-scoped command to the new global authority. | The operation changed other records and lost its predecessor validation and grouped-write semantics. | Keep the compatibility adapter's original scope, validation, and atomicity until it retires. |
| Writer-side projection only | Keep the predecessor path for old readers and assume current readers will find the versioned path. | Current readers still selected the predecessor path, read a record without the current identity field, and failed with an empty selector. | Path-level versioning needs a reader-side selector that prefers the versioned sibling at every boundary. |
| Resolve only absolute selectors | Canonicalize an absolute predecessor path but leave a symlink alias or a bare relative name unchanged. | A reader that selected the name from the record directory still read the predecessor record and missed the versioned sibling. | Resolve the symlink target and guard the no-directory case. Test the bare relative form. |
| Persist the relative target | Resolve a bare relative predecessor name to the versioned sibling and store that relative path in a generated helper, plugin, or refresher. | The consumer ran later from another directory, could not open the record, and selected an empty identity. | A path selector is not complete until its stored value is stable outside the selecting process's working directory. Anchor the path or resolve it at read time. |

## Results & Parameters

### Configuration

```yaml
read_side_cross_version_record:  {extra: ignore, validators: keep}
write_side_or_single_owner:      {extra: forbid}
existing_field_meaning_changed:  {action: bump schema_version}
existing_field_new_values:       {action: read_reader_value_checks, then: send_accepted_values_or_upgrade_readers_first}
breaking_change_with_deployed_strict_reader:
  original_path: predecessor_shape
  new_path: versioned_record
global_policy_replaces_record_values:
  predecessor_values: preserve_exact_accepted_values
  current_reader: ignore_predecessor_policy
  older_reader: never_substitute_current_policy
  shared_write: validate_both_before_one_cas
  rejected_write: publish_nothing
  legacy_command: preserve_scope_validation_and_atomicity
  fresh_current_only: emit_no_predecessor_projection
current_reader_selection:
  predecessor_path: resolve_versioned_sibling
  symlink_alias: resolve_target_then_sibling
  bare_relative_name: resolve_then_anchor
  versioned_sibling_absent: keep_predecessor
  deferred_consumer_path: anchor_before_persist
  conflict_check: compare_resolved_paths
  lazy_assignment: resolve_again
```

### Expected Output

- A new optional field in the record no longer breaks a rebuilt reader.
- The unknown-field test passes and known fields are unchanged.
- Every current reader selects the versioned record when it exists, including from the predecessor path, a symlink alias, and a bare relative name.
- A generated consumer that stores the selected path runs correctly from another working directory.
- A predecessor-only deployment keeps the predecessor path.
- The predecessor projection keeps its bytes when no shared field changes and remains valid for older strict readers.
- A global-policy change leaves every accepted predecessor policy value unchanged, and current-only values never leak into older records.
- A shared-field change is valid for both generations before publication. A rejected change leaves no intermediate or partial record.
- A deprecated record-scoped writer keeps its validation, scope, and grouped atomic write.
- The report names the older readers that still fail.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Anonymized service and client | A client status command rejected a record after one optional field was added. | The read model changed to ignore unknown fields. |
| Anonymized deployed service | A new publisher replaced a discovery record with a schema that removed required fields and added fields forbidden by a deployed strict reader. | The original path kept the predecessor projection and a versioned path carried the new schema. |
| Anonymized multi-reader setup | Dual public records, a root alias, and a schema-2 credential profile keyed by deployment identity. | Current readers selected the predecessor path and failed with an empty identity. The reader-side resolver preferred the versioned sibling at every boundary, including the alias and a bare relative name. The predecessor bytes stayed unchanged. |
| Anonymized generated consumer | A reader selected a bare relative predecessor name at install time and stored the resolved versioned path in a generated helper. | The helper worked from the selection directory but failed from another directory with an empty identity. The observed failure adds the anchor requirement to the reader-side resolver. |
| Anonymized runtime-policy migration | One global budget replaced per-record limits while two supported predecessor releases still consumed paired limits and dependent floors. | Verified CI and real-predecessor behavior tests preserved exact old values, rejected invalid shared writes before publication, retained legacy command scope, and kept the current global authority independent. |

## References

- [Related entry on additive fields and identity digests](descriptor-digest-readmission-additive-fields.md)
