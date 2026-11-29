# Storage Layout Best Practices

- **Choose formats for the access pattern**: Use [Parquet](https://parquet.apache.org/docs/overview/) for column-oriented analytical files and a table format such as Iceberg for coordinated commits and snapshots. Verify reader and writer feature compatibility; benchmark transactional updates and indexed lookups separately.

- **Partition from observed queries**: For events usually filtered by date, test daily partitioning and compare bytes scanned and file counts. Small tables may need none; avoid customer partitions that produce tiny files. Iceberg supports [date transforms and hidden partitioning](https://iceberg.apache.org/docs/latest/partitioning/).

- **Measure file layout**: Track file counts, size distribution, and query planning time. Compact small files when measurements justify it; tune write sizes for the engine and workload instead of adopting a universal threshold.

- **Keep replay data separate**: Retain raw source payloads when replay or audit requires them, and publish typed analytical tables so every query need not parse the original JSON.

- **Coordinate cleanup and retention**: Set raw, snapshot, and backup retention from replay and deletion requirements. Use [Iceberg maintenance](https://iceberg.apache.org/docs/latest/maintenance/) to expire snapshots and remove orphan files; allow in-progress writes to finish before orphan cleanup. Object-store lifecycle rules must preserve files referenced by retained table metadata, regardless of file age.

- **Test an actual restore**: Recover into an isolated location and verify catalog access, counts, and representative queries. Snapshot history alone cannot recover missing underlying files or a lost catalog.
