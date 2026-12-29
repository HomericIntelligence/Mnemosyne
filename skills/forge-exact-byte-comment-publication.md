---
name: forge-exact-byte-comment-publication
description: "Publish a machine-verified forge comment byte-exactly. Use when a protocol or exchange helper prepares a comment body and then verifies an exact readback (for example a canonical plan or review carrier), when publication fails with an identity-mismatch diagnostic although the visible text matches or the live body is a literal `@` token with no marker, or when a forge CLI or SDK is the write path for such a comment."
category: tooling
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags: [github, gh-cli, issue-comments, exact-readback, publication, canonical-comment, trailing-newline, byte-exact, recovery, raw-field, flag-expansion, in-place-repair]
---

# Forge exact-byte comment publication

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-26 |
| **Objective** | Publish a helper-prepared forge comment so that exact-readback verification passes: the live body must equal the prepared body byte for byte, and the one-comment-per-role invariant must survive a retry. |
| **Outcome** | Successful: the verifier returned a verified receipt after an identity conflict was repaired by an exact-byte update, for two drift classes: trailing-newline drift and a literal wrong-flag body with no marker. |

## When to Use

Use this skill when all or some of these conditions apply:

- A helper prepares the exact comment body and the publication does not count until a readback or digest comparison matches it byte for byte.
- The comment is one canonical artifact in a role (for example one plan or one review), so a second create breaks the protocol.
- Publication failed with an identity or conflict diagnostic even though the visible text looks equal.
- Publication failed with an identity or conflict diagnostic and the readback body is a literal `@` token (for example `@-` or a file path) instead of the prepared text.
- You pass a prepared body from a file or standard input through the GitHub CLI: `-F`/`--field` expands `@` references; `-f`/`--raw-field` sends the literal characters.

## Verified Workflow

### Quick Reference

Treat the prepared body as immutable bytes. Write it to the forge in one exact-byte call. Do not re-serialize it through `print`, `echo`, or shell string handling, which can append a newline. With the GitHub CLI:

```bash
# create: file holds the exact prepared bytes, no added terminator
gh api -X POST repos/{owner}/{repo}/issues/<number>/comments -F body=@body.md
# repair an owned comment whose live body drifted
gh api -X PATCH repos/{owner}/{repo}/issues/comments/<id> -F body=@body.md
# exact-bytes alternative: send one JSON payload file built with json.dump
gh api -X PATCH repos/{owner}/{repo}/issues/comments/<id> --input payload.json
```

`-F/--field body=@file` expands the file into the field. `-f/--raw-field` sends the literal characters, so `-f body=@-` publishes the two bytes `@-` with no error from the forge.

### Suggested Approach

1. Persist the helper's prepared body string by writing the string itself to a file. Do not use `print()` or `echo`, which add a trailing newline. Do not add your own terminator "to be safe": the digest covers every byte. Send the body with `-F body=@file` or a JSON payload file through `--input`; never use `-f/--raw-field` for a body read from a file or standard input.
2. Publish the create or update in one call. Immediately read the comment back and compare the live body with the prepared body before you run the protocol verifier: compare the lengths and the first differing byte. A one-byte difference is almost always a trailing newline added between preparation and write. A short body such as the two bytes `@-`, or a literal path, means the write flag treated the `@` reference as text and stored it as the comment body; the forge accepted it and stored no canonical marker.
3. If the identity check reports a conflict, do not panic-retry the create. A second create makes a second canonical comment with a different identity. Determine which case you have:
   - Trailing-newline drift (visible text matches, one extra `\n`): the mismatch state is already published but the marker and carrier are present; repair in place.
   - Literal wrong-flag body with no marker: the role artifact is verified-absent, and the comment is a deterministic failed delivery on the identity that the create returned; repair that same comment in place.
   - Uninspectable outcome (no returned comment identity, API error, or unreadable readback): the outcome is indeterminate; report it as an unknown outcome and do not retry.
4. Repair instead of recreate: update the owned comment with the exact bytes (PATCH with `-F body=@file` or `--input payload.json`), refresh the snapshot, and run the verifier again. A verified receipt binds the same comment identity. Delete-and-recreate is unnecessary and risks a second marker.
5. Feed the verifier a complete snapshot. For exchange helpers that normalize issue state, exhaust comment pagination, mark the snapshot complete, and give every comment author every field the schema requires (stable id, login, and an authority flag). A missing author field fails schema validation before any body comparison runs.
6. Keep the prepared operation across the retry. Publication verification binds the prepared bytes, not a fresh preparation, so re-preparing against the same unchanged snapshot must produce the same operation; use that equality check as the gate before any write.

If the forge write capability is missing, report the gap and keep the prepared operation as the retry artifact. Do not approximate the body by retyping it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Write the helper-prepared comment body to a file through a script `print()`, then post that file with a forge CLI. | The file gained one trailing newline (6580 bytes live vs 6579 prepared), so exact-readback verification reported an identity conflict although the visible text was identical. | Compare the live body and the prepared body by length and tail bytes before any retry. One extra byte is usually a newline from re-serialization, not a forge-side change. |
| Attempt 2 | Consider re-running the create operation to replace the mismatched comment content. | A second create would add a second canonical comment with a different identity ID and break the one-comment-per-role invariant that the protocol checks. | Update the owned comment in place with the exact bytes, then re-verify. Create exactly one comment per role. |
| Attempt 3 | Pass the prepared body to `gh api` with the lowercase `-f` (`--raw-field`) flag and the body on standard input (`-f body=@-`). | `--raw-field` does not expand `@` references. The forge accepted and stored the literal two-byte body `@-`, so the comment carried no canonical marker and exact-readback verification reported the same identity conflict as trailing-newline drift. | Expand a file with `-F/--field body=@file`, or send one JSON payload with `--input`. Compare readback bytes before classifying the conflict: a literal `@` body is wrong-flag delivery; PATCH the same comment identity with the exact bytes instead of creating another comment. |

## Results & Parameters

### Configuration

```bash
# prepared body -> exact bytes on disk (no added terminator)
python3 -c "import json,sys; open('body.md','w').write(json.load(open(sys.argv[1]))['operation']['body'])" prepared.json

# exact-bytes JSON payload for --input (no flag expansion, no shell string handling)
python3 -c "import json,sys; d=json.load(open(sys.argv[1])); json.dump({'body': d['operation']['body']}, open('payload.json','w'))" prepared.json

# create or repair, then compare readback bytes before verifying
gh api -X POST repos/{owner}/{repo}/issues/<number>/comments -F body=@body.md --jq .id
gh api -X PATCH repos/{owner}/{repo}/issues/comments/<id> --input payload.json --jq .id
gh api repos/{owner}/{repo}/issues/comments/<id> --jq .body | diff - body.md && echo EXACT
```

### Expected Output

A successful run shows these properties:

- The readback body equals the prepared body byte for byte (`diff` is empty).
- The protocol verifier returns a verified status with a publication receipt.
- Exactly one comment carries the role marker for the artifact.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private automation monorepo (privacy-generalized) | Canonical issue plan and review comments published through the GitHub CLI under a protocol helper with exact-readback verification; one newline-induced identity conflict repaired by exact-byte PATCH | See [forge-exact-byte-comment-publication.notes.md](forge-exact-byte-comment-publication.notes.md). |
| Private automation monorepo (privacy-generalized) | Canonical issue review comment published through the GitHub CLI; a wrong `--raw-field` flag stored the literal `@-` body with no marker, and an exact-byte in-place PATCH verified a publication receipt on the same comment identity | See [forge-exact-byte-comment-publication.notes.md](forge-exact-byte-comment-publication.notes.md). |

## References

- GitHub REST API: create and update an issue comment (`POST /repos/{owner}/{repo}/issues/{issue_number}/comments`, `PATCH /repos/{owner}/{repo}/issues/comments/{comment_id}`).
- Related mechanism, different intent: [automation-graphql-batch-comment-fetch](automation-graphql-batch-comment-fetch.md) — batched comment read for review inventory. This entry is about the exact-byte write path.
- Related mechanism, different intent: [github-issue-stale-plan-comment-cleanup](github-issue-stale-plan-comment-cleanup.md) — deleting stale plan comments after authorization checks. This entry is about creating and repairing byte-exact canonical comments.
- Related mechanism, different intent: [github-pr-review-record-void-repair](github-pr-review-record-void-repair.md) — submitted pull-request review record void and byte-identical repost; reviews cannot be deleted or PATCH-repaired in place like issue comments.
