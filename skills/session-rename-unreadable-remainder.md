---
name: session-rename-unreadable-remainder
description: "Rename the current harness session when a workflow requires it and the tools cannot read the current title. Use when: (1) a completion or workflow step prescribes a session rename that must preserve an unchanged remainder, (2) the available session tools can rename but cannot read the current title, (3) the run is non-interactive so a user-question call cannot recover the remainder, (4) the only readback paths are outside the sanctioned tool surface, or (5) the rename rule is conditional on an unreadable property of the current title (for example, leave an untitled session unchanged), or the protocol gives only the prefix change and no title text."
category: tooling
date: 2026-10-30
version: "1.1.0"
user-invocable: false
tags:
  - session-management
  - session-rename
  - write-only-tool
  - non-interactive
  - assumption-stating
  - done-protocol
  - completion-report
  - harness
  - conditional-instruction
  - prefix-pattern
---

# Session Rename With an Unreadable Remainder

**Supporting detail:** [notes](./session-rename-unreadable-remainder.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-30 |
| **Objective** | Complete a prescribed session rename without corrupting the remainder of a title that the tools cannot read. |
| **Outcome** | Operational decision branch. Verified-live in one completion protocol: the rename tool was write-only, the question call was cancelled by the non-interactive runner, and the reconstructed remainder was applied with the assumption stated. A second verified-local case held the rename as outstanding: the protocol gave only the prefix change and a condition on the unreadable title, with no title text. |

## When to Use

- A workflow or completion protocol renames the current session. An example: replace one status
  prefix with another and keep the remainder unchanged.
- The session tools can rename but return no current title. The remainder is write-only
  inaccessible.
- The run is non-interactive. A user-question call is unavailable or the runner cancels it.
- The only readback paths sit outside the sanctioned tool surface. Examples: local harness
  state stores, protected paths, provider-specific internals.
- The rename rule is conditional on a property of the unreadable title. An example: replace the
  leading status prefix in a titled session, but leave an untitled session unchanged.
- The protocol message gives only the prefix transformation pattern. It does not state the title
  text.

## Verified Workflow

### Quick Reference

```text
1. Probe the session tools for a title readback. None -> the remainder
   is unreadable from tools.
2. Probe interactivity. A cancelled question means: continue with stated
   assumptions.
3. Durable session context supplies the full remainder? Rename, state the
   assumption, give the correction path.
4. No full remainder (a prefix pattern alone is not one), or a rule that
   depends on the unreadable title? Skip the rename and log it as
   outstanding.
```

### Suggested Approach

1. Enumerate the session tools before any rename. If none returns the current title, treat the
   remainder as unreadable from tools. Do not fabricate knowledge of it.
2. Check interactivity. A non-interactive runner can cancel a user-question call and instruct
   the work to continue with stated assumptions. Do not keep the step blocked on a datum the
   harness will not supply.
3. If durable session context supplies the full remainder — for example, the assignment
   objective states the title, or the protocol message quotes the current title — perform the
   rename with the reconstructed remainder. State the assumption plainly in the completion
   report and record the one-operation correction path. A session rename is idempotent, so the
   correction is cheap. A prefix pattern alone is not a remainder: it gives only the
   transformation. It does not show that the current title has that prefix or what text remains.
4. If the rename rule is conditional on an unreadable property of the current title (for example,
   leave an untitled session unchanged), you cannot select a branch without a title readback. Do
   not assume that the prefix is present or that the session is untitled. Skip the rename and
   report it as outstanding.
5. If no durable source supplies the full remainder, do not invent it. Skip the rename and report
   it as outstanding. A missing rename beats a fabricated one: after an overwrite, the true
   remainder is unrecoverable from tools.
6. Never read local harness state outside the sanctioned tool surface to recover the title. This
   holds with and without an explicit do-not-touch directive for those paths.

### If a step is unavailable

- Interactive runs can ask the user for the exact remainder directly. Ask once, then rename.
- Harness generations change. Re-probe the session tool surface on each generation before you
  classify a remainder as unreadable.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Ask the user for the exact remainder | Issued a user-question call for the current title during a non-interactive run | The runner cancelled the call and instructed the work to continue with stated assumptions | A cancelled question is itself the answer about interactivity; reorder the decision to assumption plus stated correction |
| Read the harness's local session store for the title | Evaluated and rejected | The path sat outside the sanctioned tool surface and inside a task directive that forbade those paths | A prohibited read is never the fix for an unreadable remainder; use durable context or skip |
| Rename without stating the remainder assumption | Evaluated and rejected | The operator could not distinguish a reconstructed remainder from a read one | Every reconstructed remainder must carry its assumption and the correction path in the report |
| Blind rename from a prefix pattern | Evaluated and rejected when the protocol message gave only the prefix change and a rule that depended on the unreadable title | No durable source stated the current title, and the rule could not select a branch without a title readback; a rename could assume an absent prefix or discard the true title | A prefix pattern is not a remainder; when a rule depends on the unreadable title, skip the rename and report it as outstanding |

## Results & Parameters

### Configuration

```yaml
probe_order: [session_tool_readback, interactivity, durable_context, skip_and_log]
durable_sources: [full_title_in_objective, quoted_current_title_in_protocol]
not_a_remainder_source: prefix_pattern
conditional_on_unreadable_title: skip_and_log
rename:
  properties: [idempotent, cheap_correction]
  requirement: "state the assumption and the correction path in the report"
forbidden: [read_outside_sanctioned_surface, invent_remainder]
```

### Expected Output

- A session title that carries the required prefix change, or a rename logged as outstanding.
- In the reconstructed case, the completion report names the assumption and the correction path.
- In the conditional case, no rename occurs and the report logs the rename as outstanding.
- Zero reads outside the sanctioned tool surface.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal agent harness | A completion protocol prescribed a prefix-replacing session rename | The session tools were write-only (rename available, no title readback); the runner cancelled the question call and told the work to continue with stated assumptions; the remainder was reconstructed from the assignment objective, the rename succeeded, and the assumption was stated in the report — verified-live first case; see [notes](./session-rename-unreadable-remainder.notes.md) |
| An internal agent harness | A completion protocol prescribed a conditional prefix replacement and gave only the prefix change, not the title text | The session tools exposed rename but no title readback, and no durable context stated the current title; the conditional branch was undecidable, so the rename stayed outstanding and no title was written — verified-local second case; see [notes](./session-rename-unreadable-remainder.notes.md) |

## References

- [automation-session-naming-pr-scoped-not-commit-scoped](automation-session-naming-pr-scoped-not-commit-scoped.md) — session naming conventions for automation sessions.
- [tooling-opencode-v2-session-model-audit](tooling-opencode-v2-session-model-audit.md) — session model and tool-surface audit for one harness generation.
