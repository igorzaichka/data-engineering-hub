# Kafka Event Keys and Ordering Boundaries

Reviewed 2026-11-16 for the [Kafka Java producer 4.1.2 API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html) and Kafka 4.1 configuration. This extends [ingestion patterns](./data-integration.md). The timeline is source-checked, unexecuted; partition numbers are illustrative, not calculated hashes.

- **Partition by the entity whose transitions must stay together**: Use `order_id` as the record key and keep a unique `event_id` in the payload for deduplication. Assume unchanged key serialization, the default partitioner, `partitioner.ignore.keys=false`, no explicit partition override, and a fixed partition count; [key hashing](https://kafka.apache.org/41/configuration/producer-configs/#partitioner.class) then keeps an order's records together.

## Order Timeline

Assume one producer sends creation before cancellation, both sends succeed, and the consumer applies each partition sequentially.

| Event | Entity key | Unique event key | Expected consumer behavior |
| --- | --- | --- | --- |
| 10:00 create order 42, version 1, event A | `42` → P2 | `A` → P0 | Entity key: creation precedes cancellation in P2. |
| 10:01 cancel order 42, version 2, event B | `42` → P2 | `B` → P3 | Event key: P3 can be processed before P0; cancellation may arrive first. |

- **Treat ordering as a partition boundary**: Kafka provides a log order within a partition, not a topic-wide event-time order. Independent producers writing the same order can reach the broker in either order; the key does not serialize their business decisions. Assign an authoritative entity version upstream and reject older state downstream. Parallel consumer work must also preserve per-entity application order.
- **Keep retries from reordering one producer's sends**: Explicitly enable [idempotence](https://kafka.apache.org/41/configuration/producer-configs/#enable.idempotence), with `acks=all`, positive retries, and at most five in-flight requests per connection. This protects producer retries; application resends still need event-ID deduplication.
- **Review routing changes as migrations**: Before changing keys, serializers, partitioners, or [partition counts](https://kafka.apache.org/41/operations/basic-kafka-operations/#modifying-topics), compare old/new routing and replay behavior. Existing records stay in their old partitions while later records can move. Drain and coordinate a cutover, or use a new topic with a reconciliation plan; measure hot-key load before choosing the entity grain.
