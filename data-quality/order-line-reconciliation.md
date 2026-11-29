# Order-Line Reconciliation

Reviewed 2026-11-16. Example dialect: SQLite 3.45.1. Reconcile `(order_id,line_id)`, not order headers. Follow the [quality gates](data-quality-best-practices.md); a zero-row assertion means success, consistent with [dbt data tests](https://docs.getdbt.com/docs/build/data-tests).

- **Freeze comparable inputs**: Fixture rows are the active source/target state for orders created in `[2026-03-01,2026-03-02)` UTC, extracted at the same March 3 00:00 UTC cutoff. Apply corrections received before that cutoff on both sides; quarantine later arrivals for the next reconciliation. Production queries must derive both views from that same snapshot or CDC position.
- **State deletion semantics**: Both views exclude source-deleted lines through the cutoff. A retained target deletion is therefore extra; a physical CDC tombstone is evidence to apply, not an active sale. Do not compare a current source to yesterday's target.
- **Compare exact money**: Store integer minor units here; production `DECIMAL` values must share currency-specific scale and rounding. Tolerance is zero cents. If conversion requires tolerance, agree it per currency and line before comparing; total-level tolerance can conceal offsetting errors.

## Offsetting Error Fixture

Run in one fresh connection. Missing line `(1,1)` and duplicated `(2,1)` cancel: both global counts are four and totals 26,000 cents. USD has equal counts/totals too. EUR's changed line and extra line also cancel in the total.

```sql
CREATE TABLE source_lines (order_id INTEGER, line_id INTEGER,
  currency TEXT, cents INTEGER);
CREATE TABLE target_lines (order_id INTEGER, line_id INTEGER,
  currency TEXT, cents INTEGER);
INSERT INTO source_lines VALUES
  (1,1,'USD',10000),(2,1,'USD',10000),
  (3,1,'EUR',5000),(4,1,'EUR',1000);
INSERT INTO target_lines VALUES
  (2,1,'USD',10000),(2,1,'USD',10000),
  (3,1,'EUR',4000),(5,1,'EUR',2000);

SELECT order_id,line_id,COUNT(*) AS copies FROM target_lines
GROUP BY order_id,line_id HAVING COUNT(*)<>1;
SELECT s.order_id,s.line_id FROM source_lines s
WHERE NOT EXISTS (SELECT 1 FROM target_lines t
  WHERE t.order_id=s.order_id AND t.line_id=s.line_id);
SELECT t.order_id,t.line_id FROM target_lines t
WHERE NOT EXISTS (SELECT 1 FROM source_lines s
  WHERE s.order_id=t.order_id AND s.line_id=t.line_id);
SELECT s.order_id,s.line_id,s.cents AS source_cents,t.cents AS target_cents
FROM source_lines s JOIN target_lines t
  ON s.order_id=t.order_id AND s.line_id=t.line_id
WHERE s.currency IS NOT t.currency OR s.cents IS NOT t.cents;

SELECT 'source' AS side,currency,COUNT(*) AS rows,SUM(cents) AS cents
FROM source_lines GROUP BY currency
UNION ALL
SELECT 'target',currency,COUNT(*),SUM(cents)
FROM target_lines GROUP BY currency ORDER BY side,currency;
```

Expected failures: duplicate `(2,1,2)`; missing `(1,1),(4,1)`; extra `(5,1)`; changed `(3,1,5000,4000)`. Each side summarizes EUR `(2,6000)` and USD `(2,20000)` for this single window. Run null-key/required-value assertions and source uniqueness before these comparisons, then block publication on any mismatch; a many-to-many join cannot repair invalid keys. See SQLite's [NULL-safe `IS` comparison](https://sqlite.org/lang_expr.html#operators).

Validation: all five query results were verified in SQLite 3.45.1 via Python 3.12.3; replacing the target with the source made all four mismatch assertions return no rows. Repeat summaries by extraction window and currency in production; never add different currencies into a financial total. Repair, rerun all gates, and preserve the mismatch evidence.
