# Notes: Plan Verification Uses the Repository's Configured Toolchain

Supporting evidence for the main entry. These notes are not retrieved as guidance.

## Observed sequence

A plan verification table listed three checks: a focused pytest selection,
a lint check, and a type check for the touched module. All three commands
used the bare `python3 -m ...` form. The plan committed to a specific type
checker that the repository does not configure.

| Command from the plan | Result | Interpretation |
| --- | --- | --- |
| `python3 -m pytest <node-ids> -q` | `ModuleNotFoundError: No module named '<package>'` | The bare interpreter has no project environment; the repository runs tests through its project environment |
| `python3 -m <type-checker> <module>` | `No module named <type-checker>` | The project environment does not contain the plan-named checker |
| ambient `<type-checker>` from `PATH` | Many errors across dozens of files the change did not touch | An unconfigured tool from an unrelated environment; not evidence about the change |

## Resolution

1. The worktree had a project-owned `.venv`. The focused pytest nodes passed
   when run with `.venv/bin/python -m pytest <node-ids> -q`.
2. The repository's pre-commit configuration defines a type-check hook whose
   entry runs through the project's `uv` environment (`<hook-entry>`). Running
   that configured command reported `All checks passed!`.
3. The repository has no configuration for the plan-named checker (no tool
   section in the project manifest and no hook in the pre-commit file).
4. The pull-request body and the delivery record stated: the plan named the
   unconfigured checker, the repository configures a different type checker
   through pre-commit, the configured command passed, and the plan-named tool
   is not installed in this environment and is not part of the repository
   checks.

## Commands that found the split

```bash
# Tool authority from repository configuration, not from the plan.
grep -nE '(id|name|entry):' .pre-commit-config.yaml
grep -nE 'name:|run:|uses:' .github/workflows/*.yml
grep -nE '^\[tool\.|testpaths|pythonpath' pyproject.toml

# The project environment is the interpreter for the project package.
.venv/bin/python -m pytest <node-id> -q

# The configured hook entry is the check for the invariant.
<configured hook entry>

# Confirm an ambient tool is not configured before you read its output.
command -v <checker>; grep -rn '<checker>' .pre-commit-config.yaml pyproject.toml
```

## Disclosure text shape

> The plan named `<tool>` for the type check. The repository configures its type
> check with `<configured tool>` through `.pre-commit-config.yaml`, and the
> project environment does not contain `<tool>`. `<configured command>`:
> passed. `<tool>` is not part of the repository checks.

## Limits

- The substitution covers the named invariant (type check of the touched
  module) through the repository's configured check. It does not claim the
  plan's exact command passed.
- If the repository configures no equivalent check for an invariant, report
  the command failure and the missing check as a recorded gap.
