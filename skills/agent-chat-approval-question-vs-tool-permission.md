---
name: agent-chat-approval-question-vs-tool-permission
description: "Diagnose repeated approval requests from a coding agent and locate their instruction or permission source before you change its configuration. Use when agents keep asking for permission to run routine mutations, or when repository instructions and permission rules do not explain the requests."
category: tooling
date: 2026-12-30
version: "1.2.0"
user-invocable: false
verification: verified-local
tags:
  - agent
  - permissions
  - approval
  - instructions
  - allowlist
  - system-prompt
  - model-selection
---

# Chat Approval Questions Versus Tool Permission Prompts

Follow the [agent authority and host permissions policy](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/agent-authority.md)
for authority, host permissions, security invariants, and stop conditions. This skill classifies
approval requests; it does not grant authority.

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop routine approval requests with the correct mechanism. |
| **Outcome** | Operational. A model-specific built-in prompt was identified in a live session. Its replacement was not applied. |

## When to Use

- A user reports that agents ask for approval before routine mutations such as commit, push, or PR creation.
- The user pastes the request text, and you must find its source.
- A permission config already allows the tool, and requests continue.
- Project instructions permit the work, but the effective agent has no custom system prompt that explains the requests.

## Verified Workflow

### Quick Reference

Classify the request first. Two different sources produce an approval request:

| Source | How it looks | Where the fix is |
| --- | --- | --- |
| Tool permission layer | A harness dialog for a tool call, a path, or a command pattern | The agent permission config |
| Model chat question | Agent prose such as "May I commit and push?" with a numbered option list | The instruction source identified from the effective agent and model |

For a model chat question, find the exact instruction before you edit it. It can be in an appended
instruction file or in a model-specific base prompt.

### Suggested Approach

1. Read the pasted text. A question with a numbered option list from the agent is a chat
   question. No permission setting can stop it. Do not edit the permission config for it.
2. Locate the instruction source. Read the effective agent definition and active model. Search
   project instructions, global instructions, configured agent prompts, and installed prompt
   sources for the exact approval wording. A compiled host can have no editable local prompt file,
   so a no-match local search does not identify the source.
3. If the effective agent has no custom system prompt, inspect the host's model-specific base
   prompt at the matching public version. An exact wording match identifies that base prompt. Do
   not infer a custom launcher or gateway only because configuration files lack the wording.
4. If an appended instruction file causes the question, write the replacement rule in the global
   instruction file that the agent loads in every session. State that the user request and the
   canonical authority policy already cover commit, push of the agent's own branch, and PR work.
   State the narrow set of actions that still need a question: those that destroy work the agent
   did not create. Check that the project instructions do not already state this. A project rule
   that exists and is ignored means that a global rule can still help.
5. If a built-in base prompt causes the question, use the host's supported replacement mechanism
   instead of adding a contradictory instruction file. In OpenCode V2, a non-empty
   `agents.<id>.system` value replaces the provider base prompt, while project instructions remain
   appended. Preserve the base instructions that still apply in the replacement. Test the
   replacement in a fresh session. A prompt replacement does not change tool permission rules.
6. For a tool permission dialog, read the effective config. Check the global file, then the
   project file, then per-agent overrides. Check path rules too: a worktree outside the project
   directory can trigger an external-directory prompt even when the command pattern is allowed.
7. If the user wants an allowlist, set the host default for the command tool to ask, then list
   only the specific commands the task needs. Read the host's own matching order and precedence.
   Do not assume that one order applies to every host.
8. Tell the user what a pattern allowlist cannot do. If the host matches command prefixes, an
   allowed `git push origin *` also allows a force push because the pattern cannot exclude a
   flag from an allowed prefix. Closing that gap needs a narrow deny rule. Apply that rule only
   after you confirm the host's policy and matching syntax.
9. Back up the config before the edit. Validate it with the tool's own parser. A strict JSON
   parser can reject comments and trailing commas that the tool accepts.

If the harness log does not record permission events, do not claim a cause. State the
classification evidence you have and the limit. An exact prompt-source match can identify a model
chat cause without a permission-event log.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Blacklist | Allow all, ask on a list of destructive commands | The pasted request was a chat question, so the config could not affect it | Classify the request source before you edit config |
| Log search | Search the harness log for permission asks | The log recorded only HTTP polling of the permission endpoint | Do not rely on logs to name the prompt; ask for the exact text |
| Repository-only search | Search repository and global instruction files, then infer a custom launcher when they have no match | The model-specific base prompt was compiled into the host, so no editable local file contained the wording | Inspect the effective agent and model, then match the exact wording against the public base-prompt source |

## Results & Parameters

### Configuration

Use the host's own configuration schema and parser. The safe shape is:

- default ask for command execution;
- allow only the command patterns the task needs;
- add a narrow deny for dangerous flags that a broad allow would include.

Do not copy this shape as a portable file. Host configuration owns the exact keys and matching
rules. Follow the canonical authority policy for the action, not the pattern.

For a prompt-source repair, use the instruction layer that owns the source:

- appended instruction file: edit the file that the agent loads;
- model-specific base prompt: use the host's documented system-prompt replacement;
- tool permission dialog: use permission rules, not prompt text.

### Expected Output

- The approval request has evidence that names a tool permission rule, an appended instruction, or a model-specific base prompt.
- Chat questions for routine work stop, or become rare. The effect depends on the model and prompt replacement.
- Commands outside the allowlist request approval according to host policy.
- A prompt replacement preserves necessary base instructions and leaves tool permission behavior unchanged.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private | One local session | Config and instruction file changed. Live effect not measured. |
| OpenCode v2.3.2 with a Kimi-family model | Live approval-question diagnosis | The effective build agent had no custom system prompt. Exact wording matched the public model-specific base prompt. No replacement was applied. See [notes](agent-chat-approval-question-vs-tool-permission.notes.md). |

## References

- [Agent authority and host permissions](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/agent-authority.md)
- [OpenCode V2 agents: system-prompt replacement](https://opencode.ai/docs/agents#system)
- [OpenCode model-specific Kimi base prompt](https://github.com/anomalyco/opencode/blob/dev/packages/core/src/plugin/system-prompt/kimi.txt)
- [Least-privilege tool scopes](automation-agent-tool-scopes-least-privilege.md)
