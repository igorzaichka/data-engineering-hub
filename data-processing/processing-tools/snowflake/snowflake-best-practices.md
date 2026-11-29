# Snowflake Best Practices

## Loading and Recovery

- Use `COPY INTO` for staged bulk files. Start around **100-250 MB compressed**, with multiple files to support parallel loading; adjust for the freshness deadline. Select the relevant stage path instead of scanning the whole bucket. See [file preparation](https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare).
- Check current data-type limits, declared column lengths, and driver support before loading large values. A universal 16 MB field limit is outdated; see [object size limits](https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare#size-limits-for-database-objects).
- Use [transient tables](https://docs.snowflake.com/en/user-guide/tables-temp-transient#transient-tables) only for data that can be reconstructed. They have no Fail-safe and at most one day of Time Travel; protect the only copy of raw data accordingly.

## Tune from Measurements

- [Separate loading and reporting warehouses](https://docs.snowflake.com/en/user-guide/data-load-considerations-plan) when loads interfere with query latency. Benchmark representative work before choosing a warehouse size.
- For queued concurrent queries, evaluate [multi-cluster scaling](https://docs.snowflake.com/en/user-guide/warehouses-multicluster) (Enterprise Edition or higher). Additional clusters address concurrency; measure an individual slow query separately.
- Match [auto-suspend](https://docs.snowflake.com/en/user-guide/warehouses-considerations#automating-warehouse-suspension) to workload gaps and cache needs. Avoid repeated suspend/resume cycles that trigger the minimum billing period.
- Choose [clustering keys](https://docs.snowflake.com/en/user-guide/tables-clustering-keys) from selective query filters on large tables. A unique primary key is not an automatic choice; compare query savings with maintenance credits.
- Evaluate [Query Acceleration Service](https://docs.snowflake.com/en/user-guide/query-acceleration-service) eligibility and cost before enabling `ENABLE_QUERY_ACCELERATION = TRUE`. A fixed scale factor or concurrency setting is not suitable for every workload.

## Identify Pipeline Runs

Tag a session before its transformations, using an actual run identifier:

```sql
ALTER SESSION SET QUERY_TAG = 'pipeline=orders;run_id=2026-11-16T010000Z';
```

Use the tag in query history to compare runtime and resource usage between runs; see [query cost attribution](https://docs.snowflake.com/en/user-guide/cost-attributing).
