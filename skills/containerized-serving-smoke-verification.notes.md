# Notes: containerized-serving-smoke-verification

Privacy-safe supporting evidence for the main entry. Project, image, checkpoint,
account, cluster, and path identifiers are generalized away. No credential,
digest, or internal address is retained here.

## Source evidence

- The first bounded rerun launched the server with the host interpreter inside
  the container step. The import failed against the stack the image actually
  provides, so the engine never booted.
- The corrected rerun launched the engine with the interpreter the image ships,
  with the library path and engine flags passed explicitly through the container
  step.
- The live health route answered within the deadline, and one short completion
  returned HTTP 200 with nonempty content and a terminal finish.
- The run covers one direct two-GPU serving path on one image and one matching
  checkpoint. It does not cover routed or gateway serving, protocol coverage
  beyond the one request, performance sizing, MTP, or production pool readiness.

## Evidence boundary

The smoke is a mechanism-level claim. Report the health and completion results,
the engine settings and GPU width, and the exact scope limits. Hand the remaining
serving and release gates to the owning serving process rather than restating a
passing smoke as release readiness.

## Decision delta from adjacent guidance

The adjacent entries cover the container-plugin launch shape (two-party
distributed tests, serving benchmark sweeps) and host interpreter vs image
interpreter for distributed ranks. This entry adds the direct serving smoke and
its evidence boundary: bounded live-route verification, one completion, and an
explicit handoff instead of overstated readiness claims.
