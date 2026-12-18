---
name: powershell-rest-api-payload-and-credentials
description: "Build a correct UTF-8 JSON request payload and read an API token from Git credential storage without printing it, in Windows PowerShell 5.1 when the GitHub CLI is unavailable. Use when: (1) a REST write returns 422 and the error echoes object properties such as PSPath or PSDrive, (2) non-ASCII characters in a request body arrive as question marks, (3) gh is absent or unauthenticated and a token must come from git credential fill, or (4) a request body must be sent as explicit UTF-8 bytes."
category: tooling
date: "2026-12-17"
version: "1.0.0"
user-invocable: false
tags: [powershell, rest-api, utf-8, json-payload, git-credential, github-api, windows, http-422, invoke-restmethod]
---

# PowerShell REST API Payload and Credentials

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-17 |
| **Objective** | Send one correct JSON REST request from Windows PowerShell 5.1 when the GitHub CLI is unavailable, without leaking the token. |
| **Outcome** | Successful. A pull request was created through the REST API with this pattern after a first attempt failed with HTTP 422. |

## When to Use

- Windows PowerShell 5.1 must call a REST write endpoint, such as creating or updating a pull request, and the GitHub CLI (`gh`) is unavailable or unauthenticated.
- A POST, PUT, or PATCH returns 422 and the error echoes object note properties such as `PSPath` or `PSDrive` where a string value should be.
- Non-ASCII characters in a request body, such as a section sign or an em dash, arrive as `?`.
- An API token must be read from Git credential storage without printing it.

## Verified Workflow

### Quick Reference

```powershell
# 1) Token from Git credential storage. The trailing blank line ends the
#    request. Keep only the password line. Never print the credential object.
$cred = "protocol=https`nhost=github.com`n`n" | git credential fill
$token = ($cred | Where-Object { $_ -like 'password=*' }) -replace '^password=', ''
$headers = @{ Authorization = "Bearer $token"; Accept = 'application/vnd.github+json' }

# 2) Body file as UTF-8. Get-Content's default encoding corrupts non-ASCII
#    text in Windows PowerShell 5.1.
$body = [string][System.IO.File]::ReadAllText($bodyPath, [System.Text.Encoding]::UTF8)

# 3) Payload, then guard that body serialized as a JSON string, not an object.
$payload = @{ title = $title; head = $head; base = $base; body = $body } | ConvertTo-Json
if ($payload -notmatch '"body"\s*:\s*"') { throw 'body did not serialize as a string' }

# 4) Send UTF-8 bytes with an explicit charset. A string body can be re-encoded.
Invoke-RestMethod -Uri $uri -Method Post -Headers $headers `
  -ContentType 'application/json; charset=utf-8' `
  -Body ([System.Text.Encoding]::UTF8.GetBytes($payload))
```

### Suggested Approach

1. Read the token with `git credential fill` and keep it in a variable. The
   command needs a trailing blank line to finish the request. Filter the output
   for the `password=` line and strip the prefix. Do not echo, log, or
   interpolate the credential object into any output.
2. Read each payload text file with `[System.IO.File]::ReadAllText` and explicit
   `[System.Text.Encoding]::UTF8`. In Windows PowerShell 5.1, `Get-Content`
   decodes a file without a BOM with the legacy ANSI code page, so non-ASCII
   characters become `?` before the request is sent.
3. Cast the value to `[string]` before you put it in the payload hashtable.
   Serialize once with `ConvertTo-Json`, then check that the body key holds a
   JSON string. A 422 that echoes `PSPath` or `PSDrive` properties means the
   request carried a serialized object, not a string value.
4. Send the payload as `[System.Text.Encoding]::UTF8.GetBytes($payload)` with
   `ContentType 'application/json; charset=utf-8'`. Explicit bytes remove the
   shell encoding choice from the path.
5. On failure, read the status code and the response body before you change the
   endpoint. A serialization 422 is fixed in payload construction, not in the
   API call.

If `git credential fill` returns no `password=` line, the helper store holds no
entry for the host. Use another approved token source and repeat the same
extract-without-printing rule.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Read the body file with `Get-Content -Raw` and sent the text as the request body. | Windows PowerShell 5.1 decoded the UTF-8 file with the ANSI code page. Non-ASCII characters became `?`. | Read payload files with `ReadAllText` and explicit UTF-8 encoding. |
| 2 | Serialized the payload hashtable with `ConvertTo-Json` and sent it without a shape check. | The API answered 422 and echoed object note properties (`PSPath`, `PSDrive`) where the string body should be. A controlled re-test did not reproduce the object source. | Cast the body to `[string]`, assert that the serialized payload holds `"body": "`, and send UTF-8 bytes. |

## Results & Parameters

### Configuration

```powershell
# Token retrieval (no echo)
$cred = "protocol=https`nhost=github.com`n`n" | git credential fill
$token = ($cred | Where-Object { $_ -like 'password=*' }) -replace '^password=', ''
$headers = @{ Authorization = "Bearer $token"; Accept = 'application/vnd.github+json' }

# Payload construction
$body = [string][System.IO.File]::ReadAllText($bodyPath, [System.Text.Encoding]::UTF8)
$payload = @{ title = $title; head = $head; base = $base; body = $body } | ConvertTo-Json
if ($payload -notmatch '"body"\s*:\s*"') { throw 'body did not serialize as a string' }

# Send
Invoke-RestMethod -Uri $uri -Method Post -Headers $headers `
  -ContentType 'application/json; charset=utf-8' `
  -Body ([System.Text.Encoding]::UTF8.GetBytes($payload))
```

### Expected Output

- A successful write returns the created or updated resource object. For a pull
  request, that object carries its number and URL.
- A 422 whose error echoes `PSPath` or `PSDrive` indicates object serialization
  of the body, not a field-validation error.
- Non-ASCII text survives the round trip. Read the resource back to confirm.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An isolated C++ repository checkout | REST pull-request creation from Windows PowerShell 5.1 without the GitHub CLI | The first attempt failed with 422. The pattern above created the pull request and preserved non-ASCII text. Project, host, and account identifiers are withheld under the privacy rules. See [notes](../skills/powershell-rest-api-payload-and-credentials.notes.md). |

## References

- [GitHub REST API: pulls](https://docs.github.com/en/rest/pulls/pulls)
- [git-credential-fill documentation](https://git-scm.com/docs/git-credential-fill)
- [github-cli-pr-body-api-edit](../skills/github-cli-pr-body-api-edit.md): the gh-assisted path when gh is available but scope-limited
