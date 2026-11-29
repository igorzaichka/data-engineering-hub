# Snowflake Stream Consumption and Staleness

Reviewed 2026-11-16 against Snowflake's rolling SQL documentation for standard table streams. Examples are source-checked, unexecuted; record `SELECT CURRENT_VERSION();` in the execution log before validation. This extends [Snowflake basics](./snowflake.md); use an isolated scratch schema and warehouse, with no concurrent source writes or consumers during the fixture. The final statements clean up its objects.

- **Monitor reads and consumption separately**: A [stream stores an offset](https://docs.snowflake.com/en/user-guide/streams-intro#offset-storage), not an independent copy of source changes. `SELECT` inspects changes without advancing it. Consuming DML advances the offset only when its transaction commits; a health-check query cannot keep a populated stream current.

```sql
CREATE TABLE source_orders (id NUMBER);
CREATE STREAM order_changes ON TABLE source_orders;
CREATE TEMPORARY TABLE consumed_orders (id NUMBER);
INSERT INTO source_orders VALUES (42);
SELECT * FROM order_changes; -- One INSERT record; offset unchanged.
BEGIN;
INSERT INTO consumed_orders SELECT id FROM order_changes;
ROLLBACK; -- Target insert and stream offset both roll back.
BEGIN;
INSERT INTO consumed_orders SELECT id FROM order_changes;
COMMIT; -- Retry stores 42 once and advances the offset.
SELECT * FROM order_changes; -- Empty under the fixture assumptions.
SHOW STREAMS LIKE 'ORDER_CHANGES'; -- Inspect stale and stale_after.
SELECT SYSTEM$STREAM_HAS_DATA('ORDER_CHANGES');
DROP STREAM order_changes;
DROP TABLE source_orders;
DROP TABLE consumed_orders;
```

- **Retry the transaction after failure**: Explicitly roll back failed multi-statement work before retrying. Under [stream repeatable-read rules](https://docs.snowflake.com/en/user-guide/streams-intro#repeatable-read-isolation), a successful consuming transaction advances to its start boundary; changes committed afterward remain for later consumption. With concurrent source activity, a retry can include additional changes.
- **Alert before `STALE_AFTER`**: Track [stream status](https://docs.snowflake.com/en/user-guide/streams-manage#avoiding-stream-staleness), failed consumption, and time remaining with enough margin for recovery. The timestamp predicts staleness; do not treat a past timestamp as usable history. Calling [`SYSTEM$STREAM_HAS_DATA`](https://docs.snowflake.com/en/sql-reference/functions/system_stream_has_data) prevents staleness only when the stream is empty and returns `FALSE`. `TRUE` can be a false positive: run the normal consuming path; do not discard real changes to clear the flag.

## Recover After History Expires

**Reconcile final state at a stable boundary**: Once required history expires, intermediate events are unrecoverable from the stream. Assume source final state is sufficient; otherwise recover an upstream durable change log.

1. Pause writers and drain in-flight transactions; stop the stale-stream consumer.
2. [Create a replacement stream](https://docs.snowflake.com/en/sql-reference/sql/create-stream) on the unchanged source before taking its snapshot; keep writers paused so both share a stable boundary.
3. Snapshot and reconcile the target, applying current values and deleting target-only keys. Example: stale target `{42: created, 43: paid}`, current source `{42: paid, 44: created}` becomes target `{42: paid, 44: created}`; remove 43.
4. Validate keys, counts, and business totals against that snapshot, then publish the reconciled target and configure consumption from the replacement stream.
5. Resume writers and consume buffered/new changes with committed DML. The replacement stream captures changes after the stable boundary; verify a new order 45 appears once in the target after consumption.
