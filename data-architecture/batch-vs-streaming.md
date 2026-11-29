# Batch vs Streaming

- **Define the freshness deadline**: Record the consumer, owner, volume, acceptable delay, and recovery target. Yesterday's orders due at 07:00 UTC can use daily batch; fraud decisions within seconds need continuous updates.

- **Choose the simplest viable schedule**: Compare scheduled batches, micro-batches, and continuous processing against that deadline. Include idle capacity, monitoring, on-call support, and backfill cost in a short decision record with rejected alternatives.

- **Separate capture from processing**: CDC describes capturing source changes; those changes can feed streaming consumers or scheduled batches. For example, [Debezium connectors](https://debezium.io/documentation/reference/architecture.html) capture database logs and publish change records. Choose downstream processing frequency independently.

- **Define event handling before launch**: Specify duplicate detection, per-key ordering, delete handling, and late-event corrections. Make sink writes safe to retry; a streaming engine alone does not establish end-to-end correctness.

- **Make recovery measurable**: Retain source positions, extraction times, and raw payloads within the agreed retention period. Rehearse replay and compare recovered counts and totals; size retention for outages and catch-up time.

- **Separate pipeline responsibilities**: Use logical boundaries for raw records, quality-checked and deduplicated tables, and access-controlled consumer models, following the [medallion pattern](https://docs.databricks.com/aws/en/lakehouse/medallion). For orders, retain received changes, rebuild current state, then publish reconciled daily revenue; schemas within one platform can provide these boundaries.
