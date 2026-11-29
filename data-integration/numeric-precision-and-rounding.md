# Numeric Precision and Identifier Fidelity

Reviewed 2026-11-16: one path from JSON through [Python 3.12.3](https://www.python.org/downloads/release/python-3123/) `json`/`Decimal` to PostgreSQL 18 `NUMERIC(5,2)` and `text`. The fixture exercises the parser and conversion contract locally; PostgreSQL storage expectations are source-checked, unexecuted.

- **Declare the amount contract**: Accept finite fixed-point amounts with at most six integer and six fractional digits; reject exponent notation and malformed text. Use precision 28 during this bounded calculation, then round once to scale 2 with `ROUND_HALF_UP` (nearest, ties away from zero). This fixture's approved business rule is explicit; obtain the dataset owner's approval before adopting it. [Python Decimal](https://docs.python.org/3.12/library/decimal.html#rounding-modes) defines the rounding mode and context controls.
- **Check the rounded boundary**: Target precision 5 and scale 2 allow three integer digits, from `-999.99` to `999.99`. PostgreSQL [rounds to the declared scale before checking integer digits](https://www.postgresql.org/docs/18/datatype-numeric.html#DATATYPE-NUMERIC-DECIMAL); `999.995` therefore overflows after rounding. Reject both pre-existing overflow and rounding overflow before loading; avoid an intermediate float or another rounding step.
- **Preserve opaque identifiers**: Require JSON strings and store them as `text`: `"00123"` stays `00123`, and `"9007199254740993"` stays `9007199254740993`. [RFC 8259 section 6](https://www.rfc-editor.org/rfc/rfc8259.html#section-6) identifies the interoperable integer interval as `[-(2**53)+1, (2**53)-1]`. A binary64 parse outside that interval may already lose identity; casting the damaged value cannot recover its original digits.
- **Separate missing from rejected**: Only source JSON `null` produces status `missing` and a target SQL `NULL`. Keep the raw envelope, status and reason for every row; route `rejected` rows to [quarantine](../data-quality/quarantine-and-redrive.md), and count them separately. A safe conversion returning only `NULL` would erase this distinction.

## Executable conversion fixture

Run this standard-library block with Python 3.12.3. [`json.loads`](https://docs.python.org/3.12/library/json.html#json.loads) checks the original numeric token before constructing `Decimal` and rejects non-JSON constants. An out-of-contract numeric token rejects the envelope; retain it for investigation. Quoted invalid amounts receive a per-row rejection. Bound envelope size before decoding untrusted input. Default Python integer parsing is exact; the separate negative demonstration deliberately requests `parse_int=float` to model an unsafe binary64 ingestion hop.

```python
import json
import re
from collections import Counter
from decimal import (Context, Decimal, DivisionByZero, FloatOperation,
                     InvalidOperation, Overflow, ROUND_HALF_UP, localcontext)

CTX = Context(prec=28, rounding=ROUND_HALF_UP, Emin=-99, Emax=99,
              traps=[InvalidOperation, DivisionByZero, Overflow, FloatOperation])
FIXED = re.compile(r"-?(?:0|[1-9][0-9]{0,5})(?:\.[0-9]{1,6})?")

def reject_constant(token):
    raise ValueError("non-JSON constant: " + token)

def parse_number(token):
    if not FIXED.fullmatch(token):
        raise ValueError("numeric token outside fixed-point contract")
    return Decimal(token)

def amount(raw):
    if raw is None:
        return "missing", None, "source_null"
    if not isinstance(raw, (str, Decimal)) or not FIXED.fullmatch(str(raw)):
        return "rejected", None, "invalid_fixed_point"
    with localcontext(CTX):
        exact = Decimal(raw)
        if abs(exact) >= Decimal("1000"):
            return "rejected", None, "outside_range"
        rounded = exact.quantize(Decimal("0.01"))
        if abs(rounded) >= Decimal("1000"):
            return "rejected", None, "rounded_overflow"
        return "valid", format(rounded, ".2f"), "ok"

raw_batch = '''[
  {"id":"00123","amount":"0.10"},
  {"id":"9007199254740993","amount":0.20},
  {"id":"C","amount":"1.235"},
  {"id":"D","amount":"-1.235"},
  {"id":"E","amount":"999.99"},
  {"id":"F","amount":"999.995"},
  {"id":"G","amount":"1000"},
  {"id":"H","amount":"bad"},
  {"id":"I","amount":null}
]'''
rows = json.loads(raw_batch, parse_float=parse_number, parse_int=parse_number,
                  parse_constant=reject_constant)
assert all(isinstance(r["id"], str) and r["id"] for r in rows)
# Retain raw_batch alongside these per-row results in production.
results = [(r["id"], *amount(r["amount"])) for r in rows]
assert [r[2] for r in results[:5]] == ["0.10", "0.20", "1.24", "-1.24", "999.99"]
assert [r[3] for r in results[5:]] == [
    "rounded_overflow", "outside_range", "invalid_fixed_point", "source_null"]
counts = Counter(r[1] for r in results)
assert counts == {"valid": 5, "missing": 1, "rejected": 3}
landing = [(r[0], r[2]) for r in results if r[1] != "rejected"]
assert landing[:2] == [("00123", "0.10"), ("9007199254740993", "0.20")]
assert landing[-1] == ("I", None)
with localcontext(CTX):
    total = Decimal(landing[0][1]) + Decimal(landing[1][1])
    assert str(total) == "0.30"
damaged = json.loads('{"id":9007199254740993}', parse_int=float)["id"]
assert int(damaged) == 9007199254740992
assert str(int(damaged)) != "9007199254740993"
assert Decimal(damaged) == Decimal("9007199254740992")
print("valid=5 missing=1 rejected=3; sum=0.30; damaged_id=9007199254740992")
```

## Target expectations and publication gate

Use `CREATE TABLE payments (id text PRIMARY KEY, amount numeric(5,2));`. Send each accepted `landing` tuple through a parameterized adapter call equivalent to `INSERT INTO payments VALUES (%s, CAST(%s AS numeric(5,2)))`; bind the canonical decimal string or `None`, never a float. This SQL and adapter boundary have not been run here; validate them against the deployed driver and PostgreSQL 18 before release.

| Source amount | Status / reason | Expected target amount |
| --- | --- | --- |
| `"0.10"`, numeric `0.20` | valid / ok | `0.10`, `0.20`; exact sum `0.30` |
| `"1.235"`, `"-1.235"` | valid / ok | `1.24`, `-1.24` |
| `"999.99"` | valid / ok | `999.99` |
| `"999.995"` | rejected / rounded_overflow | No row; rounded value would be `1000.00` |
| `"1000"`, `"bad"` | rejected / outside_range, invalid_fixed_point | No row |
| `null` | missing / source_null | SQL `NULL` for ID `I` |

- **Reconcile before publishing**: Nine input identities equal five valid plus one missing plus three rejected. Six target rows include exactly one genuine `NULL`; three quarantines remain outstanding. Block a complete-publication claim until the owner resolves those rejects or approves and communicates the contract's explicit exclusion policy; scheduler success proves neither fidelity nor completeness. Apply the existing [quality gates](../data-quality/data-quality-best-practices.md).
- **Version representation changes**: Keep units, accepted lexical form, rounding and identifier encoding in the [schema rollout](../data-governance/event-schema-rollouts.md) contract. See [PySpark type representations](../data-processing/processing-tools/apache-spark/pyspark-internal-type-representations.md) for its separate runtime path; this fixture makes no Spark claim. Preserve the original raw bytes when prior systems may have rounded numbers, because downstream casts cannot reconstruct them.
