# Dataset Freshness SLIs and Error Budget Actions

Reviewed: 2026-11-16. This is a recommended dataset adaptation of [Google SRE's SLO method](https://sre.google/workbook/implementing-slos/), not a scheduler or platform guarantee. The arithmetic assertions passed locally using Python 3.12.3 standard-library `decimal`; no orchestration runtime is required.

- **Measure the consumer promise**: For `daily_sales`, promise each UTC business day's complete publication by 06:00 UTC the next day. Define completeness as every expected source shard committed, reconciled and passed publication checks. A recent row timestamp or successful task cannot satisfy that contract alone.
- **Freeze the denominator**: Evaluate the last 100 consecutive daily deadlines that have elapsed, ending at the evaluation instant. Count all 100 expected publications, including missing runs, weekends and source-empty intervals. Generate expectations from the agreed calendar, independently of task history; approve calendar changes prospectively.
- **Count good publications precisely**: The numerator counts expected intervals whose first complete, consumer-visible publication occurred at or before their deadline. Use immutable publication evidence and UTC timestamps; exclude future deadlines. A verified zero-row publication qualifies. A late repair restores usability but cannot rewrite the missed deadline as good.
- **Choose an actionable objective**: Target at least 98 good publications per 100 due intervals. Record the dataset owner, the measurement query, the [completeness gate](../data-quality/extraction-completeness.md) and the consumer's deadline together so an alert has a clear responder.

## Worked budget

At evaluation, exactly 100 deadlines have elapsed: 97 publications were complete on time, two arrived complete after their deadlines and one remains missing. Count each expected interval once, regardless of attempts or later repairs.

```python
from decimal import Decimal

expected, on_time, late, missing = 100, 97, 2, 1
assert expected == on_time + late + missing
target = Decimal("0.98")
sli = Decimal(on_time) / expected
budget = Decimal(expected) * (1 - target)
spent = late + missing
remaining = budget - spent
assert (sli, budget, spent, remaining) == (
    Decimal("0.97"), Decimal("2.00"), 3, Decimal("-1.00")
)
# SLI 97%; allowed 2 bad publications; spent 3; exceeded budget by 1.
```

**Act on the breach**: The dataset owner opens an incident for the missing interval, informs consumers of the incomplete period, and follows [recovery practices](pipeline-recovery-best-practices.md). Under the agreed budget policy, pause optional pipeline changes and prioritize the cause of the three misses until reliability recovers. Recompute the rolling window after each deadline; do not reset history after a backfill. Agree exceptions and escalation rules before incidents, and review whether source capacity, readiness checks or the deadline itself needs correction.
