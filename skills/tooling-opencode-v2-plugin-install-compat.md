---
name: tooling-opencode-v2-plugin-install-compat
description: "Check that an OpenCode plugin supports the installed OpenCode major version before you install it, and confirm that both the server and the TUI side are registered. Use when installing, configuring, upgrading, or removing a community plugin on OpenCode v2; when a plugin appears installed but its tools, commands, or sidebar are absent; when a version-pinned entry must be upgraded and plugin check still reports it current; when a plugin or skill change on a running host may have hot-reloaded and you must decide between reload and restart; when a removal must clean up a dedicated config file, plugin state, or cached package; when an installer set a config key next to a plugin and you must decide whether to keep it; or when a plugin README tells you to add the package to both opencode.json and cli.json."
category: tooling
date: 2026-12-30
version: "1.4.0"
user-invocable: false
tags: [opencode, plugins, major-version-compatibility, configuration, upgrades, hot-reload]
---

# OpenCode v2 plugin installation and major-version compatibility

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-10-09 |
| **Objective** | Install only plugins that work with the installed OpenCode major version, with the correct v2 command and config format. |
| **Outcome** | A v1 TUI plugin (`opencode-tabs` 0.3.0) installed cleanly on a v2.0.24 host but gave no working feature. It was removed with `opencode plugin remove`. |

## When to Use

- You want to install, configure, or remove a community plugin for OpenCode.
- You removed a plugin's config entry and must confirm that no dedicated config file, plugin state, or cached package remains.
- An installer set a config key next to a plugin entry, and you must decide whether removing the plugin also removes that key.
- A plugin README shows a `tui.json` config file or a `"plugin"` string array.
- A plugin install command from a README fails with `Unknown subcommand` or `Unrecognized flag: --global`.
- A plugin appears in `opencode plugin list` but has no visible effect in the TUI.
- A plugin reports one half of its function only: the sidebar is present but the agent tools and slash commands are absent, or the reverse.
- Manual edits to `~/.config/opencode/cli.json` disappear after another OpenCode instance runs.
- A plugin README tells you to add the same package to both `opencode.json` and `cli.json`.
- You want to upgrade a plugin whose entry is version-pinned, such as `<package>@<version>`.
- `opencode plugin check` reports a pinned plugin as `(current)` while the registry lists a newer release, or `plugin update` does not move the pin.
- You changed a plugin on a host with a running OpenCode service and must decide between a hot reload and a restart.

## Verified Workflow

### Quick Reference

Compare the plugin's target version with the local major version before installation:

```bash
opencode --version                                # local major version
opencode plugin add <package>                     # v2 install (no --global flag)
opencode plugin remove <package>                  # v2 removal
opencode plugin list                              # shows installed and local plugins

# Select the configuration file from the cached package entrypoints
PKG=~/.cache/opencode/npm/<name>@latest/*/node_modules/<name>
node -e "console.log(JSON.stringify(require('$PKG/package.json').exports))"
```

| Package exports | Required registration | CLI loads the TUI part? |
| --- | --- | --- |
| `.` only, or `./server` | `opencode.json(c)` | No TUI part |
| `.` and `./tui` | `opencode.json(c)`, and it must be present there | Yes, from the server plugin list |
| CLI-only, or a TUI-only package | `cli.json` | Yes, this is the only entry |

The `opencode.json(c)` entry is the load-bearing one for any package with a server entrypoint. A dual-entrypoint package that appears only in `cli.json` gives the TUI part without the server part, so its tools and commands never load.

Signals that a plugin targets OpenCode v1, not v2:

- Its README configures `.opencode/tui.json` or a `"plugin"` array. OpenCode v2 migrates `tui.json` into `~/.config/opencode/cli.json` and does not read `tui.json` after migration.
- Its source imports the plugin SDK from `@opencode-ai/plugin`. The v2 TUI exposes the plugin module `@opencode/plugin/tui`.

### Suggested Approach

1. Record the local major version with `opencode --version`.
2. Before installation, read the plugin README and its package manifest (`engines.opencode`, plugin SDK imports, peer dependencies). A `>=1.x` floor does not prove v2 support. Treat v1-only config documentation as a v1 signal.
3. On v2, install with `opencode plugin add <package>`. Do not copy v1 README commands. The v1 form `opencode plugin <package> --global` fails on v2.
4. In v2, a `plugins` entry in `~/.config/opencode/cli.json` is a string or an object `{"package": "<name>", "options": {...}}`. The published schema is `https://opencode.ai/v2/cli.json`. Plugin READMEs that show a tuple `["<name>", {...}]` describe the v1 format; use the v2 object form.
5. Select the configuration file from the plugin's entrypoints. Do not copy a README that tells you to write both files:
   - `opencode.json(c)` owns server plugins. A package that exports `.` or `./server` must have an entry here.
   - `cli.json` owns CLI-only plugins. These plugins run in the terminal and stay active against a remote server.
   - A package that exports both `.` and `./tui` needs an entry in `opencode.json(c)`. The CLI gets the active plugin list from the connected server, so the same package does not also need a `cli.json` entry.
6. Read the package `exports` field in the cached package to select the file. A package with a `./tui` export is not CLI-only.
7. Verify both sides after installation. A package with a server entrypoint must show a server row and, if it has a `./tui` export, a TUI row:

   ```bash
   opencode plugin list | grep <package>
   opencode plugin check          # prints "Server" and "TUI" sections
   ```

   Then query the loaded server plugins and confirm that the plugin is `active`:

   ```bash
   opencode api get /api/plugin | grep <plugin-id>
   ```

8. If only one row or one section is present, read the configuration file that the missing side needs. An installer can write a dual-entrypoint package to `cli.json` alone, which leaves the server side unregistered.
9. Running OpenCode instances rewrite `cli.json` from their in-memory state. Concurrent instances can silently remove manual edits and change unrelated keys. Read the file again after each edit, and prefer the plugin CLI over manual edits while other instances run.
10. If an installed plugin has no effect on v2, remove it with `opencode plugin remove <package>` and verify with `opencode plugin list`.
11. After any removal, finish the cleanup. Inventory the dedicated config file, plugin state, and cached package, and check the owner of each config key next to the plugin entry. See Complete Plugin Removal below.

### Complete Plugin Removal

Removing the `plugins` entry, or running `opencode plugin remove`, removes the registration. A plugin can leave other artifacts on disk. `opencode plugin list` does not show leftover files. Inventory and remove each artifact explicitly:

| Artifact | Location |
| --- | --- |
| Dedicated config file that the plugin created | `~/.config/opencode/<plugin-config>.json(c)`, next to `opencode.json` |
| Plugin runtime state | `~/.local/share/opencode/storage/plugin/<name>/` |
| Cached package | `~/.cache/opencode/npm/<scope-or-name>@latest/` |

```bash
# Inventory the plugin's artifacts before and after removal
grep -rn "<package>" ~/.config/opencode/opencode.json ~/.config/opencode/cli.json
ls ~/.config/opencode/                          # dedicated config files
ls ~/.local/share/opencode/storage/plugin/      # per-plugin state directories
ls ~/.cache/opencode/npm/                       # cached packages
```

Before you delete a config key that sits next to the plugin entry, check its owner. An installer can set a core config key as part of the plugin setup, for example a context-pruning plugin that disables the built-in compaction trigger. The official config schema at `https://opencode.ai/config.json` shows the owner:

- Core key: removing the plugin does not make the key plugin-owned. Keep it, or change it as a separate deliberate decision, and record the decision.
- Plugin-owned key: remove it with the plugin entry.

After removal, verify with `opencode plugin list`, confirm the edited config files still parse, and search the config directory for leftover references to the package. A running OpenCode instance may keep the plugin loaded until the config change hot-reloads or a restart occurs; verify with the steps in Hot reload versus restart.

### Version-Pinned Entries and Upgrades

A config entry can pin one version: `"plugins": ["<package>@<version>"]`. The pin lives in
the user OpenCode configuration, not in the project repository. A pin changes how the
management commands report staleness:

- `opencode plugin check` compares a pinned entry with the pin, not with the registry.
  It prints `(current)` even when the registry lists a newer release.
- `opencode plugin update` targets outdated plugins. A pin is never outdated against
  itself, so update does not move it.

Compare all three sources before you conclude that no upgrade exists:

```bash
npm view <package> version                        # registry latest
opencode plugin list                              # configured VERSION and SOURCE
grep "<package>" ~/.config/opencode/opencode.json ~/.config/opencode/cli.json
```

Upgrade a pin with remove plus re-add. The remove argument must match the configured
specifier, including the pinned version:

```bash
opencode plugin remove <package>@<pinned-version>
opencode plugin add <package>                     # unpinned: fetches the current release
opencode plugin list                              # confirm the new VERSION
```

The npm cache can keep one directory per version that was ever installed
(`~/.cache/opencode/npm/<package>@<version>`) plus `<package>@latest`. After an upgrade,
older version directories remain and are unused. They are harmless; do not treat them as
leftovers that block the upgrade.

To move a pin to one exact published release instead of the registry latest, confirm that
the target version exists, then edit only the `@<version>` suffix in the configured entry:

```bash
npm view <package> versions --json                # confirm the target version is published
# edit only the @<version> suffix in the plugins entry
ls ~/.cache/opencode/npm/<package>@<version>/     # exact-version cache tree
```

Do not set the pin to a version that the registry does not list. Confirm that OpenCode
fetched the target release by reading the `version` field in
`~/.cache/opencode/npm/<package>@<version>/<timestamp>/node_modules/<package>/package.json`.
`opencode plugin list` also shows the loaded version. Then verify the reload with the steps
in Hot reload versus restart.

### Hot reload versus restart

A plugin change usually needs a restart, but a running service can hot-reload it when the
config changes. On the verified host the service reloaded within seconds of
`plugin remove` plus `plugin add`: the log shows `loading plugin` entries under the same
service run identifier, the skill-corpus plugin redeployed its corpus, and skills that the
session had reported unavailable became available again, with no restart.

Before you restart, verify that the reload took effect:

1. The service log shows a `loading plugin` entry for the package after your change, under
   the same run identifier as before the change.
2. `opencode plugin list` shows the new version.
3. For a plugin that deploys a skill corpus into the config skills directory, the deployed
   version marker shows the new version and the harness lists the skills as available.

If any check fails, restart. Do not assume a reload happened because the CLI command
succeeded; the command writes the config, and the running service decides whether to reload.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Install with the README command | Ran the v1 README form `opencode plugin <package> --global` on v2. | v2 uses subcommands; the CLI returned `Unknown subcommand` and `Unrecognized flag: --global`. | Use `opencode plugin add <package>` on v2. Check README commands against the local major version. |
| Trust a successful install | Accepted the `installed and added to cli.json` message and the `plugin list` entry as proof of function. | A v1 TUI plugin registers in v2 but gives no working feature. | A clean install is not an interface-compatibility check. Verify the plugin target major version first. |
| Assume which file `plugin add` writes | Expected `plugin add` to write `cli.json`, from an earlier V2 version and from the vendor README. | On v2.1.1 it wrote `opencode.json`. The target file depends on the plugin entrypoints and the host version. | Read both configuration files after installation. Do not infer the target file from an earlier version. |
| Edit cli.json while other instances run | Added plugin options to `cli.json` by hand. | A concurrently running OpenCode instance rewrote the file and removed the edit (it also changed an unrelated key). | Running instances hold the config in memory and write it out. Re-read the file after edits; use the CLI where possible. |
| Add the package to both configuration files | Followed a plugin README that said to register the package in `opencode.json` and `cli.json` for the sidebar and command palette. | `plugin add` had already registered the package in `opencode.json`. The package exports both `.` and `./tui`, so the CLI loads the TUI part from the server plugin list. The second entry was redundant. | Check the package `exports` field and the official V2 CLI plugin documentation before you add a second entry. A vendor README can prescribe configuration that V2 does not require. |
| Accept a TUI-only registration for a dual-entrypoint package | A dual-entrypoint package was present only in `cli.json`, and `opencode.json` had an empty `plugins` array. `plugin list` showed the package, so the installation looked complete. | The server row and the agent tools and slash commands were absent. Only the TUI half was registered. Adding the package to `opencode.json` `plugins` made the server row `active` and registered the commands. | A package that exports `.` and `./tui` must have an `opencode.json(c)` entry. Confirm a server row and a TUI row before you call the installation complete. |
| Treat config-entry removal as complete plugin removal | Removed the `plugins` entry of a context-pruning plugin and treated `opencode plugin list` as proof of removal. | The plugin's dedicated config file, per-plugin state directory, and cached npm package remained on disk. `plugin list` does not show leftover files. | Inventory the config directory, `~/.local/share/opencode/storage/plugin/`, and `~/.cache/opencode/npm/` for the plugin's artifacts. Remove each leftover explicitly. |
| Assume a config key next to the plugin is plugin-owned | Planned to delete a compaction key that the plugin's installer had set, because the key looked related to the plugin. | The official config schema showed the key (`compaction.auto`) is a core OpenCode key with a `true` default. Deleting it would have silently re-enabled built-in compaction. | Check the owner of an adjacent key in the official config schema before you delete it. A core key needs a deliberate decision, not cleanup by association. |
| Trust `plugin check` as the staleness oracle | Ran `plugin check` on a version-pinned entry, read `(current)` as "no upgrade exists", and left the pin in place. | The check compares a pin with the pin. The registry listed a newer release that the pin excluded. | Compare the pin with `npm view <package> version`. Upgrade with `plugin remove <package>@<pin>` plus `plugin add <package>`. |
| Look for the plugin version pin in the project repository | Searched the project for the package name when the user asked to update a plugin version. | The project held no plugin pin; the version pin was in the user OpenCode configuration. | Resolve a plugin version pin in the user OpenCode configuration and npm cache, not in the project repository. |

## Results & Parameters

### Configuration

v2 global config with plugin options (`~/.config/opencode/cli.json`):

```json
{
  "plugins": [
    {
      "package": "<plugin-package>",
      "options": {
        "keybinds": { "next": "<leader>]" }
      }
    }
  ]
}
```

Mixed string and object entries in the same `plugins` array are valid under the v2 schema.

A package with server and TUI entrypoints needs one entry in `opencode.json`. Do not add it to `cli.json`:

```json
{
  "plugins": ["<package-with-server-and-tui-exports>"]
}
```

Do not leave `plugins` empty in `opencode.json` and rely on a `cli.json` entry for such a package. That combination registers the TUI part only. After you add the `opencode.json` entry, the CLI reports both halves:

```text
Server
  <plugin-id> <version> (current)
TUI
  <package> <version> (current)
```

### Expected Output

- `opencode plugin add <package>` caches the package under `~/.cache/opencode/npm/` and writes one configuration file. The file depends on the plugin entrypoints and the host version. On OpenCode v2.1.1 with a package that exports `.` and `./tui`, it wrote the `plugins` array in `opencode.json`. An earlier installer on the same host wrote `cli.json` alone. Read both files after installation instead of assuming which file changed.
- `opencode plugin list` shows the package with its version and source. For a dual-entrypoint package, a complete installation also shows the server row from `/api/plugin`.
- The server log shows `msg="loading plugin" ... entrypoint=.../dist/server.js` for the server entry. A load with no `failed to load plugin` entry and no `err_*` reference is a clean load.
- For a compatible plugin, the feature is visible after the plugin loads. A plugin change usually needs a restart, but a running service can hot-reload it on a config change. Verify the reload with the steps in Hot reload versus restart before you restart.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| OpenCode v2.0.24 (public release) | v1 TUI plugin install, `plugin add` vs v1 README command, concurrent `cli.json` rewrite | [notes.md](./tooling-opencode-v2-plugin-install-compat.notes.md) |
| OpenCode v2.1.1 (public release) | Dual-entrypoint package (`./server` and `./tui`) installed with `plugin add`; a redundant `cli.json` entry added from the vendor README and then removed | [notes.md](./tooling-opencode-v2-plugin-install-compat.notes.md) |
| OpenCode v2.1.4 (public release) | Dual-entrypoint package present in `cli.json` alone with an empty `opencode.json` `plugins` array; server row, tools, and commands absent until the `opencode.json` entry was added | [notes.md](./tooling-opencode-v2-plugin-install-compat.notes.md) |
| OpenCode v2.4.3 (public release) | Complete removal of a published context-pruning plugin: config entry, dedicated config file, plugin state directory, and npm cache removed; ownership check kept the adjacent `compaction.auto` core key | [notes.md](./tooling-opencode-v2-plugin-install-compat.notes.md) |
| OpenCode v2.6.4 (public release) | Version-pinned skill-plugin entry upgraded with `plugin remove <package>@<pin>` plus `plugin add <package>`; the running service hot-reloaded the plugin, redeployed the skill corpus, and re-registered skills with no restart | [notes.md](./tooling-opencode-v2-plugin-install-compat.notes.md) |

## References

- [OpenCode v2 CLI configuration schema](https://opencode.ai/v2/cli.json)
- [OpenCode config schema](https://opencode.ai/config.json) (config-key ownership, such as the core `compaction` key)
- [OpenCode v2 CLI plugins: automatic TUI loading from `opencode.json(c)`](https://opencode.ai/v2/docs/cli/plugins)
- [OpenCode v2 building CLI plugins: `./tui` export and `cli.json` for CLI-only packages](https://opencode.ai/v2/docs/build/plugins/cli)
- [OpenCode keybinds documentation](https://opencode.ai/docs/keybinds/)
- [Related: OpenCode v2 session deletion effects](tooling-opencode-v2-session-deletion-effects.md)
- Evidence details are in the [notes](tooling-opencode-v2-plugin-install-compat.notes.md).
