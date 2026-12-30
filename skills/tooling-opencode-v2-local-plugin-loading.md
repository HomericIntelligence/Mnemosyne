---
name: tooling-opencode-v2-local-plugin-loading
description: "Make a locally developed or checkout-based plugin load in OpenCode V2, and diagnose a loaded plugin that contributes no features. Use when: (1) a configured plugin is absent and no error message or error reference is shown, (2) a filesystem path in the plugins configuration does not load, (3) you must select a mounting form for a local plugin, (4) a plugin loads and appears in the loaded set, but its features (for example, registered models) are absent, (5) a provider plugin works in some host locations but reports a model unavailable in one location after a service restart or plugin reload while sibling locations work, (6) you design or repair provider registration that must survive a slow gateway, an unavailable tunnel, or a stale published status record, or (7) a drop-in plugin shim fails with an `ENOENT` error reference after a checkout operation removes the build output that it re-exports."
category: tooling
date: 2026-12-30
version: "1.5.0"
user-invocable: false
tags: [opencode, plugin, local-plugin, configuration, silent-failure, provider-registration, provider-reload, model-unavailable, record-based-discovery, stale-record, registration-fallback, build-output, enoent, package-install]
---

# OpenCode V2 Local Plugin Loading and Provider Registration Failures

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Make a locally developed or checkout-based plugin load in OpenCode V2, diagnose a loaded plugin that registers no features or loses provider registration at reload, and keep provider registration stable through slow probes and stale records. |
| **Outcome** | Successful. Three mounting forms and four failure signatures verified on OpenCode v2.0.24 through v2.6.4: a loader skip, a missing drop-in build-output target (`ENOENT`), a loaded plugin whose runtime input is missing, and a loaded provider plugin whose transient model-list probe failure removes registration for one location. Installing a published package spec and deleting the drop-in shim replaces ignored build output as the plugin entrypoint. A record-based registration fix removes the live probe from setup and refresh and keeps the last working registration when a record is unusable. |

## When to Use

- A configured plugin has no effect and shows no error message or `err_<id>` reference.
- `opencode plugin list` does not show a plugin that you added.
- You develop a plugin in a local checkout and must select a mounting form for it.
- A drop-in plugin shim fails with a recorded `ENOENT` error reference after a checkout operation or cleanup removes the generated build output that it re-exports.
- A plugin installation step completed, but the plugin features are not available.
- A plugin loads, `opencode plugin list` shows it, but the host lists none of its features (for example, none of its models).
- A provider plugin works in some host locations or sessions, but after a service restart or plugin reload one location reports its model unavailable while sibling locations or models work.
- A provider plugin registers no models after its live gateway probe gets a transient timeout or capacity rejection.
- A provider plugin or installer queries the gateway model-list endpoint at setup and removes the provider or its models when the probe fails or times out.
- You design provider registration that must survive a slow gateway, an unavailable tunnel, or a stale, missing, or invalid published status record.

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
| Drop-in shim that re-exports generated build output in a source checkout | The target file exists at load time and is not ignored generated output that checkout, reset, or clean removes | Loud load failure with an `ENOENT` error reference when the target is absent. Install the published package spec and delete the shim |
| Raw filesystem path as a `plugins` entry | Not supported; the array holds npm package specs | The plugin does not load; use a package spec or the drop-in directory instead |

### Suggested Approach

First, classify the failure by its signature. This classification selects the applicable rule:

- **Silent skip.** The plugin is in the configuration, but it is absent from the loaded set, there is no error reference, and the log has no INFO `loading plugin` line for it. The loader never attempted the entrypoint. Use this skill.
- **Loud rejection.** The load attempt produced an error reference (`err_<id>`) or a named module error. The loader attempted the entrypoint and rejected it. Use [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md) or [tooling-opencode-v2-invalid-tui-plugin](tooling-opencode-v2-invalid-tui-plugin.md) for a module-shape rejection. When the recorded cause is `ENOENT reading "<path>"` for a drop-in shim target, use the drop-in build-output branch below.
- **Loaded but registers nothing.** The plugin is present in the loaded set (`opencode plugin list` shows it and the log has an INFO `loading plugin` line), but it contributes no features — a provider plugin registers no models, a command-or-hook plugin does not install its hooks. The loader attempted the entrypoint and succeeded. The failure is inside the plugin's own registration path, not the mounting. Use this skill for the classification; fix the runtime input or restore a failed live probe (see the next two subsections).

Then recover the silent skip:

1. If you referenced a local directory, add a root `index.js` that exports the plugin definition, or set the package `main`/`exports` field so that it resolves to a real entrypoint.
2. If you added a raw file path to the `plugins` array, remove it. Move the file to `~/.config/opencode/plugins/<name>.js` as a drop-in, or install a package spec.
3. Restart the client and verify the loaded set again.

Two adjacent rules stay in their canonical entries. Do not duplicate them here:

- A V2 server plugin module must have a default-export definition with an `id` and an `effect` or `setup` function. See [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md) for the diagnosis and the V1-to-V2 module migration.
- V2 configuration uses the `plugins` key. The V1 `plugin` key is ignored. See [tooling-opencode-v2-plugin-install-compat](tooling-opencode-v2-plugin-install-compat.md) for the configuration and command format.

### Drop-in shim over generated build output

A drop-in file can be a shim that re-exports a built entrypoint with
`export { default } from "file://<absolute-path>"`. When that target is
generated build output in a source checkout, a checkout, reset, or clean
operation can remove it. Ignored build output is not durable installation
state.

Recover:

1. Find the recorded error reference in the server log and read the cause. The
   cause names `ENOENT reading "<path>"`. Confirm that the path is generated
   build output in a source checkout and that `opencode plugin list` shows the
   drop-in as a local entry.
2. When the same package version is available in the registry, install the
   package spec and delete the drop-in shim:

   ```bash
   opencode plugin add <package-name>@<version>
   ```

   `opencode plugin add` adds the package to `opencode.json(c)` and caches it
   outside the checkout. A drop-in shim is not a package entry. Remove it so
   the loader does not keep a second, failing entry.
3. Verify with `opencode plugin list`. It must show the package spec with its
   version and no local row for the deleted shim. In the log, the INFO
   `loading plugin` line must name the cached package entrypoint, with no new
   `failed to load plugin` reference.
4. If no published package exists, put the built entrypoint on a durable path
   that checkout and reset operations do not remove. Do not rebuild ignored
   output in the source checkout as the installation.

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
   before you register no models. Use the record-based design in the next
   subsection to remove the live probe from registration.

For a model entry that the serving endpoint refuses, use
[session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md)
instead. For a whole provider that stays missing after a tunnel or host outage,
use [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md).

### Register providers from published records instead of probing

Do not decide provider registration with a live model-list request. A slow
gateway, an unavailable tunnel, or a short timeout then removes the provider
from one location, even while the service and the model are up. Make the
published records the discovery source:

1. Read the published endpoint record and the live status record. The installer
   and the provider plugin read the same records. Do not call the gateway
   model-list endpoint at setup or refresh.
2. Use the endpoint record for the base URL and the deployment or cluster
   identity. Validate the identity fields with the publisher schema patterns,
   not only a non-empty string check. Follow a moved endpoint record only when
   a saved credential exists for that identity. Never send the install-time
   credential to a different identity.
3. Use the live status record for the current model list and live replica
   counts. It is the only published source that can report a declared model
   with zero live replicas. A model that is absent from a current record that
   covers other pools has an unknown live count, not a down state.
4. Keep the install-time inventory for first-load fallback and context
   metadata. Do not show an install-time replica count as the current state.
5. Set a maximum age for the live status record, for example 300 s. A record
   older than that limit is stale: its model list and live state are unknown.
   Treat a missing, unreadable, or invalid record the same way. The installer
   ignores the stale record's model list and live state, and registers the
   models declared by the endpoint record and install inventory with unknown
   live state. On first load, a plugin uses the baked or install-time fallback.
   On a later refresh, the plugin returns no update (for example, `null`) so
   the last working registration stays active.
6. Never remove the provider on a failed probe or record read. Remove a
   provider only for an explicit policy or user action. Do not call a
   provider-removal API from a failure path. When a refresh cannot read a
   usable record, keep the last working registration and log the cause.
7. A plugin on a remote client can query a local relay edge instead of reading
   shared records. The edge answers the model-list route from the published
   status record and never probes upstream. Use a last-good cache or a typed
   refusal when the record is unusable.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Raw file path as a `plugins` entry | Added an absolute `.js` file path to the V2 `plugins` array. | The array resolves npm package specs, not filesystem paths. The plugin did not load. | Mount a local file with the drop-in directory convention, not with a configuration entry. |
| Drop-in shim over generated build output in a source checkout | Put `~/.config/opencode/plugins/<name>.js` with `export { default } from "file://<checkout>/dist/.../plugin.js"` and let the checkout build output serve as the plugin entrypoint. | The build output directory is ignored by version control, so a checkout operation removed it. Every later load failed with a recorded `ENOENT reading` reference. | Install the published package spec with `opencode plugin add <package-name>@<version>` and delete the drop-in shim. Do not use ignored build output as the durable plugin entrypoint. |
| Directory reference without a root entrypoint | Referenced a project checkout directory that had no root `index.js`. | Silent skip: the plugin was absent from `opencode plugin list`, with no error message, no error reference, and no log line. | A directory reference must have a root `index.js` or `index.ts`. A `package.json` `main`/`exports` field alone does not trigger loading in v2.0.29 (see the row below). Verify the root entrypoint before you configure the reference. |
| Directory with `package.json` `main` but no root `index.js` | A directory contained a valid `package.json` with `"main": "plugin.js"` and a resolvable target file, but no root `index.js`. | Silent skip on OpenCode v2.0.29: no `loading plugin` log line, no error reference, absent from the loaded set. The loader does not consult `package.json` `main`/`exports` during discovery. | Add a root `index.js` (or `index.ts`) that re-exports the definition, e.g. `export { default } from "./plugin.js";`. Then restart and verify. |
| V1 module shape kept in the entrypoint | Loaded a package whose default export had a V1-style module shape. | Loud rejection with a recorded error reference. | See [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md) for the full diagnosis. |
| Re-mounting a plugin whose features are absent | Added a root `index.js` or changed the mounting form because the feature was missing, without checking the plugin's own inputs. | Mounting was already correct. The plugin's registration path read an absent input and returned nothing. No feature appeared. | Classify the signature first. When the plugin loads and lists, check the plugin's own runtime inputs (a credentials file it reads at load, for example), fix them, restart, and verify with the host listing. |
| Blamed an unserved model entry for one session's model-unavailable error | Treated the stored model as unserved and compared only that model entry with a working sibling. | Both sessions used the same served model; the failing location had no provider registration after its model-list probe failed during startup. | Probe the model-list endpoint and compare host locations before you change the session model. |
| Reinstalled or edited the plugin while a reload failure was active | Re-ran the plugin installer to restore the missing provider. | The file write triggered another hot reload across locations; concurrent model-list probes failed again and removed providers while sessions were in flight. | Let the existing refresh interval restore registration when possible. Avoid a plugin file rewrite during a transient gateway capacity failure. |
| Expected failed sessions to recover after the provider returned | Waited for the refresh interval and assumed a failed session would drain again. | The failed turn stayed failed because no new prompt caused model resolution; sibling sessions recovered because a new prompt arrived. | Confirm host registration and send a new prompt to each failed session. |
| Live model-list probe in the installer and provider plugin | Built each location's model list from a gateway model-list request at setup and on refresh. | A slow endpoint and an unavailable tunnel made the probe fail; the failure path removed the provider for the location and sessions reported the model unavailable. | Register from the published endpoint and status records. Keep the last working registration on refresh failure, and never remove the provider on a failed read or probe. |
| Stale or unreadable status record treated as an empty model list | Registered zero models, marked every model down, or removed the provider when the status record was old or could not be read. | A stale or unreadable record proves only that live state is unknown; it does not prove that the service or model is down. | Use a bounded record age. Report unknown live state, ignore stale record models at install, and return no update on refresh. |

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

Replace a drop-in shim that re-exports generated build output with the published
package spec. Delete the shim file after the package install:

```bash
opencode plugin add <package-name>@<version>
rm ~/.config/opencode/plugins/<name>.js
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

Provider registration record parameters:

```yaml
provider_registration_records:
  discovery_sources: ["published endpoint record", "published live-status record"]
  live_model_list_probe_at_setup: false
  live_model_list_probe_on_refresh: false
  provider_removal_on_failure: false
  status_record_max_age_s: 300
  stale_or_invalid_record:
    installer: "ignore record models and live state; register declared models with unknown state"
    plugin_first_load: "use baked or install-time fallback; mark live state unknown"
    plugin_refresh: "return null; keep the last working registration"
  endpoint_identity_check: "validate schema patterns; follow a moved record only with a saved credential for that identity"
  live_state:
    current_record_zero: down
    current_record_absent_pool: unknown
    stale_or_missing_record: unknown
  install_inventory: "first-load fallback and context metadata only"
  remote_client: "query a local relay edge; the edge serves from the published status record without an upstream probe"
```

### Expected Output

- `opencode plugin list` shows the plugin.
- The log has an INFO `loading plugin` entry with the plugin id and entrypoint.
- After you replace a drop-in shim with a package spec, `opencode plugin list` shows only the package spec row and the log has no new `ENOENT` reference for the plugin.
- The plugin hooks, tools, or commands operate — or, for a provider plugin, the host listing shows its registered models (`opencode models`).
- After a transient registration probe failure clears, the provider appears again for the affected location, and a fresh prompt in a failed session completes.
- With valid records, the installer and the host listing show the record models with no gateway model-list request at setup or refresh.
- With a stale, missing, or invalid status record, models stay registered with unknown live state, and a working registration stays active after a failed refresh.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| OpenCode v2.0.24 through v2.0.26 | Local plugin mounting from project checkouts and a user drop-in file, in an isolated local environment. Public stable releases. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.0.29 | Verified that a directory with a valid `package.json` `main` field but no root `index.js` is silently skipped; only a root `index.js` triggers loading. Public stable release. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.5.x | A locally installed OpenAI-compatible provider plugin loaded and appeared in `opencode plugin list`, but registered zero models; the plugin's own credential input was absent. The feature was confirmed by the host listing, not the install log. Public stable release. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.6.4 | A provider plugin with one instance per directory location probed the model-list endpoint at service restart and plugin hot reload. Concurrent probes got HTTP 503 capacity rejections; sessions in locations whose setup probe failed reported model unavailable while a sibling location worked. Refresh restored registration, and a fresh prompt succeeded. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.6.4 | A provider installer and plugin moved from a live model-list probe to published endpoint and status records. Focused behavior tests passed, the generated plugin had no model-list request, and an installer run on a remote host regenerated the plugin from the records. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |
| OpenCode v2.6.4 | A drop-in shim re-exported a built entrypoint in a gitignored build directory. A checkout operation removed the directory; every later load failed with an `ENOENT` reference. Installing the published package spec and deleting the shim restored loading from the package cache. | [notes.md](../skills/tooling-opencode-v2-local-plugin-loading.notes.md) |

## References

- [OpenCode plugins documentation](https://opencode.ai/docs/plugins/)
- [tooling-opencode-v2-invalid-server-plugin](tooling-opencode-v2-invalid-server-plugin.md)
- [tooling-opencode-v2-plugin-install-compat](tooling-opencode-v2-plugin-install-compat.md)
- [tooling-opencode-v2-invalid-tui-plugin](tooling-opencode-v2-invalid-tui-plugin.md)
- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md)
- [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md)
