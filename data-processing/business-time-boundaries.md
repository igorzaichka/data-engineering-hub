# Business Time Boundaries

Reviewed 2026-11-16. Target: PostgreSQL 18, using IANA timezone `America/New_York`. SQL is source-checked; PostgreSQL was unavailable. Independently checked UTC bounds, 23/25-hour durations, half-open inclusion and distinct repeated-hour instants using Python 3.12.3 `zoneinfo` with tzdata 2026.6; this does not execute PostgreSQL. The business day starts at local midnight; other cutoffs require a separate contract.

- **Convert boundaries independently**: Construct local midnight and the next local midnight, then convert each to an instant with [`AT TIME ZONE`](https://www.postgresql.org/docs/18/functions-datetime.html#FUNCTIONS-DATETIME-ZONECONVERT). Filter `[start,end)` to include midnight once. A fixed 24-hour UTC window mishandles daylight-saving transitions.
- **Keep evidence**: PostgreSQL [`timestamptz`](https://www.postgresql.org/docs/18/datatype-datetime.html#DATATYPE-TIMEZONES) stores an instant and displays it in the session timezone; it does not preserve the source's zone name. Retain the raw timestamp, source IANA zone and supplied UTC offset in separate columns for audit and correction. An offset identifies an instant; a zone supplies historical and future civil-time rules.

## Transition Fixtures

This query sets display to UTC; business logic still explicitly names New York. With PostgreSQL 18 timezone rules, expect March 8 bounds `05:00Z` to March 9 `04:00Z` (23 hours), and November 1 bounds `04:00Z` to November 2 `05:00Z` (25 hours).

```sql
SET TIME ZONE 'UTC';
WITH days(day) AS (VALUES (DATE '2026-03-08'),(DATE '2026-11-01')),
bounds AS (
  SELECT day,
    day::timestamp AT TIME ZONE 'America/New_York' AS lo,
    (day+1)::timestamp AT TIME ZONE 'America/New_York' AS hi
  FROM days
)
SELECT day,lo,hi,EXTRACT(epoch FROM hi-lo)/3600 AS hours
FROM bounds ORDER BY day;

WITH cases(day, label, instant) AS (
  VALUES
    (DATE '2026-03-08','before',TIMESTAMPTZ '2026-03-08 04:59:59+00'),
    (DATE '2026-03-08','start',TIMESTAMPTZ '2026-03-08 05:00:00+00'),
    (DATE '2026-03-08','last',TIMESTAMPTZ '2026-03-09 03:59:59+00'),
    (DATE '2026-03-08','next',TIMESTAMPTZ '2026-03-09 04:00:00+00'),
    (DATE '2026-11-01','start',TIMESTAMPTZ '2026-11-01 04:00:00+00'),
    (DATE '2026-11-01','first_0130',TIMESTAMPTZ '2026-11-01 01:30:00-04'),
    (DATE '2026-11-01','second_0130',TIMESTAMPTZ '2026-11-01 01:30:00-05'),
    (DATE '2026-11-01','last',TIMESTAMPTZ '2026-11-02 04:59:59+00'),
    (DATE '2026-11-01','next',TIMESTAMPTZ '2026-11-02 05:00:00+00')
)
SELECT day,label,
  instant >= (day::timestamp AT TIME ZONE 'America/New_York')
  AND instant < ((day+1)::timestamp AT TIME ZONE 'America/New_York') AS included
FROM cases ORDER BY day,instant;
```

Expected inclusions: spring `before=false,start=true,last=true,next=false`; fall `start=true,first_0130=true,second_0130=true,last=true,next=false`. Both fall 01:30 occurrences belong to the day, but represent distinct instants, `05:30Z` and `06:30Z`.

## Naive Input Policy

Require offsets or an unambiguous source contract. Quarantine ambiguous/nonexistent naive timestamps for source resolution; PostgreSQL [resolves these inputs automatically](https://www.postgresql.org/docs/18/datetime-invalid-input.html), which may conceal a source error.

```sql
SELECT TIMESTAMP '2026-11-01 01:30' AT TIME ZONE 'America/New_York' AS ambiguous,
       TIMESTAMP '2026-03-08 02:30' AT TIME ZONE 'America/New_York' AS nonexistent;
```

Expected UTC values: ambiguous `2026-11-01 06:30Z`; nonexistent `2026-03-08 07:30Z` (rendering as 03:30 local). Both would pass their day's inclusion filter despite inadequate source evidence. Do not cast naive inputs using the session timezone by accident. Record the database/tzdata version in reproducible validation because civil-time rules can change. See [processing basics](data-processing.md) for retaining source context.
