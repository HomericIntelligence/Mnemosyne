# Receipt Wait Exceeds Decision Cadence — Notes

Supporting evidence for the main entry. These notes are not part of normal
retrieval.

## Source case (generalized)

One asynchronous admission service issues one exclusive identity per owner. A
client publishes a registration request and blocks for a receipt. The service
decides requests on a periodic pass. The client wait constant was 120 s.

The client expired on every attempt, and the service decided later each time.
The measurements below are from one production session. Names, hosts, and paths
are removed.

## Measured latencies

| Request | Latency | Result |
| ------- | ------- | ------ |
| first publish | 121.1 s | succeeded |
| retry 1 | 137.3 s | succeeded, same admission |
| retry 2 | 177.9 s | succeeded |
| retry 3 | 186.3 s | succeeded, same admission |
| another client's status | 187 s | succeeded |
| status after retry 3 | 296.3 s | succeeded |
| publish near a boundary | 326 s | succeeded |

The wait was 120 s in all cases. Seven of seven publishes decided after the
client had exited.

## Cadence from decision clusters

Decision clusters at 01:59:41, 02:10:33, 02:14:23, 02:21:47. Differences:
651.7 s, 222.4 s, 438.3 s. Each difference is a whole multiple of about 110 s
(651.7/6 = 108.6, 222.4/2 = 111.2, 438.3/4 = 109.6). A cluster appears only when
there is a request to decide, so the interval is the unit, not the gap.

A pass that raises an internal transient error decides nothing and skips a whole
cycle. That is the mechanism for the 2 to 3 interval latencies.

## Retry is not a replay

Three publishes with identical content returned the same admission id, so the
service is idempotent on content. Each retry still waited a full interval because
the decision is keyed on the new request id. The retry therefore consumed another
cycle and the client expired again.

## Orphan admission

One publish expired, and the client never ran its next step (stage the credential
and submit the control job). The admission stayed live with no daemon and held the
owner's exclusive identity, so a later request with different content was refused
with a "reused" code. The documented terminal drain released it.

## Decision record shape

The result file is named by the request id and carries `outcome`, `decided_at`,
and the admitted registration. A resume needs only the request id, which the
client writes before it blocks.

## Boundary against adjacent entries

- The coordinator-side visibility entry covers per-request containment and the
  pass summary. This entry covers the client wait budget and the resume.
- The submitter duplicate guard entry (open, not merged) covers a submitter that
  stacks duplicate queued jobs and the failure path that cancels them. This entry
  covers a publish that waits for a receipt and the decision record that resolves
  an expired wait. The orphan branch here is about a live admission, not a queued
  batch job.

## Privacy scrub

Product name, cluster and environment names, hostnames, paths, and issue numbers
are removed. The numbers are retained because they carry the rule: a wait equal
to the interval fails. No credential, key, or user identifier is included.