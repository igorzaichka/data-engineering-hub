# PostgreSQL Snapshot to CDC Handoff

Reviewed: 2026-11-16. Scope: PostgreSQL 17, Debezium PostgreSQL connector 3.3.2.Final, `pgoutput`, Kafka Connect with durable offsets. These are pinned released versions, not a latest-version claim; the [3.3 release matrix](https://debezium.io/releases/3.3/) includes PostgreSQL 17 and requires Java 17+ for connectors. Provider example: source-checked, unexecuted.

## Keep the Snapshot and Log Position Together

- **Let the connector own bootstrap.** Use `snapshot.mode=initial` and its default consistent isolation; configure `wal_level=logical`, sufficient replication slots/WAL senders, table `SELECT`, replication permissions, and a publication covering `public.orders`. Give orders a primary key and appropriate replica identity for updates/deletes. Debezium records the snapshot's log position and streams from it after snapshot completion; independently scheduling a dump and a later CDC start can miss writes. See the [connector prerequisites and snapshot sequence](https://debezium.io/documentation/reference/3.3/connectors/postgresql.html).
- **Preserve application order.** For this one-table fixture, publish snapshot reads before buffered changes and process each key in order. Upsert by primary key; commit sink effects before its consumer checkpoint. Connector offsets and sink checkpoints are separate durability boundaries.

## Fixture: Update During Bootstrap

Assume source rows `(1,10), (2,20)` represent `(order_id, amount)`; target starts empty. LSNs below are illustrative positions, not generated SQL results.

| Step | Source / connector action | Expected durable target |
| --- | --- | --- |
| 1 | Begin consistent snapshot; record `L0=0/100` | Empty |
| 2 | Concurrent transaction updates order 1 to 15; commits at `L1=0/180` | Empty |
| 3 | Snapshot emits old rows `(1,10), (2,20)`; completion recorded with bootstrap position L0 | `(1,10), (2,20)` |
| 4 | Stream from L0; apply update at L1; checkpoint after durable application | `(1,15), (2,20)` |
| 5 | Crash/replay repeats update at L1 | `(1,15), (2,20)` |

## Restart Without Losing History

- **Assign one slot per connector.** Keep a stable slot name, publication, connector identity and offsets; retain the slot on stop. Only one receiver can consume a slot at once, and a server crash can repeat changes. See [logical decoding concepts](https://www.postgresql.org/docs/17/logicaldecoding-explanation.html).
- **Budget retained WAL.** Alert on slot lag, free disk and slot validity; set retention capacity for bootstrap plus the longest outage. `max_slot_wal_keep_size` can invalidate recovery when exceeded; unlimited retention can fill disk. See [replication settings](https://www.postgresql.org/docs/17/runtime-config-replication.html).
- **Verify before resuming.** Confirm the original database/slot and required WAL still cover the stored connector LSN. An interrupted initial snapshot restarts; make reads repeatable at the sink. A missing slot/WAL gap requires a fresh coordinated snapshot into staging, deletion reconciliation and validated publication. Starting at today's LSN silently loses history.
