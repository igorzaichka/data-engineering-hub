# Small-File Maintenance

Reviewed 2026-11-16. Scope: Iceberg 1.12.0, format v2, Spark 3.5.8 with matching runtime, catalog `prod`, and Iceberg SQL extensions. [Supported engine family](https://iceberg.apache.org/multi-engine-support/); [released Spark patch](https://spark.apache.org/releases/spark-release-3-5-8.html). All sizes/timings below are synthetic planning inputs, not benchmark results; SQL is source-checked and unexecuted.

- **Measure a fixed workload**: Example arrivals for one closed day: 900 files × 1 MiB, 90 × 16 MiB, 10 × 256 MiB = 1,000 files and 4,900 MiB; median 1 MiB, p95 16 MiB. Synthetic repeated date-filtered query timings have planning p50/p95 8/12 seconds and scan p50/p95 19/25 seconds. Assume this workload's planning budget is 5 seconds; the planning overrun plus file distribution triggers investigation, not an automatic universal size rule.

```sql
SELECT spec_id, count(*) AS files,
  percentile_approx(file_size_in_bytes, array(0.5, 0.95)) AS size_percentiles,
  sum(file_size_in_bytes) AS bytes
FROM prod.lab.events.files WHERE content = 0 GROUP BY spec_id;
CALL prod.system.rewrite_data_files(
  table => 'lab.events',
  where => 'event_ts >= TIMESTAMP \'2026-11-14 00:00:00\' AND event_ts < TIMESTAMP \'2026-11-15 00:00:00\'',
  options => map('target-file-size-bytes', '268435456',
    'max-concurrent-file-group-rewrites', '1',
    'max-file-group-size-bytes', '1073741824'));
```

- **Bound the first run**: Profile that same day's files separately; the metadata query above is the table-wide overview. Inspect selected files before execution: a filter selects files that might contain matching rows, so mixed files can widen work. Start with a closed day, one group at a time, and a scheduled resource window; the 1 GiB group setting limits individual groups, not total rewritten bytes. Here 256 MiB is an experiment. [Rewrite controls](https://iceberg.apache.org/docs/latest/spark-procedures/).
- **Choose the maintenance layer**: Data compaction rewrites row-bearing files; manifest rewriting reorganizes planning metadata and leaves rows unchanged. For v2 merge-on-read, position-delete rewriting compacts positional deletes and removes dangling entries; it does not handle arbitrary equality-delete maintenance. Diagnose file content and consult the format-specific rewrite path before choosing an action. [Maintenance distinctions](https://iceberg.apache.org/docs/latest/maintenance/).
- **Compare hypothetical outcomes**: A synthetic after-state is 19 files × 256 MiB plus 1 × 36 MiB: 20 files, still 4,900 MiB, median/p95 256/256 MiB. Assume planning p50/p95 falls from 8/12 to 2/3 seconds, scan p50/p95 from 19/25 to 18/24 seconds, and maintenance consumes 120 seconds. These invented outcomes illustrate evaluation; they are neither observed results nor a guaranteed output layout. At 100 comparable queries daily, planning-only savings of `100 × (8 − 2) = 600` aggregate seconds exceed the assumed maintenance cost by 480 seconds. The hypothetical decision is to compact similarly affected closed days, within the same bounds, because planning p95 meets the 5-second budget; at 10 queries, 60 seconds saved would not repay that cost.
- **Replace assumptions with evidence**: Record actual removed/added files, bytes, elapsed time, and repeated planning/scan percentiles under identical filters, cluster, and cache conditions. Require unchanged row counts, distinct keys, and representative aggregates before expanding scope. Use [metadata tables](https://iceberg.apache.org/docs/latest/spark-queries/) and [Spark monitoring](https://spark.apache.org/docs/3.5.8/monitoring.html); engine validation remains pending.
