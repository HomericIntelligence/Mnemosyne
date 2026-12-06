---
name: typer-cli-surface-duck-typing
description: "Derive or test a Typer command surface by capability, not by Click type. Use when a recursive walk finds only top-level groups instead of leaves, when isinstance(node, click.Group) is false for a node that renders subcommands, when derived leaf names come out unqualified, or when a derived leaf set must match a policy baseline."
category: architecture
date: 2026-12-02
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - typer
  - click
  - cli
  - surface
  - recursion
  - duck-typing
  - vendored-dependency
  - isinstance
  - command-matrix
  - policy-parity
---

# Typer CLI Surface by Duck Typing

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Enumerate every leaf of a Typer application, including nested groups, and prove that the result matches an independent baseline. |
| **Outcome** | Operational. The capability-based walk returned the full leaf set. A type-based walk returned silently truncated results with no error. |

Typer vendors its own copy of Click. In current Typer, that copy has no `Group` class at all. A
Typer group is a `typer._click.core.Command` subclass that implements `list_commands` and
`get_command`. Therefore `isinstance(node, click.Group)` is always false for such a node, even when
it renders subcommands. A walk that tests that type treats the root as a leaf. It returns no error
and no warning. Use a capability test instead.

## When to Use

- You walk a Typer application to list its leaves for a command matrix, a policy file, a coverage
  ledger, or a live sweep.
- A recursive command walk yields only the root group, the top-level groups, or names with no
  parent segment.
- `isinstance(node, click.Group)`, `isinstance(node, typer.core.TyperGroup)`, or another type test
  behaves differently from the rendered help tree.
- You must prove that a derived leaf set equals an independent baseline, such as a policy file or a
  dispatch table.

## Verified Workflow

### Quick Reference

Test for the capability, not the class. Seed the path with the root invocation name.

```python
from typing import Any, Iterable

from typer import _click  # the Context type that Typer itself builds


def walk(command: Any, path: list[str], context: Any) -> Iterable[tuple[list[str], Any]]:
    """Yield each leaf path and its command object."""
    list_commands = getattr(command, "list_commands", None)
    get_command_for_context = getattr(command, "get_command", None)
    if list_commands is None or get_command_for_context is None:
        yield path, command  # A leaf has no child lookup.
        return
    names = list_commands(context)
    if not names:
        yield path, command  # A group with no child is a leaf.
        return
    for name in names:
        child = get_command_for_context(context, name)
        child_context = _click.Context(child, info_name=name, parent=context)
        yield from walk(child, [*path, name], child_context)


root = typer.main.get_command(app)
leaves = [(path[1:], command) for path, command in walk(
    root, ["mycli"], _click.Context(root, info_name="mycli")
)]
```

Use `" ".join(path[1:])` as the leaf name. Use `getattr(parameter, "opts", ())` to tell an option
(`opts` is present and non-empty) from an argument. Do not import `Option` or `Argument` classes from
the vendored package. Their names and locations do not follow the public Click layout.

### Suggested Approach

1. **Print the real class graph before you design the walk.** For the root and one nested group,
   print `type(node).__module__`, `type(node).__name__`, the MRO, and the result of
   `isinstance(node, click.Group)`. Confirm which Click module the node belongs to. Typer may
   return a single `TyperCommand` for an application with one command, so this check also shows when
   the root has no children.
2. **Recurse on capability.** A node that has a callable `list_commands` and a callable
   `get_command` is a group. A node without them, or a group whose name list is empty, is a leaf.
   Both conditions are necessary. Some Typer versions render a group that has no children.
3. **Build the child context.** Call `get_command` with a context that belongs to the same module as
   the command object. Use `typer._click.Context` when the node comes from Typer. Some `get_command`
   implementations read the parent context.
4. **Seed the path with the root invocation name.** Start the walk at `["mycli"]` and strip the
   first segment when you format a leaf name. Do not start at an empty list and strip a segment
   later. That off-by-one removes the top-level segment from every name, and the result looks like a
   set of renamed leaves rather than a bug.
5. **Compare a set, not a count.** Assert that the derived leaf set equals the baseline set. A
   truncated walk can return a plausible number. Compare each leaf name, and put the comparison in a
   test that runs on every change. Name the missing and the extra entries in the failure message.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Recursed on `isinstance(node, click.Group)` | Imported the public Click module and walked only nodes that matched `click.Group` | Typer vendors Click under `typer._click`; that copy has no `Group` class, and a Typer group descends from `typer._click.core.Command`. Every group failed the test, so the walk stopped at depth one | Test for `list_commands` and `get_command`. Do not import a class from the wrong Click copy |
| Checked `isinstance(node, typer.core.TyperGroup)` | Used the Typer class instead of the public Click class | The check catches the root group only when the application has more than one command; a single-command application returns a `TyperCommand` | Print the node type first. Register two commands, or test for children, before you trust the root |
| Started the path at an empty list and sliced `path[1:]` | Kept a short seed so the leaf formatting stayed simple | The slice removed the first real segment, so every leaf name lost its top-level group and the set comparison showed fake renames | Seed the path with the root invocation name; slice only that seed |
| Trusted the derived leaf count | Compared the number of leaves with the baseline number | A truncated walk produced a similar count, so the check passed while names were wrong | Compare the sets of names and report the difference |

## Results & Parameters

### Configuration

```yaml
walk:
  group_test: "callable list_commands and callable get_command"
  leaf_test: "no child lookup, or an empty name list"
  child_context: "typer._click.Context(child, info_name=name, parent=context)"
  path_seed: "root invocation name"
  leaf_name: "space-join path[1:]"
option_test: "getattr(parameter, 'opts', ()) is non-empty"
parity_check:
  baseline: "policy file or dispatch table"
  assertion: "set equality of leaf names, with missing and extra entries in the message"
```

### Expected Output

- `isinstance(root, click.Group)` prints `False`, and `hasattr(root, "list_commands")` prints
  `True`.
- The walk returns every leaf, including leaves below nested groups, with fully qualified names.
- The derived leaf set equals the baseline set. A missing or extra leaf fails the parity test with
  its name.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Typer operations CLI | Offline command-surface derivation and policy parity test on 2026-12-02 | Typer 0.29.x, Click 8.4.x, Python 3.12. The vendored `typer._click.core` module had no `Group` attribute |

## References

- [Typer documentation: using Click classes](https://typer.tiangolo.com/tutorial/using-click/)
- Click API: `Command.list_commands(ctx)`, `Command.get_command(ctx, name)`, `Context`
- Related skill: [live-cli-sweep-invariants](live-cli-sweep-invariants.md) — a closed case
  inventory for a live sweep needs the same complete leaf set