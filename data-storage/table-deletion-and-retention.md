# Table Deletion and Retention

Reviewed 2026-11-16. Scope: Iceberg 1.12.0, format v2, Spark 3.5.8, matching runtime, catalog `prod`, Iceberg SQL extensions, and copy-on-write deletes. [Engine compatibility](https://iceberg.apache.org/multi-engine-support/); [released Spark patch](https://spark.apache.org/releases/spark-release-3-5-8.html). SQL is source-checked and unexecuted; use an isolated fixture with customers 41 and 42, one row each.

- **Distinguish three states**: `DELETE` removes customer 42 from current queries. Copy-on-write replaces affected data files; older snapshots still reference the original files. Merge-on-read v2 instead can retain data with positional/equality delete files. Neither mechanism immediately erases historical bytes. [Delete behavior](https://iceberg.apache.org/docs/latest/spark-writes/).

```sql
SELECT snapshot_id, committed_at FROM prod.lab.customers.snapshots;
-- Record the pre-delete snapshot ID as S in the run record.
DELETE FROM prod.lab.customers WHERE customer_id = 42;
SELECT count(*) FROM prod.lab.customers WHERE customer_id = 42;
-- Replace <S> with the recorded numeric ID before execution.
SELECT count(*) FROM prod.lab.customers VERSION AS OF <S>
WHERE customer_id = 42;
```

- **Choose retention from actual dependencies**: Example limits: readers 6 hours, writers 2 hours, recovery 7 days; add a 1-day operational margin to the maximum, yielding 8 days. Track reader snapshot ages and writer start times; pause expiration if they exceed those assumptions. A deletion committed November 16 cannot lose its preceding snapshot under this policy until that snapshot is over 8 days old. Preserve longer-lived branch/tag references intentionally. [Snapshot retention](https://iceberg.apache.org/docs/latest/maintenance/).

```sql
-- Illustrative run on November 25; verify dependencies before executing.
CALL prod.system.expire_snapshots(
  table => 'lab.customers',
  older_than => TIMESTAMP '2026-11-17 00:00:00', retain_last => 1);
CALL prod.system.remove_orphan_files(
  table => 'lab.customers',
  older_than => TIMESTAMP '2026-11-17 00:00:00', dry_run => true);
```

- **Verify cleanup separately**: Expect current count 0 and pre-expiration historical count 1. After S expires, expect it absent from `snapshots` and its time-travel query rejected. Expiration deletes files unreferenced by retained snapshots; inspect returned deletion counts and storage inventory for the recorded old paths. Referenced files must remain. Orphan dry-run only lists candidates; authorize actual removal after checking all in-progress writes and path matching. [Procedure safety and outputs](https://iceberg.apache.org/docs/latest/spark-procedures/).
- **Follow every copy**: Check object versions, backups, exports, and replicas through [copy-aware retention guidance](../data-security/data-access-best-practices.md). Table cleanup proves neither immediate physical erasure across copies nor legal compliance. Recovery requires retained metadata and underlying files; repeat the restore check from [storage practices](storage-layout-best-practices.md).
