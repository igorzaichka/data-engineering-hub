# Poison Record Quarantine and Controlled Redrive

Reviewed 2026-11-16 for released [Kafka client 4.1.2](https://kafka.apache.org/community/downloads/#4.1.2) and its [manual offset API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html). The executable model uses Python 3.12.3 / SQLite 3.45.1 locally; Kafka integration, disk-loss recovery and concurrent writers are untested.

- **Preserve rejected-record evidence**: Store stable `event_id`, source topic/partition/offset, entity/version, original bytes or a durable payload reference, failure reason, rule/schema/transform versions, owner and current disposition. Keep original evidence immutable; append correction provenance. The fixture stores original bytes in `ledger.raw`; its durable reference during the run is `ledger.sqlite / ledger / event_id / raw`.
- **Name the atomic boundary**: In this single-writer model, target state and disposition evidence commit in one [SQLite transaction](https://www.sqlite.org/atomiccommit.html); Kafka's committed offset is separate. Disable `enable.auto.commit`, finish the database transaction, then commit the next unprocessed offset for that partition. A crash between these commits repeats delivery, so persist identity and recognize repeats. A failed quarantine write rolls back and must prevent checkpoint progress; stop that partition before processing later records. See [recovery](../data-operations/pipeline-recovery-best-practices.md).
- **Distinguish record rejection from infrastructure failure**: The only tolerated record error here is an invalid required integer amount. A database, transport, task or checkpoint failure stops progress; a DLQ cannot universally repair these failures. This is application logic, with no claim about a connector's error-tolerance coverage. Preserve [entity ordering](../data-integration/kafka-event-keys-and-ordering.md) and use [bounded retries](../data-integration/api-rate-limit-retry-budgets.md) for transient failures.

## Valid, poison, valid fixture

All three source records are order `42` in `orders`, partition `0`: offsets `0/1/2`, event IDs `e1/e2/e3`, authoritative versions `1/2/3`, and amounts `10/bad/30`. These are consecutive offsets only for this fixture; Kafka offsets can have gaps. `checkpoint` simulates the broker's committed next offset, independently of the database. The injected exception verifies transaction rollback, not a physical disk fault. Python's [connection context manager](https://docs.python.org/3.12/library/sqlite3.html#how-to-use-the-connection-context-manager) commits or rolls back the transaction.

```python
import json
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory

scratch = TemporaryDirectory()
db = sqlite3.connect(Path(scratch.name) / "ledger.sqlite")
db.execute("PRAGMA journal_mode=DELETE")
db.execute("PRAGMA synchronous=FULL")
db.executescript("""
CREATE TABLE ledger(id TEXT PRIMARY KEY, pos INTEGER UNIQUE, raw BLOB,
                    state TEXT, evidence TEXT);
CREATE TABLE current_order(id TEXT PRIMARY KEY, ver INTEGER, amount INTEGER);
""")
events = [("e1", 0, 1, b"10"), ("e2", 1, 2, b"bad"), ("e3", 2, 3, b"30")]
checkpoint = 0

def apply(ver, value):
    old = db.execute("SELECT ver,amount FROM current_order WHERE id='42'").fetchone()
    if old and ver == old[0] and value != old[1]:
        raise ValueError("conflicting equal version")
    if old and ver <= old[0]:
        return "identical" if ver == old[0] else "superseded"
    db.execute("INSERT OR REPLACE INTO current_order VALUES ('42',?,?)", (ver, value))
    return "applied"

def persist(event, fail_quarantine=False):
    eid, pos, ver, raw = event
    with db:
        prior = db.execute("SELECT pos,raw FROM ledger WHERE id=?", (eid,)).fetchone()
        if prior:
            assert prior == (pos, raw)  # Same identity must retain the same source bytes.
            return
        evidence = dict(topic="orders", partition=0, entity="42", version=ver,
                        rule="integer-amount-v1", schema="order-v1",
                        transform="parse-v1", owner="payments-oncall", repair=None)
        try:
            value = int(raw)
        except ValueError:
            state, reason, result = "outstanding", "invalid_amount", "absent"
        else:
            state, reason, result = "accepted", None, apply(ver, value)
        evidence.update(reason=reason, result=result)
        db.execute("INSERT INTO ledger VALUES (?,?,?,?,?)",
                   (eid, pos, raw, state, json.dumps(evidence)))
        if state == "outstanding" and fail_quarantine:
            raise OSError("injected quarantine persistence failure")

def redrive(eid, value):
    # Synthetic approved manifest: ticket R1 authorizes only e2 -> 20, one revision.
    assert (eid, value) == ("e2", 20)
    state, evidence = db.execute(
        "SELECT state,evidence FROM ledger WHERE id=?", (eid,)).fetchone()
    if state == "repaired":
        return
    assert state == "outstanding"
    evidence = json.loads(evidence)
    with db:
        evidence["result"] = apply(evidence["version"], value)
        evidence["repair"] = dict(ticket="R1", revision=1, operator="owner-approved",
                                  corrected_amount=value, reason="source correction",
                                  at="2026-11-16T14:00:00Z")
        db.execute("UPDATE ledger SET state='repaired',evidence=? WHERE id=?",
                   (json.dumps(evidence), eid))

persist(events[0]); checkpoint = 1
try:
    persist(events[1], fail_quarantine=True)
except OSError:
    pass
assert checkpoint == 1 and db.execute("SELECT count(*) FROM ledger").fetchone() == (1,)
persist(events[1])  # Database commit succeeds; simulate crash before offset commit.
assert checkpoint == 1
persist(events[1]); checkpoint = 2  # Repeated delivery recognizes the durable row.
persist(events[2]); checkpoint = 3
assert dict(db.execute("SELECT state,count(*) FROM ledger GROUP BY state")) == {
    "accepted": 2, "outstanding": 1}
redrive("e2", 20); redrive("e2", 20); persist(events[1])
assert db.execute("SELECT * FROM current_order").fetchall() == [("42", 3, 30)]
assert dict(db.execute("SELECT state,count(*) FROM ledger GROUP BY state")) == {
    "accepted": 2, "repaired": 1}
raw, evidence = db.execute("SELECT raw,evidence FROM ledger WHERE id='e2'").fetchone()
assert raw == b"bad" and json.loads(evidence)["result"] == "superseded"
assert checkpoint == 3
db.close()
scratch.cleanup()
print("accepted=2 outstanding=0 repaired=1; checkpoint=3; order42=(v3,30)")
```

## Expected disposition and release decision

| Stop point | Accepted identities | Outstanding | Repaired | Committed next offset | Current order 42 |
| --- | --- | --- | --- | --- | --- |
| e1 committed; e2 quarantine fails | e1 | None; e2 remains unrecorded and blocks progress | None | 1 | v1 / 10 |
| e2 durable; checkpoint commit lost | e1 | e2 | None | 1 | v1 / 10 |
| e2 delivered again; then e3 succeeds | e1, e3 | e2 | None | 3 | v3 / 30 |
| Approved e2 correction to 20; duplicate redrive | e1, e3 | None | e2, superseded by v3 | 3 | v3 / 30 |

- **Authorize a bounded repair**: The fixture's fixed manifest models approval, not access control. In production, the owner authorizes explicit IDs, corrected bytes, reason, schema/rule versions, expiry, record limit and attempt budget; preview expected target changes before execution. Keep e2's ID, position and original bytes; record ticket R1, revision, operator, timestamp and corrected payload. A duplicate approved revision is a no-op. The target and repaired disposition commit together here; an external sink would need its own idempotent write and evidence protocol.
- **Apply versions forward**: Repairing version 2 after live version 3 resolves e2 as superseded; it must not overwrite v3 or mint a new event identity. Validate correction conflicts and serialize writers; retain a version/payload ledger when older-version conflicts must be detected. Reuse the fuller [deterministic merge contract](../data-processing/deterministic-merge.md) and [schema rollout checks](../data-governance/event-schema-rollouts.md), including retained rejected payloads.
- **Reconcile disjoint dispositions**: After e3, three observed identities equal accepted `{e1,e3}` plus outstanding `{e2}` plus repaired `{}`. After redrive they equal accepted `{e1,e3}` plus outstanding `{}` plus repaired `{e2}`. Historical rejects remain one; do not add that historical count to current outstanding or count repaired e2 again as accepted. Reconcile results to the target: e1 and repaired e2 are superseded, e3 supplies v3/30; target row count one is not input identity count three.
- **Gate publication on consumer impact**: At checkpoint 3 before repair, processing has progressed but one reject remains outstanding. `payments-oncall` owns its deadline and consumer notification; the [quality contract](data-quality-best-practices.md) decides whether unresolved events block publication. Supersession resolves this fixture's current-state view, but a complete event-history product still lacks e2's corrected published event. Require the appropriate output and reconciliation before declaring that product complete; scheduler success or an empty DLQ is insufficient.
