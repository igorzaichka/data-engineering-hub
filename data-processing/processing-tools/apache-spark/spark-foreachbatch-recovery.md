# Recovering Spark foreachBatch External Sink Writes

Reviewed 2026-11-16 for released [Spark/PySpark 4.2.1](https://spark.apache.org/releases/spark-release-4-2-1.html), Structured Streaming micro-batches, Append output of immutable sales events. The executable protocol model uses [Python 3.12.3](https://www.python.org/downloads/release/python-3123/)'s standard-library `sqlite3` client and [SQLite 3.45.1](https://sqlite.org/releaselog/3_45_1.html); these are locally verified versions, not a Spark connector compatibility claim. PostgreSQL 18 is a source-checked production mapping below; no PostgreSQL driver or Spark runtime was executed.

- **Commit before callback success**: [`foreachBatch`](https://spark.apache.org/docs/4.2.1/streaming/apis-on-dataframes-and-datasets.html#using-foreach-and-foreachbatch) defaults to at-least-once writes. Wait for the target's durable commit acknowledgement before returning; propagate failures, including an unknown commit outcome, so Spark can retry. Callback return allows Spark checkpoint progress; the checkpoint does not commit an external database transaction. Do not return while a background write is pending.
- **Reserve and apply in one transaction**: Enforce a unique `(stream_epoch, batch_id)` in the same transactional target as event deduplication and business effects. Insert the reservation atomically, apply effects only if inserted, then commit all three together. A committed ledger row proves completion; never commit a separate pending reservation. This guarantee covers one target, with no atomicity across independent sinks.
- **Keep batch identity separate from event identity**: Persist a query-specific epoch with its checkpoint configuration; reuse it on ordinary restarts, never generate it per process. `batch_id` identifies a micro-batch within that epoch, while stable `event_id` identifies a sale across batches and resets. Require deterministic replay inputs and unchanged payloads for a repeated batch identity; reject conflicting event payloads. For mutable entity state, use authoritative [versions and tie validation](../../deterministic-merge.md), not additive replay of snapshots.

## Executable Protocol Fixture

Save the block as `fixture.py` and run `python fixture.py` with Python 3.12. It creates and removes a scratch database. `apply(epoch, batch, rows)` models a callback's synchronous sink transaction; rows are tiny, bounded driver-side tuples `(event_id, cents)`, all for account `shop`. It does not run Spark, emulate checkpoint files, kill a process, or test power-loss durability. Exceptions before/after commit inject the two recovery windows; every observation opens a new connection.

```python
import sqlite3
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path
from tempfile import TemporaryDirectory
from threading import Barrier

def connect():
    c = sqlite3.connect(db_path, isolation_level=None, timeout=5)
    c.execute("PRAGMA synchronous=EXTRA")
    return c

def apply(epoch, batch, rows, fail=None):
    c = connect()
    try:
        c.execute("BEGIN IMMEDIATE")
        inserted = c.execute("INSERT INTO batches VALUES (?, ?) "
                             "ON CONFLICT(epoch, batch) DO NOTHING", (epoch, batch))
        if not inserted.rowcount:
            c.rollback()
            return "skip"
        for event, cents in rows:
            fresh = c.execute("INSERT INTO events VALUES (?, ?) "
                              "ON CONFLICT(event) DO NOTHING", (event, cents))
            if fresh.rowcount:
                c.execute("UPDATE balance SET cents = cents + ? WHERE account = 'shop'",
                          (cents,))
            elif c.execute("SELECT cents FROM events WHERE event = ?", (event,)).fetchone() != (cents,):
                raise ValueError("event payload collision")
        if fail == "before":
            raise RuntimeError("before commit")
        c.commit()  # Ledger, event identities and balance become visible together.
        if fail == "after":
            raise RuntimeError("committed; callback/checkpoint acknowledgement lost")
        return "commit"
    except Exception:
        c.rollback()  # A rollback after successful commit cannot undo that commit.
        raise
    finally:
        c.close()

def expect_error(kind, *args):
    try:
        apply(*args)
    except kind:
        return
    raise AssertionError("expected injected failure or collision")

def check(ledger, cents, events):
    c = connect()
    try:
        assert c.execute("SELECT * FROM batches ORDER BY epoch, batch").fetchall() == ledger
        assert c.execute("SELECT * FROM balance").fetchall() == [("shop", cents)]
        assert c.execute("SELECT * FROM events ORDER BY event").fetchall() == events
    finally:
        c.close()

with TemporaryDirectory() as scratch:
    db_path = Path(scratch) / "sink.db"
    c = connect()
    c.executescript("""
        CREATE TABLE batches(epoch TEXT NOT NULL, batch INTEGER NOT NULL,
                             PRIMARY KEY(epoch, batch));
        CREATE TABLE events(event TEXT PRIMARY KEY NOT NULL, cents INTEGER NOT NULL);
        CREATE TABLE balance(account TEXT PRIMARY KEY NOT NULL, cents INTEGER NOT NULL);
        INSERT INTO balance VALUES ('shop', 0);
    """)
    c.close()
    sales = [("s1", 100), ("s2", 200)]
    assert apply("A", 0, []) == "commit"
    expect_error(RuntimeError, "A", 7, sales, "before")
    check([("A", 0)], 0, [])
    expect_error(RuntimeError, "A", 7, sales, "after")
    check([("A", 0), ("A", 7)], 300, sales)
    assert apply("A", 7, sales) == "skip"
    check([("A", 0), ("A", 7)], 300, sales)
    gate = Barrier(2)
    def duplicate(_):
        gate.wait(timeout=5)
        return apply("A", 8, [("s3", 50)])
    with ThreadPoolExecutor(max_workers=2) as pool:
        assert sorted(pool.map(duplicate, range(2))) == ["commit", "skip"]
    ledger = [("A", 0), ("A", 7), ("A", 8)]
    events = sales + [("s3", 50)]
    check(ledger, 350, events)
    expect_error(ValueError, "A", 9, [("s5", 10), ("s1", 999)])
    check(ledger, 350, events)
    assert apply("A", 0, [("s4", 25)]) == "skip"  # Wrong epoch: lost new sale.
    check(ledger, 350, events)
    assert apply("B", 0, sales) == "commit"  # New epoch, same stable event IDs.
    assert apply("B", 1, [("s4", 25)]) == "commit"
    ledger += [("B", 0), ("B", 1)]
    events += [("s4", 25)]
    check(ledger, 375, events)
    # Deliberately unsafe reset: regenerated IDs make historical sales look new.
    copies = [("copy-s1", 100), ("copy-s2", 200)]
    assert apply("C", 0, copies) == "commit"
    check(ledger + [("C", 0)], 675, sorted(events + copies))
    print("PASS: rollback, committed replay, duplicate attempts, collision, reset checks")
```

## Expected Recovery States

Each row follows the preceding row; `events` retains the immutable ID/payload pairs checked in the fixture. `balance` always contains exactly one `shop` row.

| Failure or attempt | Committed batch ledger | Balance cents / event rows |
| --- | --- | --- |
| Empty A/0, then A/7 fails before commit | `(A,0)` | `0`; no events |
| A/7 commits, then callback fails before checkpoint completion | `(A,0),(A,7)` | `300`; `(s1,100),(s2,200)` |
| A/7 replay | Unchanged; skip | `300`; unchanged |
| Concurrent duplicate A/8 attempts | Add exactly one `(A,8)` | `350`; add `(s3,50)` once |
| A/9 adds s5, then reuses s1 with 999 | No A/9; whole transaction rolls back | `350`; s5 and its increment also rolled back |
| Reset reuses A/0 for new sale s4 | Unchanged; false skip | `350`; s4 incorrectly absent |
| New epoch B/0 replays sales, B/1 receives s4 | Add `(B,0),(B,1)` | `375`; add `(s4,25)`, historical sales unchanged |
| Unsafe new epoch C/0 regenerates historical event IDs | Add `(C,0)` | **Wrong: 675**; copy-s1/copy-s2 duplicate the original sales |

- **Serialize competing reservations**: SQLite [`BEGIN IMMEDIATE`](https://sqlite.org/lang_transaction.html#deferred_immediate_and_exclusive_transactions) serializes writers; the five-second timeout bounds lock waiting. After the winner commits, the loser skips; after rollback, a retry can reserve and apply. Lock timeout is failure, never callback success. The fixture uses [explicit transaction control](https://docs.python.org/3.12/library/sqlite3.html#transaction-control-via-the-isolation-level-attribute) and [`synchronous=EXTRA`](https://sqlite.org/pragma.html#pragma_synchronous) with the default rollback journal; storage must honor sync operations.
- **Map the protocol before choosing a production driver**: For PostgreSQL 18, use one connection and explicit transaction, enforced unique keys, and [`INSERT ... ON CONFLICT DO NOTHING RETURNING`](https://www.postgresql.org/docs/18/sql-insert.html) for batch reservation. Only returned reservations apply effects. Under [Read Committed](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED), a concurrent conflicting insert can wait and then skip; check an existing event's payload in a subsequent statement when its insert returns nothing. Verify the selected released driver's autocommit, rollback, timeout, parameter binding, commit acknowledgement and connection-loss behavior, plus database durable-commit/replication settings. No PostgreSQL client version is claimed as tested here; retry the whole transaction on transient failures with the same identities.
- **Keep the transaction boundary real**: Ordinary [partitioned DataFrame JDBC writes](https://spark.apache.org/docs/4.2.1/sql-data-sources-jdbc.html#data-source-option) use multiple connections; a separate ledger write cannot make them atomic. Even one JDBC partition plus a separate ledger is two transactions. A tiny bounded driver-side callback can use the protocol directly; large batches need a target-side transactional apply over immutable staged data, with completion acknowledged only after that apply commits. Fully consume any stateful batch before returning, including a duplicate path; see [streaming state](./spark-stream-stream-join-state.md).
- **Reconcile checkpoint resets**: Create a new epoch for a new checkpoint; batch numbers restart at zero. Databricks documents the analogous [`txnAppId` reset rule](https://docs.databricks.com/aws/en/structured-streaming/delta-lake#use-foreachbatch-for-idempotent-table-writes). A new epoch prevents false batch skips, but cannot recognize old business events. Preserve event identities/deduplication history across the replay horizon, or stop writers, rebuild/reconcile target and ledgers from a consistent source boundary, then resume from that agreed boundary. Follow [recovery and checkpoint guidance](../../../data-operations/pipeline-recovery-best-practices.md) and [event key/ordering boundaries](../../../data-integration/kafka-event-keys-and-ordering.md); batch IDs provide no business ordering guarantee.
