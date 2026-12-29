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

## Wrong-flag literal body and marker-free in-place repair

A second canonical issue comment (a round-1 review) was published through the
GitHub CLI with this command shape and the exact prepared bytes on standard
input:

```bash
gh api repos/<owner>/<repo>/issues/<number>/comments -f body=@- --method POST
```

The command exited 0 and returned a comment identity and URL, but the live
body was the two-byte string `@-`. The lowercase `-f` is `--raw-field`, which
does not expand `@` references; the expansion belongs to `-F`/`--field`. The
prepared body was 9,519 bytes, so the readback length comparison
(`len(live) == 2` versus `len(prepared) == 9,519`, first differing byte at
offset 0) classified the defect in one step.

The exchange publication verifier against a fresh snapshot returned:

```json
{"status":"unknown_outcome","diagnostics":[{"code":"publication_identity_conflict","message":"The prepared issue-comment outcome was not verified exactly."}]}
```

The diagnostic is identical to the trailing-newline case. The difference that
changes recovery is the content: the live body was a literal `@-` token with
no canonical marker, so the role artifact was verified-absent and the comment
was a deterministic failed delivery on the identity the create returned.
Because there was no marker, no carrier-recovery authority or duplicate-marker
handling applied.

The repair built one JSON payload file from the prepared body and sent it with
`--input` (no flag expansion and no shell string handling):

```python
import json
prepared = json.load(open("prepared.json"))["operation"]["body"]
json.dump({"body": prepared}, open("payload.json", "w"))
```

```bash
gh api repos/<owner>/<repo>/issues/comments/<comment_id> --method PATCH --input payload.json
```

After the PATCH, a fresh snapshot readback compared the live body bytes with
the prepared body (equal, same SHA-256), and `verify-publication` against the
same prepared result returned `verified` with a receipt whose `comment_id` was
the comment identity from the original create. No second comment was created
and the comment identity did not change. The re-preparation equality gate held
across the failed create and the repaired PATCH: same precondition digest and
identical prepared operation.

Observation on outcome classification: `unknown_outcome` is the verifier's
status for any un-verified readback, including a deterministic wrong body.
Read the live bytes before deciding: a definite wrong body on the returned
comment identity is repairable in place; an uninspectable outcome (no comment
identity, API error, unreadable readback) is indeterminate and must be
reported without a retry.
