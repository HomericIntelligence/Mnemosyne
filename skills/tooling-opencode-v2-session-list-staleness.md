---
name: tooling-opencode-v2-session-list-staleness
description: "Distinguish a skill file that exists on disk from a running session that has not listed it. Use when a session or old archived context reports a missing skill or plugin, when the skill file exists on disk or the recent resolve shows it was added, or when a plugin command name is absent from PATH and an install failure is suspected."
category: tooling
date: 2026-12-02
version: "1.1.0"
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

An OpenCode plugin can provide skills, hooks, or tools without installing a console command. A missing executable is not proof that the plugin is absent. Check the documented install surface before you reinstall.

## When to Use

- You invoke a plugin command and the command list in your session context does not contain it.
- You search a skill directory and find multiple skills that are absent from your session context.
- You resume an old session and find a skill (or its description) missing from your session context.
- A command such as `command -v <plugin>` fails, and you are about to treat that as a missing install.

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

### Check the install surface before you infer a missing install

1. Read the plugin's documented install surface. A plugin package can load through a configuration entry without a console command. Do not use `command -v` as install evidence for such a package.
2. Check the plugin entry, the cached package tree, and the skill directory. Confirm that the package includes the skill files or plugin entrypoint that the session expects.
3. If the files exist, treat the missing skill IDs as session state. Refresh the session or inspect the active agent's skill allowlist.
4. If the files do not exist, the install is incomplete. Use the missing-helper fallback or reinstall from the documented source.
5. Treat a change in the available-skills list without a file change as further proof that the list is session state. Do not reinstall only because the list changed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Searching disk for the skill | Looked for a missing skill file and found the directory listed. | The file existed, but the session context still resolved from an older list. | Distinguish "content on disk" from "content injected in this session." |
| Checking session start before file times | Compared a session started before the plugin install. | The session's list could not contain the skill because the install came later. | The list updates only at session start or explicit reload. |
| Treating a missing console command as a missing install | Ran `command -v <plugin>` and planned a reinstall. | The package was a plugin-only package. The command never existed, but the plugin entry and skill files were present. | Check the documented install surface before you reinstall. |
| Trusting a changing skill list as install status | Treated unavailable skill IDs as proof that the plugin was absent. | The skill files existed, and the list changed later without an install change. | Use the package tree and configuration as install evidence, not the session list. |

## Results & Parameters

### Configuration

| Key | Value |
| --- | --- |
| Rescan interval | on the order of an hour, and after each successful file layout change |
| List root | `~/.config/opencode/skills/` |
| Uptime side effect | a running process that presented the list at session start omits skills added after start |
| Install evidence | plugin configuration entry, cached package tree, and skill files |
| Not install evidence | a session's available-skills list or a missing console command |

### Expected Output

- Disk content appears in a new session after a restart.
- An already-running session keeps the old list until closed.
- A plugin-only package can be installed and active while its command name is absent from `PATH`.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| OpenCode v2 server | Reproduced many stale-list gaps of this controller-plan problem. | [notes.md](./tooling-opencode-v2-session-list-staleness.notes.md) |
| OpenCode v2.4.3 with a plugin-provided skill catalog | The plugin entry, cached package, and skill files were present. The plugin had no console command, and many skill IDs were unavailable in one session. A later list refresh exposed them without an install change. | [notes.md](./tooling-opencode-v2-session-list-staleness.notes.md) |

## References

- [OpenAI platform policy](https://openai.com/policies/platform-policies/) — refers to evidence records; not required for retrieval.
- Evidence details are in the [notes](tooling-opencode-v2-session-list-staleness.notes.md).