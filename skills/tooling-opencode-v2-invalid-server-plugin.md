---
name: tooling-opencode-v2-invalid-server-plugin
description: "Diagnose and resolve the OpenCode V2 server plugin error `Plugin must export a default definition with an id and an effect or setup function`. Use when: (1) a plugin shows `Server plugin error` with `Runtime: server` and a reference `err_*`, (2) a V1-era server plugin must work in OpenCode V2, (3) you must choose between removal, an upstream V2 port, or a replacement, (4) the newest published npm package has a V1 shape but the upstream repository can have an unreleased V2 port, (5) a Git-installed plugin loads without an error but has no effect, (6) a unique locally installed plugin bundle has no published or upstream V2 port and you adapt the module in place, (7) the cached module shape contradicts the loader schema error, or one long-running server repeats the same cause while new server processes load the same entrypoint cleanly."
category: tooling
date: 2026-12-29
version: "1.4.0"
user-invocable: false
tags: [opencode, plugin, server, api-migration, package-compatibility]
---

# OpenCode V2 Invalid Server Plugin Module

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-13 |
| **Objective** | Diagnose and resolve an OpenCode V2 server plugin that fails to load with `Plugin must export a default definition with an id and an effect or setup function`. |
| **Outcome** | Successful. Verified against OpenCode v2.0.26 and the published package that caused the failure. A second case on OpenCode v2.0.27 used direct payload installation from an immutable upstream tag. |

## When to Use

- The client reports `Server plugin error` with `Runtime: server`, status `failed`, and a
  reference `err_*`.
- A plugin entry in `plugins` of an `opencode.json(c)` configuration causes the failure.
  This config owns server plugins; `cli.json` owns TUI plugins.
- You evaluate a community server plugin that can be V1-era before you add it to a V2
  configuration.
- The newest published npm release has a V1 shape. You must find whether the upstream
  repository has a newer V2-compatible module, for example on the default branch or at
  a newer tag.
- The cached package is older than the newest published npm release, and that release
  already contains a V2-compatible module shape. The cache can pin an incompatible
  older release.
- The loader schema error contradicts the cached module shape, or one long-running
  server repeats the same failure cause while new server processes load the same
  entrypoint without failure.
- A plugin that a Git package specification installed loads with no
  `failed to load plugin` entry in the log, but its documented effect is absent.
- The plugin function is static payload delivery, for example a copy of a skill corpus
  into a harness directory.
- The plugin is a locally installed bundle: no npm release or upstream repository
  contains the source, and the plugin function is unique, so removal loses real
  capability. The recovery is an in-place V1-to-V2 adaptation of the module file, not
  an update, a replacement, or a removal.

## Verified Workflow

### Quick Reference

```bash
# 1. Find the recorded cause for the reported reference. Do not infer the cause.
grep "err_<reference>" ~/.local/share/opencode/log/opencode.log   # role=server

# 2. Inspect the cached package that the loader rejected
PKG=~/.cache/opencode/npm/<name>@latest/*/node_modules/<name>
grep -n '"version"' "$PKG/package.json" | head -1
tail -c 800 "$PKG"/dist/*.js          # last export block shows the default definition

# 2a. If the newest published release has a V2-compatible shape but the cache
#     holds an older release, refresh the cache instead of removing the plugin
npm view <name> version                # newest published release
opencode plugin list                   # installed state before the update
opencode plugin update <name>          # refreshes the cached package
opencode plugin list                   # confirm the current version is cached

# 2b. If the cached shape contradicts the loader error, verify the published
#     shape from the registry tarball
npm view <name> dist.tarball           # tarball URL for the cached version
curl -sSL <tarball-url> -o pkg.tgz
tar -xzf pkg.tgz -O package/<entry> | grep -n "export default"

# 3. Look for an unreleased V2 port in the upstream repository
git ls-remote --tags <repo-url> | sort -V | tail -3   # newest release tags
# Compare the default-export shape at the newest tag with the cached package.

# 4. When the plugin only delivers a static payload, install the payload directly
git clone --depth 1 --branch <tag> <repo-url> <tmp>
cp -r <tmp>/<payload> ~/.config/opencode/skills/<namespace>/
```

V2 server plugins require a default definition with an `id` and an `effect` or `setup`
function, for example `Plugin.define({ id, setup(context) })` from `@opencode/plugin`.
A V1-era server plugin exports a definition of the form
`{ id, server: async (input, options) => hooks }`. The loader fails schema validation
of the default export at module load time, so the failure occurs before any plugin
code runs and repeats at every load cycle with a new reference.

The cause string names the exact defect. `SchemaError(Missing key at
["default"]["effect"] ... ["default"]["setup"])` means the definition object lacks
the hook function. `SchemaError(Expected object at ["default"])` means the default
export is a factory function, for example `var plugin = async () => ({ ... })`, and
not an object at all. A successful module load proves only the export shape: hook
registrations and tool calls can still fail at run time.

A cache and loader mismatch has two sources. The cache directory can diverge from
what the version publishes; the registry tarball is the ground truth for the
published shape. And one long-running server can keep re-validating a module
namespace that it evaluated before the file on disk changed, so the same cause
repeats with a new reference. A new server process, such as a standalone run or a
service restart, imports the current file. If failures stop in one run and new runs
load the same entrypoint cleanly, the module on disk is already fixed and only the
stale process needs replacement.

A Git package specification installation can succeed at module load time but have no
effect. A publish workflow can generate the package payload, for example a bundled
skills directory, and the Git tag does not contain that payload. A plugin that catches
the resulting error and writes it to the console leaves no failure entry in the
server log. Inspect the cached package content under `~/.cache/opencode/npm/` when an
error-free load has no effect.

### Suggested Approach

1. Match the reference from the dialog to the server log entry. The entry records
   `level=WARN ... message="failed to load plugin" ... ref=err_* role=server` and a
   `cause` string. If the server log is not accessible, ask for the matching entry.
2. Read the cause literally. `SchemaError(Missing key at ["default"]["effect"] ...`
   `["default"]["setup"])` names a module-shape problem, not a configuration problem.
   Do not rewrite `plugins` syntax to fix this error.
3. Confirm the module shape with the Quick Reference commands. Check the newest
   published version with `npm view <name> versions` if the cached version is not
   current. A V1 shape in the newest published release means no published V2 port.
   Before you conclude that no V2 port exists, check the upstream default branch and
   the newest release tag. The repository can contain an unreleased V2 port.
   When the newest published release already has a V2-compatible shape and the cache
   holds an older release, an upgrade can fix the failure. Use `opencode plugin
   update <name>` and verify with `opencode plugin list` before you remove the
   plugin. If the cached shape contradicts the loader error, verify the published
   shape with Quick Reference 2b before you conclude which shape is published.
4. Select the remediation:
   - When the cache holds an older incompatible release but the newest published
     release has a V2-compatible shape, run `opencode plugin update <name>` to refresh
     the cache. The update can report the load check as failed while still installing
     the current version, so confirm the installed version with `opencode plugin
     list` before you rely on the update or remove the plugin.
   - Remove the plugin from `plugins` in the applicable `opencode.json(c)` when the
     function is not required.
   - Use a V2-compatible replacement plugin when one provides the function.
   - Adapt the module in place when the function is unique and no published or
     upstream V2 port exists. A bundled legacy plugin installed as a local file
     entrypoint can have no update route. Work from a backup of the original file.
     (a) Replace the export tail with a V2 definition,
     `export default { id, setup }`; never export a factory again. `setup` hydrates
     the V2 plugin Context into the legacy input contract: a compat client maps
     `session.get/list/prompt/command/abort` to the V2 promise-session API and keeps
     the guarded throws for surface methods with no V2 equivalent. Register the
     legacy hook surface on the V2 domains: tools via `context.tool.transform`,
     commands via `context.command.transform`, `chat.message` via
     `context.session.hook("prompt")`,
     `experimental.session.compacting` via `context.session.hook("compaction")`, and
     `tool.execute.before/after` via `context.tool.hook`. Run the consumer event hook
     from `context.event.subscribe()` and map the V2 `data` wire to the legacy
     `properties` shape; synthesize removed legacy types from their V2 successors
     (`session.compacted` from `session.compaction.ended`, and
     `server.instance.disposed` from `global.disposed`). Keep every legacy failure
     path guarded so `setup` never rejects. (b) Validate before you trust the
     watcher reload: run `node --experimental-strip-types` on a harness that imports
     the real file, asserts the default export against the loader schema, calls
     `setup` with a stub V2 Context, and executes one registered tool. The loader
     does not test registrations, so a clean load can hide latent bugs. (c) Confirm
     the watcher reload in the server log: `msg="loading plugin"` for the entrypoint
     with no following `message="failed to load plugin"`.
   - When the function is static payload delivery, install the payload directly from
     an immutable tag or commit. Remove the dead plugin entry from the configuration.
     Verify that the harness discovers the payload.
   - When the function is unique and the plugin has a publisher, request an upstream
     port to `@opencode/plugin`. OpenCode V2 does not run V1 plugin implementations.
     For a local-only bundle, use the in-place adaptation branch above.
5. Restart the service to apply the change: `opencode service restart`. Deleting the
   stale cache directory `~/.cache/opencode/npm/<name>@latest/` prevents a reinstall
   attempt on restart. When you start the restart from a session that the service
   hosts, the command can report cancellation even though the restart proceeds.
   Verify the reload in the log after the client reconnects.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | The direct approach was successful. | N/A | Bind the diagnosis to the logged reference before you inspect the package. |
| Install an already-configured package | Ran `opencode plugin add <name>` when `plugins` in `opencode.json` already contained the entry. | The command reported that the package is already configured and did not install it. | `plugin add` only edits configuration in that state. Use `opencode plugin list` to see the installed state. To change the source, remove the entry and add the new form. |
| Install the V2 port from a Git package specification | Added `github:<org>/<repo>#<tag>::path:<subdir>` because the published npm package had a V1 shape. | The module loaded without a log entry, but the effect was absent: the publish workflow generates the payload directory and the Git tag does not contain it. The plugin caught the missing-payload error and wrote it only to the console. | An error-free load does not prove payload delivery. Check the cached package for the payload. Install a publish-generated payload directly from the immutable tag. |
| Trust the cache directory alone | The cached module showed the V2 shape, but the loader kept reporting the factory-shape cause from one long-running server. | The cache had diverged from the published tarball, and the process held a module namespace it evaluated before the file changed. | Verify the published shape from the registry tarball. Compare run ids: if new processes load the same entrypoint cleanly, replace the stale process instead of re-fixing the module. |

## Results & Parameters

### Configuration

```jsonc
// opencode.json: keep only V2-compatible plugin entries
{
  "plugins": ["<v2-compatible-plugin>"]
}
```

### Expected Output

- The loader does not report `failed to load plugin` for the removed entry after the
  next service start.
- Other plugin entries continue to load.
- After an in-place adaptation, the watcher reloads the entrypoint with
  `msg="loading plugin"` and no new `failed to load plugin` reference follows.
- After a direct payload installation, the harness discovers the payload. For OpenCode
  skills, the new skills appear in the harness skill list. A restart is not necessary
  when the harness watches the skills directory.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| OpenCode v2.0.26 (public release) | Load failure of the public `oh-my-openagent` server plugin (5.1.29 cached, 5.1.30 newest published at the time); diagnosis and removal | [notes.md](../skills/tooling-opencode-v2-invalid-server-plugin.notes.md) |
| OpenCode v2.0.27 (public release) | V1-only published npm release 0.5.3 of a skills-delivery plugin; V2-compatible module at unreleased upstream tag v0.6.0; payload absent from the Git installation route; direct corpus installation from the tag | [notes.md](../skills/tooling-opencode-v2-invalid-server-plugin.notes.md) |
| OpenCode v2.0.31 (public release) | Cache and registry contradiction for a skills-delivery plugin at 0.5.3; repeated factory-shape causes from one long-running server; clean loads from new processes on the same entrypoint (2026-10-16; registry re-verified 2026-12-29) | [notes.md](../skills/tooling-opencode-v2-invalid-server-plugin.notes.md) |
| OpenCode v2.2.5 (public release) | Cached npm release 0.5.3 was incompatible with the V2 module schema; published release 0.6.0 had the V2 shape; `opencode plugin update` refreshed the cache and the plugin loaded | [notes.md](../skills/tooling-opencode-v2-invalid-server-plugin.notes.md) |
| OpenCode v2.2.5 (public release) | In-place V1-to-V2 adaptation of a unique locally installed plugin bundle with no published or upstream source; node-harness and live server-log verification (2026-11-23) | [notes.md](../skills/tooling-opencode-v2-invalid-server-plugin.notes.md) |

## References

- [OpenCode V2 plugins guide](https://opencode.ai/v2/docs/build/plugins)
- [OpenCode V1 to V2 plugin migration guide](https://opencode.ai/v2/docs/build/plugins/migrate-v1)
- [OpenCode V2 troubleshooting](https://opencode.ai/v2/docs/troubleshooting)
- [Related skill: tooling-opencode-v2-invalid-tui-plugin](tooling-opencode-v2-invalid-tui-plugin.md)
- [Related skill: tooling-opencode-v2-plugin-install-compat](tooling-opencode-v2-plugin-install-compat.md)
- [Related skill: tooling-opencode-v2-local-plugin-loading](tooling-opencode-v2-local-plugin-loading.md)
