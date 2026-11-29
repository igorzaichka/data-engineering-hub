# Data Processing

- [Transformation practices](data-processing.md): deduplication, normalization, joins, aggregation, and late arrivals.
- [Deterministic MERGE](deterministic-merge.md): duplicate keys, version ordering, conflicting ties, and replay.
- [Business-time boundaries](business-time-boundaries.md): local-day windows, daylight-saving transitions, and ambiguous timestamps.
- [Processing tools](processing-tools/README.md): Spark, Azure Data Factory, Databricks, Snowflake, and Informatica.
- [Orchestration tools](orchestration-tools/README.md): Airflow and Stonebranch.
- [Data operations](../data-operations/README.md): monitoring, retries, deployments, and backfills.

Define the [model's grain](../data-modeling/README.md) before transforming data; run [quality checks](../data-quality/README.md) before publishing it.
