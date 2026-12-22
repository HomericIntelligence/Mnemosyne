# Notes: pip-pypi-metadata-floor-conflicts

Supporting evidence for the main entry. Generalized; identifiers removed.

## Recorded failure sequence (two build-stage cycles)

1. First failure: `pip install -r requirements.txt` inside the build stage
   stopped at `Processing /opt/<staging-dir>/<foundation>-<version>-<abi>.whl
   (from <companion>==<v> -> -r requirements.txt (line N))` followed by
   `OSError: No such file or directory`. The path is the base image build
   machine's wheel-staging directory, recorded in the installed foundation's
   `direct_url.json`; it does not exist in derived images.
2. Second failure (after the metadata-relaxation attempt): the log showed
   `Successfully installed <companion>` (the `--no-deps` pre-install worked),
   `relaxed the torch floor in <companion>-<v>.dist-info` (the edit ran), and
   `Requirement already satisfied: <companion>==<v>` — then the main resolution
   still printed the identical `Processing` line and error. This is the direct
   proof that resolution reads index metadata, not the installed dist-info.

## Sandbox reproduction (minutes, no GPU or cluster needed)

- Create a virtualenv; build a minimal fake foundation wheel with the exact
  local version string of the real foundation (`Version: X.Y.Z+local.build`,
  plus a `WHEEL` file; pip rejects wheels without it).
- Install it from a local file so `direct_url.json` records the file URL; delete
  the wheel file afterward. This mimics the missing build-machine path.
- Write a constraint file pinning `foundation==X.Y.Z+local.build`.
- Install the conflicting companion with `--no-deps`, then relax its installed
  `Requires-Dist` floor in `dist-info/METADATA`.
- `pip install --dry-run -r <full requirements file>` (the real, generated
  requirements set — a short one can pass by accident) reproduces:
  `The conflict is caused by: <companion> <v> depends on <foundation>>=<floor>;
  The user requested (constraint) <foundation>==X.Y.Z+local.build`.
- Tested with pip 24.0 and a 26.x build; identical behavior. The behavior is in
  the resolver's candidate-metadata source, so it is not expected to be
  pip-version-specific.

## Floor-probe results (generalized shape)

The probe read each top-level requirement's `requires_dist` from the index and
kept packages with an active floor on the foundation above the foundation
version:

- one quantization-format package: floor `>=2.10.0` vs foundation `2.8.0a0`
  (recoverable range floor; pre-install with `--no-deps` and drop from the
  requirements set);
- packages with extras-only floors (for example `; extra == "audio"`): not
  active, no conflict;
- two kernel-companion packages: one exact pin on a newer foundation
  (`==2.15.0`), one floor `>=2.14.1` (structural; the wheels are compiled
  against the newer ABI, and the served model's attention path needs one of
  them). This ended the version-divergence lane; a source build of the
  companions was considered and rejected as unjustified.

## Recovery validation

After the pre-install, the requirements removal, and a floors relaxation guard
for any remaining range floors, the next full build stage completed dependency
resolution and moved to the later compile stage. The later failure in that
lane was the structural one above, not the resolution conflict.

## Scope boundary recorded during the same investigation

The structural check generalizes: before investing in a version-divergent
foundation, list the stack's exact-pinned companions. If any load-bearing
companion pins the newer foundation exactly, the divergence is not one
dependency short of working — it is impossible without source builds of the
compiled companions, whose cost and correctness risk need their own
justification.
