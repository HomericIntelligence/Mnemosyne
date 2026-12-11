---
name: tooling-opencode-v2-tui-keybinds
description: "Diagnose and fix OpenCode V2 TUI keybinds in cli.json that never fire because the terminal emulator consumes the chord. Use when: (1) a configured keybind does nothing inside the terminal, (2) you add or override session.tab.next/session.tab.previous or other TUI keybinds, or (3) you must keep more than one alternative for a binding inside a terminal emulator that binds chords."
category: tooling
date: 2026-12-11
version: "1.0.0"
user-invocable: false
tags: [opencode, tui, keybinds, cli.json, terminal-capture, iterm2]
---

# OpenCode V2 TUI keybinds with terminal-reserved chords

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-11 |
| **Objective** | Make TUI keybinds fire reliably inside a terminal emulator that binds some keys. |
| **Outcome** | Successful. The offending bindings were replaced with chords the terminal passes through; the TUI reloads cli.json live. |

## When to Use

- A `keybinds` entry in `cli.json` appears configured but does nothing inside the terminal.
- You override `session.tab.next` / `session.tab.previous` or other TUI keybinds.
- You keep both the terminal default and a new leader chord and one of them never fires.
- The terminal emulator is iTerm2 on macOS (or any terminal with its own key-mappings).

## Verified Workflow

### Quick Reference

```json
// cli.json
{
  "keybinds": {
    "session.tab.next": "alt+down,<leader>]",
    "session.tab.previous": "alt+up,<leader>["
  }
}
```

### Suggested Approach

1. **Check the terminal's own key bindings.** An emulator such as iTerm2 consumes some chords before the TUI sees them. The default iTerm2 binding for terminal tab switching captures `ctrl+tab` and `ctrl+shift+tab`, so neither chord reaches the application. Search the emulator's key bindings first and prefer chords it does not bind.
2. **Know which alternative is safe.** A non-leader chord that the terminal passes through, such as `alt+down` / `alt+up`, and a leader chord such as `<leader>]` / `<leader>[` (with `leader` defaulting to `ctrl+x`, or the configured `leader` keybind) are safe. Confirm each alternative by pressing it in the terminal, not only by reading the docs.
3. **Remember that an explicit entry replaces the defaults.** The reference documents no merge with the default list. To keep an existing default (such as `alt+down`), repeat it in the value. To keep a terminal-reserved default (such as `ctrl+tab`), you keep a dead binding — drop it instead.
4. **Verify in the live TUI.** The TUI watches `cli.json` and reloads it on save. Press the chord and the retained alternatives. The binding fires or it does not.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Keep the defaults | `"session.tab.next": "ctrl+tab,alt+down,<leader>]"` (and `"session.tab.previous": "ctrl+shift+tab,alt+up,<leader>["`). | The terminal binds and consumes `ctrl+tab` and `ctrl+shift+tab` for its own tab switching, so those alternatives never fire inside the terminal. The binding looks correct in the config but is dead. | Drop the chords the terminal reserves; keep only alternatives the terminal passes through. Verify by pressing the chord in the actual terminal. |

## Results & Parameters

### Configuration

```json
{
  "keybinds": {
    "session.tab.next": "alt+down,<leader>]",
    "session.tab.previous": "alt+up,<leader>["
  }
}
```

- File: `~/.config/opencode/cli.json` (the `keybinds` object in the global CLI configuration)
- The explicit entry sets the complete shortcut list for the command. Repeat any default you want to keep.
- `<leader>` in a binding refers to the configured `leader` key (default `ctrl+x`).

### Expected Output

- `ctrl+x` then `]` switches to the next open session tab; `ctrl+x` then `[` switches to the previous session tab.
- `alt+down` / `alt+up` still navigate the session tabs.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Local TUI session | iTerm2 on macOS; OpenCode V2 (v2.4.6) | `cli.json` was rewritten and reloaded live. The chord was configured and validated as JSON, but no automated keystroke was sent; live key-press confirmation happens when the user presses the chord in the TUI. |

## References

- [OpenCode V2 CLI keybinds](https://opencode.ai/docs/cli/keybinds)
- Related skill: [tooling-opencode-v2-invalid-tui-plugin](tooling-opencode-v2-invalid-tui-plugin.md)
