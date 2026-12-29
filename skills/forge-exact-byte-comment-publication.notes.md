# Notes: forge exact-byte comment publication

Supporting evidence for `forge-exact-byte-comment-publication.md`. Main-file rules stay in the main file; this file holds the session-grade detail.

## Verified context (privacy-generalized)

Source session: a canonical plan–review exchange on an issue tracker inside a private monorepo. The exchange helper prepares each comment body (visible text plus a signed carrier), the author posts it with the GitHub CLI, and a verifier compares the live comment with the prepared operation byte for byte and checks the one-comment-per-role invariant. Repository name, issue number, and comment IDs are withheld by policy; the byte counts and diagnostics below are the useful invariant.

## The failing write path

The prepared body string (6579 bytes) was placed into a file with this shape of code:

```python
print(prepared["operation"]["body"])   # writes body + "\n" -> 6580 bytes
```

`gh issue comment <number> --body-file` then posted exactly those 6580 bytes. The verifier compared and reported an identity conflict:

```
{"code":"publication_identity_conflict","message":"The prepared issue-comment outcome was not verified exactly."}
```

Diagnosis commands that found the real difference in seconds:

```python
live = <read-back body>; op = <prepared body>
print(len(live), len(op))          # 6580 6579
print(repr(live[-30:]), repr(op[-30:]))  # tail shows the extra "\n"
```

First differing byte search found none: `live[:-1] == op`. The whole conflict was the terminator.

## The repair that verified

```bash
python3 -c "import json; open('body-exact.md','w').write(json.load(open('prepared.json'))['operation']['body'])"
gh api -X PATCH repos/{owner}/{repo}/issues/comments/<comment_id> -F body=@body-exact.md
# refresh the snapshot, then re-run the verifier against the same prepared operation
```

Verifier then returned a verified publication receipt with the comment's digest. No second comment was created.

## Snapshot completeness failure mode

A second, earlier failure in the same flow came from an incomplete snapshot, not from bytes:

```
issue comments[0].author has invalid fields: missing is_authority.
```

The snapshot builder had to supply each comment author with its stable numeric ID, login, and an authority boolean, plus an explicit `comments_complete: true` after paginating every page (page size 100; log the last page length). Schema validation runs before any body comparison, so this failure surfaces first and can be mistaken for a content problem.

## Re-preparation equality gate

Before each write, the session re-fetched the snapshot and re-ran preparation; the gate used was:

```python
assert new["operation"] == previous["operation"]
assert new["precondition_sha256"] == previous["precondition_sha256"]
```

Both held across every write that verified. This equality check is cheap and catches snapshot drift (a new comment, an edited body) before a stale write.

## Non-issues ruled out

- The forge did not normalize or alter the body on create; the drift was introduced locally before the write.
- `-F body=@file` reads the file literally. It was not the source of the newline; `print()` was.

## Missing terminator from shell command substitution

A second verified session hit the opposite sign of the same defect. The prepared body was
9712 bytes and ended with a line feed (the renderer emits a final line feed). The create call
passed the file through shell command substitution inside a raw string field argument:

```bash
gh api repos/<owner>/<repo>/issues/<number>/comments -X POST --field body="$(cat body.md)"
```

Command substitution removes trailing line feeds, so the published comment body was 9711 bytes.
The first bytes were equal; only the final line feed was missing. The exact-readback verifier
returned the same diagnostic shape as in the added-newline case:

```
{"code":"publication_identity_conflict","message":"The prepared issue-comment outcome was not verified exactly."}
```

The readback was determinate: the comment existed, the author was the authenticated actor, and
the only byte difference was the removed final line feed. The repair was one byte-exact PATCH of
the same comment with a JSON payload file built from the prepared string:

```bash
python3 -c "import json; json.dump({'body': json.load(open('prepared.json'))['operation']['body']}, open('payload.json','w'))"
gh api -X PATCH repos/<owner>/<repo>/issues/comments/<id> --input payload.json
```

The API returned the exact prepared digest. A fresh snapshot and the same prepared publication
operation then returned a verified receipt; no second comment was created. The `--input` JSON
payload preserves the trailing line feed because no shell substitution touches the string.

## Trailing line feed count

Shell command substitution removes all trailing newlines, not only one. A prepared body that
legitimately ends with more than one line feed would lose all of them. Use a file path or a JSON
payload file for every write; do not rely on how many terminators the prepared body has.

## Raw-field literal `@file` replaces the body

A third verified session prepared a review comment body (30,649 bytes) and updated the comment with:

```bash
gh api -X PATCH repos/{owner}/{repo}/issues/comments/<comment_id> -f body=@publish_body.md
```

The lowercase `-f` (`--raw-field`) flag does not read `@file`. The readback snapshot proved the
live body was the 16-byte literal string `@publish_body.md`. The verifier returned:

```
{"status":"unknown_outcome","diagnostics":[{"code":"publication_identity_conflict","message":"The prepared issue-comment outcome was not verified exactly."}]}
```

This is the same diagnostic as the terminator failures, but the length check identifies the cause
in one step: `len(live)` equals the short path argument and `repr(live)` is the literal `@...`
string.

The repair that verified:

```python
import json
prepared = json.load(open('prepared.json'))
json.dump({'body': prepared['operation']['body']}, open('payload.json', 'w'))
```

```bash
gh api -X PATCH repos/{owner}/{repo}/issues/comments/<comment_id> --input payload.json
# fresh canonical snapshot, then verify-publication against the SAME prepared operation
```

Readback length equaled 30,649 bytes; the verifier returned `verified` with the same
`operation_sha256` and `precondition_sha256` as before the writes. Only the actor-owned comment
was replaced. The plan comment was never touched. The interim literal body carried no foreign
content, so the corrective update replaced only the session's own wrong bytes. The
prepared-operation equality gate (`new["operation"] == previous["operation"]`) held across the
re-preparation before the write.

`gh api --help` documents the distinction: `-F/--field` interprets a leading `@` as a filename to
read the value from, and `-f/--raw-field` adds a static string parameter. `--input` supplies one
preconstructed JSON body and bypasses field-flag parsing. The readback was deterministic, so this
was a wrong-byte write to repair once, not an ambiguous outcome to abandon.
