# Pipeline Cost and Freshness Budgets

Reviewed: 2026-11-16. Scope: Snowflake rolling SQL, standard warehouses and current resource-monitor behavior. Capture `SELECT CURRENT_VERSION();` before provider checks. The arithmetic fixture passed in Python 3.12.3; schedules, prices and costs are synthetic assumptions, not measured account results. No Snowflake SQL was executed.

## Price a Successful Publication

- **Define the unit**: Count distinct publication IDs that pass reconciliation and become consumer-visible; task success and attempts are not publications. Fix the interval, timezone, contracted credit price and attribution boundary before comparing schedules.
- **Charge failed work**: For this illustrative day, four successful publications consume six scheduled credits plus two retry credits, one allocated idle credit and one independently attributed serverless credit. Charge all ten credits to the four publications. Allocate three backfill credits to a separate historical publication; never silently spread them over today's denominator. Include a backfill in today's numerator only if it was necessary to deliver today's contract.

```python
from decimal import Decimal

price = Decimal("3.00")  # Illustrative USD/credit; use your contract.
scheduled, retries, idle, serverless = map(Decimal, ("6", "2", "1", "1"))
successful_publications = 4
daily_cost = (scheduled + retries + idle + serverless) * price
cost_per_publication = daily_cost / successful_publications
backfill_cost = Decimal("3") * price
assert daily_cost == Decimal("30.00")
assert cost_per_publication == Decimal("7.50")
assert backfill_cost == Decimal("9.00")
print(daily_cost, cost_per_publication, backfill_cost)
```

Expected output: `30.00 7.50 9.00`. Storage, transfer, tax and external orchestration are excluded from this compute boundary; add them as separate attributed amounts when estimating delivered cost. Follow the [query/warehouse reconciliation](../data-processing/processing-tools/snowflake/snowflake-cost-attribution.md) so query costs are not added again to their warehouse totals.

## Compare Delivery, Then Controls

Assume source readiness at 06:00 UTC, a 07:00 consumer deadline, four daily publications and identical coverage. The following daily totals include retries, allocated idle and serverless; record actual publication timestamps and a representative runtime distribution before choosing.

| Schedule | Morning start → publication | Daily credits | USD/publication at $3/credit | Deadline |
| --- | --- | --- | --- | --- |
| A: warehouse resumes for short batches | 06:10 → 06:40 | 10 | 7.50 | Meets by 20 minutes |
| B: consolidate into later batches | 06:45 → 07:15 | 8 | 6.00 | Misses by 15 minutes |

- **Budget against delivery**: Choose A under this contract despite B's $6 daily saving; rerun the comparison if source readiness or the deadline changes. Track late/failed days separately rather than hiding them in an average cost per success.
- **Separate alerts from suspension**: [Resource monitors](https://docs.snowflake.com/en/user-guide/resource-monitors) can notify without stopping compute, suspend after running statements complete, or suspend immediately and cancel statements. Configure notifications and an owner before a deadline-sensitive suspension; thresholds do not guarantee an exact billing cap.
- **Meter excluded services**: Resource monitors cover warehouses and supporting cloud services, not serverless/AI spend. Track Snowpipe, automatic clustering, QAS and other used services independently with service-specific usage and budgets. Warehouse suspension does not stop independent work such as Snowpipe or automatic clustering; [QAS is separately billed](https://docs.snowflake.com/en/user-guide/query-acceleration-service#adjusting-the-scale-factor) while accelerating eligible queries.
