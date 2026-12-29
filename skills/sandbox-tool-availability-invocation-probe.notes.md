# Notes: Probe Tool Availability by Invocation, Not by Inspection

Supporting evidence for `sandbox-tool-availability-invocation-probe.md`. Generalized from a
verified-local session; identifiers are intentionally omitted.

## Session context

- Environment: a hosted agent platform that offers (a) a sandboxed code runtime whose tool
  catalog is fixed for each turn and (b) direct native tool calls at the harness level.
- Work: a multi-step delivery task in a shared repository that required shell execution, Git
  signing, and pull-request operations.
- Constraint: the sandboxed runtime rejected every shell invocation with an unknown-tool error
  for several turns.

## Timeline evidence

1. Sandbox invocation failure. A zero-side-effect shell call through the sandbox API returned
   the unknown-tool error. This was repeated on each of three consecutive turns with the same
   result.
2. False positive from inspection. An introspection pass over the runtime's proxy object
   reported several plausible executor names (the primary name and five guessed aliases) as
   present and callable. Every invocation through each of these names still failed with the
   same unknown-tool error. Conclusion: the proxy resolves names that are not registered in
   the per-turn catalog.
3. Read-only delivery. While execution remained unavailable, the session completed every
   deliverable that did not need execution: test-result evaluation, a disposition table, the
   exact remaining commands for an unblocked turn, and the values that the later verification
   had to confirm.
4. Recovery. After the turn reported the blocker, a new turn began with a relaunched harness.
   A single native direct shell call succeeded immediately. All shelled work ran normally in
   the same turn.

## Commands

The zero-side-effect probes used:

```bash
# Through the sandbox API of the runtime: returned the unknown-tool error on every alias.
# As a native direct harness call:
echo <marker> && <auth-status-command>
# Result: marker printed, authentication listing succeeded.
```

## Decision rules that the evidence supports

- Invocation is the only authoritative probe. Name and property inspection of a sandbox proxy
  can report unregistered names as callable.
- A sandbox catalog is per-turn and per-confinement. It can omit tools that the host harness
  exposes natively. After a relaunch, probe again once instead of carrying over a stale
  conclusion.
- Repeated probing of a fixed catalog yields no new information. One invocation per interface
  per turn is enough; further retries only consume turns.
- Read-only work first keeps an execution outage low-cost: the unblock was one probe and one
  continuation, not a re-plan.

## Privacy notes

Internal paths, organization and repository identifiers, issue and pull-request numbers, and
personal identifiers are intentionally omitted from the main entry and from these notes. The
generalized interface terms ("sandboxed code runtime", "native direct call") describe the
public capability model of hosted agent platforms and are sufficient for the decision rule.

## v1.1.0 — wrapper catalog is not a native availability list

Source: one session that blocked an operational validation task after it misread a wrapper tool
catalog. Repository and organization identifiers are omitted.

Pattern, with repository identifiers removed:

- The host harness offered two tool routes: a code-mode wrapper runtime with its own per-turn tool
  catalog, and direct native tools outside the wrapper. The harness instructions stated that
  wrapper tools run inside the wrapper and that other available tools are normal direct calls.
- At the start of the turn, two direct native shell calls succeeded.
- Later in the same turn, a shell invocation made through the wrapper returned an unknown-tool
  error. Enumerating the wrapper's tool catalog showed no shell tool.
- The session treated the wrapper-only result as proof that the shell capability was unavailable
  and reported the task blocked. It did not re-check the earlier successful native tool results
  or call the native shell directly.
- In the next turn, one direct native shell call printed a marker and succeeded. The capability had
  been available during the blocked turn.

Decision rules that the evidence supports:

- A wrapper catalog names only the tools routed through the wrapper. It is not an availability
  list for native tools.
- A successful direct native invocation earlier in the same session remains evidence of
  availability. A later failure through another interface does not cancel it. Check the session
  tool results before a blocker report.
- When the harness states a routing rule for wrapper and native tools, call native tools directly
  and do not test for them through the wrapper.
- A blocker report must not contradict the session's own successful tool results.

Limits:

- This is one observed hosted harness session. The rule is general to wrapper catalogs but was not
  measured across several harnesses.
