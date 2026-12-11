# Notes: helper-script-python-floor

Supporting evidence for `helper-script-python-floor.md`. Not part of normal retrieval.
No secrets, credentials, user names, host names, product names, project names, internal paths,
repository names, or infrastructure details are recorded.

## Evidence

The installed dependency-resolution helper was invoked with the default `python3` command:

```bash
python3 <installed-helper-directory>/resolve_knowledge_checkout.py \
  --mode read-only --knowledge-root <knowledge-root> --json
```

Observed result:

```text
resolve_knowledge_checkout.py: error: This helper requires Python 3.12.3 or newer. This interpreter is 3.9.2.
```

Exit status 2. The helper produced no JSON.

The default interpreter was checked:

```text
Python 3.9.2
```

Newer interpreters were located with `command -v python3.12 python3.13 python3.14`. The helper was
invoked again with a newer interpreter found in that list:

```bash
<newer-python> <installed-helper-directory>/resolve_knowledge_checkout.py \
  --mode read-only --knowledge-root <knowledge-root> --json
```

Result: the helper returned JSON with a repository, revision, checkout path, trust basis, and
freshness limit. The same interpreter was used for later read-only and write-mode helper calls.
Those calls succeeded.

## Scope

The observed failure is an interpreter floor enforced by an installed helper. It is not a missing
Python package, not a network failure, and not a repository trust failure. Do not apply this rule to
those other failure modes without matching evidence.

The 3.12.3 value is the floor reported by the observed helper. A different helper can report a
different floor. Read the message each time.

## Privacy screen

Screened against the prohibited-material list. The evidence uses placeholders for the helper
directory, knowledge root, and interpreter path. No credential, secret, personal identifier,
internal path, host name, internal URL, repository name, issue number, environment name, or
infrastructure detail is included.
