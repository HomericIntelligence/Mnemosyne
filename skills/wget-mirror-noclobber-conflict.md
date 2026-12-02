---
name: wget-mirror-noclobber-conflict
description: "Use when a recursive Wget mirror must not overwrite existing local files. Do not combine `-m`/`--mirror` with `-nc`/`--no-clobber`. `-m` adds `-N` timestamping. Use explicit `-r -nc -nH -l inf --no-remove-listing`."
category: tooling
date: 2026-12-02
version: "1.0.0"
user-invocable: false
tags: [wget, ftp, sync, no-clobber, mirror, no-overwrite]
---

# Wget mirror cannot be combined with no-clobber

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Recursively sync files without overwriting existing local files. |
| **Outcome** | Successful. Do not use `-m`/`--mirror` with `-nc`/`--no-clobber`. |

## When to Use

- You mirror a remote tree over FTP, HTTP, or HTTPS with Wget.
- You must not overwrite any file that already exists in the local target.
- Wget fails with `Can't timestamp and not clobber old files at the same time.`
- You currently pass `-m`/`--mirror` together with `-nc`/`--no-clobber`.

Boundary: this rule is about Wget flag selection. It does not make `-nc` resume an incomplete file.

## Verified Workflow

### Quick Reference

Do not use `wget -m -nc ...`. Spell out recursion without timestamping:

```bash
wget -r -nc -nH -l inf --no-remove-listing \
  --ftp-user=<user> \
  --ftp-password=<password> \
  'ftp://<host>:<port>/<remote-path>' \
  -P <local-target>
```

For non-FTP sources, drop `--ftp-user` and `--ftp-password`. Keep `-nc`.

### Detailed Steps

1. Set the remote URL. Use `ftp://`, `http://`, or `https://`.
2. Set `<local-target>`. Wget writes remote files below this directory.
3. Use `-r` to recurse. Use `-l inf` to remove depth limits.
4. Use `-nc` so Wget does not overwrite an existing local file.
5. Use `-nH` so Wget does not create a host-name directory.
6. Use `--no-remove-listing` so Wget keeps `.listing` files. These files are local artifacts.
7. Do not add `-m`/`--mirror`. `-m` adds `-N`, which conflicts with `-nc`.
8. Run the command again later. Existing files are skipped; new remote files are added.

### Why `-m` conflicts

GNU Wget treats `-m`/`--mirror` as `-r -N -l inf --no-remove-listing`. `-N`/`--timestamping`
downloads when the remote file is newer. `-nc`/`--no-clobber` skips a file that already exists.
GNU Wget rejects `-N` with `-nc`. Remove `-m`, or remove `-nc`. This rule needs `-nc`, so remove `-m`
and write the other `-m` flags explicitly.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| `wget -m -nc ...` | Mirror a remote tree without overwriting local files. | GNU Wget 1.21 stops with `Can't timestamp and not clobber old files at the same time.` | `-m` adds `-N`, which cannot be combined with `-nc`. |

## Results & Parameters

### Flags

- `-r` / `--recursive`: recurse into directories.
- `-nc` / `--no-clobber`: do not overwrite an existing local file. Skip it.
- `-nH` / `--no-host-directories`: do not create a directory named after the host.
- `-l inf` / `--level=inf`: no recursion depth limit. `-m` uses this value.
- `--no-remove-listing`: keep `.listing` files. `-m` uses this value.
- `-N` / `--timestamping`: overwrite a local file when the remote file is newer. Do not combine with `-nc`.
- `-m` / `--mirror`: shorthand for `-r -N -l inf --no-remove-listing`. Do not combine with `-nc`.
- `-P <dir>` / `--directory-prefix=<dir>`: write files below `<dir>`.
- `--ftp-user=<user>`, `--ftp-password=<password>`: FTP credentials.

### No-overwrite boundary

`-nc` inhibits the download of a file when a local copy already exists. This includes an incomplete
local copy. `-nc` does not resume a partial download. Use `-nc`, not `-N`, when no overwrite is
required. Do not rely on `-m`, because `-m` adds `-N`.

### Expected Output

- Existing local files are not changed.
- New remote files are downloaded.
- No `Can't timestamp and not clobber old files at the same time.` error occurs.
- A later run skips files that are already present.

## Verified On

| Context | Details |
| --------- | --------- |
| GNU Wget 1.21 | Rejected `-m -nc` with `Can't timestamp and not clobber old files at the same time.` |
| GNU Wget 1.21 | Explicit `-r -nc -nH -l inf --no-remove-listing` passed flag checks on an FTP target. |
| GNU Wget 1.21 | Local test kept a pre-existing local file unchanged. `-nc` skipped it. See notes. |

## References

- GNU Wget manual: `--no-clobber`, `--mirror`, `--timestamping`.
