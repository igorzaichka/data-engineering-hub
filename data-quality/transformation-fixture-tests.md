# Transformation Fixture Tests

Reviewed 2026-11-16. Source-checked target: Python 3.12, [dbt-core 1.12.7](https://pypi.org/project/dbt-core/1.12.7/), [dbt-postgres 1.11.0](https://pypi.org/project/dbt-postgres/1.11.0/), PostgreSQL 18. Commands and PostgreSQL SQL below were not executed here; expected outcomes are acceptance criteria, not observed results.

- **Test candidates and persisted state separately**: dbt [unit tests](https://docs.getdbt.com/docs/build/unit-tests#unit-testing-incremental-models) check rows supplied to materialization; they do not check final `MERGE` results. Use [macro overrides](https://docs.getdbt.com/reference/resource-properties/unit-test-overrides) to exercise both branches, then run an integration replay against PostgreSQL.
- **Order by source authority**: `seq` increases per line; conflicting equal-sequence rows fail upstream. Quarantine null keys before this model; the null fixture verifies exclusion. Retain history for rebuilds.
- **Select corrections by version**: Event date can move backwards. Comparing it with the target maximum loses late corrections; compare each key's source sequence instead. This example assumes no deletes; add deletion fixtures before adopting tombstones.

## Scratch Project Fixtures

In a scratch dbt project with a PostgreSQL profile, install `python -m pip install dbt-core==1.12.7 dbt-postgres==1.11.0` in an isolated environment. Use default paths. Save as `seeds/input_lines.csv`:

```csv
order_id,line_id,seq,event_day,cents
1,1,1,2026-03-10,1000
1,1,2,2026-03-09,1200
2,1,1,2026-03-11,2000
2,1,1,2026-03-11,2000
,1,1,2026-03-11,9000
```

Save as `models/current_lines.sql`, using PostgreSQL's supported dbt [`merge` strategy](https://docs.getdbt.com/docs/build/incremental-strategy):

```sql
{{ config(materialized='incremental', incremental_strategy='merge',
          unique_key=['order_id', 'line_id']) }}
with ranked as (
  select *, row_number() over (
    partition by order_id,line_id order by seq desc
  ) as rn
  from {{ ref('input_lines') }}
  where order_id is not null and line_id is not null
), candidates as (
  select order_id,line_id,seq,event_day,cents from ranked where rn=1
)
select c.* from candidates c
{% if is_incremental() %}
where not exists (
  select 1 from {{ this }} t
  where t.order_id=c.order_id and t.line_id=c.line_id and t.seq>=c.seq
)
{% endif %}
```

Save as `models/current_lines.yml`. Both expected sets exclude duplicates/nulls; the unchanged target line must survive integration despite absence from candidates.

```yaml
version: 2
unit_tests:
  - name: lines_full
    model: current_lines
    overrides:
      macros:
        is_incremental: false
    given:
      - input: ref('input_lines')
        rows: &batch
          - {order_id: 1, line_id: 1, seq: 1, event_day: '2026-03-10', cents: 1000}
          - {order_id: 1, line_id: 1, seq: 2, event_day: '2026-03-09', cents: 1200}
          - {order_id: 2, line_id: 1, seq: 1, event_day: '2026-03-11', cents: 2000}
          - {order_id: 2, line_id: 1, seq: 1, event_day: '2026-03-11', cents: 2000}
          - {order_id: null, line_id: 1, seq: 1, event_day: '2026-03-11', cents: 9000}
    expect:
      rows: &expected
        - {order_id: 1, line_id: 1, seq: 2, event_day: '2026-03-09', cents: 1200}
        - {order_id: 2, line_id: 1, seq: 1, event_day: '2026-03-11', cents: 2000}
  - name: lines_incremental
    model: current_lines
    overrides:
      macros:
        is_incremental: true
    given:
      - input: ref('input_lines')
        rows: *batch
      - input: this
        rows:
          - {order_id: 1, line_id: 1, seq: 1, event_day: '2026-03-10', cents: 1000}
          - {order_id: 3, line_id: 1, seq: 1, event_day: '2026-03-10', cents: 3000}
    expect:
      rows: *expected
```

## Verification and Failure Injection

Create the parent and empty target first. With the model above, the final command is expected to pass both unit tests (exit 0).

```sh
dbt seed --select input_lines --full-refresh
dbt run --select current_lines --empty --full-refresh
dbt test --select "current_lines,test_type:unit"
```

Replace the incremental `where not exists (...)` clause temporarily with `where c.event_day > (select max(event_day) from {{ this }})`. Run the same `dbt test` command: expect `lines_incremental` to fail (exit 1), missing order 1's March 9 correction. Restore the clause and rerun: expect both tests to pass. Keep this failure injection in the scratch project.

For integration, replace the seed with this initial state, run `dbt seed --select input_lines --full-refresh` and `dbt run --select current_lines --full-refresh`, restore the five-row batch CSV, then seed again and run `dbt run --select current_lines` twice. Never full-refresh the target during those two replay runs.

```csv
order_id,line_id,seq,event_day,cents
1,1,1,2026-03-10,1000
3,1,1,2026-03-10,3000
```

Query the target schema after each replay: `select order_id,line_id,seq,cents from current_lines order by order_id,line_id;`. Expected: `(1,1,2,1200),(2,1,1,2000),(3,1,1,3000)`; three unique keys, 6,200 cents, no null keys, identical on replay. Extend with the [quality checklist](data-quality-best-practices.md).
