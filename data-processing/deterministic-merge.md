# Deterministic MERGE with Keys, Versions, and Ties

Reviewed 2026-11-16 against Snowflake's rolling SQL `MERGE`, `QUALIFY`, and [Scripting exception API](https://docs.snowflake.com/en/developer-guide/snowflake-scripting/exceptions). Source-checked, unexecuted: capture [`SELECT CURRENT_VERSION();`](https://docs.snowflake.com/en/sql-reference/functions/current_version) before running in a scratch schema. Assume one writer, a frozen source batch, non-null fields, and an authoritative increasing integer version per order; wall-clock arrival time is not that version. See [processing basics](./data-processing.md).

- **Reject conflicts before choosing a winner**: Validate every `(id, ver)` payload, including versions below the maximum and equal-version target rows. Arbitrarily sorting conflicting payloads conceals data corruption. The fixture deliberately rejects order 77 even though version 2 would otherwise hide its version 1 conflict.

```sql
CREATE TEMPORARY TABLE orders (id NUMBER NOT NULL, ver NUMBER NOT NULL,
                              payload VARCHAR NOT NULL);
CREATE TEMPORARY TABLE incoming LIKE orders;
INSERT INTO orders VALUES (42, 2, 'paid');
INSERT INTO incoming VALUES
    (42, 1, 'created'), (42, 2, 'paid'),
    (42, 3, 'cancelled'), (42, 3, 'cancelled'),
    (99, 1, 'created'), (99, 1, 'created'),
    (77, 1, 'created'), (77, 1, 'conflict'), (77, 2, 'paid');

EXECUTE IMMEDIATE $$
DECLARE
    invalid_batch EXCEPTION (-20001, 'Duplicate target key or version conflict');
BEGIN
    IF (EXISTS (SELECT id FROM orders GROUP BY id HAVING COUNT(*) > 1)
        OR EXISTS (
            SELECT id, ver FROM (
                SELECT id, ver, payload FROM incoming
                UNION ALL
                SELECT id, ver, payload FROM orders
            ) GROUP BY id, ver HAVING COUNT(DISTINCT payload) > 1
        )) THEN
        RAISE invalid_batch;
    END IF;
    MERGE INTO orders t
    USING (
        SELECT DISTINCT id, ver, payload FROM incoming
        QUALIFY ROW_NUMBER() OVER (PARTITION BY id ORDER BY ver DESC) = 1
    ) s ON t.id = s.id
    WHEN MATCHED AND s.ver > t.ver THEN
        UPDATE SET ver = s.ver, payload = s.payload
    WHEN NOT MATCHED THEN
        INSERT (id, ver, payload) VALUES (s.id, s.ver, s.payload);
END;
$$;
```

## Expected Outcomes

First run: exception `-20001`; target remains `(42, 2, paid)`. Resolve the known fixture error with `DELETE FROM incoming WHERE id = 77 AND payload = 'conflict';`, then rerun only the `EXECUTE IMMEDIATE` block. In production, quarantine and resolve the disputed source record rather than guessing its payload.

| Input after correction | Expected target effect |
| --- | --- |
| 42 versions 1, 2, 3, including duplicate 3 | `(42, 3, cancelled)` |
| Unmatched 99 duplicated at version 1 | One `(99, 1, created)` |
| 77 versions 1 and 2 | `(77, 2, paid)` |
| Replay the corrected batch | No changes |
| Later batch containing only `(42, 1, created)` | Remains version 3 |

- **Reduce explicitly and update forward**: After validation, [`QUALIFY`](https://docs.snowflake.com/en/sql-reference/constructs/qualify) selects the greatest version per key; identical duplicates have interchangeable payloads. The version predicate prevents delayed retries from overwriting newer state.
- **Enforce the write contract outside MERGE**: Keep [`ERROR_ON_NONDETERMINISTIC_MERGE=TRUE`](https://docs.snowflake.com/en/sql-reference/sql/merge#duplicate-join-behavior), but validate target keys and serialize competing writers. Raw unmatched source duplicates can each insert a row. `MERGE` does not enforce uniqueness, and [standard-table primary keys](https://docs.snowflake.com/en/sql-reference/constraints-overview) are not enforced. Retain a version/payload ledger if conflicts against older, already-overwritten versions must also be detected.
