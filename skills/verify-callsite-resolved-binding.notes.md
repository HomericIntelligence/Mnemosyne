# verify-callsite-resolved-binding — Evidence Notes

Privacy-safe supporting evidence for the main skill. Repository, branch, issue,
host, and path identifiers are generalized per the privacy rules.

## Source context

An independent follow-up review examined one commit on an existing pull request
branch at a pinned head commit against its recorded base. The commit was small
and additive: it registered a new per-pool state journal in a service-path
ownership manifest, added the source-backed sample for that path, regenerated
the ownership document, and extended one parametrized classification test.

The manifest row declared the journal as a regular file with mode `0600`, the
service owner, and the administrators group as writers and group owner. Its
sample cited two source lines: the path-definition line and the write-call line
that set the mode.

## The binding trap

The write call at the cited line used a generic serialization name. The
apparent defining module had a plain function with that same name. The plain
function accepted an optional mode and no group argument, created temporary
files with `0o666 & ~umask`, and did not call `fchown` or `fchmod`.

The reviewed module did not import the plain function. A top-level import
statement aliased the strict core writer to the generic name:

```python
from core_writer_module import strict_core_writer as generic_writer_name
```

The strict core writer accepted an optional mode and a group:

- create mode was `0o600` when a group was passed and the mode was `None`;
- the temporary file was `fchown`ed to the administrator group;
- the file was `fchmod`ed to `0o600` when the mode was `None`.

The reviewed module called the generic name with no mode argument. The resolved
call therefore reached the strict branch and satisfied the declared `0600` mode
and administrators group. A review finding based on the same-named plain
function would have been a false blocking finding.

## Verification performed

- Both cited source lines were checked at the reviewed commit with
  `git show <sha>:<path>` and exact line addresses (`awk`/`nl`), not from the
  working tree. The first cited line was the path-definition return; the
  second was the write call.
- The reviewed module's import statement bound the generic call-site name to
  the strict core writer.
- The follow-up commit changed only the manifest, its generated document, and
  one test tuple. It changed no runtime behavior.
- The hosted CI workflow on the exact reviewed head was green across all test
  shards, lint, typecheck, and policy jobs.
- A separate inherited check failed with a stale test oracle that also failed at
  the recorded base and was repaired on the default branch; the reviewed commit
  did not touch that test or its subject. The failure log's exact test identity
  and assertion matched the documented inherited failure before it was
  classified as non-causal.

## Limits

- The source session is one review of a single follow-up commit in one
  repository.
- The local review worktree was behind the reviewed head, so the review used
  read-only `git show`/`git diff` inspection of fetched objects instead of a
  local test run. The affected test module ran in hosted CI on the exact head.
