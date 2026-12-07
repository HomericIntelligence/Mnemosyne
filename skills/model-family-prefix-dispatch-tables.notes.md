# Model Family Prefix Dispatch Tables — Notes

Supporting evidence for the main entry. These notes are not part of normal retrieval.

## Source case (generalized)

A benchmarking wrapper for a two-generation model family kept a table that mapped a model id
to a per-family sweep driver script. The table was keyed on the bare family name, so every
first-generation id matched the second-generation driver and silently executed it. The
second-generation driver carries generation-scoped campaign constants and engine flags, so
first-generation runs would have used incompatible settings with no exception raised.

## Finding to fix map

| Class | Defect at head | Fix | Verification |
| --- | --- | --- | --- |
| Prefix-overmatch | The dispatch table was keyed on the bare shared family name, so a first-generation id matched the second-generation driver. | Key the table on the generation boundary prefix (e.g. `generation-2`, never `family-name`). The first-generation id then misses the table and falls through to the existing missing-resolution fallback. | Positive case: the intended generation resolves to its intended driver (file exists). Negative case: every other first-generation id resolves to status `missing` — never to a same-prefix driver. Assert both in the same test file that covers the table. |
| Fallback blind | The fallback path (segment-split `<id>.split("-", 1)[0]` then `<segment>_driver.py`) would return a driver file if one existed for the segment; a first-generation id's segment-derived filename did not exist, so the status stayed `missing` and the run would not have started silently. | Keep the fallback honest: never substitute a best-effort driver for an unmatched id. Assert the negative case so a future driver file name cannot re-route first-generation ids. | Same guard test; the negative assertions fail if the segment file is added later. |

## Harness pattern that proved the branch

1. Read the dispatch path top to bottom: explicit-path branch, table loop (`startswith`), and the
   segment fallback. Note which files exist on disk — a fallback that lands on a nonexistent file
   is honest (explicit missing status), not a defect.
2. Add one positive assertion for the intended generation and one negative assertion per other
   family member, in the same guard test that already covers the table.
3. Run the focused test file only (`pytest tests/test_<wrapper>.py -q`). Do not run the full suite.
4. Diff the change: one table key, no other code, no model-id renames, no parser changes, no
   documentation edits. That is the expected shape for this lesson.

## Provenance

Inferred from a real routing mismatch in a benchmark wrapper for a two-generation family.
Generalized to replace the concrete family, the concrete model ids, and the forge issue id —
no concrete names below.

**Limits**

- The lesson is about the routing key only. It does not cover renaming ids for a recorded
  reason; that is the separate
  [logical-model-family-rename-with-storage-exceptions](logical-model-family-rename-with-storage-exceptions.md)
  lesson.
- The guard test proves the routing logic. It does not prove the first-generation driver's
  constants are correct — there is no first-generation driver by design, so absence is the
  expected state.
