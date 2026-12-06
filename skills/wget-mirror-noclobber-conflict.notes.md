# Notes: wget-mirror-noclobber-conflict

Supporting evidence for `wget-mirror-noclobber-conflict.md`. Not part of normal retrieval.
No secrets, credentials, host names, user names, internal paths, or personal data are recorded.

## Tool version

GNU Wget 1.21 (reported by `wget --version`).

## Evidence 1: `-m` conflicts with `-nc`

Command shape tested (credentials and target redacted):

```bash
wget -m -nc -nH \
  --ftp-user=<user> \
  --ftp-password=<password> \
  'ftp://<host>:<port>/' \
  -P <local-target>
```

Observed output on GNU Wget 1.21:

```text
Can't timestamp and not clobber old files at the same time.
Usage: wget [OPTION]... [URL]...
```

Exit status nonzero. The command did not start transferring files.

## Evidence 2: `-m` expands to include `-N`

GNU Wget documents `-m`/`--mirror` as shorthand for `-r -N -l inf --no-remove-listing`.
The `-N`/`--timestamping` part conflicts with `-nc`/`--no-clobber`. GNU Wget documents that `-N`
and `-nc` cannot be combined. Removing `-m` and writing the other three flags explicitly avoids the
conflict.

## Evidence 3: corrected form

Corrected command shape tested against an FTP source (credentials and target redacted):

```bash
wget -r -nc -nH -l inf --no-remove-listing \
  --ftp-user=<user> \
  --ftp-password=<password> \
  'ftp://<host>:<port>/' \
  -P <local-target>
```

Result: no flag error. Wget began downloading. In a separate sandbox run, a trial copy was killed by
a fixed 120-second command timeout because the remote tree was large. That timeout is not a flag
conflict. A full end-to-end sync to completion was not re-verified in this sandbox.

## Evidence 4: no-overwrite check

Local test on GNU Wget 1.21 with a temporary loopback HTTP server. A source file and a local target
file had different content. The target already contained the file name. Command shape:

```bash
wget -q -r -nc -nH -l inf --no-remove-listing -P <local-target> 'http://127.0.0.1:<port>/'
```

Result: the pre-existing local file content was unchanged. Wget skipped the existing file. Temporary
test files were created outside any repository and are not part of this change.

## Boundary

- `-nc` skips an existing local file. It inhibits re-download even when the local copy is incomplete.
- `-nc` does not resume a partial download.
- `-N` would consider timestamps and overwrite when the remote is newer. `-N` is not used here.
- `-nc` governs local files. It does not change remote files.
- This rule selects Wget flags. It is not a rule about FTP credentials, FTP login lockout, or rsync.

## Privacy screen

Screened against the prohibited-material list. No secrets, credentials, personally identifiable
information, product names, project names, customer names, vendor names, organization names, internal
paths, host names, URLs of internal systems, repository names, issue IDs, environment names, or
infrastructure details. The FTP example uses `<host>`, `<port>`, `<user>`, `<password>`, `<remote-path>`,
and `<local-target>` placeholders. The local test used a temporary loopback server and a temporary
directory; neither is recorded.
