# Notes: Validation-Variant Image Baking

Supporting detail for `validation-variant-image-baking.md`. Identifiers are
generalized; hostnames, account names, absolute paths, issue numbers, and job
numbers are omitted on purpose.

## Evidence pattern

A serving fleet needed validation variants for five model targets. The normal
production images had to remain unchanged so an operator could disable fast
start and roll back immediately. The reviewed production build route was not
usable for the full set:

- the reviewed source pin lacked two required model classes;
- existing production images used source revisions outside the reviewed pin;
- the production image store was read-only to the working identity;
- runtime proof helpers lived in operator staging paths, not in durable
  production artifacts.

The plan therefore classified four validation-only variants outside the
production store: one shared variant for two targets and one each for three
targets.

## Lineage reconstruction and hash checks

1. For three production-backed variants, every existing proof overlay target
   in the production image matched the proof pristine manifest. The fourth
   target's proof overlay targeted a missing staged image.
2. A pre-patch base image and a recorded 32-patch stack were available. All 32
   patches applied cleanly to the extracted source tree, and all 23 proof
   pristine source hashes matched. This proved the reconstructed base matched
   the missing derived proof base. The proof overlay then replaced its 24
   target files on top of that tree.
3. A pre-patch base without the patch stack did not match the proof pristine
   hashes; the first plan that treated it as the proof base was rejected by
   independent review and then corrected with the hash evidence.

## Baked artifacts and verification

Each variant image baked the proof overlay list plus the consolidated
process-snapshot helper, receipt, restore binary, GPU checkpoint helper,
interposer frontend/core/coordinator, restore plugin, shared libraries, cache
redirect file, and model-specific retention or preload fix. The runtime
recipe could then point to in-image paths with no host artifact binds.

Build jobs ran in node-local workspaces, applied the complete patch stack
where needed, installed all files with explicit modes, wrote markers and a
variant record with only destination paths, hashes, sizes, and modes, checked
the hash manifest, and syntax-compiled installed source files. After export,
a separate verifier rehashed the image file, checked the digest in the name,
extracted only the baked paths, and compared every destination size and hash
plus the markers. All four images passed.

## Storage boundary

An initial pass staged images and records under a privileged shared
administrative root. When the boundary was made explicit, the staged files,
sidecars, build logs, scripts, and validation evidence were relocated to
node-local staging storage on the executing node, and the final results moved
to the user workspace and the forge. No build intermediary or result record
remained under the shared administrative root, and no repository checkout was
treated as a result store.

## Selection and claim boundaries

- The default recipe views resolved to their original production image
  digests; only the staged variant records pointed to the new images.
- One target's base recipe carried an environment key that the engine image
  rejects. A named variant that merges map-valued environment settings could
  not delete the inherited key. The staging record marked this as a base
  recipe blocker instead of assuming the variant cleared it.
- One target defaulted to a different engine on the selected cluster; the
  variant had to select the engine matching the baked image.
- The target lane operator was running, but the local administrator credential
  was pending and the claim path returned a credential-enrollment error. The
  live configuration tree was not edited directly. The exact failing commands
  and errors went into the staging record.
- No deployment, capture, restore, or speedup claim was made. The matched
  warm-restore-to-serving versus cold-to-serving gate remains mandatory.
