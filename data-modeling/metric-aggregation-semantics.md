# Metric Aggregation Semantics

Reviewed 2026-11-16. Example dialect: SQLite 3.45.1. Fixtures use integer counts and USD cents; floating output is illustrative, while the fraction defines the exact ratio. Start with the [grain and measure definitions](dimensional-modeling-best-practices.md).

- **Keep additive components**: Sales cents sum over disjoint order lines, products and dates within one currency. Conversions and eligible visits sum over disjoint cohorts with the same eligibility definition; overlapping audiences require deduplication before aggregation.
- **Calculate ratios after grouping**: Conversion rate is non-additive. Sum numerator and denominator at the requested reporting grain, then divide in the semantic layer or final SQL. Never average stored rates without their weights. This follows [Kimball's measure classifications](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/additive-semi-additive-non-additive-fact/).
- **Choose the time operator explicitly**: Closing balances are semi-additive: sum accounts at the same snapshot date and currency, then select the period's closing snapshot. Adding snapshots across dates counts the same stock repeatedly. Require all expected accounts at close; silently substituting older snapshots changes the metric.

## Conversion Fixture

Assume one row per disjoint campaign/day, the same day for both campaigns, and one conversion at most per eligible visit. Zero eligible visits produces SQL `NULL` (undefined), displayed as unavailable; do not silently publish zero percent. SQLite's [aggregate functions](https://sqlite.org/lang_aggfunc.html) and [expressions](https://sqlite.org/lang_expr.html) describe the arithmetic used here.

```sql
WITH campaign(name, conversions, visits) AS (
  VALUES ('A',1,2),('B',9,90)
)
SELECT SUM(conversions) AS conversions, SUM(visits) AS visits,
       1.0*SUM(conversions)/NULLIF(SUM(visits),0) AS rate,
       AVG(1.0*conversions/visits) AS naive_rate
FROM campaign;

SELECT 1.0*0/NULLIF(0,0) AS empty_rate;
```

Expected: numerator `10`, denominator `92`, exact rate `10/92 = 5/46` (approximately `0.108695652173913`, or `10.8695652173913%`); naive average `0.30` (`30%`). The second query returns `NULL`. A cohort with conversions greater than visits violates this fixture's contract and must fail a separate quality gate.

## Balance Fixture

Assume one closing row per account/day, all accounts present, and no currency conversion. For a two-day reporting period, use its final date, March 2.

```sql
WITH balance(day, account, cents) AS (
  VALUES ('2026-03-01','A',10000),('2026-03-01','B',5000),
         ('2026-03-02','A',12000),('2026-03-02','B',4000)
)
SELECT day, SUM(cents) AS closing_cents
FROM balance GROUP BY day ORDER BY day;
```

Expected daily totals: March 1 `15000`, March 2 `16000`; period closing balance `16000`, never the across-time sum `31000`. A time-weighted average balance is a different, explicitly defined metric. All three query results were verified in SQLite 3.45.1 via Python 3.12.3; consumer eligibility and accounting policy remain explicit assumptions.
