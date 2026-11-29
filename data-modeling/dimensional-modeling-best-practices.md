# Dimensional Modeling Best Practices

- **Declare the grain first**: Define what one row represents before choosing columns. For example, `fact_order_line` holds one current row per `(order_id, line_id)`; order totals and daily snapshots belong in separate tables. Follow [Kimball's grain guidance](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/grain/).

- **Define every measure**: Document whether revenue includes tax, shipping, discounts, cancellations, and refunds. Retain currency and convert to an agreed reporting currency before combining amounts.

- **Prevent join fanout**: Test row counts and measure totals before and after dimension joins. Aggregate multiple refunds to the order-line grain before joining them to sales; otherwise each refund repeats the sale amount.

- **Keep keys traceable**: Retain source business keys for reconciliation, including source identity where keys can collide. Give each dimension version a unique surrogate key and define how facts with missing dimensions are handled.

- **Resolve history at event time**: Overwrite attributes when only current values matter. For historical regions, use [Type 2 dimensions](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/type-2/) with a key per version and nonoverlapping validity intervals; resolve the version at sale time, including backfills.

- **Enforce consumer assumptions**: Add [quality checks](../data-quality/README.md) for grain uniqueness, missing dimension keys, and reconciled totals. Publish measure and history definitions in [data contracts](../data-governance/README.md).

Example: order `42` has lines worth `30` and `20`. Repeating its header total `50` on both lines produces `100` when summed; use line amounts to report `50`.
