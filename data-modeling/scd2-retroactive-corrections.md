# Retroactive SCD2 Corrections

Reviewed 2026-11-16. Example dialect: SQLite 3.45.1; ISO dates compare lexically here. All intervals are half-open `[valid_from, valid_to)`; `9999-12-31` is an exclusive sentinel. See the [modeling basics](dimensional-modeling-best-practices.md).

- **Separate missing context from corrected history**: Fill an unresolved customer's placeholder attributes when context arrives; retain its key if it represents the same known interval. A retroactive region change for an already known customer creates another version and requires fact reassignment, as described by [Kimball's late dimension guidance](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/late-arriving-dimension/).
- **Bound the repair**: A March 20 delivery says customer C moved East on March 10. Correct only C and `[2026-03-10,2026-04-01)` because the independently known April version remains valid. Persist affected sale IDs and old/new keys in the production audit before publishing both repairs atomically.

## Repair Fixture

Run the blocks in order in a fresh SQLite connection. Initially C has key 1 West until April, then key 2 North. Sales 10/11/12 reference keys 1/1/2. Amounts are USD cents.

```sql
CREATE TABLE dim_customer (
  sk INTEGER PRIMARY KEY, customer TEXT, region TEXT,
  valid_from TEXT NOT NULL, valid_to TEXT NOT NULL
);
INSERT INTO dim_customer VALUES
  (1,'C','West','2026-03-01','2026-04-01'),
  (2,'C','North','2026-04-01','9999-12-31');
CREATE TABLE sales (
  sale_id INTEGER PRIMARY KEY, customer TEXT, sold_on TEXT,
  customer_sk INTEGER, cents INTEGER
);
INSERT INTO sales VALUES
  (10,'C','2026-03-09',1,1000),
  (11,'C','2026-03-10',1,2000),
  (12,'C','2026-04-01',2,3000);
BEGIN;
UPDATE dim_customer SET valid_to='2026-03-10' WHERE sk=1;
INSERT INTO dim_customer VALUES
  (3,'C','East','2026-03-10','2026-04-01');
UPDATE sales SET customer_sk=3
WHERE customer='C' AND sold_on>='2026-03-10'
  AND sold_on<'2026-04-01';
SELECT sale_id, customer_sk FROM sales ORDER BY sale_id;
SELECT customer_sk, SUM(cents) FROM sales GROUP BY customer_sk;
```

Expected keys: `(10,1),(11,3),(12,2)`. After repair, intervals are West `[March 1,March 10)`, East `[March 10,April 1)`, North `[April 1,sentinel)`. Total stays 6,000 cents; the bounded repair contains one sale and 2,000 cents. Regional totals change from West 3,000/North 3,000 to West 1,000/East 2,000/North 3,000.

## Publication Gates

Keep the transaction open while running these assertions; each must return no rows. A returned row does not automatically abort SQL execution: on any failure, execute `ROLLBACK;`, stop, and investigate. Gap detection applies between retained adjacent versions; separately require coverage of the contracted history start/end. The running maximum catches nested overlaps; see SQLite's [window functions](https://sqlite.org/windowfunctions.html).

```sql
WITH ordered AS (
  SELECT *, MAX(valid_to) OVER (
    PARTITION BY customer ORDER BY valid_from, sk
    ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
  ) AS prior_end FROM dim_customer
)
SELECT sk, 'overlap/gap/invalid' AS problem FROM ordered
WHERE valid_from>=valid_to
   OR (prior_end IS NOT NULL AND prior_end<>valid_from);

SELECT s.sale_id FROM sales s
LEFT JOIN dim_customer d ON d.customer=s.customer
 AND s.sold_on>=d.valid_from AND s.sold_on<d.valid_to
GROUP BY s.sale_id, s.customer_sk
HAVING COUNT(d.sk)<>1 OR MAX(d.sk) IS NOT s.customer_sk;

SELECT 'repair scope or total' AS problem
WHERE (SELECT COUNT(*) FROM sales WHERE customer_sk=3)<>1
   OR (SELECT SUM(cents) FROM sales WHERE customer_sk=3)<>2000
   OR (SELECT SUM(cents) FROM sales)<>6000;
```

Only when all three assertions returned no rows, commit the checked repair:

```sql
COMMIT;
```

Validation: executed the SQL in SQLite 3.45.1 via Python 3.12.3; expected keys, totals and zero-row gates passed, including negative overlap/gap, NULL-key and rollback checks. Production concurrency and downstream aggregate rebuilding require integration checks.
