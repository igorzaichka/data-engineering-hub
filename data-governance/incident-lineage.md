# Incident Lineage

Scope: OpenLineage documentation displaying version 1.55.0, reviewed 2026-11-16. The graph fixture passed in Python 3.12.3 using standard libraries; it represents team-maintained incident evidence, not an OpenLineage event or collector integration.

- **Freeze the incident boundary**: Bad FX snapshot `fx-17`, effective 2026-11-15 UTC, feeds `revenue_usd` run `r` below, completed at 2026-11-16T01:05:00Z. Follow that run's actual inputs to revenue snapshot `rev-42`, partition `date=2026-11-15`; table-name traversal alone would also implicate valid partitions and earlier snapshots.
- **Separate supported metadata from captured evidence**: [OpenLineage's object model](https://openlineage.io/docs/spec/object-model/) supplies job/dataset namespace and name, run UUID, event time, and inputs/outputs. Its [dataset facets](https://openlineage.io/docs/spec/facets/dataset-facets/) include ownership, version, and subset definitions; a scheduled `nominalTime` differs from execution time. Confirm what each integration actually emits. Dashboard refresh bindings, incident status, acknowledgment, manual exports, and last-verified timestamps need team capture; use a catalog or [custom facets](https://openlineage.io/docs/spec/facets/) with a project prefix, `_producer`, and immutable `_schemaURL` when emitting extensions.
- **Derive a scoped contact list**: The fixture identifies `rev-42` and two refreshed dashboards: Revenue Daily / Finance Analytics and Regional Margin / Commercial BI. Customer Health / CRM Analytics reads only customers and remains outside this observed impact. Prepare an incident notice containing run, version, partition, refresh time, incorrect metric, workaround, and next update; the fixture sends nothing.
- **Label uncertainty before clearance**: An unregistered spreadsheet export or stale dashboard binding means unknown coverage, not evidence of safety. Ask owners to reconcile query history and exports against refresh evidence; record confidence and acknowledgments. After correcting FX, validate the replacement partition and both dashboard refreshes before closure; retain the original graph for audit. Link responsibilities to the [data contract](data-contracts.md).

## Local impact fixture

Run the Python block locally. Every dataset key includes namespace, name, version, and partition; dashboard keys identify specific refreshed copies. Expected output lists exactly the three affected assets below; the previous partition and customer report are excluded by assertions. This checks graph traversal only, without querying an engine or lineage service.

```python
def dataset(name, version, partition):
    return ("warehouse://prod", name, version, partition)

bad = dataset("fx", "fx-17", "date=2026-11-15")
r = ("job://prod", "revenue_usd", "123e4567-e89b-42d3-a456-426614174000",
     "2026-11-16T01:05:00Z")
revenue = dataset("revenue", "rev-42", "date=2026-11-15")
previous = dataset("revenue", "rev-41", "date=2026-11-14")
daily = ("bi://prod", "Revenue Daily", "2026-11-16T02:00:00Z")
margin = ("bi://prod", "Regional Margin", "2026-11-16T02:10:00Z")
customers = dataset("customers", "cust-9", "all")
health = ("bi://prod", "Customer Health", "2026-11-16T02:00:00Z")
edges = [(bad, r), (r, revenue), (revenue, daily), (revenue, margin),
         (customers, health)]
owners = {revenue: "Revenue Engineering", daily: "Finance Analytics",
          margin: "Commercial BI", health: "CRM Analytics"}

seen, pending = {bad}, [bad]
while pending:
    upstream = pending.pop()
    for source, target in edges:
        if source == upstream and target not in seen:
            seen.add(target)
            pending.append(target)

affected = {asset: owner for asset, owner in owners.items() if asset in seen}
assert set(affected) == {revenue, daily, margin}
assert previous not in seen and health not in seen
for asset, owner in sorted(affected.items(), key=lambda item: item[0][1]):
    print(f"{asset[1]} -> {owner}")
# Regional Margin -> Commercial BI
# Revenue Daily -> Finance Analytics
# revenue -> Revenue Engineering
```
