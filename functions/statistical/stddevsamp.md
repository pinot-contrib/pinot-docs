---
description: This section contains reference documentation for the STDDEVSAMP function.
---

# STDDEVSAMP

Returns the sample standard deviation of values in a group as `Double`. This is the square root of the sample variance (using Bessel's correction).

From Apache Pinot 1.7.0, `STDDEV` is an alias for `STDDEV_SAMP` ([#20414](https://github.com/apache/pinot/pull/20414)), as in PostgreSQL, Trino and Calcite. MySQL's `STDDEV` is the population standard deviation, so use [`STDDEV_POP`](stddevpop.md) for that.

## Signature

> STDDEVSAMP(colName)

## Usage Examples

These examples are based on the [Batch Quick Start](../../basics/getting-started/quick-start.md#batch-processing).

```sql
select STDDEVSAMP(hits) AS value
from baseballStats
WHERE hits > 0
```

| value             |
| ----------------- |
| 35.13680          |
