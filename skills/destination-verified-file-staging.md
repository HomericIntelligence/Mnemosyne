---
name: destination-verified-file-staging
description: "Verify staged file bytes at the destination before a remote consumer runs them. Use when an agent stages a script or config to a remote host through its own write and transfer tools, when the source-side write report is the only completion signal, or when content can contain markup-like tokens that a serializer can alter."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - staging
  - checksum
  - transport-integrity
  - remote-execution
  - base64
  - consumer-gate
---

# Destination-Verified File Staging

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prove that a staged file carries the intended bytes before a remote consumer parses or runs it. |
| **Outcome** | Successful. One corrupted stage was caught by the destination consumer gate, re-staged over a lossless transport, and confirmed by matching checksums at both ends. |

## When to Use

- An agent writes a file with its own file-write tool, then moves the file to
  a remote host.
- The source-side write report is the only completion signal. No pinned digest
  or upstream revision defines the intended content.
- Content can contain markup-like tokens, such as angle-bracket tags, that a
  serializer can copy into the file by mistake.
- The remote consumer parses the file before it runs, such as a shell parser,
  a Python compiler, or a JSON or YAML loader.

Scope: when an external source of truth exists, such as a pinned digest or an
upstream revision, verify against that source. This skill covers the case with
no external source, where the destination checksum is the truth for the
transfer.

## Verified Workflow

### Quick Reference

```bash
# 1. Gate the file with the consumer's own parser, locally, before staging.
bash -n staged.sh
python3 -m py_compile staged.py
python3 -c 'import json, sys; json.load(open(sys.argv[1]))' staged.json

# 2. Stage over a lossless transport: encode at the source, decode at the target.
base64 < staged.sh | ssh HOST 'base64 -d > /remote/path/staged.sh'

# 3. Compare the checksum at both ends. They must match.
shasum -a 256 staged.sh
ssh HOST 'sha256sum /remote/path/staged.sh'
```

### Suggested Approach

1. Gate first, locally. Run the consumer's own parser against the file before
   any transfer. A syntax-class corruption fails at the cheapest layer.
2. Prefer a lossless transport when the path can alter bytes: encode at the
   source, decode at the destination.
3. Verify at the destination, not at the source. A writer success report states
   that the write call returned. It does not state which bytes landed.
4. Compare checksums at both ends. Matching sha256 values prove byte identity
   for this transfer.
5. On a mismatch or a consumer-gate failure, re-stage the whole file from the
   local source and re-verify. Do not patch bytes in place at the destination.

Evidence limit: this lesson comes from one non-deterministic occurrence. The
trigger stayed undetermined. The invariant the evidence supports is the
verification placement at the destination, not a specific serializer defect.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Stage a script right after the file-write tool reported success, with no local parser gate and no destination checksum. | The file carried a serialized markup token on its last line. The write report did not show it. The remote consumer `bash -n` gate caught the corruption, at a more expensive layer. | A writer success report is not byte proof. Run the local parser gate first and verify bytes at the destination. |

## Results & Parameters

### Configuration

```yaml
stage_file:
  local_parser_gate: required   # the consumer's own parser, run before transfer
  transport: base64             # lossless encode/decode pair across the transfer
  checksum: sha256              # computed at both ends; values must match
  on_mismatch: re-stage         # re-stage the whole file; never patch in place
```

### Expected Output

- The local parser gate exits 0 before any transfer starts.
- The destination checksum equals the source checksum for every staged file.
- The remote consumer parses the file without a syntax error before it runs.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An operational automation session (name withheld by privacy rules) | Staged shell scripts and a Python probe from an agent workspace to a remote compute host, using the agent write tool and an SSH transfer. | One write produced a serialized markup token. The remote `bash -n` gate caught it. A base64 re-stage with matching sha256 values at both ends passed, and the probe ran. Single-occurrence evidence; the trigger stayed undetermined. |

## References

- [Dataset Pickle Deserialization: Stage, Verify, Convert, Cleanup](dataset-pickle-stage-verify-convert-cleanup.md) — the pinned-digest variant, where an external source of truth exists.
- [Model Revision Staging Verification](model-revision-staging-verification.md) — the upstream-revision variant.