# Notes: dashboard selected time range

Supporting evidence for [the skill](./dashboard-selected-time-range-bounds-every-number.md).

## Type behavior on PostgreSQL 17

A direct probe ran one statement for each form. `t0` is a quoted timestamp with no type.

| Form | Result |
| --- | --- |
| `SELECT now() UNION ALL SELECT DISTINCT t0` | Error: `UNION types timestamp with time zone and text cannot be matched` |
| `SELECT now() UNION ALL SELECT t0` | Success. The plain arm takes the timestamp type |
| `SELECT now() UNION ALL SELECT DISTINCT timestamptz t0` | Success. This is why a typed test substitution hides the error |
| `SELECT now() UNION ALL SELECT DISTINCT t0::timestamptz` | Success |
| `SELECT t0 + interval '1 millisecond'` | Error: `invalid input syntax for type interval` |
| `SELECT t0::timestamptz + interval '1 millisecond'` | Success |

With a ten-minute step and a range start of 09:34:56, a row at 09:35 goes to the 09:30 bucket,
which is before the range start.

## Temporary database server without a container runtime

```bash
work=$(mktemp -d /tmp/pg.XXXXXX)
CONDA_PKGS_DIRS="$work/pkgs" conda create -y -p "$work/pg" \
  -c conda-forge --override-channels postgresql=17
"$work/pg/bin/initdb" -D "$work/data" -A trust -U postgres
"$work/pg/bin/pg_ctl" -D "$work/data" -l "$work/pg.log" \
  -o "-k $work -p 55432 -c listen_addresses=''" -w start
```

The server listens only on a socket in `$work`. Stop it with `pg_ctl ... -m immediate stop`.
`-A trust` is safe only for a temporary server with no network listener, in a directory that
other users cannot open.

When a test suite gets its database from container fixtures, a local test plugin can supply the
same fixtures and point the connection functions at the socket. Keep that plugin outside the
repository.
