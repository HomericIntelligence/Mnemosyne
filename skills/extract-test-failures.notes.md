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

## Verification limit

One read-only run observed this report shape. The lesson covers failure
extraction and report structure. It does not cover repair of either failure or
a regression baseline comparison.
