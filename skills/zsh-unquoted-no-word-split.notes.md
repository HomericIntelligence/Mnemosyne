# Notes: zsh-unquoted-no-word-split

Supporting evidence for the main entry. Environment-specific identifiers are generalized.

## Why this rule exists (observed, generalized)

Two failures in one working session traced to the same zsh behavior:

1. **Silent no-op.** A file-list variable held several names. A `for f in $FILES` loop was meant to copy each file. Under zsh the loop ran once with `f` set to the whole string, so the copy targeted one combined path that did not exist. Nothing changed, and because the failure was not surfaced it read as if the work had succeeded.
2. **Runaway loop.** A stubbed timing harness used a word-split list in its stop condition. Under zsh the list was not split, the stop condition never fired, and the loop ran without bound, writing a very large output file (tens of gigabytes) before it was stopped.

Both were fixed by switching to an array (`"${arr[@]}"`) or by forcing the split (`${=VAR}`).

## The underlying difference

- bash and POSIX sh: an unquoted `$VAR` is split on `IFS` (word splitting is on by default).
- zsh: an unquoted `$VAR` is NOT split unless `SH_WORD_SPLIT` is set; it is off by default. macOS uses zsh as the default interactive shell, so this is the common case there.

Therefore `for x in $VAR` is portable-correct in bash and silently wrong in zsh.

## Correct forms

```zsh
# array (preferred): each item stays intact, spaces included
items=(a b c)
for x in "${items[@]}"; do :; done

# force the split of an existing string
items="a b c"
for x in ${=items}; do :; done

# split command output by line
while IFS= read -r line; do :; done <<< "$(cmd)"

# split command output into an array by line
items=("${(@f)$(cmd)}")
```

Avoid `setopt sh_word_split` as a global fix: it changes every unquoted expansion in the session and hides the intent.

## Detection and verification

- Show the loop variable to see the iteration count: `for x in $VAR; do print -r "[$x]"; done`.
- Check the option: `[[ -o shwordsplit ]] && echo on || echo off`.
- Confirm the shell: `echo $ZSH_VERSION` (empty under bash/sh).

## Limits

- The observed failures are from one session; the rule generalizes the shell behavior, not a specific project.
- The runaway example is a caution about bounding test/simulation loops; the root cause is still the missing word split.
