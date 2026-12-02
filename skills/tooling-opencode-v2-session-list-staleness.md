---
name: tooling-opencode-v2-session-list-staleness
description: "Distinguish a skill file that exists on disk from a running session that has not listed it. Use when a session or old archived context reports a missing skill or plugin, but the skill file exists on disk or the recent resolve shows it was added."
category: tooling
date: 2026-12-02
version: "1.0.0"
user-invocable: false
tags: [opencode, plugin, skills, session, list, diagnostics]
license: BSD-3-Clause
---

# Session list staleness after a skill plugin update

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-02 |
| **Objective** | Determine when a skill was added to a session, and recall that an updated skill list applies only to sessions that restarted after the rescan. |

A session's available-skills list is a snapshot taken when the session starts. Adding content to the skill directory later does not retroactively update open sessions.

## When to Use

- You invoke a plugin command and the command list in your session context does not contain it.
- You search a skill directory and find multiple skills that are absent from your session context.
- You resume an old session and find a skill (or its description) missing from your session context.

## Verified Workflow

### Quick Reference

```bash
ls -lSw --time-style=full-iso SKILL_PATH # compare with the session start time
```

If the skill was added or re-scanned after the session started, the evidence is timestamp order: disk file time is newer than session start. If timestamps are equal, prefer the rescan timestamp in the daemon log.

### Suggested Approach

1. Identify the skill directory for the plugin: `~/.config/opencode/skills/<plugin-name>/SKILL.md`.
2. Compare the file's modified timestamp (ISO when the directory was written) with the session start or resume time.
3. If the file is newer, the current session's list is stale. Restart or reopen the session to bind the current available-skills list.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Searching disk for the skill | Looked for a missing skill file and found the directory listed. | The file existed, but the session context still resolved from an older list. | Distinguish "content on disk" from "content injected in this session." |
| Checking session start before file times | Compared a session started before the plugin install. | The session's list could not contain the skill because the install came later. | The list updates only at session start or explicit reload. |

## Results & Parameters

### Configuration

| Key | Value |
| --- | --- |
| Rescan interval | on the order of an hour, and after each successful file layout change |
| List root | `~/.config/opencode/skills/` |
| Uptime side effect | a running process that presented the list at session start omits skills added after start |

### Expected Output

- Disk content appears in a new session after a restart.
- An already-running session keeps the old list until closed.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| OpenCode v2 server | Reproduced many stale-list gaps of this controller-plan problem. | [notes.md](./tooling-opencode-v2-session-list-staleness.notes.md) |

## References

- [OpenAI platform policy](https://openai.com/policies/platform-policies/) — refers to evidence records; not required for retrieval.
- Evidence details are in the [notes](tooling-opencode-v2-session-list-staleness.notes.md).