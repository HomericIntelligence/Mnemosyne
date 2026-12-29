# Notes: rendered-artifact-paths-bind-at-runtime

Supporting evidence for the main entry. Environment-specific identifiers are generalized.

## Incident evidence

Two refusal signatures were observed in the same donation and daemon system. Both
share one cause: a rendered command holds an absolute path that a later phase moves.

1. **Baked registry path refused after an upgrade.** The renderer wrote the
   absolute deployment-context path of the install that rendered the daemon.
   The entry point resolved through the client `current` link, which the
   installer moves on upgrade. After one upgrade the entry point followed the
   link but the baked path stayed in the old version root. Every step was
   refused as not registered, and the whole donation idled until a re-register.
2. **Missing state file in a derived directory.** The daemon derived its engine
   keys in its own work directory. A registration that fell back to a holder
   name ran the daemon in a different directory (`<owner>--<holder>`), but the
   rendered command still pointed at the render-time owner directory. Every
   step was refused because the state file was absent there.

## Fix pattern

- The daemon binds the state-directory argument at launch from its own work
  directory, for both the `--flag=<value>` and `--flag <value>` forms, and for
  every occurrence. A dangling flag is refused at launch and also rejected at
  render time.
- The entry point and its registry resolve through the same stable alias on
  every run.
- Rollout limit: a running daemon keeps the artifact it started with. Only a
  re-register or control-job re-submit adopts a new render.

## Verification

- Unit tests drive the rendered artifact through a fake process seam and assert
  the bound argument list and that the state file lands in the bound directory.
  Each binding test fails when the binding is removed.
- The change was code-reviewed and merged to the default branch. It was not
  verified by a production restart in the source session.
