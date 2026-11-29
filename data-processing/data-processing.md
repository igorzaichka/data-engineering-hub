# Data Processing

## Clean Without Losing Evidence

- Deduplicate using the business key and an authoritative source version. For order lines, use `(order_id, line_id)` and keep the greatest source sequence; an ingestion timestamp alone cannot reliably identify the newest update.
- Preserve rejected records with a reason and run ID. A missing customer key should trigger a defined quarantine or "unknown customer" rule; replacing it with an arbitrary ID hides a source problem.
- Normalize timestamps to UTC while retaining the source timezone where needed. Convert currency and units using documented rates and effective dates.

## Join and Aggregate at the Intended Grain

Joining three order lines to two payment records produces six rows. Aggregate both sides to one row per order before joining order totals, or explicitly model payment allocation. Check row counts and monetary totals before and after joins; see [data modeling](../data-modeling/README.md) and [quality checks](../data-quality/README.md).

## Make Time and Replay Explicit

- Batch jobs should read a fixed interval and produce the same result on retry. Airflow recommends partition-specific inputs and retry-safe writes in its [task guidance](https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html#creating-a-task).
- For streams, distinguish event time from arrival time. Set a lateness policy and retain replayable input for corrections beyond that window; Spark's [watermark guarantees](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html#semantic-guarantees-of-aggregation-with-watermarking) describe which late records an aggregation guarantees to include.
