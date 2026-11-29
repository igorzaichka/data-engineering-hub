# Restore Drills with Recovery Evidence

Reviewed: 2026-11-16. Scope: rolling Snowflake SQL, permanent standard tables with effective Time Travel retention of at least one day. Capture `SELECT CURRENT_VERSION();`, edition and retention settings. Provider SQL is source-checked, unexecuted; worksheet values are illustrative, not measured recovery results.

## Restore in Isolation

- **Prepare an isolated fixture**: Use a disposable drill database, an existing warehouse and a role allowed to create schemas/tables there. Verify namespace and future grants before running. This fixture creates new objects only; use a unique schema name per drill. Never redirect consumers during rehearsal.

```sql
USE DATABASE DRILL_DB; -- Existing disposable database; never production.
CREATE SCHEMA restore_20261116_01;
USE SCHEMA restore_20261116_01;
CREATE TABLE customers (customer_id INTEGER);
INSERT INTO customers VALUES (1), (2);
CREATE TABLE orders (order_id INTEGER, customer_id INTEGER, amount NUMBER(10,2))
  DATA_RETENTION_TIME_IN_DAYS = 1;
INSERT INTO orders VALUES (101, 1, 10), (102, 2, 20);
SET drill_started = CURRENT_TIMESTAMP();
UPDATE orders SET amount = 0; -- Deliberate damage, isolated fixture only.
SET damage_query_id = LAST_QUERY_ID();
CREATE TABLE orders_restored CLONE orders
  BEFORE (STATEMENT => $damage_query_id);
SELECT COUNT(*) AS row_count, COUNT(DISTINCT order_id) AS unique_orders,
  SUM(amount) AS downstream_total FROM orders_restored;
-- Expected: 2, 2, 30.00.
SELECT COUNT(*) AS orphan_orders
FROM orders_restored o LEFT JOIN customers c USING (customer_id)
WHERE c.customer_id IS NULL; -- Expected: 0.
SHOW GRANTS ON TABLE orders_restored;
-- Under the designated test consumer role, verify SELECT succeeds;
-- under an excluded test role, verify access fails. Record both query IDs.
-- Mark completion only after those permission tests and downstream checks.
SELECT $drill_started AS started_at, CURRENT_TIMESTAMP() AS verified_at,
  DATEDIFF('millisecond', $drill_started, CURRENT_TIMESTAMP()) AS elapsed_ms;
```

- **Verify the consumer path**: Run the actual downstream aggregation against the restored table in isolation and compare its total with 30.00. For real multi-table incidents, restore every dependency to one consistent point; unchanged `customers` is an explicit fixture assumption. Reconcile keys, joins and business totals before considering cutover.
- **Verify access deliberately**: [Cloning](https://docs.snowflake.com/en/sql-reference/sql/create-clone) without `COPY GRANTS` does not inherit explicit table grants, but schema future grants can still apply. Compare the restored access matrix with the intended policy, including negative tests; inspect policies and dependencies separately.

## Record Observations and Limits

| Worksheet field | Illustrative entry; replace with drill evidence |
| --- | --- |
| Recovery point | Immediately before recorded damaging statement ID |
| Business RPO / measured loss | Target ≤5 minutes; fixture loses 0 acknowledged orders, $0 |
| Recovery interval | Start before damage simulation; end after all checks, e.g. 180,000 ms |
| Business RTO / outcome | Target ≤10 minutes; illustrative 3 minutes, not an observation |
| Evidence | Version, retention, timestamps, statement IDs, counts, orphan checks, total, access results, owner |

- **Measure loss against acknowledgments**: In a real drill compare restored IDs with the durable accepted-input/publication ledger after the recovery point; count missing records and their business value. Snapshot age alone does not establish observed loss.
- **Rehearse expired history**: Record the failed historical query/clone and escalate to the recovery owner. [Time Travel](https://docs.snowflake.com/en/user-guide/data-time-travel) cannot access expired versions; increasing retention afterward does not resurrect them. Do not shorten production retention to simulate failure.
- **Test independent recovery**: A retained clone shares the account failure domain. Validate separately retained exports/backups, manifests, keys, permissions and reload time; their snapshot age bounds recovery and subsequent changes need replay. Fail-safe is provider-managed recovery, not a self-service substitute or a promised recovery deadline. See the [recovery runbook](pipeline-recovery-best-practices.md).
