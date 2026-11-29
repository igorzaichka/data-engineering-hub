# Concurrent Table Writes

Reviewed 2026-11-16. Scope: Iceberg 1.12.0, format v2, Spark 3.5.8 with matching runtime, catalog `prod`, and Iceberg SQL extensions; [supported engine family](https://iceberg.apache.org/multi-engine-support/), [released Spark patch](https://spark.apache.org/releases/spark-release-3-5-8.html). These are source-checked timelines, not observed engine runs.

- **Make the conflict concrete**: Use identity partitioning on integer `account_group`: snapshot S has `(id, balance) = (1,100), (2,200)` in file F, group 1; file H holds `(3,300)`, group 2. Set `write.merge.mode=copy-on-write` and `write.merge.isolation-level=serializable` explicitly. Compactor C selects only group 1. Choose one M statement below for each independent timeline. [Write settings](https://iceberg.apache.org/docs/latest/configuration/).

```sql
MERGE INTO prod.lab.accounts t
USING (SELECT 1 AS id, 110 AS balance) s
ON t.account_group = 1 AND t.id = s.id
WHEN MATCHED THEN UPDATE SET balance = s.balance;
-- Alternative M for the disjoint timeline; do not run both statements.
MERGE INTO prod.lab.accounts t
USING (SELECT 3 AS id, 310 AS balance) s
ON t.account_group = 2 AND t.id = s.id
WHEN MATCHED THEN UPDATE SET balance = s.balance;
-- C runs in a separate Spark session:
CALL prod.system.rewrite_data_files(
  table => 'lab.accounts', where => 'account_group = 1',
  options => map('rewrite-all', 'true'));
```

| Step | Overlap: conflict and recovery | Disjoint work: successful retry |
| --- | --- | --- |
| 1 | C and M plan from S, both reading F. | C plans F; M explicitly targets id 3 in separate file H. |
| 2 | M commits F → F1 with balance 110. | M commits H → H1; F remains present. |
| 3 | C cannot validate removal of F; stale replacement must fail. | C loses the catalog update race, refreshes metadata, validates F remains, then commits F → G. |
| 4 | C refreshes, replans F1, and commits a fresh rewrite. | Both changes survive; no business operation replay is needed. |

- **Verify selection before retrying**: Inspect `files` paths and partition values at S: C must select only F in group 1; M's disjoint physical plan must prune group 1 and touch only H. Afterward compare each commit's removed/added paths through `all_entries`, filtered by its snapshot ID; require C never removed H and disjoint M never removed F. Filters select files that might match, so verify the actual sets. [Rewrite selection](https://iceberg.apache.org/docs/latest/spark-procedures/).
- **Validate assumptions before retrying**: Iceberg commits metadata atomically and may retry when another commit wins. Reuse is safe while assumptions hold; replacing an already removed file requires fresh planning. Different IDs alone cannot establish disjoint read/write sets. [Concurrency and retry validation](https://iceberg.apache.org/docs/latest/reliability/).
- **Separate commit retry from business replay**: Replanning a pure compaction changes layout only. Replaying `balance = balance + 10` after an uncertain successful commit can charge twice. Resolve uncertain outcomes from snapshot/job evidence; use a stable operation ID and deduplicated source or a [deterministic assignment](../data-processing/deterministic-merge.md) before restarting business work. [MERGE semantics](https://iceberg.apache.org/docs/latest/spark-writes/).
- **Check the recovered state**: Query `id, count(*), min(balance), max(balance)` grouped by ID. Overlap expects `(1,1,110,110), (2,1,200,200), (3,1,300,300)`, total 610; disjoint expects balances 100, 200, 310, exactly once each, also total 610. Totals alone cannot detect wrong-key updates; reconcile each key and inspect snapshots for both commits. [Snapshot inspection](https://iceberg.apache.org/docs/latest/spark-queries/).
