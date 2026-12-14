---
name: zsh-unquoted-no-word-split
description: "zsh does not word-split an unquoted variable, so a for loop over $list runs once over the whole string instead of once per item. Use when writing or reviewing shell loops or iterations over a variable on macOS or any zsh shell, or when a loop silently does nothing, copies the wrong path, or runs away."
category: debugging
date: 2026-12-11
version: "1.0.0"
user-invocable: false
tags: [zsh, shell, word-splitting, for-loop, macos, bash-compatibility]
---

# zsh Does Not Word-Split Unquoted Variables

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-11 |
| **Objective** | Write shell loops that iterate over each item of a list on zsh, and recognize the silent and runaway failures that occur when an unquoted variable is treated as a list. |
| **Outcome** | Successful. The rule prevents two observed failures: a loop that silently changed nothing, and an unbounded loop that wrote gigabytes of output. |

## When to Use

- You write `for x in $VAR ...; do` or `for x in $(cmd) ...; do` where `$VAR` or the command output holds several space- or newline-separated items.
- You run shell on macOS, where the default interactive shell is zsh, or in any zsh session.
- A loop that should run once per item runs once for the whole string, or never stops.
- You copy, rename, or iterate files from a variable that lists them, and the command sees one combined path instead of each path.
- You review a script that must behave the same under bash and zsh.

## Verified Workflow

### Quick Reference

In zsh an unquoted `$VAR` is one word, not a list. Use an array, or force the split:

```zsh
# WRONG in zsh: iterates once with x="a b c"
items="a b c"
for x in $items; do echo "$x"; done

# RIGHT: array, iterates three times
items=(a b c)
for x in "${items[@]}"; do echo "$x"; done

# RIGHT: force the split of an existing string
items="a b c"
for x in ${=items}; do echo "$x"; done
```

### Suggested Approach

1. **Know the default.** bash and POSIX sh split an unquoted `$VAR` on the characters in `IFS`. zsh does not split it unless the `SH_WORD_SPLIT` option is set, which it is not by default. The same `for x in $VAR` line therefore works in bash and misbehaves in zsh. This is a portability trap, not a typo.
2. **Prefer an array for a list of items.** Build the list as an array (`items=(a b c)`, or `items=(${(f)"$(cmd)"})` to split command output by line) and iterate with `"${items[@]}"`. An array keeps each item intact even when it contains spaces.
3. **Force the split only when a plain string must be reused.** `${=VAR}` splits on `IFS` for that one expansion. Avoid `setopt sh_word_split` globally: it changes the behavior of every unquoted expansion in the session and hides the intent.
4. **Split command output deliberately.** Use `$(cmd)` with `${(f)...}` for line splitting, or pipe into `while IFS= read -r line; do ... done <<< "$(cmd)"`. Do not rely on unquoted `$(cmd)` inside a `for` list under zsh.
5. **Confirm the shell before trusting the loop.** When behavior is unclear, run `zsh --version` and `echo $ZSH_VERSION`, or check the option with `setopt` / `[[ -o shwordsplit ]]`. A quick `for x in $VAR; do print -r "[$x]"; done` shows whether the loop ran once or once per item.
6. **Make the script portable on purpose.** If it must run under both shells, use arrays or an explicit `while IFS= read -r` loop, or declare `#!/usr/bin/env bash` and run it with bash. Do not assume the interpreter splits words for you.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Iterate a space-separated string in a `for` loop | `for f in $FILES; do cp "$DIR/$f" ...; done` with `FILES` holding several names, under zsh | zsh did not split `$FILES`, so the loop ran once with `f` set to the whole string; the copy targeted one combined path and changed nothing, and the failure was easy to miss | Treat an unquoted variable as one word in zsh. Use an array (`"${arr[@]}"`) or `${=VAR}` when you need each item. |
| Run a stubbed loop harness to check timing | A simulation loop whose stop condition depended on a word-split list, under zsh | The list was not split, the stop never fired, and the loop ran without bound, writing a very large output file before it was stopped | Bound simulation and test loops with a timeout and an output cap, and confirm the loop actually iterates per item before trusting it. |

## Results & Parameters

### Configuration

```zsh
# List as an array (preferred)
files=(one.txt two.txt three.txt)

# Iterate each item, spaces preserved
for f in "${files[@]}"; do
  process "$f"
done

# Force the split of an existing space-separated string
files="one.txt two.txt three.txt"
for f in ${=files}; do
  process "$f"
done

# Split command output by line into a loop
while IFS= read -r line; do
  process "$line"
done <<< "$(cmd)"
```

### Expected Output

- An array loop prints or processes one line per item.
- `${=VAR}` prints one line per whitespace-separated item of `VAR`.
- An unquoted `$VAR` in a `for` list under zsh prints one line containing the whole string.
- A portable script gives the same per-item behavior under bash and zsh.

## References

- zsh manual, "Shell Parameter Expansion" and the `SH_WORD_SPLIT` option; bash manual, "Word Splitting".
- Related: bash failure-mode entries in this corpus cover command substitution and jq parsing, which fail for their own reasons.
