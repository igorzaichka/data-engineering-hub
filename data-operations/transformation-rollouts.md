# Historical Rebuilds After Incremental Logic Changes

Reviewed 2026-11-16. Source-checked scope: released [dbt-core 1.12.7](https://pypi.org/project/dbt-core/1.12.7/), [dbt-postgres 1.11.0](https://pypi.org/project/dbt-postgres/1.11.0/) and [PostgreSQL 18.7](https://www.postgresql.org/docs/release/18.7/). These runtimes were not installed or executed here. The standalone protocol model below ran with Python 3.12.3/SQLite 3.45.1; it does not test dbt materialization or PostgreSQL concurrency.

- **Repair historical values deliberately**: Editing incremental SQL affects rows selected on the next run; excluded historical rows retain the old formula. [`on_schema_change`](https://docs.getdbt.com/docs/build/incremental-models#what-if-the-columns-of-my-incremental-model-change) handles column changes, not historical value backfill. A full refresh or explicit bounded repair must recompute affected history and dependent outputs.
- **Isolate physical outputs**: Build in a candidate schema/table namespace with separate write permissions; never full-refresh the active target in place. [`--defer`](https://docs.getdbt.com/reference/node-selection/defer) resolves references using a prior manifest; it neither copies data nor freezes referenced production inputs, backfills history or coordinates publication.
- **Freeze replayable inputs**: Retain an immutable snapshot through L100 plus the authoritative change log after L100 until rebuild, catch-up and rollback windows close. Here sequence numbers are globally ordered committed source positions; equal-sequence conflicts are rejected upstream, and there are no deletes. Event time is not the replay cursor.

## One correction across a rebuild

Old logic v1 returns `gross_cents`; new logic v2 returns `gross_cents * 9 // 10` for eligible orders, otherwise gross. Amounts below are divisible by ten. Rebuild scope is the entire three-order fixture; production must enumerate the affected partitions/keys and every dependent aggregate.

| Boundary | Latest source change | v1 production total | v2 expected rows `(order,net)` and total |
| --- | --- | --- | --- |
| L100 snapshot | `(1,L90,1000,eligible)`, `(2,L100,2000,ineligible)` | 3000 | `(1,900),(2,2000)` = 2900 |
| L105 correction | Order 1 gross becomes 1500, still eligible | 3500 | `(1,1350),(2,2000)` = 3350 |
| L110 fence | New eligible order 3, gross 1000 | 4500 | `(1,1350),(2,2000),(3,900)` = 4250 |
| L115 after cutover | Order 2 gross becomes 3000, still ineligible | 5500 under rollback logic | `(1,1350),(2,3000),(3,900)` = 5250 |

**Reject the stale candidate**: Switching to the L100 candidate after L105 would replace order 1's authoritative correction with net 900 instead of 1350; switching after L110 would also drop order 3. A valid L100 snapshot is not a valid L110 publication.

**Fence and reconcile before switching**: Pause production materialization writers, drain their in-flight work through L110 and keep later source events queued durably. Replay exactly `(L100,L110]` into the isolated v2 candidate with source-version ordering. Validate key coverage, per-key sequence/net, totals and [completeness](../data-quality/extraction-completeness.md) against an independently derived L110 expectation. Freeze validated rows, atomically switch the consumer pointer, route resumed writers to v2, then release the fence. On replay or validation failure, leave the v1 pointer active and resume its writers; preserve evidence for retry.

PostgreSQL [READ COMMITTED](https://www.postgresql.org/docs/18/transaction-iso.html) gives each statement a fresh snapshot; `BEGIN` alone cannot freeze a multi-query input scan. A PostgreSQL REPEATABLE READ snapshot can stabilize the initial extraction, but does not include later L105/L110 changes or replace the publication fence. Production must implement writer ownership/locking; the sequential model below assumes that coordination is already held.

## Executable local protocol model

Save as `rollout_model.py` and run `python rollout_model.py`. SQLite tables represent isolated publication namespaces; only the active-pointer function exposes a candidate. This models immutable published versions: post-cutover writes build `v2_next`, leaving `candidate` available for existing readers.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE output(pub TEXT, oid INT, seq INT, net INT, PRIMARY KEY(pub,oid));
CREATE TABLE active(pub TEXT);
INSERT INTO active VALUES (NULL);
""")
events = [(90, 1, 1000, True), (100, 2, 2000, False),
          (105, 1, 1500, True), (110, 3, 1000, True),
          (115, 2, 3000, False)]

def apply(pub, lo, hi, logic):
    for seq, oid, gross, eligible in events:
        if lo < seq <= hi:
            net = gross * 9 // 10 if logic == 2 and eligible else gross
            db.execute("""INSERT INTO output VALUES (?,?,?,?)
              ON CONFLICT(pub,oid) DO UPDATE SET seq=excluded.seq,net=excluded.net
              WHERE excluded.seq > output.seq""", (pub, oid, seq, net))
    db.commit()

def rows(pub):
    return db.execute("SELECT oid,seq,net FROM output WHERE pub=? ORDER BY oid",
                      (pub,)).fetchall()

def total(pub):
    return sum(row[2] for row in rows(pub))

def copy(source, target):
    db.execute("INSERT INTO output SELECT ?,oid,seq,net FROM output WHERE pub=?",
               (target, source))
    db.commit()

def publish(pub, expected):
    if rows(pub) != expected:
        raise ValueError("candidate does not match the fenced source")
    with db:
        db.execute("UPDATE active SET pub=?", (pub,))

apply("v1_L100", 0, 100, 1)
apply("candidate", 0, 100, 2)
assert (total("v1_L100"), total("candidate")) == (3000, 2900)
apply("v1_L110", 0, 110, 1)  # Live v1 includes the L105 correction.
publish("v1_L110", [(1, 105, 1500), (2, 100, 2000), (3, 110, 1000)])
expected = [(1, 105, 1350), (2, 100, 2000), (3, 110, 900)]
try:
    publish("candidate", expected)  # Stale L100 candidate must fail.
    raise AssertionError("stale candidate was published")
except ValueError:
    assert db.execute("SELECT pub FROM active").fetchone()[0] == "v1_L110"
apply("candidate", 100, 110, 2)  # Bounded catch-up under the writer fence.
publish("candidate", expected)
assert total("candidate") == 4250
copy("candidate", "v2_next")
apply("v2_next", 110, 115, 2)
publish("v2_next", [(1, 105, 1350), (2, 115, 3000), (3, 110, 900)])
assert total("v2_next") == 5250
copy("v1_L110", "rollback")
assert total("rollback") == 4500  # Old pointer would lose L115's correction.
apply("rollback", 110, 115, 1)  # Reconcile retained input under old logic.
publish("rollback", [(1, 105, 1500), (2, 115, 3000), (3, 110, 1000)])
assert total("rollback") == 5500
print("PASS: stale blocked; L110=4250; L115=5250; rollback L115=5500")
```

- **Roll back data with code**: After L115, pause/drain writers again, identify a rollback fence and reconcile all writes through it into a separate v1 target before validation and pointer switch. The model restores v1's formula while preserving L105, L110 and L115 input versions; its 5500 total intentionally differs from v2's 5250. If old logic cannot represent new inputs or replay history expired, block rollback and repair forward. A code revert or switch to retained v1_L110 would lose the order 2 correction.
- **Retain evidence until recovery closes**: Record logic revision, snapshot/catch-up boundaries, input retention, validation results and publication IDs. Follow [transformation fixtures](../data-quality/transformation-fixture-tests.md), [deterministic merge](../data-processing/deterministic-merge.md), [pinned publication](multi-table-publication.md), [recovery practices](pipeline-recovery-best-practices.md) and [restore drills](restore-drills.md). Actual dbt rebuilds, adapter behavior, concurrent fencing and PostgreSQL pointer transactions still require integration checks.
