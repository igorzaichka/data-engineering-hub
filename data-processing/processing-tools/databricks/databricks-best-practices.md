# Best Practices

- Follow [architectural principles for performance efficiency](https://docs.databricks.com/en/lakehouse-architecture/performance-efficiency/best-practices.html)
- Utilize [apache spark best practices](../apache-spark/apache-spark-best-practices.md)
- Use a [supported Databricks Runtime](https://docs.databricks.com/aws/en/release-notes/runtime/) and its bundled Spark/Delta Lake after checking every reader, writer and enabled table feature; apply compatible optimization [settings/technics/processes](https://docs.databricks.com/en/delta/best-practices.html).
  - Inventory example (reviewed 2026-11-16; source-checked, unexecuted): batch/streaming writer = DBR 16.4 LTS / Spark 3.5.2; reporting reader = DBR 15.4 LTS / Spark 3.5.0. Record external connector/Delta client versions, read/write roles and owners too; an unknown client blocks feature rollout.
  - Inspect a staging Delta table before and after enabling a feature with [DESCRIBE DETAIL](https://docs.databricks.com/aws/en/tables/operations/table-details); assume `main.sandbox.events` exists and you have access.

    ```sql
    DESCRIBE DETAIL main.sandbox.events;
    ```

  - Expected inspection: one row containing `minReaderVersion`, `minWriterVersion` and `tableFeatures`; a deletion-vector fixture requires reader protocol 3, writer protocol 7 and `deletionVectors` among its features. Compare every client's support against the [protocol and feature requirements](https://docs.databricks.com/aws/en/tables/features/feature-compatibility), then verify reads and actual write operations on staging, including streams.
  - Check feature-specific support: both inventoried runtimes support [deletion-vector reads and writes](https://docs.databricks.com/aws/en/tables/features/deletion-vectors); a deliberately incompatible OSS Delta 2.2 reader cannot read this fixture (reads require OSS Delta 2.3+). Upgrade that reader or defer the feature.
  - Plan rollback per feature: disabling deletion-vector creation does not remove existing vectors or downgrade the protocol. On DBR 16.4 LTS, [DROP FEATURE deletionVectors](https://docs.databricks.com/aws/en/tables/features/drop-feature) can rewrite files and retains `checkpointProtection`; external writers must support that remaining feature. Stop concurrent writes and restart affected streams. Not every feature can be dropped; history truncation for incompatible legacy writers requires a separate procedure, at least 24 hours and loss of older history/time travel. Reinspect and retest all clients before resuming.
- Review [Comprehensive Guide to Optimize Databricks, Spark and Delta Lake Workloads](https://www.databricks.com/discover/pages/optimize-data-workloads-guide)
- Implement [Error Handling](https://docs.databricks.com/en/error-messages/index.html)
- [Software engineering best practices for notebooks](https://docs.databricks.com/en/notebooks/best-practices.html)
- [Unity Catalog best practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices)
