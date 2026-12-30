# Supporting evidence: extract-test-failures

All identifiers are generalized. Repository names, paths, issue numbers, and
local host details are withheld.

## Source observation

A read-only delegated test run used one environment-prefixed package-runner
`pytest` command over a named test-file list. The caller stated that one fixture
update was intentional and requested a separate report if a specific
mount-instance failure remained. The caller also requested source locations for
all other failures.

No files changed, and no tests outside the named list ran. The command ended
with a nonzero status and reported both passing tests and failures.

- The pre-identified failure remained. A path-canonicalization check rejected a
  configured path during context construction.
- All remaining failures shared one guarded subprocess denial. One
  representative causal path ran through multiple helper frames to the guarded
  process launch. The report listed each affected test with its own source
  line.
- No other distinct failure group remained.

## Reusable change

The source adds reporting branches that generic log extraction did not state:

1. Treat a caller-identified intentional or known failure as its own output
   section even when it remains failing.
2. Group other failures by shared failure boundary without dropping any failing
   test identity or source line.
3. Freeze the exact command and scope when the caller asks for a read-only test
   run.

## Additional observation: captured warning without a traceback

A second read-only test-runner request named one exact test command and
prohibited edits and other tests. The command ran once and produced two
assertion failures and many passing tests.

Each failure included a captured warning from an application exception boundary.
The warning named an exception class and message but included no traceback or
exception cause. The log record location was a shared warning helper, not the
catch site. Read-only source inspection found the broader operation that caught
the exception and converted it to a warning, but the captured output did not
expose the original raise site. The request limited the run to one command, so
no additional test ran to reproduce the traceback.

The report kept four items separate:

- failed assertion locations from the failure traceback;
- the warning message and its log record location;
- the catch site visible in source;
- the original raise location, marked as unavailable.

## Additional reusable change

Add a read-only reporting branch: a log record source location identifies where
the warning was emitted, not where the exception was raised. State when
traceback evidence is absent instead of assigning a raise location. Read source
only within the permitted scope to identify the catch boundary.

## Verification limit

Two read-only test runs observed this report shape. The lesson covers failure
extraction and report structure. It does not cover repair of a failure, a
regression baseline comparison, or a later validation run.
