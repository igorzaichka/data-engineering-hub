# Consumer-Consistent Multi-Table Publication

Reviewed 2026-11-16. Scope: Snowflake managed service, precreated standard tables, explicit transactions and default `AUTOCOMMIT=TRUE`; excludes hybrid/Iceberg tables and stored procedures. SQL is source-checked against [Snowflake transactions](https://docs.snowflake.com/en/sql-reference/transactions), not executed in Snowflake. Results below are expected fixture outcomes.

- **Keep the writer boundary explicit**: DML on both tables commits atomically. A failed statement does not automatically undo earlier successful statements; the client must issue `ROLLBACK` and stop that attempt.
- **Keep DDL outside publication**: DDL commits an active transaction before executing separately; a later rollback cannot undo that commit.
- **Choose the reader boundary**: Under READ COMMITTED, each statement reads committed data at its start, plus its own transaction's changes. A single joined statement sees a consistent committed pair; separate statements can see different commits, even inside `BEGIN`.

## Two-table writer fixture

Run setup in an empty scratch schema before any transaction. There is one order, with two lines; all amounts are integer cents.

```sql
CREATE TABLE orders (order_id NUMBER, publication_id VARCHAR, total_cents NUMBER);
CREATE TABLE order_lines (
  order_id NUMBER, line_id NUMBER, publication_id VARCHAR, cents NUMBER
);
INSERT INTO orders VALUES (1, 'p1', 1000);
INSERT INTO order_lines VALUES (1, 1, 'p1', 700), (1, 2, 'p1', 300);
```

**Inject a failed writer**: Execute statements individually so the client can handle the expected numeric conversion error and explicitly roll back. Do not proceed to `COMMIT` on an error.

```sql
BEGIN TRANSACTION;
UPDATE orders SET publication_id='p2', total_cents=1500 WHERE order_id=1;
INSERT INTO order_lines VALUES (1, 3, 'p2', 'invalid_number'); -- Expected error.
ROLLBACK;
```

Expected after rollback: order `(1,p1,1000)`; lines `(1,1,p1,700),(1,2,p1,300)`. Next demonstrate the DDL trap, then restore the order to p1 before the successful attempt:

```sql
BEGIN TRANSACTION;
UPDATE orders SET publication_id='p2', total_cents=1500 WHERE order_id=1;
CREATE TABLE ddl_probe (n NUMBER); -- Implicitly commits the order update.
ROLLBACK; -- Cannot restore p1; lines still p1, totaling 1000.
UPDATE orders SET publication_id='p1', total_cents=1000 WHERE order_id=1;

BEGIN TRANSACTION;
UPDATE orders SET publication_id='p2', total_cents=1500 WHERE order_id=1;
UPDATE order_lines SET publication_id='p2', cents=1200 WHERE line_id=1;
UPDATE order_lines SET publication_id='p2' WHERE line_id=2;
COMMIT;
SELECT o.publication_id, o.total_cents, SUM(l.cents) AS line_total
FROM orders o JOIN order_lines l ON l.order_id=o.order_id
GROUP BY o.publication_id, o.total_cents;
-- p2 | 1500 | 1500; before that commit: p1 | 1000 | 1000.
```

**Reproduce the reader gap**: With the fixture initially at p1, reader R executes `SELECT total_cents FROM orders` and gets 1000; writer W commits the successful p2 DML; R executes `SELECT SUM(cents) FROM order_lines` and gets 1500. R's report now disagrees by 500 although W committed both tables together. Wrapping R's two reads in `BEGIN` does not pin a repeatable snapshot.

## Pin an immutable publication

**Publish a validated version**: The following is an application protocol, using separate tables from the mutable demonstration. A single publisher owns version IDs and the singleton pointer; consumers cannot mutate published rows. Create all objects first, then stage immutable rows. Standard-table key uniqueness is an explicit validation gate, not an assumed constraint.

```sql
CREATE TABLE orders_v (publication_id VARCHAR, order_id NUMBER, total_cents NUMBER);
CREATE TABLE lines_v (
  publication_id VARCHAR, order_id NUMBER, line_id NUMBER, cents NUMBER
);
CREATE TABLE publication_manifest (
  publication_id VARCHAR, orders_count NUMBER, lines_count NUMBER,
  total_cents NUMBER, status VARCHAR
);
CREATE TABLE active_publication (name VARCHAR, publication_id VARCHAR);
INSERT INTO orders_v VALUES ('p1', 1, 1000);
INSERT INTO lines_v VALUES ('p1', 1, 1, 700), ('p1', 1, 2, 300);
INSERT INTO publication_manifest VALUES ('p1', 1, 2, 1000, 'validated');
INSERT INTO active_publication VALUES ('sales', 'p1');
INSERT INTO orders_v VALUES ('p2', 1, 1500);
INSERT INTO lines_v VALUES ('p2', 1, 1, 1200), ('p2', 1, 2, 300);
```

**Gate the manifest**: For each version assert exactly order key `{1}`, line keys `{(1,1),(1,2)}`, no null/duplicate/orphan keys, and order total equals line sum (p1: 1000; p2: 1500). Require [complete extraction](../data-quality/extraction-completeness.md), then freeze that version's rows. Only on success execute this DML transaction; any failure issues `ROLLBACK`. Enforce one affected pointer row; keep the pointer unchanged if validation fails.

```sql
BEGIN TRANSACTION;
INSERT INTO publication_manifest VALUES ('p2', 1, 2, 1500, 'validated');
UPDATE active_publication SET publication_id='p2' WHERE name='sales';
COMMIT;
```

**Capture once per report**: Execute the first query once, retain its one result as application parameter `:p`, and use it for every subsequent read. Never resolve the pointer separately for each table.

```sql
SELECT a.publication_id FROM active_publication a
JOIN publication_manifest m ON m.publication_id=a.publication_id
WHERE a.name='sales' AND m.status='validated';
SELECT order_id,total_cents FROM orders_v WHERE publication_id=:p;
SELECT order_id,line_id,cents FROM lines_v WHERE publication_id=:p;
SELECT o.order_id,o.total_cents,SUM(l.cents) AS line_total
FROM orders_v o JOIN lines_v l
  ON l.publication_id=o.publication_id AND l.order_id=o.order_id
WHERE o.publication_id=:p GROUP BY o.order_id,o.total_cents;
-- :p=p1 => 1|1000|1000; :p=p2 => 1|1500|1500.
```

- **Retain pins through completion**: Register reader leases while synchronized with garbage collection, or enforce a maximum report duration plus a retention grace period covering acquisition. Keep both versioned tables and their manifest until every pin is released or expires; expired consumers must restart. Reject missing versions instead of returning partial reports.
- **Recover from the publication record**: Failed staging/validation leaves the pointer unchanged; abandoned rows can be removed after proving they were never published or pinned. After an uncertain commit, read the pointer/manifest before retrying. Keep prior versions for [recovery](pipeline-recovery-best-practices.md) and [transformation rollouts](transformation-rollouts.md); [stream retention](../data-processing/processing-tools/snowflake/snowflake-stream-staleness.md) is a separate replay dependency, not a substitute for publication retention.
