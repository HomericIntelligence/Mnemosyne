# Notes: OpenCode V2 TUI keybinds with terminal-reserved chords

Supporting evidence for `tooling-opencode-v2-tui-keybinds` (v1.0.0, 2026-12-11).
No credentials, environment variables, or private source material are included.

## Observed case

- The global CLI configuration `~/.config/opencode/cli.json` was edited to add:

  ```json
  "keybinds": {
    "session.tab.next": "ctrl+tab,alt+down,<leader>]",
    "session.tab.previous": "ctrl+shift+tab,alt+up,<leader>["
  }
  ```

- The user reported that `ctrl+tab` did not work inside the terminal.
- The terminal is iTerm2 on macOS, whose terminal tab switching captures `ctrl+tab` and `ctrl+shift+tab` before the application sees them. Both chords never fire in that terminal even though they are documented as the defaults.
- The fix was to keep only the alternatives the terminal passes through. The final configuration:

  ```json
  "keybinds": {
    "session.tab.next": "alt+down,<leader>]",
    "session.tab.previous": "alt+up,<leader>["
  }
  ```

## What was verified

- `cli.json` remained valid JSON after both edits.
- The TUI watches `cli.json` and reloads it on save; no restart was needed.
- The user did not press the chords during the session. No automated keystroke was sent and no live key-press test was performed, so the chord's activation is unverified. A live confirmation is a one-key press in the TUI after the save.

## Sources

- [OpenCode V2 CLI keybinds](https://opencode.ai/docs/cli/keybinds) — explicit entries set the complete shortcut list for the command; `<leader>` refers to the configured leader key (default `ctrl+x`).
- Default iTerm2 key bindings: terminal tab switching uses `ctrl+tab` and `ctrl+shift+tab`.
- Related skill: [tooling-opencode-v2-invalid-tui-plugin](tooling-opencode-v2-invalid-tui-plugin.md) — shows the same `<leader>]` / `<leader>[` chords as a replacement for a community tabs plugin; that entry's "repeat the defaults to keep them" example would be misleading inside a terminal that captures the default chord, and is the reason this skill exists.
