# Notes: replace-custom-parser-with-upstream-library

Supporting, privacy-safe evidence for
[replace-custom-parser-with-upstream-library.md](./replace-custom-parser-with-upstream-library.md).
This file is not in normal retrieval.

## Session shape

One change set replaced six hand-rolled parser and transport layers with
maintained libraries. Each replacement kept the existing public contract and
added focused tests for the decision points that the library could change.

## Replacements and reusable decisions

| Area | Old path | Replacement | Contract decision |
| -------- | -------- | -------- | -------- |
| Shared label grammar | One parser for one metric format | Shared strict label parser | Tree parser uses the shared grammar and still returns its own named error codes. Reserved label names stay parseable so a later label-set check returns the documented error. |
| GPU sampling | Pointer-based sampling calls | Device-management sampling API | Use an explicit sample interval and metric identifiers. Free both sample buffers on success and failure. Failure paths return the existing empty result. |
| Certificate field decoding | External command output parsing | In-process x509 decoder | Lowercase names; return an empty tuple when no alternative names exist; decode supported name variants; expand IPv6 text; raise the existing remote error on failure. |
| Device identity probe | Custom probe | Device-management identity API | Normalize byte and string values; require all devices to agree; match the local host; fall back per field; do not update state on a probe failure. |
| Certificate issuance | External command wrapper | In-process EC key and certificate builder | Keep key constraints, extended key usage, subject and authority key identifiers, subject alternative names, CA reuse and validation, UTC validity, cleanup, and file modes. Switch one pointer and remove the old command path. |
| Migration SQL splitting | Hand-written splitter and comment stripper | SQL tokenizer adapter | Record comment spans from the tokenizer, keep only SQL comments, preserve string prefixes and quoted identifiers, preserve statement slices and strip shape. Malformed SQL propagates the tokenizer error as a documented fail-closed change. |

## Measurements that changed a decision

### Corpus comparison

All 158 existing migration SQL files produced zero differences between the old
and new split and strip outputs. One sample test input contained a quoted
identifier with a comment marker; the new tokenizer kept it as an identifier.
The sample test was updated to expect the corrected result.

### Fail-closed rejection

The old splitter tolerated some malformed SQL that the new tokenizer rejects.
The plan selected fail-closed behavior and recorded the change in the pull
request body instead of suppressing the error.

### Dependency bounds

Two direct dependencies were added with bounded ranges and regenerated lockfile
entries. Validation ran against the resolved versions.

## Verification evidence

- Focused local tests covered label and tree parsing, sampling success and
  failure paths, certificate field decoding, device identity, certificate
  issuance, and SQL split and strip behavior.
- Formatter and type checks passed on the changed files.
- Hosted CI passed every executed check, including the documentation build.
- A fresh independent review returned GO before merge.

## Limits

- The local host could not run some broader listener fixtures because a
  descriptor capability was absent. Hosted CI ran those checks on Linux and
  passed them.
- The knowledge checkout's remote freshness could not be verified during this
  delivery. Duplicate and open-pull-request discovery used the validated local
  checkout and the live open-pull-request query.
