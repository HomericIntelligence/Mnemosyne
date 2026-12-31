---
name: minified-bundle-context-extraction
description: "Extract verbatim evidence context from minified single-line bundles and packed application archives by byte-offset slicing when line- or window-based text tools fail. Use when a bounded grep repetition error, a single-line minified target, or packed-archive hit attribution blocks evidence extraction in a read-only audit."
category: tooling
date: 2026-12-31
version: "1.0.0"
user-invocable: false
tags:
  - static-analysis
  - evidence-extraction
  - minified-bundles
  - asar
  - byte-slicing
---

# Minified Bundle Context Extraction by Byte-Offset Slicing

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-31 |
| **Objective** | Extract verbatim evidence context from minified single-line bundles and packed archives when line- or window-based text tools fail, without executing any payload. |
| **Outcome** | successful |

Scope: this entry covers extraction mechanics only. Reporting discipline for
audit findings, such as tiering evidence as code-present, locally-executed, or
logged-network, is out of scope.

## When to Use

- A bounded grep repetition fails on macOS/BSD grep with "maximum repetition
  exceeds 255" and you need context wider than 255 characters.
- The target is a minified single-line bundle; line-based context tools
  (grep -A/-B, sed, awk) return the whole line or nothing.
- A match is inside a packed archive (for example, an Electron asar) and each
  hit must be attributed to an internal file path.
- The task is a read-only audit: the payload must not be executed,
  instantiated, or parsed as code.

## Verified Workflow

### Quick Reference

```bash
# Locate every occurrence as a byte offset. This works on single-line files.
grep -boa '<literal needle>' <file>

# Slice a context window around byte offset N. Read-only.
dd if=<file> bs=1 skip=$((N-800)) count=1600 2>/dev/null
```

### Suggested Approach

1. Fix the needle as a literal string, not a regex. Run `grep -boa` to get one
   byte offset per occurrence.
2. Choose a window width, for example 800 characters on each side. Slice each
   offset with dd. For large files, `tail -c +<start> <file> | head -c <window>`
   is a faster equivalent form; the dd form is the one verified in the field.
3. Confirm the needle appears inside each slice. This proves alignment before
   you quote anything.
4. If the target is a packed archive, parse the header once and map byte
   offsets to internal paths. For asar, the observed layout is: the UInt32 at
   offset 4 is the header size A; the archive data starts at byte 8 + A; the
   JSON file table starts at byte 16; each entry carries an offset relative to
   the data start and a size. For a hit at packed-file offset H, compute
   internal_offset = H - (8 + A); the entry whose range contains
   internal_offset owns the hit. Sanity-check the map on one known entry before
   trusting it, and re-derive the layout per archive; do not carry it across
   formats.
5. Deduplicate by origin. One string can appear in several archive entries
   when a build copies a chunk into a compile cache. Attribute every
   occurrence, then count distinct origins, not raw entries.
6. Verify before counting. A raw substring match can span the boundary between
   two adjacent strings in a binary string table. Print the context for every
   hit and confirm the real identifier before counting it.
7. Record the file path, the byte offset, and the verbatim quote for each
   piece of evidence. Label every inference as an inference.

If the archive format is unknown, do not guess the offset base. Derive the two
facts from the format's documentation or header bytes: where the file table
starts, and how entry offsets are expressed. Verify against one known entry.
If the container has no file table, report each hit by its packed-file offset
and say that attribution is unavailable.

Completion: the task is complete when every reported hit has a path, a byte
offset, and a verbatim quote, and every packed-archive hit names an owning
internal file.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Windowed repetition grep | `grep -oE '.{0,800}<needle>.{0,800}'` for wide context on a minified chunk, tried twice on macOS | BSD grep caps bounded repetition at 255: "maximum repetition exceeds 255" | Use byte-offset locate plus slice when you need context wider than 255 characters on BSD grep |
| Boundary-unsafe counting | Counted bare substring hits in a packed string table | A match spanned the join of two adjacent strings; context showed a false token, not the identifier | Context-verify every hit before counting |

## Results & Parameters

### Configuration

```yaml
needle: "<literal identifier or byte sequence>"  # fixed string, not regex
window_chars: 800                                # context on each side of the match
locate: "grep -boa '<needle>' <file>"            # byte offsets, one per occurrence
slice: "dd if=<file> bs=1 skip=<start> count=<bytes> 2>/dev/null"
packed_data_start: "8 + uint32_at(offset_4)"     # asar observed layout; verify per archive
```

### Expected Output

- One verbatim context slice per occurrence, each tied to a file path and byte
  offset.
- For packed archives: every hit attributed to an internal file path, with
  duplicate origins identified.
- A reportable evidence list: path + offset + quote, with inference labeled
  separately.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| Packaged desktop-application installer audit (identity withheld) | Read-only static audit of a downloaded installer; extracted feature-flag and registry strings from minified renderer chunks and an asar archive | macOS BSD grep 255-repetition cap and single-line minified chunks were the field triggers; product and host identifiers withheld per corpus privacy rules |

## References

- [Electron asar archive format](https://github.com/electron/asar) — the
  layout in this entry was observed in the field; re-derive it per archive.