# Notes: Code Anchor Verification Against the Named Object

Supporting detail for
[audit-doc-consistency-fix-verify-coordinates-on-disk.md](audit-doc-consistency-fix-verify-coordinates-on-disk.md).
This file is not part of normal retrieval.

## Code anchor audit table

Use this table shape for a per-anchor audit at the pinned base commit. Keep one
row per anchor that the artifact cites.

| Cited anchor | Named fact | Actual line content | Result | Correction |
| --- | --- | --- | --- | --- |
| `<path>:<line>` | `<the object and fact named in the prose>` | `<quoted line text>` | Correct, wrong sibling object, early range start, or short range end | `<new anchor or none>` |

## Base-commit commands

Print the exact cited lines from the pinned commit. Do not read a moving branch
head when the artifact binds a base commit.

```bash
# One line
git show <base-sha>:<path> | nl -ba | sed -n '<line>p'

# A range with context
git show <base-sha>:<path> | nl -ba | sed -n '<start>,<end>p'

# Locate a repeated literal, then read its enclosing block
git show <base-sha>:<path> | grep -n '<literal>'
```

Read the enclosing call or property for each hit. A repeated literal returns
several hits in one file. The hit belongs to the object that the enclosing call
or property names. When the enclosing subject is not the object named in the
prose, the anchor is a wrong-sibling anchor.

## Sanitized incident summary

A plan cited a mode assertion on a child directory. The cited line held the same
mode literal inside the sibling parent-directory call block. The child block's
own assertion was 27 lines lower. A `grep -n` check had passed because the
literal existed at the cited line.

The plan also carried two range starts that included an adjacent check and one
range that stopped before the property body completed. A reviewer raised one
required finding for the wrong-object anchor and asked for an audit of the
remaining anchors.

The plan was transcribed into a decision record that becomes immutable after
acceptance. An anchor audit at the pinned base corrected all four anchors in one
author response. The corrected plan passed exact readback verification.

## Why the pre-publication audit matters

An accepted decision record keeps its text. A later correction needs a
superseding record. When a plan transcribes its anchors into that record, an
anchor defect becomes a required review finding and a new author round. Make
the per-anchor audit before the first publication.
