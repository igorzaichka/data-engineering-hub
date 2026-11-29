# Data Quality Best Practices

- **Gate publication**: Check required fields, business-key uniqueness, allowed statuses, and parent relationships before publishing. These checks map to [dbt data tests](https://docs.getdbt.com/docs/build/data-tests) or standalone SQL assertions.
- **Match the business grain**: Test composite keys together; individually repeating order IDs or line IDs may be valid.
- **Reconcile comparable totals**: Compare counts and monetary totals with the source using the same extraction window, filters, currency, and deletion policy. Record agreed tolerances.
- **Check completeness and freshness**: Set [freshness thresholds](https://docs.getdbt.com/reference/resource-configs/freshness) against consumer deadlines. Track completed extraction windows alongside timestamps so an idle source can prove ingestion completed.
- **Assign failure actions**: Block publication for duplicate business keys or invalid financial totals. Preserve rejected rows with run ID and reason; alert the [dataset owner](../data-governance/README.md).
- **Test important cases**: Before release, verify expected outputs for duplicates, null keys, missing parents, late updates, deletes, empty inputs, and replayed batches.
- **Verify repairs**: [Replay affected windows](../data-operations/pipeline-recovery-best-practices.md), then rerun gates before publishing.

Assume `order_lines` contains one current row per `(order_id, line_id)` and both columns are required. This assertion passes when it returns no rows; it does not check missing parents or totals:

```sql
SELECT order_id, line_id, COUNT(*) AS row_count
FROM order_lines
GROUP BY order_id, line_id
HAVING order_id IS NULL
    OR line_id IS NULL
    OR COUNT(*) > 1;
```
