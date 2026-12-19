---
name: powershell-rest-api-payload-and-credentials
description: "Build a correct UTF-8 JSON request payload and read an API token from Git credential storage without printing it, in Windows PowerShell 5.1 when the GitHub CLI is unavailable. Use when: (1) a REST write returns 422 and the error echoes object properties such as PSPath or PSDrive, (2) non-ASCII characters in a request body arrive as question marks, (3) gh is absent or unauthenticated and a token must come from git credential fill, (4) a request body must be sent as explicit UTF-8 bytes, or (5) ConvertTo-Json keeps echoing the body as an object and the payload must survive byte-exact — then build the JSON in Python and send the file with -InFile."
category: tooling
date: "2026-12-18"
version: "1.1.0"
user-invocable: false
tags: [powershell, rest-api, utf-8, json-payload, git-credential, github-api, windows, http-422, http-400, invoke-restmethod, in-file]
---

# PowerShell REST API Payload and Credentials

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-17 |
| **Objective** | Send one correct JSON REST request from Windows PowerShell 5.1 when the GitHub CLI is unavailable, without leaking the token. |
| **Outcome** | Successful. Two sessions created pull requests through the REST API: the PowerShell-native path after a 422 fix, and a Python-built payload sent with `-InFile` that a byte-exact readback verified. |

## When to Use

- Windows PowerShell 5.1 must call a REST write endpoint, such as creating or updating a pull request, and the GitHub CLI (`gh`) is unavailable or unauthenticated.
- A POST, PUT, or PATCH returns 422 and the error echoes object note properties such as `PSPath`, `PSDrive`, or a `value` key where a string value should be.
- Non-ASCII characters in a request body, such as a section sign or an em dash, arrive as `?`.
- An API token must be read from Git credential storage without printing it.
- The body must survive byte-exact, and the PowerShell-native payload path already produced an object-echo error or a shape-assertion mismatch. Build the JSON in Python and send the file with `-InFile`.

## Verified Workflow

### Quick Reference — Path A: PowerShell-native payload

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

### Quick Reference — Path B: Python-built payload

```powershell
# 1) Token: use the Path A credential block (step 1) and headers.

# 2) Build the payload file in Python. argv keeps shell quoting safe:
#    (bodyPath, title, head, base, payloadPath). ensure_ascii=False keeps
#    non-ASCII characters as real characters. A file opened with encoding='utf-8'
#    is written without a BOM.
python -c "import json,sys; body=open(sys.argv[1],encoding='utf-8').read(); json.dump({'title':sys.argv[2],'head':sys.argv[3],'base':sys.argv[4],'body':body},open(sys.argv[5],'w',encoding='utf-8'),ensure_ascii=False)" $bodyPath $title $head $base $payloadPath

# 3) Send the file. -InFile transmits the file bytes as-is. There is no
#    ConvertTo-Json and no string re-encoding on this path.
Invoke-RestMethod -Uri $uri -Method Post -Headers $headers `
  -ContentType 'application/json; charset=utf-8' `
  -InFile $payloadPath
```

### Choosing a path

- Choose Path B when Python is available and the body must survive byte-exact, or when Path A already produced an object-echo error. Path B removes PowerShell JSON serialization from the request path.
- Choose Path A when only PowerShell is available. Keep the shape assertion in a script file and run it with `powershell -File`. A regex that travels through a command channel can be mangled in transit (see notes).

### Suggested Approach — Path A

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

### Suggested Approach — Path B

1. Read the token with the shared credential block. Do not print it.
2. Build the payload file with the Python command above. Pass file paths and
   text values through argv. Verify the file before you send it: it must parse
   as JSON, hold a string body, and carry no BOM.
3. Send the file with `-InFile` and
   `ContentType 'application/json; charset=utf-8'`.
4. Read the created resource back. Compare the body byte length and the count
   of each non-ASCII character against the source file before you report
   success.
5. On failure, read the status code and the response body. HTTP 400
   `Problems parsing JSON` means the transport encoding broke the JSON syntax.
   A 422 object echo means PowerShell object serialization. Fix payload
   construction, not the API call.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Read the body file with `Get-Content -Raw` and sent the text as the request body. | Windows PowerShell 5.1 decoded the UTF-8 file with the ANSI code page. Non-ASCII characters became `?`. | Read payload files with `ReadAllText` and explicit UTF-8 encoding. |
| 2 | Serialized the payload hashtable with `ConvertTo-Json` and sent it without a shape check. | The API answered 422 and echoed object note properties (`PSPath`, `PSDrive`) where the string body should be. A controlled re-test did not reproduce the object source. | Cast the body to `[string]`, assert that the serialized payload holds `"body": "`, and send UTF-8 bytes. |
| 3 | Sent the `ConvertTo-Json` output as a `-Body` string with no explicit charset. | A second session received HTTP 400 `Problems parsing JSON`. The shell encoded the string body with its default encoding, and non-ASCII bytes broke the JSON syntax. | Do not send a JSON string body from Windows PowerShell 5.1. Send file bytes with `-InFile` (Path B) or explicit UTF-8 bytes. |
| 4 | Read the body file with `Get-Content -Raw -Encoding UTF8`, serialized with `ConvertTo-Json`, and sent the result as `UTF8.GetBytes` bytes with `charset=utf-8`. | HTTP 422 echoed the body as an object with a `value` key, and non-ASCII characters corrupted despite the explicit UTF-8 read. This is the second occurrence of object serialization; the root cause remains unproven. | Stop serializing in PowerShell: build the payload in Python and send the file with `-InFile` (Path B). |

## Results & Parameters

### Configuration — Path A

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

### Configuration — Path B

```powershell
# Payload build (argv keeps quoting safe; UTF-8 without BOM)
python -c "import json,sys; body=open(sys.argv[1],encoding='utf-8').read(); json.dump({'title':sys.argv[2],'head':sys.argv[3],'base':sys.argv[4],'body':body},open(sys.argv[5],'w',encoding='utf-8'),ensure_ascii=False)" $bodyPath $title $head $base $payloadPath

# Pre-send verification of the payload file
python -c "import json,sys; d=json.load(open(sys.argv[1],encoding='utf-8')); assert isinstance(d['body'], str); print('body is a string, chars:', len(d['body']))" $payloadPath

# Send the file bytes
Invoke-RestMethod -Uri $uri -Method Post -Headers $headers `
  -ContentType 'application/json; charset=utf-8' `
  -InFile $payloadPath
```

### Expected Output

- A successful write returns the created or updated resource object. For a pull
  request, that object carries its number and URL.
- HTTP 400 `Problems parsing JSON` means the request bytes were not valid JSON.
  Check the transport encoding of the body, not the field values.
- A 422 whose error echoes the body as an object — a `value` key, `PSPath`, or
  `PSDrive` — indicates PowerShell object serialization, not a field-validation
  error.
- Non-ASCII text survives the round trip. Read the resource back to confirm.
  For a byte-exact write, compare the body byte length and the count of each
  non-ASCII character against the source file.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An isolated C++ repository checkout | REST pull-request creation from Windows PowerShell 5.1 without the GitHub CLI | The first attempt failed with 422. The pattern above created the pull request and preserved non-ASCII text. Project, host, and account identifiers are withheld under the privacy rules. See [notes](../skills/powershell-rest-api-payload-and-credentials.notes.md). |
| A second isolated checkout | The same REST pull-request task from Windows PowerShell 5.1 without the GitHub CLI | The object-echo 422 recurred despite an explicit UTF-8 read and a byte-array body. The Python-built payload with `-InFile` created the pull request, and the readback matched the source file byte for byte. Identifiers are withheld under the privacy rules. |

## References

- [GitHub REST API: pulls](https://docs.github.com/en/rest/pulls/pulls)
- [git-credential-fill documentation](https://git-scm.com/docs/git-credential-fill)
- [Invoke-RestMethod](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod): the `-InFile` parameter sends a file as the request body.
- [github-cli-pr-body-api-edit](../skills/github-cli-pr-body-api-edit.md): the gh-assisted path when gh is available but scope-limited
