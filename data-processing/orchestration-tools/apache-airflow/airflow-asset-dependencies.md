# Airflow Asset Dependencies and Partition Readiness

Reviewed: 2026-11-16. Examples target the Apache Airflow 3.4.0 public `airflow.sdk` API, [released November 6, 2026](https://airflow.apache.org/docs/apache-airflow/3.4.0/release_notes.html) on the [maintained Airflow 3 line](https://airflow.apache.org/docs/apache-airflow/3.4.0/installation/supported-versions.html). DAG code is source-checked, not executed; the independent readiness assertions passed locally on Python 3.12.3.

- **Choose the trigger deliberately**: Use `orders & customers` when both inputs must update; use `orders | customers` to react to either update. Airflow's [asset scheduling rules](https://airflow.apache.org/docs/apache-airflow/3.4.0/authoring-and-scheduling/asset-scheduling.html) track events, not matching business partitions.
- **Emit after committing**: A successful task with an outlet emits an update. A skipped or failed task emits no outlet update. For an AND consumer with no pending events, orders success plus customers skip/failure cannot satisfy the condition; both successes can, even if their business dates differ.
- **Assert the requested interval**: Resolve a target business interval from an explicit work queue or run configuration. Read both inputs' durable completeness receipts for that exact interval before publishing; do not infer it from the newest event or the consumer's logical date.

## Producer and consumer API

This wiring fixture emits demonstration events only: replace producer bodies with committed writes and consumer bodies with the readiness gate below plus publication. Deploy it only after that integration.

```python
from datetime import datetime, timezone
from airflow.sdk import DAG, Asset, task

orders = Asset("s3://example-lake/orders")
customers = Asset("s3://example-lake/customers")
start = datetime(2026, 11, 1, tzinfo=timezone.utc)

with DAG("produce_inputs", start_date=start, schedule=None):
    @task(outlets=[orders])
    def write_orders():
        return "demonstration only"

    @task(outlets=[customers])
    def write_customers():
        return "demonstration only"

    write_orders()
    write_customers()

for name, condition in [("report_all", orders & customers),
                        ("inspect_any", orders | customers)]:
    with DAG(name, start_date=start, schedule=condition, catchup=False):
        @task
        def consume():
            return "wire the readiness gate before publication"

        consume()
```

## Matching-interval gate

**Require complete inputs**: Here each key represents one entire UTC business-day interval; `True` means all expected shards passed the [completeness ledger](../../../data-quality/extraction-completeness.md). In production query those receipts, reject duplicate or conflicting versions, and publish idempotently. Keep unresolved intervals in a durable queue and retry them after repairs; one event can cover multiple intervals.

```python
def ready(day, receipts):
    return all(receipts.get((asset, day)) is True
               for asset in ("orders", "customers"))

receipts = {
    ("orders", "2026-11-14"): True,
    ("customers", "2026-11-15"): True,
}
assert not ready("2026-11-14", receipts)  # Different dates: fail.
assert not ready("2026-11-15", receipts)  # Orders absent: fail.
receipts[("customers", "2026-11-14")] = True
assert ready("2026-11-14", receipts)      # Matching complete inputs: pass.
receipts[("orders", "2026-11-15")] = False
assert not ready("2026-11-15", receipts)  # Present but incomplete: fail.
```
