# Session list staleness after a skill plugin update — notes

## Source session summary

A session of a multi-session development controller reported that a skill-related command or
resource was missing while the disk-state and the daemon's own listing had it. Investigation
resolved the following concrete evidence, reproduced here so the reusable rule can be verified.

## Evidence

- Disk state: the plugin skill directory existed and each `SKILL.md` file was present at
  `~/.config/opencode/skills/<plugin-slug>/` (plugin catalog root).
- Daemon listing: the agent daemon recorded an hourly rescan in its log; each rescan printed a
  `skills=` list with the same keyword set, including the newest catalog files.
- Session payload: the running session's injected available-skills list predated the last rescan,
  contained only the older set, and never reflected the file timestamps in the directory.
- Ordering conclusion: the disk files were written after the session started, so the session
  could not list them. Restarting or resuming produced a session whose injected list matched the
  daemon listing. See the main file for the repeatable comparison method and warning signs.

## Install surface versus session list

A second session tested the same rule from the install side:

- Command check: `command -v <plugin>` failed with exit 127. The package did not install a
  console command, so this result did not show that the plugin was missing.
- Package tree: the cached package contained `plugin.js`, `skills/`, and `_cli.py`, with no
  executable entry in its package manifest.
- Configuration: the plugin package appeared in the harness plugin configuration.
- Disk state: the skill catalog was present under the installed skills root, and the harness
  skill scan listed all 19 skill IDs.
- Session state: 14 of the 19 skill IDs were unavailable in the active session while their
  files stayed on disk. The exact filter was not recorded in the session log.
- Later state: the same 14 skill IDs were available without an install or file change.

The install evidence was the configuration, package tree, and skill files. The session list was
not install evidence.

## Verification notes

- The daemon records an hourly scan and a 1-hour commit scan for the catalog root.
- The session injection happens when session context is assembled; a resumed or running session
  keeps its injected list until that context is rebuilt.
- The diagnostic comparison method is reused by operator-structured processes; do not reuse the
  same disk timestamps across sessions of different harnesses because the injection point differs.

## Defect or incident notes

- Initial suspicion: the skill catalog was not installed at all. Disproved by the plugin entry
  and the complete file presence.
- Initial suspicion: the plugin failed to load. Disproved by the daemon rescan having complete
  entries and by the plugin reporting "installed" status.
- Root cause class: cross-session data-race between filesystem state and injected list, resolved
  by a boundary between the listing and the injection point.

## Limitations recorded

- The harness did not print the exact moment of list priming; start time stamps are local hub
  logs in the minutes-to-hours window and were used as the ordering evidence.
- The def updater's clock and the session hop's clock are separate local sources; compare only
  relative ordering, not absolute instants.
- The filter that made 14 of 19 skill IDs unavailable was not recorded. The evidence is the
  on-disk catalog plus the later availability without an install change, not a named allowlist.