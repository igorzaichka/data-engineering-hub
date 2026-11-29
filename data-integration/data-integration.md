# Data Integration

Choose change detection separately from delivery: incremental loads can run in batches; a streaming feed can still contain duplicates or arrive late.

## Choose an Extraction Pattern

- **Snapshot**: For a small reference table without change tracking, load a full snapshot into staging, validate it, then publish atomically. Avoid truncating the live table before extraction succeeds.
- **Watermark**: Use a reliable modification column for inserts and updates. An increasing ID alone misses updates. Microsoft's [incremental-load example](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-portal) stores a checkpoint and advances it after copying.
- **Change data capture (CDC)**: Use a supported feed when deletes or ordered changes matter. Check snapshot consistency and log retention; an expired cursor needs recovery. A [timestamp watermark misses hard deletes](https://learn.microsoft.com/en-us/fabric/data-factory/incremental-copy-job#when-to-use-watermark-based-incremental-copy).

## Example: Hourly Orders Load

1. Read the successful checkpoint and capture a fixed upper bound.
2. Extract `(last_checkpoint, upper_bound]` into run-specific staging.
3. Deduplicate by order ID and source version; validate affected rows and totals.
4. Commit newer versions to the target, then advance the checkpoint. Use a transaction or validated-version switch for publication; retry ranges safely.

This assumes changes become visible in watermark order. For delayed commits or backdated updates, use an overlap window plus reconciliation, or CDC; a fixed window cannot capture arbitrarily late changes.

## API and File Sources

- Follow every page/cursor; honor the provider's retry and rate-limit rules. Use supported batch endpoints instead of per-row requests.
- Track file identity/version, ingestion time, source keys, and deletion flags. Do not append a retried file twice.

See [source limitations](./source-systems/README.md) and [backfill procedures](../data-operations/README.md).
