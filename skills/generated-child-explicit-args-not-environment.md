---
name: generated-child-explicit-args-not-environment
description: "Pass per-run values to a child command with explicit positional arguments, not an environment handoff. Use when: (1) a rendered job or launcher exports per-run identity for its payload, (2) a policy forbids environment variables for run configuration, (3) an environment-surface scan rejects a new exported name, (4) an older rendered artifact must keep its baked behavior, (5) a generated child from another release must resolve its own packaged configuration, (6) the child CLI can select a deployment by a stable identity, (7) a fixed wrapper runs an inner shell that reads a value computed by the outer shell, (8) two callers of the same probe pass different argument sets, or (9) a caller cannot supply an optional positional value from its stored record."
category: architecture
date: 2026-11-24
version: "1.3.0"
user-invocable: false
tags: [environment-variables, explicit-arguments, generated-script, child-process, run-configuration, allowlist, shell-quoting, cross-release, packaged-data, deployment-identity, registry, nested-shell, probe-wrapper, optional-argument, caller-parity, unbound-variable]
---

# Generated Child Commands Take Explicit Arguments, Not Environment

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-24 |
| **Objective** | Remove a per-run environment handoff from a generated child job and give the fixed payload command explicit inputs. |
| **Outcome** | Successful. The generated script passes the values as positional arguments. The retired environment names and their allowlist rows are gone. Behavior tests and CI passed. |

A generated script often starts one fixed command. That command can need values that exist only at launch, such as a recipe identifier or a node count. An `export` is a short solution. It is also ambient run configuration: every descendant inherits it, a stale export changes behavior, and a surface scan must record the new name. Pass the values as arguments to the command instead.

## When to Use

- A rendered batch script, launcher, or child-job template exports identity or shape values for its payload command.
- A repository policy forbids environment variables for run configuration.
- An environment-surface check rejects a new variable name, or reports a stale allowlist row after a removal.
- The payload command is fixed at render time and accepts a stable positional interface.
- Older rendered artifacts are already running and must keep their baked behavior until they finish.
- The generated child comes from another release and reads a registry, context file, or other data that its release packages.
- The generated child CLI has a deployment-identity selector that reads the child installation's own registry.
- A fixed wrapper script runs an inner shell, such as a scheduler or container step, and the inner shell reads a value that the outer shell computed.
- Two callers start the same probe with different argument sets, or one caller omits an optional positional value.

Do not use this skill to hide an environment override behind a new flag. That change moves the input; it does not remove it. Do not put a secret in positional arguments. Secrets need a protected file or descriptor.

## Verified Workflow

### Quick Reference

Replace the export with quoted positional arguments:

```bash
# Before: ambient state for the whole child tree.
export JOB_RECIPE_ID="$recipe_id"
export JOB_NODE_COUNT="$node_count"
exec "$payload_command"

# After: explicit inputs to one command.
exec "$payload_command" "$recipe_id" "$node_count"
```

Define and document the argument order. Update the command contract in the same change.

### Cross-Release Child Data

A child from another release has its own package root and its own registry. Use
the most specific selector that the child owns. When the child CLI can select a
deployment by a stable identity, pass that identity:

```bash
# deployment_selector is the child CLI's deployment-identity option.
# deployment_id is the identity from the parent's validated context.
exec "$child_command" "$deployment_selector" "$deployment_id"
```

The child resolves the identity in its own registry. The parent does not need to
know the child's install layout. The identity must be registered in the child
installation. An unknown identity must fail before the first child effect.

Use an absolute path only when the child CLI has no identity selector. A path is
a location in one installation. Do not pass the parent's path. Resolve the path
with the child's own interpreter:

```bash
child_context=$(
  "$child_python" -c \
    'import sys; from pathlib import Path; from package.data import data_root; print(Path(data_root("registry")) / sys.argv[1])' \
    "$context_name"
) || child_context=""
if [ -z "$child_context" ] || [ ! -f "$child_context" ]; then
  echo "the candidate release has no packaged context: $context_name" >&2
  exit 2
fi
exec "$child_command" --context "$child_context"
```

The parent supplies a stable relative selector. The child release owns the base
path. Check that the result is a readable file before the first child effect.
When the child CLI has an identity selector, test that selector first. Test each
supported older release with its own packaged data. Do not use a synthetic path,
and do not use the parent's path, because either test can pass option parsing
while the real cross-release call fails.

### Nested Child Shell and Optional Positional Inputs

A fixed wrapper can start an inner shell, for example `launcher ... bash -euo pipefail -c '...' --`. A value that the outer shell computes is not visible in the inner shell unless it is exported. Do not rely on an export. Pass the value as a positional argument after `--`, and read it by position in the inner shell:

```bash
# Outer shell computes every probe input.
launcher ... bash -euo pipefail -c '
  expected_cuda="$1"
  interpreter="$2"
  expected_torch_cuda="$3"
  test -n "$expected_torch_cuda"
  ...
' -- "$expected_cuda" "$declared_interpreter" "$expected_torch_cuda"
```

An inner `bash -u` shell aborts with `unbound variable` before the actual check when a value is not passed. That result is a wrapper defect, not a rejected artifact. When an optional positional value comes before a later value, keep an empty placeholder to preserve the positions. Do not shift the positions for one caller.

Every caller of the same probe must pass the same complete argument set. If a caller does not have a value in its record, add an explicit option to supply the value and pass it to the probe. Reject that option for artifact kinds whose probe has no such input. Do not accept an option and ignore it. If the repository derives a command-surface policy or matrix from the CLI, update its option row in the same change.

Test the inner shell boundary. An assertion on the outer process argument list can pass while the inner shell aborts on an unset variable. Run the inner command under `bash -euo pipefail` with a stub for the external launcher, or assert that the child shell receives each documented positional value.

### Suggested Approach

1. **Find the complete handoff.** Search the generated script and its renderer for `export`, `env`, and the payload command line. Do not stop at the source module. Include documentation, help text, and tests that repeat the variable names.
2. **Define one positional contract.** Put stable values in a fixed order, for example `payload <recipe-id> <node-count>`. Quote every value with the shell's quoting helper or a portable quoting routine. A value that is safe today can contain whitespace or shell syntax later.
3. **Remove the exports.** Pass the values directly on the `exec` line. Do not add a fallback that reads the old environment value. A fallback keeps the ambient input and defeats the removal.
4. **Update the user-visible contract.** Change the help text and the task guide. State what the command receives and in what order. If the payload command is optional, state that the default command serves no traffic until the caller supplies one.
5. **Remove the retired surface rows.** A literal scan fails in both directions. When the last occurrence of a name is gone, delete every allowlist row for that name and path pair. Then run the repository's environment-surface check.
6. **Keep older artifacts compatible.** A rendered artifact already in flight keeps its own text. Make the new renderer use arguments. Do not rewrite or signal a running artifact to force the new interface. State this boundary in the change description.
7. **Prove the new handoff with behavior.** Assert that the generated script passes the expected arguments in order. Do not add a test that only checks for the absence of the old literal. That test string becomes a new surface occurrence and can fail the same scan.
8. **Run the focused tests, the type check, and the surface check.** Report the exact commands and results.
9. **Forward outer-shell values into a nested child shell.** Compute the value in the outer shell and pass it after `--` as a positional argument. Do not export it or expect inheritance. A `set -u` inner shell aborts with `unbound variable` before the check starts.
10. **Keep one positional contract across all callers.** Use a fixed position for every input, and keep an empty placeholder when an earlier optional input is absent. If a caller lacks the value in its record, add an explicit option and pass it in. Reject the option for artifact kinds whose probe declares no such input. Update the derived command-surface policy row in the same change.
11. **Prove the inner child boundary.** Assert that the inner shell receives the documented positional values, or run the inner command with `bash -euo pipefail` and a stub for the external launcher. An outer argv-only test can pass while the inner shell fails.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Keep the exports and add allowlist rows | Treated the new names as an accepted surface | The policy forbids environment-based run configuration, and the allowlist is not an approval mechanism | Remove the handoff. Do not grow the surface to make a forbidden pattern pass |
| Add a test that asserts the old name is absent | Searched the generated script text for the retired literal | The test literal is itself a new occurrence, so the surface scan fails again | Assert the positive argument handoff. Do not test a text absence with the forbidden text |
| Keep an environment fallback for old callers | Read the variable when the argument is absent | The ambient value still changes behavior and remains a supported input | Remove the fallback. Give old rendered artifacts their baked behavior and make new artifacts use arguments |
| Pass unquoted values | Interpolated the values directly into the command line | A space or shell metacharacter splits the argument or changes the command | Quote every positional value with the platform's shell-quoting routine |
| Change the source but not the documentation | Updated the renderer only | The help text and task guide still promised the environment variables, so users kept the removed workflow | Update the command contract, help text, and guide in the same change |
| Pass the parent's packaged context to an older child | Reused the absolute registry path from the rendering release | Each release registry accepts only its own paths, so the child refused the path | Prefer the child's identity selector. Otherwise resolve the child's data root with the child's interpreter and pass its own file |
| Omit the selector and rely on an exported identity | Removed the explicit selector and expected the child CLI to read the exported deployment id | The CLI did not read the export; it used its default lane and selected the wrong deployment or none | Pass the identity as an explicit selector argument. An export is not an argument |
| Test a cross-release child with a synthetic path | Supplied a temporary path that the peer had not packaged | The test proved option parsing but missed the real release-boundary failure | Test each supported peer with the file from that peer's own package |
| Defer a missing child context to the child command | Passed the path without an existence check | The failure moved past the selector and lost the actionable release name | Refuse an empty or missing child context before the first probe |
| Read an outer-shell value inside an inner shell | The outer script computed the expected value, but the inner `bash -euo pipefail -c` command read it from the environment without an export | The inner shell exited on `unbound variable` before the import check, and the record showed an empty probe result | Pass the value after `--` as a positional argument and prove the inner shell receives it |
| Update only one caller of the same probe | The build path passed the optional identity as the fourth positional value, but the standalone qualification caller passed three arguments | The two callers ran the probe with different inputs, so the standalone caller could not make the same assertion | Keep one complete positional contract for every caller. Preserve empty placeholders and add an explicit option when a caller lacks the value |
| Accept and ignore an option that does not apply to an artifact kind | Added an engine-specific option without a check in the probe caller | Another engine accepted the option and silently ignored it | Reject the option for artifact kinds whose probe has no such input, and add the option to the command-surface policy row |
| Test only the outer argument list | Asserted the outer process arguments in a unit test | The outer list was correct while the inner shell read an unset variable and failed in production | Run the inner shell with a stub launcher under `bash -euo pipefail`, or assert the child receives each positional value |

## Results & Parameters

### Configuration

```python
# Render-time command contract.
# argv[1] = recipe identifier
# argv[2] = node count
script = (
    "set -uo pipefail\n"
    "umask 077\n"
    f"exec {payload_command} {quote(recipe_id)} {quote(str(node_count))}\n"
)
```

```json
{
  "surface_check": "remove every allowlist row for a retired name and path pair",
  "behavior_test": "assert the payload receives the identifiers in the documented order",
  "compatibility": "older rendered artifacts keep their baked script",
  "cross_release_context": "resolve with the child package root and pass the child's own file",
  "cross_release_identity": "pass the deployment identity; the child resolves it in its own registry",
  "exported_identity": "an export is not a selector; the child CLI can use its default lane",
  "missing_child_context": "refuse before the first child effect",
  "nested_child_value": "pass an outer-shell value after -- as a positional argument; the inner set -u shell aborts on an unexported value",
  "optional_placeholder": "keep an empty positional placeholder when an earlier optional input is absent",
  "caller_parity": "every caller passes the same complete positional set; add an explicit option when a record lacks the value",
  "inapplicable_option": "reject the option for artifact kinds whose probe declares no such input",
  "inner_boundary_test": "run the inner command under bash -euo pipefail with a stub launcher"
}
```

### Expected Output

- The generated script contains no `export` of run identity.
- The payload receives one argument per documented value.
- The environment-surface check passes with no rows for the retired names.
- The focused tests pass.
- Older running artifacts keep their previous behavior.
- A cross-release child selects its deployment by identity in its own registry, or resolves its own packaged file when it has no identity selector.
- A missing or unknown child identity stops before any child effect. An omitted selector does not fall back to the exported identity.
- A nested child shell receives every outer-shell value as a positional argument. It does not fail on an unset variable.
- Every caller of one probe passes the same positional set, with an empty placeholder where an optional value is absent.
- An option that does not apply to an artifact kind is rejected, not ignored.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A scheduler-managed model-serving repository | A rendered child-job artifact with a fixed payload command | The environment handoff was removed. Behavior tests, type check, surface check, and CI passed. |
| A scheduler-managed model-serving repository | A reviewed GPU probe run through a nested scheduler or container shell | An outer-shell value was passed after `--` to the inner shell. One caller passed an optional identity position, and another caller rejected the option for an engine without that input. Focused tests and the command-surface policy check passed. |

## References

- [Plan an env-var to typed CLI-option migration](planning-env-var-to-typed-cli-option-migration.md): operator-facing knobs become typed options.
- [A scheduler job inherits the submitter's environment](scheduler-job-inherits-submitter-environment.md): diagnose unintended environment inheritance.
- [One environment lookup rule in shell and Python](one-env-lookup-rule-in-shell-and-python.md): keep one owner for an environment-derived path.
- [Release context change: use the prior client before cutover](release-context-change-prior-client-before-cutover.md): a client accepts only its own installation's registry.
