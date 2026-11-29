# Airflow Pools for Shared Source Capacity

Reviewed: 2026-11-16. DAG examples target Apache Airflow 3.4.0 and its public `airflow.sdk` API, source-checked against [pool documentation](https://airflow.apache.org/docs/apache-airflow/3.4.0/administration-and-deployment/pools.html); no scheduler runtime was available. Version 3.4.0 is the current patch on the [maintained Airflow 3 line](https://airflow.apache.org/docs/apache-airflow/3.4.0/installation/supported-versions.html).

- **Share one capacity boundary**: Create a pool named `source_db` with three slots before deploying these DAGs. Assign every task accessing that source to it; a per-DAG concurrency setting cannot coordinate independent DAGs or clients outside Airflow.
- **Weight the actual pressure**: Reserve two slots for a heavy extraction and one for a small lookup. Calibrate weights from measured source load. Requests exceeding the pool size cannot fit.
- **Choose deferred accounting**: For this example set the pool's **Include deferred tasks** option to enabled. In Airflow 3.4.0 a deferred task then retains its configured pool slots; with the option disabled its deferred state does not consume pool slots. Select the setting based on whether the deferred operation still occupies source capacity, and verify it in the pool UI.

## Two DAGs, one pool

These tasks demonstrate assignment. Replace their bodies with source work; preserve their pool settings. Both DAGs compete for the same capacity.

```python
from datetime import datetime, timezone
from airflow.sdk import DAG, task

start = datetime(2026, 11, 1, tzinfo=timezone.utc)

@task
def read_source(label):
    return label  # Replace with bounded source extraction.

with DAG("source_orders", start_date=start, schedule=None):
    read_source.override(task_id="bulk", pool="source_db", pool_slots=2)("bulk")
    read_source.override(task_id="lookup", pool="source_db", pool_slots=1)("lookup")

with DAG("source_customers", start_date=start, schedule=None):
    read_source.override(task_id="lookup", pool="source_db", pool_slots=1)("lookup")
```

One possible admission sequence, assuming other scheduler and executor limits permit work:

| Task | Weight | At full capacity | After orders lookup completes |
| --- | --- | --- | --- |
| `source_orders.bulk` | 2 | Running | Running |
| `source_orders.lookup` | 1 | Running | Success |
| `source_customers.lookup` | 1 | Waiting/queued for capacity | Admitted/running |

**Inspect admission pressure**: Initially running tasks consume all three slots; the additional request must wait. Ordering depends on scheduler/executor capacity and priority; the table promises no fairness. A queued executor task can reserve capacity before running.

**Separate concurrency from rate**: A one-slot task can issue hundreds of requests per second or open multiple connections internally. Enforce request-per-second quotas with an explicit shared rate limiter or source-side controls, and keep retries bounded. Use [freshness objectives](../../../data-operations/data-freshness-slos.md) to assess the consumer impact of waiting.
