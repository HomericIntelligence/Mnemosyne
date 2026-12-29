# Notes: shell interpolation corrupts prose-bearing JSON payloads

Supporting evidence for `shell-prose-json-payload-corruption.md`. Main-file rules stay in the main file; this file holds privacy-safe session detail.

## Verified context (privacy-generalized)

Source session: a bounded issue-plan and review exchange batch in a private code repository. A stateless review-exchange helper consumes one JSON input file per step (`inspect`, `prepare-plan`, `prepare-review`, `verify-publication`). Each prepare input embeds a Markdown content file and an event record. The helper returns either a rejection (exit 1) or a ready prepared operation whose exact body is published to an issue comment and verified by exact readback.

## Failure 1: double-quoted jq program with backticked prose

The review preparation input was assembled with one `jq` program inside a double-quoted shell argument. The program read the review Markdown with `--rawfile` (safe) and embedded the event fields as inline JSON literals. The finding impact text contained Markdown code spans (backticked identifiers).

Observed behavior:

- The shell executed the backticked identifiers as commands; stderr showed command-not-found messages.
- The output file could not be parsed: `json.load` failed with "Expecting value: line 1 column 1 (char 0)".
- The helper returned exit code 1 with "The input is not valid bounded JSON." No remote write occurred.

Repair:

- Rebuilt the input file with `python3 - <<'PY'` (single-quoted heredoc), reading the snapshot JSON and the review Markdown file, building the event dictionary with Python string literals, and writing with `json.dump`.
- The same helper call then returned status `ready` with a create operation for the review comment.
- Publication and exact-readback verification succeeded with a verified receipt whose body digest equaled the prepared operation body digest.

## Failure 2: compound command with prose quoting before a publication

A shell command built a JSON report record that contained apostrophes and quotes and, in the same `&&` chain, published a prepared review comment. Shell parsing failed and the whole chain stopped before the publication step. The publication was re-run as its own simple command, read back, and verified.

## Safe patterns used after repair

```bash
# Full JSON input from files under a quoted heredoc.
python3 - <<'PY'
import json
snap = json.load(open("snapshot.json"))
content = open("review.md").read()
event = {"event_type": "reviewer_assessment", "responses": []}
json.dump({"snapshot": snap, "content": content, "event": event}, open("prep.json", "w"))
PY

# File field injection with jq.
jq --rawfile content review.md '.content = $content' prep_base.json > prep.json

# Exact prepared body to JSON payload, then one write call.
jq '{body: .operation.body}' prepared.json > payload.json
gh api repos/<owner>/<repo>/issues/<number>/comments --input payload.json
```

## Verification and limits

- Verified locally in one session by the helper's ready result and the publication verifier's verified receipt.
- Single-case evidence; no automated test was added for this prose workflow.
- The underlying mechanism is standard shell command substitution inside double-quoted strings.
