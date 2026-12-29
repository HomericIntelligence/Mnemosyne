---
name: hephaestus-issue-body-dependency-parse
license: BSD-3-Clause
description: "Diagnose and prevent a Hephaestus automation-loop implementation hold caused by issue-body dependency parsing: the admission gate reads issue numbers from dependency keyword lines and holds implementation until each parsed issue closes. Use when: (1) repository or intake preparation completes but no implementation claim or agent session starts for hours, (2) an issue body mentions a parent epic or tracker after a dependency keyword or on the same line as one, (3) you author or edit issue bodies that the loop will process, or (4) the loop summary says the item is RESUMABLE at implementation with zero sessions."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - hephaestus-automation
  - automation-loop
  - admission
  - dependency-parser
  - issue-body
  - blocked-by
  - epic
  - implementation-stall
  - zero-session
  - parse-issue-dependencies
---

# Hephaestus Issue-Body Dependency Parse

## Overview

| Field | Value |
| ------- | --------- |
| **Date** | 2026-12-29 |
| **Objective** | Find and remove an implementation admission hold that comes from how the Hephaestus automation loop parses dependency edges out of an issue body, and write issue bodies that do not create false dependency edges. |
| **Outcome** | Operational. A leaf issue waited for hours with zero agent sessions because its body carried `Blocks: ... #<epic>` on the `Blocked by:` line; the parser added the open epic as a dependency. A body rewrite that removed the epic reference unblocked the implementation claim within 14 seconds. |
| **Verification** | verified-live: the symptom reproduced on one leaf issue, `parse_issue_dependencies` explained the hold, and the rewrite restored the implementation claim on the next loop run. |

The implementation admission gate derives a hard dependency list from each issue body with
`parse_issue_dependencies` (in `hephaestus/automation/pipeline/admission.py`). The parse is
text-based and positional:

- The parser searches each line for a dependency keyword: `depends on`, `blocked by`, `requires`,
  or `dependencies` (case-insensitive).
- The scan starts at the first keyword on the line and covers the rest of that line in clauses.
  A clause ends at a sentence boundary (`. `, `? `, `! `), a semicolon, a comma, or a bracket.
  Each `#N` in a clause becomes a dependency, except a clause that contains parent or epic prose
  (`part of`, `child of`, `sub-issue of`, `parent`, `epic`, `relates to`).
- The parser also reads list items that start with `- #N` or `* #N` under a `## Dependencies`
  heading.

The gate then holds the implementation stage until every parsed dependency is CLOSED (it reads
live facts for each number; a failed fact read also holds the item).

A common authoring pattern defeats the rule: the line

```markdown
- Blocked by: nothing. Blocks: every component page in #<epic>.
```

matches `blocked by`. The second sentence is a clause in the same line scope. It carries
`#<epic>`, and `blocks` is not a parent-prose word. The epic becomes a hard dependency of the
leaf. An epic closes only after all children finish, so the leaf waits without end.

Symptom: repository or intake preparation completes, then the run makes no progress. The item sits
in the implementation stage with zero agent sessions; the round ends as
`RESUMABLE at implementation` (usually at a round cap), and repeated rounds repeat the hold. The
log can also show `dependency facts could not be read` while the gate retries the fact read.

## When to Use

- Repository or intake preparation completes, but no implementation claim, workspace, or agent
  session starts for hours; the issue has no PR.
- The run summary reports `RESUMABLE at implementation` and the session store shows no session for
  the intake directory.
- A run log shows `dependency facts could not be read` while an item waits in the implementation
  stage.
- You author, generate, or edit issue bodies that a Hephaestus automation loop will process.
- You want sibling leaves to gate each other through the issue body.

## Verified Workflow

### Quick Reference

Rule: do not put `#N` after a dependency keyword on the same line unless the close of issue N is
the intended gate. Keep a non-gating `Blocks:` sentence in a separate paragraph, and put no issue
number on any line that carries a dependency keyword unless that number is the intended gate.

Inspect the parser output for a live issue:

```bash
python3 - <<'EOF'
import subprocess
from hephaestus.automation.pipeline.admission import parse_issue_dependencies

body = subprocess.run(
    ["gh", "issue", "view", "<issue>", "--repo", "<owner>/<repo>",
     "--json", "body", "--jq", ".body"],
    capture_output=True, text=True, check=True,
).stdout
print(parse_issue_dependencies(body))
EOF
```

Safe dependency sections:

```markdown
## Dependencies

- Blocked by: #<sibling> — lands first and closes via its own PR.
```

```markdown
## Dependencies

- Blocked by: nothing. Downstream component pages consume this leaf after it lands.
```

The first shape creates one valid gate on a real close. The second shape yields an empty list.

### Suggested Approach

1. Classify the stall before you change timeouts. If repository or intake preparation completed
   and the session store has zero sessions for that intake directory, the item never reached agent
   work: the hold is before the model. Do not raise timeouts, and do not relaunch again and again;
   each round parses the same body and holds again. For model-level zero-progress stalls, see
   signature 11 of [hephaestus-interrupted-implementation-lane-recovery](hephaestus-interrupted-implementation-lane-recovery.md).
2. Extract the parsed list from the live body (Quick Reference). For each parsed `#M`, decide
   whether the intended design is "hold until M closes". An edge to a sibling leaf that closes with
   its own PR is a valid gate. An edge to an epic, tracker, or parent that closes only after all
   children is a self-deadlock.
3. Find the sentence that created a bad edge. Search the body for dependency keywords. Remember
   that the scope starts at the first keyword on a line and covers the rest of that line, split
   only at sentences, semicolons, commas, and brackets. A `Blocks: ... #N` sentence on the same
   line as `Blocked by:` is in the scope. A `#N` in a clause that also says `part of`, `parent`, or
   `epic` is skipped by the parent-prose exclusion, but do not rely on that wording for a new edge.
4. Rewrite the body. Keep the Dependencies section with one edge per list item. Use numeric
   blocked-by edges only for siblings that close through their own PR. Remove issue numbers from
   every line that carries a dependency keyword unless that number is the intended gate. A plain
   `- Blocks: #N` line without another keyword is not parsed, but do not rely on that shape; put
   the downstream description in a paragraph with no keyword line.
5. Verify the parse on the re-read body. Re-read the issue after the edit and check that
   `parse_issue_dependencies` equals the expected list. A read immediately after an edit can return
   the previous body; re-read once before you conclude that a rewrite did not apply.
6. Apply the same check to every body you generate from a template. A shared template repeats the
   trap in every child issue. Search all candidate bodies for keyword lines that contain `#`, then
   parse each one.
7. Relaunch the loop after the rewrite. A leaf with a clean dependency list claims the
   implementation stage within seconds of repository preparation (observed: about 14 seconds). If
   the item still holds, run the parse check on the live body again.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Waited for the round cap and raised timeouts | Left the item in the run; each round ended at the round cap with the item `RESUMABLE at implementation` and zero sessions | The hold is semantic, not a timing failure; the parsed epic stays OPEN while its leaves run, so the gate never opens | Check the parsed dependency list before you adjust a timeout |
| Treated the GraphQL retry warnings as the root cause | Focused on the `dependency facts could not be read` warnings while the item held | The gate reads live facts for each parsed dependency; a failed read also holds, but the durable block is the false open-epic edge that remains after fact reads succeed | Fix the parsed dependency list, not the fact read |
| Reset the loop repeatedly | Killed held rounds and started fresh loops | Every round re-reads the same body text and holds identically | Relaunch only after `parse_issue_dependencies` returns the intended list |
| Fixed one issue body | Rewrote the Dependencies line for one leaf only | Every leaf body generated from the same template carried the same `Blocks: ... #<epic>` sentence, so the other leaves kept holding | Search all generated bodies for keyword lines with `#` and parse each one |

## Results & Parameters

### Configuration

```yaml
dependency_keywords: [depends on, blocked by, requires, dependencies]
scope:
  start: first keyword on the line
  clauses: split at sentence boundary, semicolon, comma, or bracket
  skip: clauses that contain part of / child of / sub-issue of / parent / epic / relates to
dependencies_section:
  heading: "## Dependencies"
  list_pattern: "^- #N" or "^* #N"
gating: hold implementation until each parsed dependency is CLOSED
```

### Expected Output

- `parse_issue_dependencies` on the rewritten body equals the intended dependency list (empty for a
  leaf that has no gating dependency).
- The next run claims the implementation stage within seconds of repository preparation
  (measured: about 14 seconds).
- Each intended sibling edge still holds until the sibling's PR closes its issue.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Hephaestus automation loop with one documentation issue tree | A leaf issue held for two hours with zero agent sessions because its body carried `Blocks: ... #<epic>` on the `Blocked by:` line; the parser added the open epic as a dependency. Rewriting 12 leaf bodies to numeric sibling edges, then re-verifying with the parser, unblocked the implementation claim within 14 seconds. | See [notes.md](hephaestus-issue-body-dependency-parse.notes.md) |

## References

- [hephaestus-interrupted-implementation-lane-recovery](hephaestus-interrupted-implementation-lane-recovery.md) —
  recovery for interrupted implementation lanes; its signature 11 covers the model-level
  zero-progress timeout that this skill distinguishes from an admission hold.
- [automation-loop-exclude-epic-roadmap-issues](automation-loop-exclude-epic-roadmap-issues.md) —
  excluding epic and tracker issues from discovery; this skill covers how an epic mention in a
  leaf body becomes a false dependency edge.
- Parser source: `hephaestus/automation/pipeline/admission.py` (`parse_issue_dependencies`,
  `dependency_block_reason`).
