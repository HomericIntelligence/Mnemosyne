---
name: previous-release-test-synthesized-input
license: BSD-3-Clause
description: "Decide if a failing previous-release or cross-version test shows a real rollback break before you report one. Use when: (1) a change renames or reshapes a key in a file, record, or schema, (2) a compatibility test fails and a test helper builds the old-format input from current sources, (3) you are about to report that a rollback fails, or to propose a legacy key or a shim."
category: debugging
date: 2026-12-23
version: "1.0.1"
user-invocable: false
verification: verified-ci
tags:
  - backward-compatibility
  - rollback
  - previous-release
  - test-helper
  - schema-version
  - false-positive
---
# Skill: previous-release test with synthesized input

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-23 |
| **Objective** | Report a rollback break only when a shipped release can receive the input that fails |
| **Outcome** | Successful. A wrong break report was corrected before a legacy key was added to production files. The repair was in the test helper |

## When to Use

- A compatibility test runs an old reader against a new change and fails.
- The test does not read a file that an old release really had. A helper builds an
  old-format document from current files.
- You are about to write "rollback breaks", or to keep an old key for an old reader.

## Verified Workflow

A failure of such a test shows that the old reader rejects **the input of the
test**. It shows a rollback break only when that input can exist where the old
release reads.

1. Find the producer of the failing input: a stored old file, a current file, or a
   helper that converts current files to the old format.
2. If a helper makes the input, compare that input with the old format. A renamed
   key that passes through the helper unchanged is a helper defect. The old
   release never had that key.
3. Find what the old release can receive in a rollback. At the shipped tag, not in
   the current tree, find the path that the old release opens and the format versions
   that it accepts. Then find what is at that path after a rollback. A file that ships
   inside a release is replaced by the old copy. A file or record that the new release
   wrote, and that stays on disk or in a database, is not replaced. If the old release
   opens it and rejects its version or a key in it, that is a rollback break. If a
   process of the older release reads the same path while both releases run, do this
   step for that period also.
4. Classify:

   | Producer of the failing input | Result |
   | --- | --- |
   | A current file or stored record that is still at a path the old release reads after a rollback, including a format version that it does not know | Break. Report the release, the read site, and the key |
   | Production code converts current data to the old format | Break if that converter emits the new key. Check the converter, not the test helper |
   | Only the test helper | Not a rollback break. Repair the helper |

5. Until step 3 is complete, report "a compatibility test fails". Do not report
   "rollback breaks".
6. If you already reported a break and it is wrong, correct it in the same place.

### Quick Reference

```bash
# How does the failing test make its input?
grep -nE "def [a-z0-9_]*(spec|document|payload|legacy)" <compat-test-file> <test-helper-files>
# Which format does the current file declare?
git grep -nE "\"?(schema_)?version\"?[[:space:]]*[:=]" <current-ref> -- <changed-file>
# Where does the shipped release read it? An empty result is not proof: paths can be
# built from parts, so also search for the loader function.
git grep -nE "<file-name>|<loader-function>" <old-tag> -- <source-dir>
```

A helper repair maps the new name back to the name that the old format has:

```python
section = document.get("section")
if section and "new_name" in section:
    section = dict(section)
    section["old_name"] = section.pop("new_name")
    document["section"] = section
```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| 1 | Saw an old strict reader reject a document in a previous-release test, and reported that a rollback to the earlier releases would fail | A test helper built that document from current files. A rollback restores each earlier release with its own files in the older format, so it never gives those releases that document | Trace the failing input to its producer before you report a break |
| 2 | Proposed to keep the old key in the production files and accept it in new code | It added compatibility for a reader that does not exist, and it delayed the change that the requirement asked for | Confirm the reader before you design a shim |

## Results & Parameters

| Parameter | Value |
| --- | --- |
| Evidence that decides | The producer of the test input, the read site at the shipped tag, and what is at that path after a rollback |
| Repair for a helper defect | Down-convert the renamed key inside the helper |
| Verification basis | `verified-ci`: the helper repair merged with the required checks green |
