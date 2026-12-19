# Notes: Codex agent-message ResponseInput repair

Companion evidence for [codex-agent-message-responseinput-repair](codex-agent-message-responseinput-repair.md).
Identifiers, paths, hosts, and private model names are generalized.

## Observed failure

- A persisted multi-agent client thread failed every new turn with HTTP 400,
  `type: invalid_request_error`, `param: input`, `code: invalid_type`. The
  message was `Invalid JSON data: Failed to deserialize the JSON body into the
  target type: input: data did not match any variant of untagged enum
  ResponseInput at line 1 column <N>`.
- Error columns observed across retries with short appended messages:
  1,333,226; 1,333,359 (+133); 1,334,086 (+727). The column moved with additions
  because the untagged enum error is reported at the end of the input array.
- The first failure occurred immediately after the first `agent_message`
  response item entered the parent history, from a subagent whose turn failed.
  The child subagent thread also contained an `agent_message` task item and
  failed on its first request at column 29,351.
- The stored response item types in the parent were: 168 `function_call`,
  168 `function_call_output`, 84 `reasoning`, 36 `message`, 6
  `custom_tool_call`, 6 `custom_tool_call_output`, and 1 `agent_message`. All
  types except `agent_message` are standard Responses API input items.

## Minimal probe

- Direct response requests with the same model and provider headers:
  - Standard user message input: HTTP 200 with a response object.
  - One `agent_message` input item: HTTP 400 with the exact `ResponseInput`
    message (at column 208 in the small body).
  - Standard user message body after conversion: schema accepted (a transient
    503 was a separate serving-availability error).
- This confirms the item type, not body size or JSON syntax, causes the 400.

## Repair measurements

- Two rollout files were affected: the parent thread (3,159,869 bytes, 923
  records) and its child subagent thread (58,704 bytes, 13 records).
- The rejected items were at rollout ordinal 905 in the parent and ordinal 11
  in the child. Each line was converted from `agent_message` to `message` with
  `role: user`, and padded with trailing spaces to the original line byte
  length: parent 1,086 -> 1,040 + 46 spaces; the child line was padded the same
  way.
- The stored thread history projection state had `next_rollout_byte_offset =
  3,159,869` and ordinal 923. After the edit, the file size and line count were
  unchanged, so the projection remained aligned.
- A backup directory stores the original config and both rollouts.

## Tool exposure and feature flags

- `features list` showed `multi_agent` as deprecated, effective true, and
  `multi_agent_v2` as stable, effective false.
- Running `features disable multi_agent` wrote `[features] multi_agent = false`,
  but a warning said this flag controls only the V1 fallback. A captured request
  after that change still had the `collaboration` tool namespace.
- Setting `[agents] enabled = false` removed the `collaboration` namespace and
  its subagent tools from the captured request `tools` array (7 tools remained,
  including `exec_command`, `apply_patch`, and `goals`).
- Capture method: a local Python HTTP server recorded the first POST body and
  returned 400; the provider `base_url` pointed at
  `http://127.0.0.1:<port>/v1`, and the client ran one short prompt. No model
  call was needed.
- The client extension also stored feature overrides in its app-server settings
  file; check those if config changes do not reach the running app server.

## Resume verification

- An isolated copy of the client home contained the patched rollout and copied
  SQLite state files; the copied thread row pointed at the copied rollout.
- `codex exec resume -m <model> <thread-id> "Reply with one word: OK"` returned
  `OK` after the patch.
- Before the patch, the same command returned the exact `ResponseInput` 400.
- With a different model after the patch, the request failed with HTTP 400
  `Custom tools with a grammar format are not supported; only free-form text
  custom tools are accepted. (parameter=tools)`. The captured tools list
  contained a `custom apply_patch` tool. This is a model and tool-schema
  compatibility issue.

## Related

- The worker's OpenCode store repair and batch resume coordinator are separate
  recovery areas; see related skills.
