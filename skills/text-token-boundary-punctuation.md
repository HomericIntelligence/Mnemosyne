---
name: text-token-boundary-punctuation
license: BSD-3-Clause
description: "Match one exact identifier, command name, or path token in raw text and keep every real hit. Use when a scanner finds an exact token with boundary checks, when a hit ends at a sentence period, a quote, or a path prefix, or when a match must not include a longer name."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [exact-token, boundary, scanner, raw-bytes, sentence-punctuation, stale-reference, consumer-audit]
---

# Exact Token Boundaries Around Sentence Punctuation

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Find every reference to one exact identifier, command name, or path token, and reject a match to a longer name. |
| **Outcome** | Operational. |
| **Verification** | verified-local: the single boundary class lost the sentence-final hit in a synthetic case; the split boundary rule found it and the live scan classified all candidates. |

## When to Use

- A scanner finds an exact token in raw text or bytes. Examples are a console script name, a module name, or a repository path.
- A hit can end a sentence, sit inside quotes or backticks, or follow `./` or a directory prefix.
- A longer name, a suffixed file name (`cmd.bak`), or a sibling directory (`other/cmd`) must not match.
- A scan fails closed on content it cannot decode, and you must not fail on a binary file that holds no hit.

## Verified Workflow

### Quick Reference

```python
# Left side: reject a word character, '.', '+', and '-'. Allow '/'.
_PREFIX_RE = re.compile(rb"[A-Za-z0-9_.+-]")
_WORD_RE = re.compile(rb"[A-Za-z0-9_]")
_CONTINUATION_RE = re.compile(rb"[A-Za-z0-9_.+-]")

def boundary_before(data: bytes, start: int) -> bool:
    return start == 0 or _PREFIX_RE.match(data[start - 1 : start]) is None

def boundary_after(data: bytes, end: int) -> bool:
    if end >= len(data):
        return True
    following = data[end : end + 1]
    if _WORD_RE.match(following) or following in b"+/":
        return False
    if following in b".-":
        return _CONTINUATION_RE.match(data[end + 1 : end + 2]) is None
    return True
```

### Suggested Approach

1. Split the boundary rule into a left check and a right check. One shared character class loses real hits.
2. On the left, reject a word character, `.`, `+`, and `-`. Do not reject `/`. A direct call (`./bin/tool`) and a prefixed mention (`bin/tool`) then match, while `xtool` and `tool` inside `other/xtool` do not match a token that starts with `tool`.
3. On the right, reject a word character, `+`, and `/`. Treat `.` and `-` as a continuation only when the next character continues the token. `tool.` at the end of a sentence is a hit. `tool.bak` and `tool-extra` are not.
4. Keep the full token, including its path prefix. Match a path target as `path/to/tool.sh`, not as `tool.sh`. Then a sibling directory cannot match by basename.
5. Add one regression test for each right-side branch: a sentence-final period, a suffix continuation, and the end of the file. A live corpus that puts hits in backticks can hide a too-strict rule.
6. Find the hit before you decode the blob. After a hit exists, decode the blob as strict UTF-8 and reject a NUL byte. A binary asset with no hit needs no decode.
7. Classify the hit in a separate step. A raw match is evidence of a mention, not evidence of use. Classify a mention in documentation as inventory, a mention in a negated sentence as negated, and a mention in a command span as operational.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| One boundary class on both sides | Used one class with `.`, `+`, `-`, and `_` for the left and the right side | The sentence `delegates to the tool.` produced no candidate, because the period ended the match and was treated as part of the name | Treat `.` and `-` on the right as a continuation only when the next character continues the token |
| Reject `/` on the left | Treated `/` as a boundary character on both sides | Direct calls (`./scripts/tool.sh`) and prefixed mentions (`bin/tool`) did not match | Allow `/` on the left; a lookbehind that rejects it drops real invocations |
| Decode all blobs first | Decoded every scanned blob as UTF-8 before the match | A binary asset with non-UTF-8 bytes failed the scan although it held no hit | Test for a hit first, then decode the candidate blobs and fail closed |

## Results & Parameters

### Expected Output

- Every bounded token hit, with its path and line number.
- No hit inside a longer name or a suffixed file name.
- One failure when a candidate blob has a NUL byte or invalid UTF-8.

### Configuration

```python
# Left rejects: word characters, '.', '+', '-'. Left allows: '/', quotes, spaces.
# Right rejects: word characters, '+', '/'.
# Right conditional reject: '.' or '-' followed by a continuation character.
```

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| Repository consumer audit | Raw-byte scan of an immutable tree for script-path and console-script targets | The synthetic sentence-final case failed with one boundary class and passed with the split check. The live scan classified every candidate. |

## References

- [Python `re` module](https://docs.python.org/3/library/re.html)
