# Data Integration

Choose how to extract changes, handle deletes, and resume an interrupted load.

- [Ingestion patterns](./data-integration.md): snapshots, watermark loads, CDC, and API pagination.
- [PostgreSQL snapshot to CDC](./postgresql-cdc-snapshot-handoff.md): consistent bootstrap, log positions, and replication-slot recovery.
- [REST API pagination](./rest-api-pagination.md): complete page traversal and durable resume checkpoints.
- [API retry budgets](./api-rate-limit-retry-budgets.md): provider limits, bounded retries, and shared-worker coordination.
- [Kafka event keys and ordering](./kafka-event-keys-and-ordering.md): entity keys, partition boundaries, and replay.
- [Numeric precision and rounding](./numeric-precision-and-rounding.md): exact amounts, opaque identifiers, and explicit conversion failures.
- [Source systems](./source-systems/README.md): Salesforce and SAP connectors, best practices, and limitations.

Define the source schema with [governance](../data-governance/README.md), validate loads with [quality checks](../data-quality/README.md), and document replay in [operations](../data-operations/README.md).
