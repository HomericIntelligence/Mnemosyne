# guard-marker-callsite-review — supporting notes

## Source evidence (2026-12-30)

A read-only pull-request review examined a one-line fix for a guarded command
façade. The façade rejects a raw GraphQL command shape unless the caller passes
a private boolean marker keyword. A dynamic mutation builder sent its argv
through the guarded runner without the marker, so the host step stopped with a
guard error.

The pull request added the marker keyword and a regression test. The test
injected a fake runner and asserted the marker keyword and the built argv.

### Checks executed during the review

1. Source inspection at the exact pull-request head found the guard removes the
   marker with a keyword pop before it calls the raw executor.
2. The default runner comes from the guarded façade through the class method
   resolution order.
3. Three raw builders of the guarded command shape existed in the layer. The
   fixed builder and one other passed the marker. The third builder feeds a
   typed dispatcher that marks the call.
4. The focused regression passed at the reviewed head.
5. The same test failed after marker removal in a scratch copy made from the
   exact head with `git archive`.
6. A probe used the real guarded façade with only the raw executor patched. The
   call returned without the guard error, the executor keyword arguments had no
   marker key, and the executor argv had no marker token.

### Decision value added

A test with an injected fake runner proves only the call-site arguments. It
cannot show that the real guard accepts the call or removes the marker. The
review must run the real guard with the raw executor patched and must remove
the fix in a scratch copy to prove that the regression detects the defect.

### Privacy record

This note omits repository names, issue identifiers, file paths, internal
function names, raw error text, and command output. It keeps only the general
pattern and the observed verification results.
