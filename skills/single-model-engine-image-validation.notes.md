# Notes: Validate One Model Across Engine Default Images

Supporting evidence for `single-model-engine-image-validation.md`. Raw cluster,
model, host, path, registration, job, and repository identifiers are generalized.

## Validation evidence

A validation campaign covered four production cells: two clusters by two engine
default images. Each cell ran the same sequence for one pulled checkpoint:

1. preflight and script dry-run;
2. pull with an explicit model name and the selected engine;
3. engine-qualified private donation, private smoke, and cleanup;
4. general donation, load, shared smoke, and cleanup.

All four cells passed. Cold-start private smoke took roughly 8 to 12 minutes on
the first serving attempt. The engine settled after several hundred CUDA graph
captures; a 600-second wait was too short on a fresh donor node. A 1800-second
wait passed all cells.

## Findings that changed the sequence

- Pulling the same model name with a second engine while the first recipe was
  still installed kept the first engine. Retiring the dynamic model between
  cells made the next pull reuse the sealed checkpoint and write the new engine
  recipe.
- Running a general donation and an engine-qualified private donation at the
  same time exceeded a shared scheduler node group limit. The control job
  stayed pending. Serializing the engine donation before the general donation
  removed the pending allocation.
- The private route answered 403 with a no-replica message during cold start.
  Retrying that answer and 503 within one deadline produced the expected 200
  after startup. Other 4xx answers failed at once.
- A load created service-owned holder donations. Pool down did not immediately
  clear those control jobs; deregistering the holder registrations and waiting
  for terminal jobs was required before pool-record cleanup.
- Published checkpoint trees are read-only and contain one-time allocation keys
  in the donation registration output. Removing the tree needed owner write
  permission after all references were gone, and the keys were deleted from the
  kept logs.

## Cleanup verification

After each cell, the hold was cleared, the dynamic model was retired, and the
pool records were purged. After the final cell, both clusters had no model
entry, no hold, no validation donation, no control job, and no staged
checkpoint tree. Intermediate and failed-run artifacts were removed.
