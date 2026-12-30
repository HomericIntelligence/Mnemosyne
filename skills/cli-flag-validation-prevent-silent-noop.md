---
name: cli-flag-validation-prevent-silent-noop
license: BSD-3-Clause
description: "Prevent CLI options from becoming silent no-ops for a selected backend. Use when: (1) a flag value is unsupported by one backend, (2) a unified option accepts components that one execution branch drops, (3) tests cover one backend branch while another branch omits the value, or (4) an identifier flag can act on the wrong object type."
category: tooling
date: 2026-12-30
version: "1.2.0"
user-invocable: false
verification: verified-local
tags:
  - argparse
  - cli
  - flag-validation
  - silent-no-op
  - silent-drop
  - backend-compatibility
  - multi-backend
  - option-forwarding
  - provider-boundary
  - fail-open
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/cli-flag-validation-prevent-silent-noop.history"
history-cleanup-date: "2026-09-20"
---

# CLI Flag Validation and Supported Option Forwarding

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-30 (v1.2.0; originally 2026-06-08) |
| **Objective** | Prevent a CLI option from becoming a silent no-op. Reject values that the selected backend does not support. Forward supported components through each backend execution branch. Prove each branch at its provider boundary. |
| **Outcome** | Parse-time rejection behavior was verified in local tests. A later multi-backend CLI review found a second branch: the parser accepted a supported model component, stored it in a request, and one backend branch omitted it before provider execution. |
| **Verification** | `verified-local` for the parse-time rejection and behavior tests. The supported-but-dropped branch was established by source inspection and a mocked provider-boundary probe. |

## When to Use

- A CLI supports multiple backends, and one backend does not support a flag value.
- One unified flag accepts several components, such as backend, model, and effort.
- A backend branch stores a parsed component in a request object but does not pass it to the final subprocess command or provider call.
- CLI tests pass for one backend while a sibling backend branch silently drops a supported component.
- A backend accepts the base component but rejects or ignores a subordinate component, such as an effort selector.
- An identifier flag accepts the wrong object type during resolution and can act on that object instead of failing.

## Verified Workflow

### Quick Reference

Classify the value before you select the repair:

```text
selected backend does not support the value
    -> reject at the parse boundary with a clear error

selected backend supports the value but its branch omits it
    -> repair that branch and forward the value to the provider boundary

selected backend supports the base value but not a subordinate part
    -> remove only the unsupported part; forward the supported base value
```

Show the forwarding difference in the branch contract:

```python
# Wrong: the request holds the model, but one provider branch omits it.
if provider == "provider_a":
    resume_a(session_id, model=request.model)
elif provider == "provider_b":
    resume_b(session_id)  # request.model is silently lost

# Right: map the parsed component into each provider boundary.
if provider == "provider_a":
    resume_a(session_id, model=request.model)
elif provider == "provider_b":
    resume_b(session_id, model=request.model)
```

### Suggested Approach

1. **Classify the no-op.** Test the actual provider boundary for the selected backend. Do not decide from the parser or request schema alone. Use one of these two repair paths:
   - **Unsupported value:** The backend cannot honor the value. Reject it at parse time or at the earliest resolution boundary. Name the selected backend and the unsupported option.
   - **Supported component that is dropped:** The parser and contract allow the value, but the execution branch omits it. Repair the branch. Do not reject a supported value as incompatible.

2. **Trace the parsed value through every layer.** Follow the value from argument parsing to request construction, branch dispatch, and final command arguments or provider call options. A value stored in a request object is not proof that the provider receives it. A provider helper that has no parameter for the value cannot forward it.

3. **Forward the supported base component.** A backend can use the base value and ignore a subordinate value. For example, a backend can accept a base model and ignore an effort selector. Remove only the unsupported subordinate part. Forward the base model with the provider's native option. Do not discard the full selection because of one unsupported part.

4. **Use data-driven unsupported values.** Store unsupported values per backend and per option. Do not write one flat condition for every option or backend.

   ```python
   UNSUPPORTED = {
       "backend_a": {
           "--approval": frozenset({"untrusted", "on-request"}),
           "--sandbox": frozenset({"full-access"}),
       },
   }

   def reject_unsupported(parser, args):
       unsupported = UNSUPPORTED.get(args.backend, {})
       for option, values in unsupported.items():
           if getattr(args, option.removeprefix("--")) in values:
               parser.error(f"--backend={args.backend} does not honor {option}")
   ```

5. **Describe the constraint from the selected backend.** Write “`--backend=backend_a` does not honor `--option=value`.” Do not write the error from a sibling backend's perspective. That wording becomes stale when a new backend is added.

6. **Validate before work.** Run unsupported-value rejection immediately after parsing and before any operation, subprocess, network call, or side effect. For identifier flags, validate the object type during resolution and before any mutation. If the identifier resolves to the wrong type, stop with a clear message. Do not retry and then act on that object.

7. **Reject only values that are truly unsupported.** Keep a regression test for a supported value on the same backend. Over-restricting valid combinations is a different silent failure.

8. **Test each backend branch at its own boundary.** Use distinct values on each branch so a misrouted value cannot pass by coincidence. Patch or fake the final command builder or provider boundary. Assert the received argument or option, not only the request object. Cover these cases:
   - Each backend branch receives the supported component.
   - A backend that ignores a subordinate component omits only that component and keeps the base component.
   - The omitted option preserves its configured default.
   - An unsupported combination fails before work starts.
   - A supported value on the same backend still succeeds.

9. **Use a boundary probe to confirm a suspected drop.** Call the public entry point with fake provider executors. Record the parsed selection, the request field, the provider call arguments, and the provider helper signature. A request field with no value in the provider call or no provider parameter proves a silent drop.

The identifier-type rule is a proposed guard unless an implementation and behavior test cover it. Keep the proposal label until evidence shows the guard runs before side effects.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Over-restricting all non-default values | Rejected every value of an option for one backend after finding one unsupported value | Blocked a valid value that the same backend honored | Reject only the specific unsupported values. Test each value and keep a valid-value regression case. |
| Describing the constraint through another backend | The error said one sibling backend honors the option while the selected backend did not | The message becomes incorrect when a backend is added or removed | State the constraint from the selected backend's perspective. |
| Validating late inside provider execution | Compatibility checks ran after setup and wasted work | Operators saw a deep failure instead of a clear parse-time error | Reject unsupported values before operations. |
| Flat per-option conditionals | Every backend added another scattered condition | New backends required edits at several sites and one site was missed | Store unsupported values in one data structure keyed by backend and option. |
| Assuming a request field reaches the provider | A unified parser stored the model reference in a request, and one branch forwarded it | A sibling branch called its provider resume helper with no model parameter, so the selected base model had no effect while tests stayed green | Trace the value to the final subprocess arguments or provider options. Test every backend branch at its boundary. |
| Testing only the branch that honors the new component | New tests covered the provider branch that accepted and forwarded the full selection | The test suite had no case for the sibling provider branch, so it did not detect the silent drop | A passing test for one provider branch cannot prove another branch forwards the value. Add a distinct-value test for each branch. |
| Dropping the full selection when one part is unsupported | A backend ignored the effort part, so the code omitted the whole model reference | The backend also lost the supported base model, and every call used its default model | Remove only the unsupported part. Forward the supported base value. |
| Letting a wrong identifier type fall through | An identifier resolver failed for one object type and later acted on that identifier anyway | The command retried and then changed the wrong object type | Validate the identifier type at resolution and stop before side effects. This guard remains a proposal until it is implemented and tested. |

## Results & Parameters

### Configuration

```yaml
unsupported_values:
  backend_a:
    --approval: [untrusted, on-request]
    --sandbox: [full-access]
  backend_b: {}

selection_mapping:
  input: "model:effort"
  backend_a:
    forward: [model]
    ignore: [effort]
    command_args: ["--model", "<model>"]
  backend_b:
    forward: [model, effort]
    provider_options:
      model: "<model>"
      effort: "<effort>"
```

### Expected Output

- An unsupported backend value fails before work and names the selected backend and option.
- Each supported backend branch receives the selected base component at its provider boundary.
- A backend omits only the subordinate component that it does not support.
- A branch that drops a supported component fails its boundary test.
- An omitted option keeps the backend's configured default.
- A wrong-type identifier stops during resolution before any side effect, when that guard is implemented.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| An internal Python agent CLI | Parse-time rejection of backend-incompatible values | Local unit tests covered rejected values, an allowed value on the same backend, defaults, and an unaffected backend. |
| An internal multi-backend session CLI | Review-time provider-boundary probe for a unified selection option | The parser accepted a base model and effort, stored the model reference in the request, and one branch forwarded it. A sibling branch accepted the selection but called its provider resume helper without a model parameter. Tests covered the forwarding branch and a bare selection only. This was read-only review evidence, not an applied implementation change. |

## References

- [Test doubles must assert the requested command contract](testing-fake-output-asserts-requested-format.md) — assert boundary inputs instead of only checking that a caller produced a request.
- [Discovery-backed CLI contract sweeps](testing-parametrized-console-script-test-incomplete-implementation.md) — exercise shared CLI contracts across every discovered entry point or branch.
- [Honor the CLI JSON flag](cli-json-flag-emitter-selection-status-vs-data.md) — another registered option that becomes a silent no-op when its handler never reads it.
