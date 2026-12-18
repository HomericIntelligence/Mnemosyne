# Supporting Notes: powershell-rest-api-payload-and-credentials

Privacy-safe source details for the main skill. Identifiers for the source
project, host, account, and pull request are withheld under the privacy rules.

## Source context

A session performed GitHub REST API operations, including pull-request creation
and body update, from Windows PowerShell 5.1 on a Windows host. The GitHub CLI
was not installed, so every call used `Invoke-RestMethod` with a token obtained
from `git credential fill`.

## Observed failure evidence

- First attempt: HTTP 422. The response echoed PowerShell object note properties
  (`PSPath`, `PSDrive`) in place of the string body. The body file had been read
  with `Get-Content -Raw` and no `-Encoding`, so UTF-8 content was decoded with
  the ANSI code page and non-ASCII characters appeared as `?`.
- Fix: `[System.IO.File]::ReadAllText` with explicit UTF-8, a `[string]` cast,
  a pre-send shape assertion, and a UTF-8 byte array body with
  `ContentType 'application/json; charset=utf-8'`. The pull request was created
  successfully with this pattern.

## Verification detail: assertion anomaly resolved

A controlled re-test of plain-string serialization (`Get-Content -Raw` into a
hashtable, then `ConvertTo-Json`) once returned an unexpected result: the shape
assertion did not match even though the value type reported `System.String`.

A later delivery reproduced and resolved the anomaly. The same assertion, passed
through an agent command channel, failed against a correctly serialized payload.
Windows PowerShell 5.1 `ConvertTo-Json` emits two spaces after a colon
(`"body":  "..."`), and the payload body was a plain string. The identical regex
loaded from a script file reported its expected length and matched both the
two-space and zero-space forms. The command channel mangled the regex
backslashes or quotes in transit. Put regex patterns and multi-step request
logic in a script file and run it with `powershell -File`, not in a transported
command string.

The original object-serialization root cause (the echoed `PSPath`/`PSDrive`
properties) still remains unproven. The main skill records the observed failure
mode and the verified fix, not a root cause. If the assertion fires on a
known-good payload, inspect the exact serialized text around the body key, then
check how the pattern reached the shell.

## Environment notes

- Windows PowerShell 5.1. `Get-Content` without `-Encoding UTF8` uses the legacy
  ANSI code page for files without a BOM.
- `git credential fill` requires a trailing blank line to end the request and
  prints `key=value` lines, including a `password=` line.
- Passing a byte array to `-Body` avoids the shell re-encoding a string body.
- Repository CI forbids silent-failure workarounds in shell, YAML, and justfile
  files, so runnable examples belong in skill Markdown, not in scripts.
