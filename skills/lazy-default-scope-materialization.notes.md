# Lazy Default Scope Materialization — Notes

Supporting evidence for the main entry. These notes are not part of normal retrieval.

## Source case (generalized)

A deployment context carried one fair-share policy per model. A new model needed an edit of the context. The change replaced the per-model map with one `default_policy` object (`user_weights`, `other_weight`), added a runtime policy document with a `default` plus explicit `models` overrides, and made the active service and the shadow observer create a scope for an unlisted model on first use.

## Observed failure signature

At the start of the change, a request for an unlisted model hung until the test timeout. The service had zero explicit models, so the started list of per-model worker tasks was empty (`[]`). Two checks depended on that list:

- the `start()` idempotency guard: `if self._dispatchers or self._maintenance_task is not None: return`
- the late-start branch in the lazy creation path: `if self._dispatchers: create task`

Both checks were false with an empty explicit set, so the new scope got no worker task. The allocator held the waiting head, the statistics showed the request admitted, but no grant was issued. A `_started` flag set in `start()` and reset in `close()` fixed both checks. The waiting request then yielded and the new worker ran.

A second defect appeared in the status snapshot: it indexed the explicit policy map (`self._policies[model]`) for every key in `self.models`. A scope in the default-derived map was not in the explicit map. A separate `materialized` map and one lookup that resolves explicit first, then materialized, fixed the reader.

The reload guard compared `set(policies) != set(self._policies)`. Keeping default scopes out of `self._policies` kept that guard as the explicit-override authority; adding a default scope to the explicit map would have made the guard refuse the update as an added protected model.

## Consumer and test changes from one default

- A proxy that previously accepted a finite model flag set now treats an empty tuple as default mode: no 404 for an unlisted key, model-set mismatch reporting suppressed, and a fallback partition mapping accepted with no matching model flag. A nonempty flag set keeps its legacy finite-set checks during a mixed rollout.
- A command that compared the context model list with the active policy became a compatibility no-op because no static list exists.
- A launch template loop over the removed model list was deleted; the seed now carries one default and an empty override map.
- Two behavior tests read per-model weights from the checked-in context. After removal, the tests held explicit weights directly. One assertion that expected an unrelated key to stay unused (`begins == 0`) changed because the default covers every key; it now asserts that the second key receives the default (the check still proves per-key scope isolation).
- One preflight test checked membership in the allocator map as a second model-authority check. The SMG model-profile map stayed the validity boundary; only the allocator membership condition was removed.

## Legacy document behavior

- A legacy durable file with only a `models` map loads with the registered context default. The default is supplied in memory for command readers; the file bytes stay unchanged until an authorized write replaces the file.
- A legacy deployment context that still holds the removed per-model key fails at strict load with the model's `extra_forbidden` diagnostic that names the key. This is a pre-launch check, not a runtime stop.

## Validation evidence

The change ran focused module tests (config, context schema and loaders, active service, shadow observer, model sets, render, preflight, dashboard, private-writer CLI). Result at head: 1709 passed and 5 failed. Each of the 5 failures was a socket or temporary-path test that also failed identically at the base commit with the same `FileExistsError` on a stale shared temporary path. A full proxy module run had 349 passed, 1 skipped, and 1 load-sensitive 503 failure that also failed identically at base under the same load and passed alone on both heads. Schema exporter check, strict documentation build, and the linter passed. A check for newly added environment-variable reads found no match.

## Limit

The lesson is verified local on one implementation. The scheduling/allocation core was not changed; only the service boundary, the observer, the loaders, the render path, and consumer projections.
