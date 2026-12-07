# Notes: symlink-mirror-fixture-write-follows-host-link

## Source case (privacy-generalized)

A serving control-plane repository's release-publisher fixture mirrors the host standard library
into a fresh per-test prefix, creating one symlink per stdlib entry and excluding only
`site-packages`. On scheduled CI runners the suite uses the system interpreter; Debian/Ubuntu
ships a root-owned `sitecustomize.py` inside the standard library directory (the repo's own
gateway-lifecycle test documentation records this hazard for `.pth`/`PYTHONUSERBASE` carriers).
The fixture later writes `sitecustomize.py` by name into the prefix; `pathlib.write_text`
follows the symlink and opens the root-owned host file as the unprivileged runner user:

```
FAILED <test> - PermissionError: [Errno 13] Permission denied:
  '<tmpdir>/shrd/dev/venv/current/lib/python3.12/sitecustomize.py'
  (pathlib write_text -> io.open(mode='w', encoding='locale'))
```

Three consecutive scheduled nightly runs failed this way on different runners and different
temp directories (deterministic, not flaky). Development hosts use a standalone CPython build
that ships no stdlib `sitecustomize.py`, so the collision was invisible in development and the
suite passed there.

## Evidence chain

1. Failure signature identical across three runs and two CI profiles (nightly shard and
   coverage shard of the same module).
2. Prefix creation uses `exist_ok=False`; a plain write of a fresh name in an owner-writable
   prefix cannot produce `EACCES` — only a follow-the-link write can.
3. The mirror loop excludes only `site-packages`; no exclusion for the later-written name.
4. The chown pass over the prefix tree skips symlinks, so ownership "fixes" leave the link
   targeting the untouched root-owned host file.
5. No uid/gid switch exists anywhere in the fixture: group names are probed/monkeypatched at
   the `grp`/`getgroups` layer only; chowns keep the effective uid. An initial hypothesis of an
   identity problem was rejected on this evidence.
6. Mechanism probe (safe, own files under `/tmp`): mirror loop that symlinks an unwritable
   host-shaped file, then a by-name `write_text` → `errno 13`; with the name excluded from the
   loop, the write creates a fresh regular file and succeeds.

## Fix shape (applied in the source repository after this lesson was captured)

Exclude the later-written names from the mirror loop (one line, alongside the existing
`site-packages` exclusion). All fixture assertions kept; no skip; no production-source change.
The probe verified both variants before the fix was chosen.

## Companion findings

- The coverage-profile failure was the same test (verified via the CI failed-log of the third
  run), so one exclusion fixes both profiles.
- A related fixture in the same suite documents the host-ships-startup-file hazard for `.pth`
  and `PYTHONUSERBASE` carriers but was not affected (different write surface).
- Full-fixture local reproduction was NOT possible on the authoring host (its only supplementary
  group matched the fixture's expected administrator group name, tripping an earlier assertion);
  the mechanism probe plus three CI transcripts carried the verification instead.

## Verification limits

- The mechanism probe is the direct verification; the full fixture fix was validated in the
  source repository's own CI after the fix merged (outside this lesson's scope).
- Corpus comparison performed against a local knowledge checkout whose freshness could not be
  verified (fetch timeout); duplicate and open-PR checks were re-run at write-mode resolution.
