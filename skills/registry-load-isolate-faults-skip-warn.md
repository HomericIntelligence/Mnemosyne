---
name: registry-load-isolate-faults-skip-warn
license: BSD-3-Clause
description: "Isolate per-record faults in a multi-record authority registry load: skip and warn for records a request does not need, refuse concisely for the record it does, and surface every skipped record. Use when one corrupt registry entry or configuration file blocks consumers or triggers a packaged fallback, when a tolerant reader drops a malformed selected record, when a cached skipped or degraded set is stale, or when a raw validation dump reaches end users."
category: architecture
date: 2026-11-23
version: "1.2.0"
user-invocable: false
tags:
  - registry
  - fail-closed
  - degraded-state
  - skip-and-warn
  - error-isolation
  - loader
  - health-surface
  - authority-data
  - validation-dump
  - config-fallback
  - selected-record
  - stale-state
  - operator-boundary
---

# Registry Load: Isolate Faults, Skip and Warn, Keep Refusals Scoped

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-23 |
| **Objective** | Keep a set of authority records usable when one record is invalid, without weakening any trust boundary. |
| **Outcome** | Operational. A defect review reproduced the whole-set block twice at the reviewed revision of a multi-binary CLI service: one record with one wrong field, and one malformed file, each blocked every command for every user. The isolation repair is designed and tracked. A later merged operator-path change applies the selected-record rule: it probes the current selected path, refuses a present-but-unusable record before a packaged fallback, and keeps the tolerant reader for running components. |
| **Verification** | verified-ci for the merged selected-record operator-path rule; verified-local for the original multi-record registry repair design. Treat the original load-loop details as design guidance until that repair lands. |

## When to Use

- A loader validates every record of a set (registry entries, inventory files, profiles) inside one loop, and the first invalid record raises out of the load.
- One malformed or mis-edited record blocks every command, job, or consumer, including the ones that need none of that record's authority.
- End users see a raw library validation dump: multi-line parser output, a truncated record repr, or a link to the library's error documentation.
- You must decide where fail-closed ends and degraded service starts for a set of records.
- You are reviewing a loader change and must keep the recovery path observable.
- A tolerant reader warns and drops a malformed selected record, and a consumer can fall back to a packaged, cached, or default copy.
- The same selected record is read by a tolerant running component and by an operator command that selects it by name.
- A consumer decides from a cached skipped or degraded set that can remain after the record is deleted or repaired.
- A selected record can be invalid, unreadable, non-UTF-8, oversized, deeply nested, a broken symbolic link, or a non-regular file.

## Verified Workflow

### Quick Reference

```text
1. Classify the fault before you choose the failure mode:
   per-record fault  -> isolate, skip, warn, continue
   set ambiguity     -> refuse the load (two valid records conflict)
   all records bad   -> refuse, with one bounded cause per record
2. Load each record independently. A fault skips that record, not the set.
3. Print one bounded warning per skipped record. No library dumps.
4. Run every request that needs no skipped record normally.
5. Refuse only the request that selects the skipped record, with one
   concise line: file, field, expected vs observed, remedy.
6. List skipped records in the health or status surface.
7. A skipped record grants no authority. Never use a partial record.
8. A skipped record is not an absent record. Never use a packaged,
   cached, or default fallback for a selected record that was skipped.
9. Probe the current selected path at the decision point. Do not base a
   later refusal decision on a cached skipped or degraded set.
10. Refuse a present-but-unusable selected record before the fallback with
    one bounded line and no side effect. Fall back only when it is absent.
11. Keep the tolerant reader for running components. Put the strict probe
    only in the operator command that selects the record. Catch every parse
    and read failure, including recursion or stack errors.
```

### Suggested Approach

1. Reproduce with the smallest bad record: change one field value in one
   registered file, then register a syntactically broken file. Record what
   every command prints and which consumers stop. A whole-set block with a
   library dump is the defect shape this rule repairs.
2. Split the load loop. Give each record its own validation step and catch
   the per-record fault there. Collect skipped records with their causes
   instead of raising out of the load. See
   [coded-rejection-boundary-catch-completeness](coded-rejection-boundary-catch-completeness.md)
   for how to split one exception family by cause at the boundary.
3. Bound every client-facing message. One line per skipped record: the file
   name, the one-line cause, and a statement that the other records stay
   usable. Do not render library exception objects, record reprs, or
   documentation links for end users.
4. Scope the refusal to the authority the request uses. A request that
   selects the skipped record, explicitly or through auto-resolution, gets
   the bounded one-line refusal and a nonzero exit. Every other request
   runs. Fail-closed protects the authority a request consumes; it does not
   stop unrelated work.
5. Surface the degradation. Add the skipped records and their causes to the
   status or health output that operators already read. A degradation that
   the health surface cannot see persists until a user reports it.
6. Keep the guards that make skipping safe. A skipped record provides no
   authority: no partially valid spec, no defaults filled from it, no
   silent repair. Ambiguity between two valid records still refuses the
   load, because a conflict between two authorities is not a simple
   per-file error. When every record fails, refuse with the bounded
   per-record causes; there is nothing left to select.
7. Keep the trust boundaries unchanged: canonical-path and no-follow
   checks, ownership and ancestor checks, and environment prohibitions stay
   strict. Do not widen a tolerant-read mode to cover this rule: tolerant
   read answers version skew between releases, not corruption. The two
   mechanisms stay separate.
8. Test each branch: skip-and-continue, the bounded warning, the scoped
   refusal, the all-invalid refusal, the valid-conflict refusal, and the
   status surface listing. When no status surface exists yet, the stderr
   warning is the minimum, and the surface item becomes the follow-up.
   When a fallback exists, also test the present-but-unusable refusal and
   the absent fallback.
9. For a fallback consumer, see "Skip Is Not Absence" below. Probe the
   selected path at the decision point. Keep the shared reader tolerant,
   and put the strict lookup only in the operator command that selects the
   record.

### Skip Is Not Absence

A consumer that falls back to a packaged, cached, or default copy must know
why the selected record is missing. Use the fallback only when the identity
is absent. If the selected identity exists but is skipped or unusable,
refuse the request before the fallback. A fallback after a skip is a silent
authority change, not a recovery.

Return skipped identities with the valid set so commands can report them
and so a decision taken from the same load can tell a skip from an
absence. Do not trust a skipped or degraded set cached by a long-lived
reader for a later decision. That set can stay stale after the file is
deleted, repaired, or changed again. Probe the selected path at the
decision point.

A present-but-unusable selected path is not absent:

- malformed or schema-invalid content, non-UTF-8 input, an oversized file,
  or a parse failure, including a recursion or stack error from deeply
  nested input;
- an unreadable file or an unreadable directory on the path;
- a symbolic link with no target, a target that is not a regular file,
  such as a directory or FIFO, or a missing file whose parent directory is
  a broken link.

Treat a selected file as absent only when the selected path has no entry
and no intermediate directory is a broken symbolic link. Follow a valid
symbolic link to a regular file.

Keep the tolerant reader for running components: those readers continue to
log and degrade. Add a separate strict lookup at the operator command that
selects the record, and run it before any tolerant read that would log a
second warning. Probe the current path directly (lstat on the selected
entry, stat on the target, then the parser probe). Convert every parse and
read failure to one bounded line that names the path and cause, exit
nonzero, and start no side effect such as a load or submission.

Test both branches together:

- selected identity skipped or present-but-unusable -> bounded refusal,
  fallback is not called, no side effect;
- selected identity absent -> fallback is used, and the result says so;
- stale degraded state from an earlier load does not cause a refusal after
  the file is deleted or repaired;
- broken selected and parent links, directory and FIFO targets, unreadable
  directories, invalid content, non-UTF-8 input, oversized input, and
  deeply nested input each produce one bounded line;
- bind the real strict lookup to the fixture directory instead of replacing
  it with a stub that returns a path, and assert at the caller boundary
  that the refusal prints one line and starts no side effect.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Whole-set fail-closed as a safety stance | Kept the one-loop load that refuses all records when one is invalid, on the grounds that authority data must be exact | The refusal stopped every consumer of every record, including requests that needed none of the bad record's authority | Fail-closed belongs to the authority a request actually uses. Unrelated sibling records degrade, warn, and recover when fixed. |
| Widen tolerant-read to absorb the bad record | Considered passing the tolerant flag to skip validation failures | Tolerant read ignores fields that a newer release wrote; it does not isolate a corrupt file, and it would hide real damage | Version skew and corruption are different failure modes with different mechanisms. Isolation is structural; tolerance is field-level. |
| Ship the library dump to users | Let the validation library render its own multi-line error with a truncated record repr and a documentation link | Users cannot act on it, it leaks the full record structure on every command, and it repeats for every consumer | Render one bounded line yourself: file, cause, remedy. Keep the detail in a log or diagnostic surface, not the user path. |
| Skip records silently | Considered dropping bad records without a warning or a status entry | The damage became invisible: consumers worked against fewer records and nobody knew which authority was missing | A skip is a state change. Warn once per run and list the skips where operators look. |
| Fall back after a skip | The tolerant loader dropped a malformed selected record, so the consumer found no record and used a packaged fallback copy | The command appeared to succeed with different authority, and the skip warning was easy to miss | A skipped selected record must refuse before the fallback. Return skipped identities from the same load, and probe the current path for a later decision, so the consumer can tell skip from absence. |
| Trust a cached skipped or degraded set for a later decision | Checked the tolerant reader's cached degraded paths before the fallback | Cached entries can stay after a delete, repair, or transient read failure; the check can refuse a recovered record or miss a new fault | Probe the current selected path at the decision point. Use cached state for reporting, not for a current refusal. |
| Make the shared tolerant reader strict for every caller | Weighed raising in the shared reader so the operator command would fail | Running components must degrade instead of fail closed, and unrelated callers must stay tolerant | Keep the reader tolerant and add a strict lookup only in the operator command that selects the record. |
| Collapse a broken link or unreadable directory into absence | Used a plain existence test that follows links and collapses read errors | A broken selected or parent link fell through to the packaged fallback; a directory or FIFO target could be read | Treat a broken link, a non-regular target, and an unreadable directory as present-but-unusable, not absent. |
| Catch only the expected parser error | Caught only the syntax error type from the parser at the strict probe | Deeply nested input raised a recursion error and escaped as a traceback | Catch all parse and read exceptions at the probe and render one bounded line. |
| Replace the strict lookup in caller tests | Patched the lookup seam with a stub that returned a path | The caller tests no longer exercised the strict probe, so a regression to tolerant behavior stayed green | Bind the real strict lookup to the fixture directory and keep caller-level refusal and fallback tests on it. |

## Results & Parameters

### Configuration

Shape of the isolated load loop:

```python
entries, skipped = [], []
for name in manifest.records:
    try:
        entries.append(load_record(directory / name))
    except RecordError as error:
        skipped.append((name, bounded_cause(error)))  # one line, no reprs
warn_once_per_run(skipped)   # stderr: file, one-line cause, set stays usable
validate_set(entries)        # ambiguity between valid records still refuses
```

Shape of the selected-path probe for a fallback consumer:

```yaml
selected_record_probe:
  fallback_when: selected path is absent with no broken directory link
  refuse_when: present but malformed, unreadable, non-regular, or broken link
  probe: current path at decision time; not cached skip or degraded state
  runtime_reader: tolerant (log and degrade)
  operator_lookup: strict (nonzero exit, one bounded line, no side effect)
  parse_faults: catch all, including recursion or stack errors
  test_seam: real strict lookup bound to the fixture directory
```

### Expected Output

- One stderr line per skipped record: `warning: skipped <file>: <one-line cause>; the other registered records stay usable`
- Every command that needs no skipped record: normal output, normal exit code
- A command that selects the skipped record: one refusal line naming file, field, expected vs observed, and remedy; nonzero exit
- The status or health surface: a list of skipped records with their causes
- No library exception text, no record reprs, no documentation URLs in any user-facing message
- A present-but-unusable selected file: one bounded line naming path and cause; nonzero exit; fallback, load, and submission not called
- A genuinely absent selected file: packaged fallback used, and the result says so
- Stale degraded state from an earlier read: no refusal after the file is repaired or deleted

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A multi-binary CLI service (private deployment) | Registry-load defect review at the reviewed revision, 2026-11 | Reproduced the block with one wrong field and one malformed file; the same shape appeared in the client registry, an administrator inventory, and a launch preflight. Repair designed and tracked; see [notes](registry-load-isolate-faults-skip-warn.notes.md). |
| A CLI operator path with a tolerant configuration tree and a packaged fallback (private deployment) | Merged operator-path strict probe, 2026-11 | A malformed selected configuration file was refused with one bounded line before load or submission; an absent file still used the packaged fallback; focused tests and required checks passed. See [notes](registry-load-isolate-faults-skip-warn.notes.md). |

## References

- [Coded Rejection Boundary: Catch Every Type the Call Raises](coded-rejection-boundary-catch-completeness.md) — split one exception family by cause at the boundary
- [Explicit Config Path Must Fail Closed; Auto-Discovery May Fall Through](config-explicit-path-fail-closed.md) — the single explicit path keeps fail-closed; this rule adds the multi-record dimension
- [Registry Map: Total Lookup, Empty Writer, Silent Fallback](registry-map-total-lookup-silent-empty-fallback.md) — the publication-completeness counterpart for per-key entries
- [Runtime Component Checks Degrade, They Do Not Stop](runtime-component-checks-degrade-not-stop.md) — keep running components tolerant; refuse only at the operator or request boundary
- [Slurm Explicit Grant Placement for Shared Work](slurm-explicit-grant-placement-for-shared-work.md) — the same present-invalid versus absent rule for owner placement records
