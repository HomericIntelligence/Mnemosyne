---
name: sealed-artifact-dir-owner-approved-add
description: "Add one large verified artifact to a shared directory of sealed artifacts whose mode is deliberately read-only. Use when: (1) a copy of a multi-gigabyte image into a mode 555 shared directory fails with permission denied, (2) you are tempted to chmod or work around the read-only mode, (3) a script opens a temporary owner-write window on the sealed directory with a restore trap and can be re-run after an interrupted or failed attempt."
category: tooling
date: 2026-11-18
version: "1.1.0"
user-invocable: false
tags: [shared-storage, permissions, read-only, sealed-artifacts, checksum, trap, scheduler, content-addressed]
---

# Add an Artifact to a Sealed Read-Only Shared Directory

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-18 |
| **Objective** | Place one verified build artifact in a shared directory of sealed artifacts without leaving the directory writable or the file half-copied. |
| **Outcome** | Operational. One owner-approved script copies, verifies, and re-seals in one run. |

## When to Use

- A verified image or filesystem artifact of tens of gigabytes must join a shared directory of sealed artifacts.
- The directory mode is `555`, so even the owner cannot create files, and the copy fails with permission denied.
- You consider `chmod`, a different target directory, or another workaround.

## Verified Workflow

### Quick Reference

The read-only mode is deliberate. Do not loosen it on your own. Ask the human owner first.
After approval, run one script as a scheduler job on a CPU node, not on the login node:

```bash
sealed_mode=<recorded sealed mode>                 # 0. durable value; do not capture the live mode
got=$(stat -c %a "$DIR")
[ "$got" = "$sealed_mode" ] || { echo "$DIR is $got, expected sealed $sealed_mode; an earlier window is still open" >&2; exit 1; }
src_sum=$(sha256sum "$SRC" | cut -d' ' -f1)        # 1. record source checksum
restore() { rc=$?; chmod "$sealed_mode" "$DIR"; [ "$(stat -c %a "$DIR")" = "$sealed_mode" ] || echo "WARN: $DIR is $(stat -c %a "$DIR"); run chmod $sealed_mode $DIR" >&2; return $rc; }
trap restore EXIT                                  # 4. restore, read back, and warn, even on failure
chmod u+w "$DIR"                                   # 2. this directory only, no -R
tmp="$DIR/.tmp.$$.${NAME}"
cp "$SRC" "$tmp"                                   # 3. temporary name, same directory
final="$DIR/${NAME}-${src_sum}.img"
[ ! -e "$final" ] || { rm -f "$tmp"; exit 1; }     # 5. never overwrite
mv -n "$tmp" "$final"                              # 5. content-addressed final name
[ "$(sha256sum "$final" | cut -d' ' -f1)" = "$src_sum" ] || exit 1   # 6. compare
chmod --reference="$SIBLING" "$final"              # 7. same file mode as siblings
# 8. after the trap: stat -c %a "$DIR" equals $sealed_mode; no .tmp.* file remains
```

### Suggested Approach

1. Stop at the permission error. Report it to the owner and ask for approval. Continue other independent work.
2. Put steps 1 through 8 in one script so no step is done by hand. Run it as a scheduler job on a CPU node.
3. Hold the sealed mode as a durable value from the owner approval or a manifest; never use the live mode as the restore target. Before the window opens, compare the live mode with the recorded value. If they differ, stop and report that an earlier run left the window open. After the restore, read the mode back and report a mismatch with the exact manual command. Do not hide a failed restore behind a silent success default.
4. Treat a failed source probe or a checksum mismatch as a stop: no copy at all, or remove the temporary file and do not publish the final name.
5. Group owner: a group different from the sibling artifacts is acceptable only if the file is world-readable.
6. Record the final path, size, and checksum on the tracking issue, not in the pull request under review.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Loosen the mode alone | Run `chmod` on the sealed directory without asking | The read-only mode protects sealed artifacts on purpose | Ask the owner first |
| Manual chmod, copy, chmod back | Three separate shell steps | A failed copy left the directory writable | Restore the mode with a trap |
| Recursive mode change | `chmod -R u+w` on the directory | Unseals every sibling artifact | Change only the one directory |
| Copy straight to the final name | Reader saw a partial file | A reader could use a half-written artifact | Copy to a temporary name, then rename |
| Capture the live mode as the restore target | The trap read `orig_mode=$(stat -c %a "$DIR")`; a failed run left the directory at the widened mode and a later run read that mode as the baseline | The retry restored the widened mode instead of the sealed mode, so the sealed directory stayed writable | Keep the sealed mode as a recorded value, refuse to start when the live mode differs, and verify the restore by reading the mode back |

## Results & Parameters

| Check | Expected |
| ------- | ---------- |
| Copy checksum | Equals the source checksum |
| Final name | Contains the checksum; no existing file overwritten |
| Sealed mode record | Durable value from the owner approval or a manifest; the live mode matched it before the window opened |
| File mode | Same as sibling artifacts |
| Directory mode | Recorded sealed mode (for example `555`) restored and read back |
| Leftovers | No temporary file in the directory |
