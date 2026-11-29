# Snowflake Pipeline Cost Attribution

Reviewed: 2026-11-16. Scope: rolling Snowflake SQL, current Account Usage views and standard warehouses. Capture `SELECT CURRENT_VERSION();` with results. SQL is source-checked, unexecuted; replace warehouse/run identifiers and use a closed UTC day older than eight hours.

## Reconcile Separate Ledgers

- **Tag every attempt**: Set `QUERY_TAG` before pipeline statements, including retries and backfills. Keep a stable run ID and distinct attempt; reset pooled sessions afterward. The prefix below selects both attempts without charging another run.
- **Align boundaries**: Use the same warehouse ID and whole-hour half-open window for both views. Query attribution is a query-start cohort, whereas metering is hourly consumption; first check Query History for queries crossing either boundary. Quiescent boundaries make this example comparable; otherwise report the boundary residual rather than treating it as idle.

```sql
ALTER SESSION SET TIMEZONE = 'UTC';
ALTER SESSION SET QUERY_TAG =
  'pipeline=orders;run_id=2026-11-15;attempt=1';
SET window_start = '2026-11-15 00:00:00 +00:00'::TIMESTAMP_TZ;
SET window_end = '2026-11-16 00:00:00 +00:00'::TIMESTAMP_TZ;
SET target_wh_id = 123; -- Replace with the standard warehouse's ID.
SET run_prefix = 'pipeline=orders;run_id=2026-11-15;';

-- Must return no rows for this quiescent-boundary comparison.
SELECT query_id, start_time, end_time
FROM snowflake.account_usage.query_history
WHERE warehouse_id = $target_wh_id
  AND ((start_time < $window_start AND end_time > $window_start)
    OR (start_time < $window_end AND end_time > $window_end));

WITH q AS (
  SELECT SUM(credits_attributed_compute) AS all_query_credits,
    SUM(IFF(STARTSWITH(COALESCE(query_tag, ''), $run_prefix),
      credits_attributed_compute, 0)) AS run_credits,
    SUM(IFF(STARTSWITH(COALESCE(query_tag, ''), $run_prefix),
      COALESCE(credits_used_query_acceleration, 0), 0)) AS run_qas
  FROM snowflake.account_usage.query_attribution_history
  WHERE warehouse_id = $target_wh_id
    AND start_time >= $window_start AND start_time < $window_end
), w AS (
  SELECT SUM(credits_used_compute) AS warehouse_compute,
    SUM(credits_attributed_compute_queries) AS hourly_query_compute
  FROM snowflake.account_usage.warehouse_metering_history
  WHERE warehouse_id = $target_wh_id
    AND start_time >= $window_start AND start_time < $window_end
)
SELECT q.*, w.*,
  warehouse_compute - hourly_query_compute AS warehouse_idle,
  hourly_query_compute - all_query_credits AS cohort_residual
FROM q CROSS JOIN w;
ALTER SESSION UNSET QUERY_TAG;
```

Expected shape: one row; e.g., synthetic run=3, all-query=8, warehouse=10, hourly-query=8 gives idle=2 and residual=0. Missing rows yield NULL aggregates, not evidence of zero spend. The adapted CTE passed synthetic-table checks in SQLite 3.45.1, including negative residuals and missing usage; this does not validate Snowflake views or execution.

- **Respect coverage and latency**: [Query attribution](https://docs.snowflake.com/en/sql-reference/account-usage/query_attribution_history) requires `SNOWFLAKE.USAGE_VIEWER` or `GOVERNANCE_VIEWER`, can lag eight hours, omits very short queries (approximately ≤100 ms), idle and Adaptive Warehouse jobs. Adaptive jobs require `QUERY_METERING_HISTORY`; do not substitute its column names here. Ask the administrator for the relevant Account Usage database-role access.
- **Keep idle separate**: [Warehouse metering](https://docs.snowflake.com/en/sql-reference/account-usage/warehouse_metering_history) compute can lag three hours, cloud services six. Its hourly attribution column measures query compute without idle. Investigate nonzero residuals, missing tags and incomplete coverage before allocating overhead; record any allocation policy explicitly.
- **Avoid double counting**: Run compute is part of warehouse compute, never an additional charge. Add run QAS once in a separate service ledger; it is outside warehouse compute. Storage, transfer, other serverless and AI charges require their own ledgers. Reconcile billed cloud-services adjustments using daily metering; raw warehouse cloud-services usage is not final billed credits. See [cost attribution](https://docs.snowflake.com/en/user-guide/cost-attributing).
