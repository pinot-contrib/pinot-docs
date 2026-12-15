---
description: >-
  This section contains reference documentation for the least function.
---

# least

Returns the smaller of two values. This is a polymorphic function that preserves the input numeric type.

## Signature

least(col1, col2)

| Argument | Type                                    | Description |
| -------- | --------------------------------------- | ----------- |
| `col1`   | INT, LONG, FLOAT, DOUBLE, BIG_DECIMAL  | First value |
| `col2`   | INT, LONG, FLOAT, DOUBLE, BIG_DECIMAL  | Second value|

Returns the same numeric type as the inputs (or the wider type if inputs differ).

In the multi-stage query engine, fractional `DECIMAL(p, s)` operands with `s > 0` and `p <= 30` count as `DOUBLE` for return-type inference. For example, `least(CAST(col1 AS DOUBLE), 1.0)` returns `DOUBLE`, not `BIG_DECIMAL`. Scale-zero decimals and fractional decimals with precision above 30 do not use this rule.

## Usage Examples

```sql
SELECT least(10, 5) AS value
FROM myTable
```

| value |
| ----- |
| 5     |

```sql
SELECT least(10.5, 10.3) AS value
FROM myTable
```

| value |
| ----- |
| 10.3  |

```sql
SELECT least(100, 50L) AS mixed_int_long, least(3.14F, 2.71F) AS float_least, least(3.14, 2.71) AS double_least
FROM myTable
```

Returns INT/LONG, FLOAT, DOUBLE respectively (preserving input type or the wider type).
