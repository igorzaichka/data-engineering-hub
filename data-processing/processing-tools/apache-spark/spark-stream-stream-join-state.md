# Bounded State in Spark Stream-Stream Joins

Reviewed 2026-11-16 for Apache Spark/PySpark 4.2.1, Structured Streaming micro-batch execution, inner join, Append output. The example extends [Spark basics](./apache-spark.md); it is source-checked, unexecuted. Assume `impressions` and `clicks` are streaming DataFrames with string IDs and UTC timestamp columns shown below.

- **Bound lateness and matching separately**: Put [watermarks on both inputs and constrain event time](https://spark.apache.org/docs/4.2.1/streaming/apis-on-dataframes-and-datasets.html#stream-stream-joins). Watermarks alone do not bound an unrestricted join; a one-hour business match interval alone does not tell Spark when delayed counterparts can no longer arrive.

```python
from pyspark.sql.functions import expr

spark.conf.set("spark.sql.streaming.multipleWatermarkPolicy", "min")
i = impressions.withWatermark("impression_time", "2 hours").alias("i")
c = clicks.withWatermark("click_time", "3 hours").alias("c")
joined = i.join(c, expr("""
    i.ad_id = c.ad_id
    AND c.click_time >= i.impression_time
    AND c.click_time <= i.impression_time + INTERVAL 1 HOUR
"""), "inner")
# Attach an Append sink and a durable, query-specific checkpoint before starting.
```

## Expected Matches

Use separate IDs per case, each with an impression at 10:00. Supply timely rows before advancing input event times; lateness is relative to observed event-time progress, not wall-clock waiting.

| Click event time and arrival condition | Expected result |
| --- | --- |
| 10:20, timely | One match. |
| 10:20, arrives out of order but within the click lateness allowance; impression retained | One match. |
| 11:01, timely | No match: outside the one-hour interval. |
| 10:20, arrives after the applicable watermark has passed | May be dropped; no guaranteed correction. Replay retained input for reconciliation. |

- **Watch progress as well as memory**: Record `query.lastProgress["eventTime"]` and [state operator metrics](https://spark.apache.org/docs/4.2.1/api/python/_modules/pyspark/sql/streaming/listener.html): `numRowsTotal`, `numRowsRemoved`, `memoryUsedBytes`, and `numRowsDroppedByWatermark`. Compare trends with input event-time maxima, throughput, and checkpoint growth; a flat row count alone does not establish correctness.
- **Investigate stalled inputs before tuning state storage**: With the default `min` watermark policy, one idle input can hold back cleanup while the other accumulates state. An event-time bound is not a fixed memory cap. Restore input progress or reconcile the source outage; switching to `max` advances with the faster stream and can aggressively drop the slower stream's records.
