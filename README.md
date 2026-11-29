# Data Engineering Hub

Practical data engineering notes on the failures that break real pipelines: gaps and duplicates during change data capture, non-deterministic merges, broken history, wrong aggregates, unsafe retries and incomplete loads. Each topic explains when an approach applies, shows a worked example, and names the failure to watch for, with links to the official documentation it relies on.

**For**: data engineers and analytics engineers who build or review batch and streaming pipelines on tools such as Spark, Databricks, Snowflake, Azure Data Factory, Airflow and Kafka.

## How to Use

1. Start with the [engineering principles](./DEEP.md).
2. Pick the area that matches your problem from the [table of contents](#table-of-contents); each section README lists its articles with a one-line summary.
3. Before applying an example, check the version and review date stated in the article against your platform; examples use synthetic data and placeholder names (`<account>`, `<group>`), and most have not been run against the vendor services they describe.
4. Use the tool articles under [processing tools](./data-processing/processing-tools/README.md) and [orchestration tools](./data-processing/orchestration-tools/README.md) for product settings, naming conventions and known issues.

## Start Here

- [PostgreSQL snapshot to CDC handoff](./data-integration/postgresql-cdc-snapshot-handoff.md): bootstrap a table and switch to change capture without gaps or duplicates.
- [Deterministic MERGE](./data-processing/deterministic-merge.md): duplicate keys, version ordering, ties and replay.
- [Retroactive SCD2 corrections](./data-modeling/scd2-retroactive-corrections.md): repair historical intervals and the facts that reference them.
- [Order-line reconciliation](./data-quality/order-line-reconciliation.md): catch missing and duplicate rows that matching totals hide.
- [Spark foreachBatch replay safety](./data-processing/processing-tools/apache-spark/spark-foreachbatch-recovery.md): idempotent writes to external sinks after stream restarts.
- [Restore drills](./data-operations/restore-drills.md): measure recovery instead of assuming it.

## Table of Contents

- [Data Architecture](./data-architecture/README.md): workload requirements, freshness targets, and pipeline boundaries.
- [Data Governance](./data-governance/README.md): owners, contracts, lineage, and retention responsibilities.
- [Data Integration](./data-integration/README.md): snapshots, incremental loads, change data capture, and source connectors.
- [Data Modeling](./data-modeling/README.md): grain, keys, history, and safe joins.
- [Data Processing](./data-processing/README.md): transformations, processing tools, and orchestration.
- [Data Security](./data-security/README.md): identities, access, secrets, and sensitive data.
- [Data Storage](./data-storage/README.md): storage choices, partitioning, retention, and recovery.
- [Data Quality](./data-quality/README.md): validation, reconciliation, and failure handling.
- [Data Operations](./data-operations/README.md): freshness alerts, retries, backfills, and deployment checks.

## Feedback

Found an error or an outdated claim? Open an [issue](https://github.com/igorzaichka/data-engineering-hub/issues) with the article, the claim and a source. See [CONTRIBUTING](./CONTRIBUTING.md) and [further resources](./resources-to-follow.md). Report security problems as described in [SECURITY](./SECURITY.md).

## License

[MIT](./LICENSE).
