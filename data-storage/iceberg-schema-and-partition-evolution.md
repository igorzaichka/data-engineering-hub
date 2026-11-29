# Iceberg Schema and Partition Evolution

Reviewed 2026-11-16. Scope: Iceberg 1.12.0, table format v2, Spark 3.5.8 with its matching Iceberg runtime, configured catalog `prod`, and Iceberg SQL extensions. The [engine matrix](https://iceberg.apache.org/multi-engine-support/) supports Spark 3.5; [3.5.8 is released](https://spark.apache.org/releases/spark-release-3-5-8.html). Examples are source-checked, unexecuted Spark SQL.

- **Preserve field identity**: Rename through Iceberg DDL; field IDs retain values in existing files. Renaming breaks SQL using the old name, so migrate views, jobs, and exports through the [consumer contract](../data-governance/data-contracts.md) first. Never simulate a rename by dropping and re-adding a column. [Evolution rules](https://iceberg.apache.org/docs/latest/evolution/).
- **Separate widening from conversion**: `INT` to `BIGINT` is supported; `BIGINT` to `INT` and integer to string are incompatible schema updates. For a string representation, add a separate column, explicitly backfill and reconcile values, then migrate consumers. That backfill rewrites data; the rename and widening below update metadata. [Spark DDL](https://iceberg.apache.org/docs/latest/spark-ddl/).

```sql
CREATE TABLE prod.lab.events (
  id INT, customer_name STRING, event_ts TIMESTAMP
) USING iceberg PARTITIONED BY (days(event_ts))
TBLPROPERTIES ('format-version'='2');
INSERT INTO prod.lab.events VALUES
  (1, 'Ada', TIMESTAMP '2026-10-01 12:00:00'),
  (2, 'Bo', TIMESTAMP '2026-10-02 12:00:00');
ALTER TABLE prod.lab.events RENAME COLUMN customer_name TO display_name;
ALTER TABLE prod.lab.events ALTER COLUMN id TYPE BIGINT;
-- Execute separately: expect rejection, with schema/data unchanged.
ALTER TABLE prod.lab.events ALTER COLUMN id TYPE INT;
ALTER TABLE prod.lab.events REPLACE PARTITION FIELD days(event_ts)
  WITH months(event_ts);
INSERT INTO prod.lab.events VALUES
  (3, 'Cy', TIMESTAMP '2026-10-03 12:00:00');
SELECT spec_id, count(*) AS files
FROM prod.lab.events.files WHERE content = 0 GROUP BY spec_id;
SELECT count(*) AS rows, sum(id) AS id_sum FROM prod.lab.events;
SELECT id, display_name FROM prod.lab.events
WHERE event_ts >= TIMESTAMP '2026-10-02 00:00:00' ORDER BY id;
```

- **Keep both layouts readable**: Expect data files under the original daily spec and the new monthly spec; do not depend on particular spec IDs or file counts. Existing files stay daily until deliberately rewritten. Filtering `event_ts` spans both specifications; directory-name filtering is unsafe. Changing partitioning also changes dynamic partition overwrite scope. [Partition evolution](https://iceberg.apache.org/docs/latest/evolution/).
- **Check every reader**: Before inserting row 3, expect `(rows, id_sum) = (2, 3)` after each accepted DDL and after the rejected narrowing; afterward expect `(3, 6)` and filtered rows `(2, Bo), (3, Cy)`. Run these checks in each deployed reader, refresh cached schemas, and confirm the old name fails. Compare file paths before/after DDL to confirm no rewrite; reserve a separate maintenance window for historical layout conversion. [Metadata queries](https://iceberg.apache.org/docs/latest/spark-queries/).
