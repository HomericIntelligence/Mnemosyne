---
name: tooling-opencode-v2-local-plugin-loading
description: "Make a locally developed or checkout-based plugin load in OpenCode V2, and diagnose a loaded plugin that contributes no features. Use when: (1) a configured plugin is absent and no error message or error reference is shown, (2) a filesystem path in the plugins configuration does not load, (3) you must select a mounting form for a local plugin, (4) a plugin loads and appears in the loaded set, but its features (for example, registered models) are absent, or (5) a provider plugin works in some host locations but reports a model unavailable in one location after a service restart or plugin reload while sibling locations work."
category: tooling
date: 2026-12-21
version: "1.3.0"
user-invocable: false
tags: [opencode, plugin, local-plugin, configuration, silent-failure, provider-registration, provider-reload, model-unavailable]
---

# OpenCode V2 Local Plugin Loading and Provider Registration Failures

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-21 |
| **Objective** | Make a locally developed or checkout-based plugin load in OpenCode V2, and diagnose a loaded plugin that registers no features or loses provider registration at reload. |
| **Outcome** | Successful. Three mounting forms and three failure signatures verified on OpenCode v2.0.24 through v2.6.4: a loader skip, a loaded plugin whose runtime input is missing, and a loaded provider plugin whose transient model-list probe failure removes registration for one location. |

## When to Use

- A configured plugin has no effect and shows no error message or `err_<id>` reference.
- `opencode plugin list` does not show a plugin that you added.
- You develop a plugin in a local checkout and must select a mounting form for it.
- A plugin installation step completed, but the plugin features are not available.
- A plugin loads, `opencode plugin list` shows it, but the host lists none of its features (for example, none of its models).
- A provider plugin works in some host locations or sessions, but after a service restart or plugin reload one location reports its model unavailable while sibling locations or models work.
- A provider plugin registers no models after its live gateway probe gets a transient timeout or capacity rejection.

## Verified Workflow

### Quick Reference

1. Verify the loaded set before you change the configuration:

```bash
opencode plugin list
```

2. If the plugin is absent with no error reference, suspect a silent skip. Then select the mounting form:

| Mounting form | Requirement | Result when the requirement is not met |
| --------- | --------- | --------- |
| npm package spec in the `plugins` array (for example `name@latest`) | A published or cached package with a valid entrypoint | Loud load error with a recorded error reference if the module shape is invalid |
| Reference to a local directory | A root `index.js` (or `index.ts`) in the directory. A `package.json` `main`/`exports` entry alone does **not** resolve in OpenCode v2.0.29; only a root index file triggers loading | Silent skip: no error, no log reference, absent from the loaded set |
| Drop-in file `~/.config/opencode/plugins/<name>.js` | A `.js` file directly in the user plugins directory | Loads as a local plugin without a `plugins` configuration entry |
| Raw filesystem path as a `plugins` entry | Not supported; the array holds npm package specs | The plugin does not load; use a package spec or the drop-in directory instead |

### Suggested Approach

First, classify the failure by its signature. This classification selects the applicable rule:

- **Silent skip.** The plugin is in the configuration, but it is absent from the loaded set, there is no error reference, and the log has no INFO `loading plugin` line for it. The loader never attempted the entrypoint. Use this skill.
- **Loud rejection.** The load attempt produced an error reference (`err_<id>`) or a named module error. The loader attempted the entrypoint and rejected it. Use [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md) or [tooling-opencode-v2-invalid-tui-plugin](tooling-opencode-v2-invalid-tui-plugin.md).
- **Loaded but registers nothing.** The plugin is present in the loaded set (`opencode plugin list` shows it and the log has an INFO `loading plugin` line), but it contributes no features — a provider plugin registers no models, a command-or-hook plugin does not install its hooks. The loader attempted the entrypoint and succeeded. The failure is inside the plugin's own registration path, not the mounting. Use this skill for the classification; fix the runtime input or restore a failed live probe (see the next two subsections).

Then recover the silent skip:

1. If you referenced a local directory, add a root `index.js` that exports the plugin definition, or set the package `main`/`exports` field so that it resolves to a real entrypoint.
2. If you added a raw file path to the `plugins` array, remove it. Move the file to `~/.config/opencode/plugins/<name>.js` as a drop-in, or install a package spec.
3. Restart the client and verify the loaded set again.

Two adjacent rules stay in their canonical entries. Do not duplicate them here:

- A V2 server plugin module must have a default-export definition with an `id` and an `effect` or `setup` function. See [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md) for the diagnosis and the V1-to-V2 module migration.
- V2 configuration uses the `plugins` key. The V1 `plugin` key is ignored. See [tooling-opencode-v2-plugin-install-compat](tooling-opencode-v2-plugin-install-compat.md) for the configuration and command format.

### Loaded but registers nothing

A local plugin can load cleanly and still contribute nothing. The loader
attempts the entrypoint, the log line is present, the loaded set entry exists,
and the host still shows no models or hooks. This signature has a different
cause than a silent skip: the mounting is fine. The plugin's own registration
path returned nothing.

For a provider plugin, that path reads the plugin's own inputs at load and
refreshes on a timer — typically a credential or a record of the endpoint it
talks to. When that input is missing, the path returns nothing and the
provider registers no models. The install log and the host listing both
"work": the plugin is loaded and the install step succeeded. The feature is
absent.

Recover by checking the plugin's own runtime inputs, not the mounting:

1. Confirm the plugin is genuinely loaded: `opencode plugin list` and an INFO `loading plugin` line in the log.
2. Check the features the plugin is meant to contribute: `opencode models` for a provider plugin, or its hook surface for a hook plugin. Zero entries is the symptom.
3. Read the plugin's registration path for the inputs it reads at load time. Look first at a credential or key file it opens at load, that must be readable and parseable for the registration to proceed.
4. If the input is absent, the registration path returns nothing. Fix the input state (for example, the login or key-storage flow for the provider), not the mounting: no root `index.js` change helps when the mounting already works.
5. Restart the client and verify the host listing again. The host listing, not the install log, is the proof.
6. If the input is present and readable, the plugin is failing its own checks (a record that moved, an endpoint that will not answer). The plugin logs its own cause; read it there. That is a runtime failure the mounting cannot fix.

A stale install of a plugin is a second cause: an installed plugin from an older installer version can register a stale model list or identity. Verify the plugin's install version and reinstall it from the current installer. The reinstall does not replace the credential input; it only refreshes the baked-in values.

### Transient probe failure removes a provider per location

A provider plugin can work normally and still lose its provider in some host
locations after a service restart or plugin hot reload. The plugin loads for
each directory location and calls a live model-list probe at setup. When the
probe fails or times out, a plugin that registers only after a successful
probe removes the provider for that location. Sessions in that location then
report the model unavailable. Sibling locations whose probes succeeded keep
working. A timer refresh or a later successful reload restores the provider.

Do not treat this as an unserved model entry. Probe the provider's model-list
endpoint directly. When a sequential probe succeeds and the model has a live
backend, the model is served; the fault is the location's provider
registration. Check the host log for a plugin reload or file change around the
failure time, and compare a location that works with one that fails. A small
concurrent probe burst can confirm whether the gateway rejects parallel
model-list calls with a capacity error or timeout; one such rejection is enough
to remove the provider from the failing location.

Recover without switching the model or changing the provider policy:

1. Confirm the gateway model-list endpoint answers and the model appears in
   the host model listing for a working location.
2. Wait for the plugin's refresh interval or a successful reload, and confirm
   the provider appears again for the failed location. Avoid reinstalling or
   editing the plugin while healthy; a file change can trigger another hot
   reload and remove providers again.
3. Send a new prompt to the failed session. A session that failed while
   opening a turn does not resolve its model again without new work. A session
   with an in-flight generation can continue until the current step finishes
   and then fail on the next model-resolution step; let that step finish
   before you retry.
4. If you own the plugin, keep the last working registration when a reload
   probe fails, and retry transient timeout and capacity errors with backoff
   before you register no models.

For a model entry that the serving endpoint refuses, use
[session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md)
instead. For a whole provider that stays missing after a tunnel or host outage,
use [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Raw file path as a `plugins` entry | Added an absolute `.js` file path to the V2 `plugins` array. | The array resolves npm package specs, not filesystem paths. The plugin did not load. | Mount a local file with the drop-in directory convention, not with a configuration entry. |
| Directory reference without a root entrypoint | Referenced a project checkout directory that had no root `index.js`. | Silent skip: the plugin was absent from `opencode plugin list`, with no error message, no error reference, and no log line. | A directory reference must have a root `index.js` or `index.ts`. A `package.json` `main`/`exports` field alone does not trigger loading in v2.0.29 (see the row below). Verify the root entrypoint before you configure the reference. |
| Directory with `package.json` `main` but no root `index.js` | A directory contained a valid `package.json` with `"main": "plugin.js"` and a resolvable target file, but no root `index.js`. | Silent skip on OpenCode v2.0.29: no `loading plugin` log line, no error reference, absent from the loaded set. The loader does not consult `package.json` `main`/`exports` during discovery. | Add a root `index.js` (or `index.ts`) that re-exports the definition, e.g. `export { default } from "./plugin.js";`. Then restart and verify. |
| V1 module shape kept in the entrypoint | Loaded a package whose default export had a V1-style module shape. | Loud rejection with a recorded error reference. | See [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md) for the full diagnosis. |
| Re-mounting a plugin whose features are absent | Added a root `index.js` or changed the mounting form because the feature was missing, without checking the plugin's own inputs. | Mounting was already correct. The plugin's registration path read an absent input and returned nothing. No feature appeared. | Classify the signature first. When the plugin loads and lists, check the plugin's own runtime inputs (a credentials file it reads at load, for example), fix them, restart, and verify with the host listing. |
| Blamed an unserved model entry for one session's model-unavailable error | Treated the stored model as unserved and compared only that model entry with a working sibling. | Both sessions used the same served model; the failing location had no provider registration after its model-list probe failed during startup. | Probe the model-list endpoint and compare host locations before you change the session model. |
| Reinstalled or edited the plugin while a reload failure was active | Re-ran the plugin installer to restore the missing provider. | The file write triggered another hot reload across locations; concurrent model-list probes failed again and removed providers while sessions were in flight. | Let the existing refresh interval restore registration when possible. Avoid a plugin file rewrite during a transient gateway capacity failure. |
| Expected failed sessions to recover after the provider returned | Waited for the refresh interval and assumed a failed session would drain again. | The failed turn stayed failed because no new prompt caused model resolution; sibling sessions recovered because a new prompt arrived. | Confirm host registration and send a new prompt to each failed session. |

## Results & Parameters

### Configuration

Package-spec mounting in `~/.config/opencode/opencode.json`:

```jsonc
{
  "plugins": ["<package-name>@latest"]
}
```

Drop-in mounting needs no configuration entry:

```text
~/.config/opencode/plugins/<name>.js
```

A drop-in file or a root `index.js` must contain the V2 definition shape:

```js
export default {
  id: "<plugin-id>",
  setup: async (context) => ({
    // hooks, tools, or commands
  }),
}
```

Provider probe-failure parameters:

```yaml
provider_probe_failure:
  symptom: "model unavailable in one location after restart or plugin reload; sibling location works"
  sequential_probe: "GET <gateway>/v1/models; require HTTP 200 and the model entry"
  concurrent_burst: "small parallel model-list requests; note HTTP 503 capacity rejection or timeout"
  recovery: "wait for refresh interval or successful reload; confirm host model listing; send a new prompt to each failed session"
  plugin_fix: "keep the last working registration on reload failure; retry transient timeout and 503 errors with backoff"
```

### Expected Output

- `opencode plugin list` shows the plugin.
- The log has an INFO `loading plugin` entry with the plugin id and entrypoint.
- The plugin hooks, tools, or commands operate — or, for a provider plugin, the host listing shows its registered models (`opencode models`).
- After a transient registration probe failure clears, the provider appears again for the affected location, and a fresh prompt in a failed session completes.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| OpenCode v2.0.24 through v2.0.26 | Local plugin mounting from project checkouts and a user drop-in file, in an isolated local environment. Public stable releases. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.0.29 | Verified that a directory with a valid `package.json` `main` field but no root `index.js` is silently skipped; only a root `index.js` triggers loading. Public stable release. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.5.x | A locally installed OpenAI-compatible provider plugin loaded and appeared in `opencode plugin list`, but registered zero models; the plugin's own credential input was absent. The feature was confirmed by the host listing, not the install log. Public stable release. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.6.4 | A provider plugin with one instance per directory location probed the model-list endpoint at service restart and plugin hot reload. Concurrent probes got HTTP 503 capacity rejections; sessions in locations whose setup probe failed reported model unavailable while a sibling location worked. Refresh restored registration, and a fresh prompt succeeded. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |

## References

- [OpenCode plugins documentation](https://opencode.ai/docs/plugins/)
- [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md)
- [tooling-opencode-v2-plugin-install-compat](tooling-opencode-v2-plugin-install-compat.md)
- [tooling-opencode-v2-invalid-tui-plugin](tooling-opencode-v2-invalid-tui-plugin.md)
- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md)
- [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md)
