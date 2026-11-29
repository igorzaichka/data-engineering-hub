# Snowflake Query Profile Diagnosis

Reviewed: 2026-11-16. Scope: Snowflake rolling SQL and Snowsight Query Profile for standard warehouses; record `SELECT CURRENT_VERSION();`, warehouse size, query IDs and account settings with each benchmark. SQL is source-checked, unexecuted; all numbers below are synthetic, not observed results.

## Separate Three Causes

- **Locate the expensive operator**: Open the query ID in [Query Profile](https://docs.snowflake.com/en/user-guide/ui-snowsight-activity). Inspect TableScan partitions, filter output, Join input/output and Aggregate spill separately; a small final result does not imply little intermediate work.
- **Use a concrete contract**: Assume `orders` contains one row per order, timestamps are UTC `TIMESTAMP_NTZ`, and `customer_versions` contains two historical rows per customer, exactly one current. The intended report counts each order once against its current customer country.

```sql
ALTER SESSION SET USE_CACHED_RESULT = FALSE;
SELECT c.country, SUM(o.amount) AS revenue
FROM orders o
JOIN customer_versions c ON o.customer_id = c.customer_id
WHERE o.ordered_at >= '2026-11-15'::TIMESTAMP_NTZ
  AND o.ordered_at < '2026-11-16'::TIMESTAMP_NTZ
GROUP BY c.country;
-- Scan: selective date interval; inspect partitions, not final row count.
-- Join: missing c.is_current = TRUE duplicates each qualifying order.
-- Aggregate: inspect local/remote spill after repairing join semantics.
```

The illustrative profile below reads 1,000,000 order rows at baseline, emits 100,000 after filtering, joins to 200,000, then returns five countries. Partitions refer only to the orders TableScan; spill bytes are query totals. Each row changes only its stated factor against its named baseline.

| Experiment | Baseline | Partitions scanned/total | Filter rows → join rows | Local/remote spill bytes | Elapsed seconds |
| --- | --- | --- | --- | --- | --- |
| Original query | — | 1,000/1,000 | 100,000 → 200,000 | 268,435,456/67,108,864 | 60 |
| Date-ordered scratch copy | Original | 100/1,000 | 100,000 → 200,000 | 268,435,456/67,108,864 | 42 |
| Add current-row predicate | Original | 1,000/1,000 | 100,000 → 100,000 | 134,217,728/33,554,432 | 35 |
| Increase warehouse one size | Predicate fixed | 1,000/1,000 | 100,000 → 100,000 | 0/0 | 22 |

## Run Controlled Experiments

- **Test pruning with layout**: Populate a scratch copy ordered by `ordered_at`; preserve records and query text, then compare scan partitions and bytes. [Micro-partition metadata](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions) enables pruning; a selective predicate alone does not establish effective pruning.
- **Test fanout with semantics**: Add `AND c.is_current = TRUE` to the join, first proving current-row uniqueness. Compare join output and independently reconciled revenue; runtime improvements cannot excuse incorrect totals.
- **Test spill with compute**: On the corrected query, change warehouse size only. Repeat comparable cache/concurrency conditions, record median elapsed time, spill and credits, and retain the larger size only if its benefit justifies cost.

Capture [QUERY_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/query_history) fields `PARTITIONS_SCANNED`, `PARTITIONS_TOTAL` (across all tables), `BYTES_SPILLED_TO_LOCAL_STORAGE`, `BYTES_SPILLED_TO_REMOTE_STORAGE` and `TOTAL_ELAPSED_TIME` (milliseconds), plus operator row counts from the profile. Keep compilation/queue time separate from operator execution.
