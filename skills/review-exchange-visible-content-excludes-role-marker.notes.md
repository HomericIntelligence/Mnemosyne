# Notes: review-exchange-visible-content-excludes-role-marker

Source: one issue-plan authoring session with the installed review-exchange helper.
Identifiers are generalized; no repository, issue, account, or digest values from
that session are recorded.

## Evidence sequence

1. The author drafted the visible plan text from the desired published comment
   shape. A published plan comment starts with the canonical plan-issue role
   marker line, then a blank line, then the plan body, then the author-event
   carrier.
2. The first prepare call placed that complete draft in the content field. The
   helper exited 1 with the diagnostic "Visible content cannot contain an Athena
   artifact marker." The installed helper source confirms the prepare path
   builds the visible content by prepending the canonical role marker to the
   supplied content, and the shared guard rejects content that already carries
   a role marker.
3. The author removed only the first marker line and prepared again against the
   same snapshot. The call exited 0 with status `ready` and a `create` operation
   for the plan role.
4. The freshness gate repeated: a second snapshot producer run, then a second
   prepare with identical content. The precondition digest and the operation
   digest were equal, and the prepared body was byte-identical.
5. The single create call published the prepared body. Readback verification
   returned `verified` and bound the comment identity, the prepared operation
   digest, and the body digest.
6. Observation: the forge API reports a comment body length in characters, not
   bytes. For a body that contains non-ASCII punctuation, the returned character
   length is smaller than the UTF-8 byte count of the prepared body. Compare
   digests through the helper, not raw length.

## Helper behavior anchors

- The plan and review prepare commands require nonempty visible content without
  an Athena artifact marker.
- The render command rejects visible content that contains a review-exchange
  marker.
- The visible-content digest binds the complete visible span, including the
  prepended role marker line and its blank separator.
