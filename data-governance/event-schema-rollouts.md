# Event Schema Rollouts

Scope: [Avro 1.12.0 schema resolution](https://avro.apache.org/docs/1.12.0/specification/#schema-resolution) and [Confluent Schema Registry rolling documentation](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html), reviewed 2026-11-16. Examples are source-checked expectations; serializer and registry execution remain unverified.

- **Check reader direction explicitly**: `BACKWARD` tests the new reader against the latest existing writer; `FORWARD` tests the latest existing reader against the new writer. `FULL` requires both. Their `_TRANSITIVE` variants compare against all previous subject versions. Default `BACKWARD` checks only the latest; record the effective subject setting.
- **Test additions and historical gaps**: V2 adds nullable `currency` with a reader default and removes `order_id`. The default supplies `null` when reading V1; it does not make the field optional when encoding V2. V3 wrongly reuses `order_id` as `long`: its reader accepts V2 through default `0` but rejects retained V1 strings. Thus V3 can pass latest-only backward checking while failing backward-transitive checking.
- **Roll out against retained history**: For backward-only changes, upgrade consumers before producers; for forward-only changes, upgrade producers first and resolve old retained data before upgrading readers. V2 requires retiring V1 readers before V2 writes. Replay representative retained schema IDs with deployed reader versions, including the oldest records, nulls, and application assertions; record offsets, outputs, and consumer-owner approval.
- **Prove rollback and deprecation**: Before rollout, test the rollback reader against every writer already emitted: V1 cannot read V2, so producer rollback alone cannot restore V1 consumers. Keep compatible reader binaries and writer-schema access through the retention/replay window. Remove fields only after active consumers, archives, and rollback paths pass the matrix.
- **Check meaning separately**: Changing `amount` from cents to dollars preserves its `long` schema: `1250` becoming `12` silently changes USD 12.50 into USD 0.12 for a cents reader. Require unit-aware golden totals and a separately named, versioned field; record units in the [data contract](data-contracts.md).

## Exact schemas and expected reads

Assume subject `payments-value` and the same record name throughout. Each line is a complete schema, in V1/V2/V3 order; V3 is rejected under backward-transitive policy.

```json
{"type":"record","name":"Payment","fields":[{"name":"amount","type":"long"},{"name":"order_id","type":"string"}]}
{"type":"record","name":"Payment","fields":[{"name":"amount","type":"long"},{"name":"currency","type":["null","string"],"default":null}]}
{"type":"record","name":"Payment","fields":[{"name":"amount","type":"long"},{"name":"currency","type":["null","string"],"default":null},{"name":"order_id","type":"long","default":0}]}
```

Datums use ordinary JSON notation, not Avro's union JSON encoding. Verify the matrix by serializing each with its writer schema and deserializing with each reader schema.

| Writer and datum | V1 reader | V2 reader | V3 reader |
| --- | --- | --- | --- |
| V1: `{"amount":1250,"order_id":"A7"}` | Pass | Pass; `currency=null` | Fail; string cannot resolve to long |
| V2: `{"amount":1250,"currency":null}` | Fail; missing `order_id`, no reader default | Pass | Pass; `order_id=0` |
| V3: `{"amount":1250,"currency":null,"order_id":7}` | Fail; long cannot resolve to string | Pass; `order_id` ignored | Pass |
