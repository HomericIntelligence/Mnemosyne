---
name: codex-agent-message-responseinput-repair
description: "Repair a persisted Codex thread whose Responses API turns fail with HTTP 400 `untagged enum ResponseInput` after a subagent handoff item enters its history. Use when every new turn fails on `input`, the error column moves as messages grow, or you must edit rollout history and disable subagent tools without breaking the history projection."
category: tooling
date: 2026-12-18
version: "1.0.0"
user-invocable: false
tags: [codex, responses-api, session-recovery, rollout-jsonl, multi-agent, schema-mismatch, tool-schema]
---

# Repair a Codex thread rejected by the Responses API input schema

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Restore a persisted Codex thread that the Responses API rejects with `untagged enum ResponseInput`, and stop the client from adding the rejected item type again. |
| **Outcome** | Successful. Converted subagent handoff items to standard user messages in the parent and child rollouts, disabled subagent tools, and verified a resumed turn in an isolated copy. |

## When to Use

- A saved Codex thread fails every new turn with HTTP 400 `invalid_request_error`, `param: "input"`, and a message that contains `data did not match any variant of untagged enum ResponseInput`.
- The first failure occurs right after `spawn_agent` or another multi-agent handoff item (`type: "agent_message"`) enters the conversation.
- The reported line and column change when you append messages, but the error remains.
- You must repair stored rollout history and keep the client history projection consistent.
- You must stop subagent tools from emitting the rejected item type.
- After the input error stops, a model returns HTTP 400 about `tools` and a custom tool with a grammar format.

## Verified Workflow

### Quick Reference

| Rule | Reason |
| ------ | -------- |
| Read `untagged enum ResponseInput` as an item-type mismatch | The server accepted the JSON syntax and rejected one item in the `input` array. It is not a body-size limit or truncated JSON. |
| Do not use the reported column to find the bad item | An untagged enum reports the failure at the end of the `input` array. The column moves when you add messages. |
| Confirm the item with a minimal direct probe | A standard user message returns 200; the suspect item type returns the same 400. |
| Convert `agent_message` to a standard user `message` item | The Responses API accepts `{"type":"message","role":"user","content":[...]}`. Keep the original content. |
| Keep each edited rollout line the same byte length | Append trailing JSON whitespace when the replacement is shorter. The history projection stores byte offsets and line ordinals. |
| Repair the parent and child rollouts | A subagent handoff appears in the parent result and in the child task prompt. |
| Disable subagents with `[agents] enabled = false` | The deprecated `multi_agent` feature flag can still leave the collaboration tools in the request. |
| Verify the `tools` array with a local capture endpoint | Check that the subagent namespace is gone before you resume the thread. |
| Treat a later `tools` grammar error as a separate problem | It is a model and tool-schema compatibility issue, not remaining bad history. |

### Suggested Approach

1. Reproduce the failure on an isolated copy. Copy the client config, model catalog, SQLite state files, and the affected rollout. Update the copied thread record so it points at the copied rollout. Run a small resume prompt and confirm the same 400. Do not test or edit the live thread first.
2. Inventory the stored response items for the failing thread. Group them by payload type. Look for a client-specific type that first appears in the failing turn. In this failure class the type is `agent_message`, the multi-agent handoff item. Compare accepted Responses API input item types (`message`, `reasoning`, `function_call`, `function_call_output`, `custom_tool_call`, `custom_tool_call_output`) with the stored types.
3. Confirm the candidate with a minimal request to the same endpoint. A request with a standard user `message` item must return 200. A request with the suspect item must return the same `untagged enum ResponseInput` 400. This probe separates a bad item type from an endpoint outage.
4. Back up the live config and all affected rollout files. Record the file sizes and line counts.
5. Convert each rejected item in each affected rollout. Use a standard user message: set `payload.type` to `message`, set `role` to `user`, keep `content` and its text, use a `msg_` identifier, and remove client-only fields such as `author` and `recipient`. Append spaces to the JSON line when the new text is shorter so the serialized line keeps the original byte length. Keep the line count and newlines. The thread history projection stores `next_rollout_byte_offset` and a line ordinal; this edit keeps both valid.
6. Disable the client feature that emits the rejected item. In `config.toml`, set `[agents]` with `enabled = false`. A feature flag such as `features.multi_agent = false` is deprecated and can leave the collaboration tools in the request. Reload the client window or restart its app server so it reads the new config. Client extensions can also set feature overrides in their own settings; check those when the tools list does not change.
7. Verify the tool list from a captured request. Run a local HTTP listener that writes the first request body to a file and returns 400. Point the provider `base_url` at that listener and start a client turn. Check that `tools` has no `collaboration` namespace or subagent functions. This check avoids a full model turn.
8. Validate the repaired thread on a fresh isolated copy. Copy the patched rollout and current state files, update the copied thread `rollout_path`, and run the resume command with a short prompt. The request must succeed and return a model reply.
9. If the resumed turn returns HTTP 400 with `param: "tools"` and a message such as `Custom tools with a grammar format are not supported; only free-form text custom tools are accepted`, the history repair is complete. Use a model that accepts the client's custom tool schema, or adjust the tool definition. Do not continue editing the history.
10. Apply the rollout and config edits to the live files only after the isolated copy passes. Tell the owner to reload the client and select a compatible model. Keep the backup directory until the owner confirms the thread works.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Treated the reported line and column as the bad item location | Edited items near the reported column | An untagged enum reports failure at the end of the `input` array, so the column shifts with each appended message | Inspect item types and confirm with a minimal request |
| Assumed truncated JSON or a body-size limit | Retried the same turn and changed message length | The JSON was valid; a different body size returned the same schema error | Read the path `input` and `untagged enum` as a type mismatch |
| Switched to another model before repairing the input | Retried the thread on a second model | Both models rejected the same stored item with the same `ResponseInput` error | Repair the rejected item first |
| Disabled only `features.multi_agent` | Set the deprecated feature flag to false | The warning said it controls only the V1 fallback; the request still included the collaboration tool namespace | Use `[agents] enabled = false` and verify the captured `tools` array |
| Edited the rollout line without length padding | Replaced the item with a shorter JSON line | The history projection tracks byte offsets and ordinals; a shorter line shifts all later records | Pad the converted line to its original byte length |
| Kept retrying after the input error stopped | Re-ran the same model | The model returned a separate 400: `Custom tools with a grammar format are not supported` | Switch to a model that accepts the custom tool schema or adjust the tool |
| Edited the live session before a copy test | Changed the original rollout directly | A bad edit can lose the only copy of the thread history | Test on an isolated copy and keep backups |

## Results & Parameters

### Configuration

Disable subagent tools in the client config:

```toml
[agents]
enabled = false
```

Convert a rejected handoff item to a standard input message:

```json
{"type":"message","id":"msg_<id>","role":"user","content":[{"type":"input_text","text":"<original content text>"}]}
```

Keep the serialized line byte length equal to the original line. In the verified case, the original line was 1,086 bytes and the converted line was 1,040 bytes; 46 trailing spaces restored 1,086 bytes. The rollout file size stayed equal to the stored projection byte offset (`next_rollout_byte_offset`).

### Expected Output

- No saved rollout contains a `response_item` with `payload.type == "agent_message"`.
- The rollout file size equals the thread projection byte offset, and the line count equals the projection ordinal count.
- A resumed copy answers the test prompt and returns no `ResponseInput` error.
- A captured request has no collaboration namespace in `tools`.
- A remaining `tools` grammar error is classified as a model or tool-schema issue.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Codex CLI v0.179.0 | Persisted multi-agent thread with parent and child rollouts, each with one `agent_message` item; repaired line lengths and verified resume on an isolated copy | [notes](codex-agent-message-responseinput-repair.notes.md) |

## References

- [OpenAI Responses API reference](https://platform.openai.com/docs/api-reference/responses)
- Related: [Agent session broadcast delivery verification](agent-session-broadcast-delivery-verification.md)
- Related: [OpenCode V2 corrupt database recovery](tooling-opencode-v2-corrupt-db-recovery.md)
