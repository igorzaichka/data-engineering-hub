# Extraction Completeness Beyond Fresh Timestamps

Reviewed: 2026-11-16. SQL fixture executed locally with SQLite 3.45.1: UTC daily intervals `[day 00:00, next day 00:00)`. The ledger design is a recommendation; dbt is not required to run it.

- **Plan before extracting**: Freeze the required intervals and source shards independently of worker receipts. An expectation row that was never created must block publication just like a missing completion; counting only existing ledger rows hides both failures.
- **Record durable completion**: Write a receipt only after exhausting the source interval and committing its output. Include the extraction boundary, row count, run identifier and completion time in production. A successful empty read writes a zero-row receipt; an absent receipt never means zero rows.
- **Separate clocks**: Event time describes the business event; ingestion time records arrival; the completed extraction boundary certifies which source interval was fully read. A row ingested at `2026-11-16T00:05Z` can advance `MAX(ingested_at)` while shard B for November 14 remains missing. A recent maximum cannot prove coverage.
- **Keep freshness and completeness gates**: [dbt freshness](https://docs.getdbt.com/reference/resource-configs/freshness) evaluates timestamp age using configured queries or adapter metadata. Passing that age threshold does not establish that every required shard arrived. Use this coverage assertion alongside [quality checks](data-quality-best-practices.md).

## Publication assertion

Run the whole fixture in one connection. The independent plan requires A and B for both days. Primary keys reject duplicate receipts, foreign keys reject unplanned receipts, and the left joins expose missing expectation rows. Production retries should verify the existing receipt matches the committed output before accepting an identical replay.

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE intervals (day TEXT PRIMARY KEY);
CREATE TABLE shards (shard TEXT PRIMARY KEY);
INSERT INTO intervals VALUES ('2026-11-14'), ('2026-11-15');
INSERT INTO shards VALUES ('A'), ('B');
CREATE TABLE expected (
    day TEXT NOT NULL, shard TEXT NOT NULL,
    PRIMARY KEY (day, shard),
    FOREIGN KEY (day) REFERENCES intervals(day),
    FOREIGN KEY (shard) REFERENCES shards(shard)
);
CREATE TABLE receipts (
    day TEXT NOT NULL, shard TEXT NOT NULL,
    rows_read INTEGER NOT NULL CHECK (rows_read >= 0),
    PRIMARY KEY (day, shard),
    FOREIGN KEY (day, shard) REFERENCES expected(day, shard)
);
INSERT INTO expected VALUES
    ('2026-11-14', 'A'), ('2026-11-14', 'B'), ('2026-11-15', 'A');
INSERT INTO receipts VALUES
    ('2026-11-14', 'A', 20), ('2026-11-15', 'A', 0);
CREATE VIEW publication_blockers AS
SELECT i.day, s.shard,
       CASE WHEN e.day IS NULL THEN 'missing_expectation'
            ELSE 'missing_receipt' END AS reason
FROM intervals AS i CROSS JOIN shards AS s
LEFT JOIN expected AS e ON e.day = i.day AND e.shard = s.shard
LEFT JOIN receipts AS r ON r.day = e.day AND r.shard = e.shard
WHERE e.day IS NULL OR r.day IS NULL;
SELECT * FROM publication_blockers ORDER BY day, shard;
-- 2026-11-14|B|missing_receipt
-- 2026-11-15|B|missing_expectation
INSERT INTO expected VALUES ('2026-11-15', 'B');
INSERT INTO receipts VALUES
    ('2026-11-14', 'B', 0), ('2026-11-15', 'B', 0);
SELECT * FROM publication_blockers; -- No rows: both intervals eligible.
```

**Publish atomically**: Require zero blockers for the target interval, then expose that interval's committed output. Evaluate the assertion and publication against a consistent ledger snapshot so concurrent repairs cannot invalidate the decision. See [recovery practices](../data-operations/pipeline-recovery-best-practices.md) for repairing blocked intervals.
