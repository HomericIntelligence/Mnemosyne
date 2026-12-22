# Notes: controller-allocation-is-not-serving-capacity

Privacy-safe supporting detail for the main rule. No internal identifiers, paths,
hostnames, or account names.

## Observed validation pattern

A scheduler controller job held an exclusive multi-GPU node and reported a
clean exit after a short run. Scheduler accounting had wrapper and external
step entries only. It had no payload step, so the allocation produced no
serving work.

A longer controller job on another node launched several engine steps. Some
engine steps failed with out-of-memory exits. One engine step ran but had no
router registration or current per-instance serving metric. Another endpoint
on the same controller job had a router entry, a current metric scrape, and
real request and token activity. Running step state alone did not separate
those cases.

## Mixed replica classes

The aggregate pool status counted replicas from one holder class only. A
separate external donor endpoint was routed and showed current request and
token counters. It added serving capacity outside the aggregate status count.
The same audit must also check the reverse case: a positive status count can
keep a failed or stale registration, so each endpoint needs its own route and
activity check.

## Endpoint identity and time

An earlier process at a worker address left request failures in the gateway
log before it exited. A replacement process later used the same address. The
old log lines were not evidence about the replacement. The replacement stayed
unconfirmed until a current route and per-instance metric were present. Capture
the current endpoint list and metrics together, record the observation time,
and repeat the check before a final capacity claim.

## Evidence limits

- No readable controller log does not block the scheduler step or serving
  metric check.
- A routed endpoint with no activity in the window is routed but unproven for
  traffic.
- A health route or shared pool completion is not proof that one named donor
  endpoint served the request.
