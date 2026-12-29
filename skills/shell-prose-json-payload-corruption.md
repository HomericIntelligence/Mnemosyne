---
name: shell-prose-json-payload-corruption
description: "Build JSON input files that embed Markdown or prose with file-reading JSON tooling, not shell string interpolation. Use when: (1) a protocol or exchange helper takes one JSON file that embeds comment, plan, review, or event prose, (2) inline jq or shell construction of that file produced an invalid-JSON rejection, (3) backticks, apostrophes, or quotes in the prose can change a double-quoted shell string, or (4) a compound shell command that included prose stopped before its forge write."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [shell-quoting, command-substitution, backticks, json-payload, markdown-prose, heredoc, jq-rawfile, protocol-helper, input-rejection, publication-isolation, compound-command]
---

# Shell Interpolation Corrupts JSON Payloads with Prose

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Build a valid JSON input file that embeds free-form Markdown or prose for a protocol helper, and keep the forge write step independent of shell quoting. |
| **Outcome** | Operational. One helper input was rejected as invalid JSON after a double-quoted shell argument ran backticks in the prose as command substitutions. A rebuild from files with a quoted-heredoc Python writer produced a valid input, and the helper returned a ready prepared operation. One compound command with prose quoting stopped before its publication step; a separate simple command published the record. |
| **Verification** | verified-local in one bounded plan-and-review exchange batch: the rebuilt input was accepted as ready, and the publication verifier returned a verified receipt for the prepared operation body. Single-case evidence; the failure mechanism follows from standard shell semantics. |

## When to Use

- A protocol helper (for example, a review-exchange prepare command) takes one JSON file that embeds Markdown or prose: visible content, review findings, event fields, or notes.
- You build that JSON file with a `jq` program or an inline literal in a double-quoted shell string, and the prose contains Markdown code spans, apostrophes, quotes, or line breaks.
- The helper stops with an input-parse rejection such as "the input is not valid bounded JSON" or "the input is not valid JSON", although the content file is correct.
- One compound shell command both builds a prose-bearing JSON record and performs a forge write, and the command fails or leaves an unclear result.
- You change the visible content of an artifact that a prepared helper operation binds by digest, and you prepare to publish it.

## Verified Workflow

### Quick Reference

```bash
# Safe: read prose from files in a Python writer under a quoted heredoc.
# The single-quoted delimiter stops all shell expansion inside the program.
python3 - <<'PY'
import json

snapshot = json.load(open("snapshot.json"))
content = open("review.md").read()  # Markdown backticks and quotes stay literal
event = {
    "event_type": "reviewer_assessment",
    "new_findings": [{"impact": "cites the helper definition and the ValueError path"}],
}
with open("prep.json", "w") as stream:
    json.dump({"snapshot": snapshot, "content": content, "event": event}, stream)
PY

# Also safe: inject one file field into an existing JSON object with jq --rawfile.
jq --rawfile content review.md '.content = $content' prep_base.json > prep.json

# Parse-check the file before you call the helper.
python3 -c "import json; json.load(open('prep.json'))"

# Keep the forge write as its own simple command. Build the payload from the
# exact prepared body and post it with --input.
jq '{body: .operation.body}' prepared.json > payload.json
gh api repos/<owner>/<repo>/issues/<number>/comments --input payload.json
```

### Suggested Approach

1. Keep prose in a file or in a Python string literal inside a single-quoted heredoc. Do not paste Markdown into a double-quoted shell string or into a shell-quoted JSON literal.
2. A double-quoted shell string evaluates backticks as command substitution and applies shell quote rules. Markdown code spans are pairs of backticks, so each pair runs the text between the backticks as a command. The JSON output can then be empty, malformed, or changed without an error that you notice.
3. Use `python3 - <<'PY'` (single-quoted delimiter) with `json.dump`, or `jq --rawfile` for file content. These tools escape quotes, newlines, backslashes, and control characters correctly. Do not build a JSON string by concatenating shell variables.
4. Parse-check the produced file before the helper call. An input-parse rejection from the helper is a protocol or input failure with exit code 1 and no remote write. Correct the input file and call the helper again with the same snapshot; do not retry a forge write.
5. When content that a prepared operation binds changes, replace its content field from the edited Markdown file and run the prepare command again. Do not edit the prepared operation JSON or its digests by hand.
6. Write only the helper's exact prepared operation body. Keep that write in a separate, simple command. Do not chain prose construction, reporting steps, and the write in one compound command: a shell parse error can stop the chain before the write, and later output can hide that the write did not occur.
7. After a failed or stopped compound command, read the remote state or take a fresh snapshot before you retry. Re-run only the step that did not run.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | ------------- |
| Inline jq program in a double-quoted shell argument | Built the review-prep JSON with a `jq` program in double quotes; the program read the content file with `--rawfile` and embedded event fields as inline JSON literals that contained backticked identifiers. | Backticks in the event prose ran as command substitutions. The output file was empty, and the helper rejected the input with exit code 1 ("The input is not valid bounded JSON."). | Keep all prose in files or in a single-quoted heredoc Python writer. Never put Markdown prose in a double-quoted shell string. |
| Prose record inside a compound publication command | Built a report JSON record with embedded apostrophes and quotes in a longer `&&` chain that also published a prepared review comment. | Shell parsing failed and the whole chain stopped before the publication step ran. The review comment stayed absent until a separate command published it. | Keep each forge write in its own simple command. Build prose-bearing JSON with a JSON-aware tool, and check remote state before a retry. |

## Results & Parameters

### Configuration

```bash
# Failure shape: literal Markdown prose with backticks inside a double-quoted
# shell string. The shell runs the backticked text as commands.
jq -n --arg impact "cites the `helper_name` definition" '{impact: $impact}' > prep.json

# Safe: read the prose file in a Python writer under a quoted heredoc.
python3 - <<'PY'
import json
snapshot = json.load(open("snapshot.json"))
content = open("review.md").read()
event = {"new_findings": [{"impact": "cites the helper_name definition"}]}
with open("prep.json", "w") as stream:
    json.dump({"snapshot": snapshot, "content": content, "event": event}, stream)
PY

# Safe: inject one file field with jq --rawfile.
jq --rawfile content review.md '.content = $content' prep_base.json > prep.json

# Parse check before the helper call.
jq -e . prep.json > /dev/null
```

### Expected Output

- The JSON file parses with `jq -e .` or `json.load` before the helper call.
- The helper returns a ready result with the prepared operation instead of an exit-1 input-parse rejection.
- The publication verifier returns a verified receipt whose body digest equals the prepared operation body digest.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Private plan-review batch automation (privacy-generalized) | One review-prep input was rejected as invalid JSON after a double-quoted jq program contained backticked prose; a rebuild with a quoted-heredoc Python writer was accepted as ready and the publication verified. One compound command that mixed prose JSON with a publication stopped before the write; a separate simple command published it. | See [notes](shell-prose-json-payload-corruption.notes.md). |

## References

- Related mechanism, different intent: [forge-exact-byte-comment-publication](forge-exact-byte-comment-publication.md) — publishes a prepared comment body byte-exactly and verifies the readback. This entry covers the input JSON that the prepare step consumes.
- Related mechanism, different intent: [github-issue-workflow-and-preflight-gates](github-issue-workflow-and-preflight-gates.md) — stages issue bodies in files before bulk issue filing. This entry covers JSON helper inputs that embed prose as escaped strings.
- Related mechanism, different intent: [bash-script-and-jq-failure-modes](bash-script-and-jq-failure-modes.md) — diagnoses strict-shell and jq failure modes with trace evidence.
- Related mechanism, different intent: [review-exchange-plan-only-requirements-rebind](review-exchange-plan-only-requirements-rebind.md) — one canonical snapshot producer for review-exchange requirements digests.
