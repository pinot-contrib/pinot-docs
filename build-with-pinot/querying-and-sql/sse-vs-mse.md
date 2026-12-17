---
description: >-
  Apache Pinot supports distributed SQL joins, including FULL OUTER JOIN, with
  the multi-stage engine. Learn when to use each query engine.
---

# Query Engines (SSE vs MSE)

**Apache Pinot supports distributed SQL joins** through its **multi-stage engine (MSE)**. Supported [join types](joins.md) include `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and [`FULL OUTER JOIN`](joins.md#full-join).

The **single-stage engine (SSE)** is the default for simple queries. It has lower overhead for filtering, grouping, and aggregating data from a single table.

## Quick decision

| If your query needs… | Use | Why |
| --- | --- | --- |
| SQL joins | MSE | MSE can join two fact tables or a fact table and a dimension table at query time |
| Window functions, subqueries, or set operations | MSE | MSE distributes work across multiple stages |
| Filtering, projection, or aggregation on one table | SSE | SSE handles these operations with lower overhead |
| `GROUPING SETS`, `ROLLUP`, `CUBE`, `GROUPING()`, or `GROUPING_ID()` | SSE or MSE | Choose MSE if the query also needs joins or other multi-stage features |

## Joins and data movement

MSE can use existing indexes and [segment pruning](../../operate-pinot/tuning/segment-pruning.md) when reading each table. For an equality join, Pinot can [partition the inputs at query time](multi-stage-query/join-strategies/query-time-partition-join-strategy.md).

If both tables are partitioned the same way on the join key and matching partitions reside on the same servers, a [colocated join](multi-stage-query/join-strategies/colocated-join-strategy.md) can avoid shuffling either input across the network.

For an outer join, moving a filter from `WHERE` to `ON` can change which unmatched rows appear in the result. See [Optimizing joins](multi-stage-query/optimizing-joins.md) for guidance on filtering and [Join strategies](multi-stage-query/join-strategies/README.md) for data distribution options.

## Single-stage engine (SSE)

The broker sends the query to the relevant servers. Each server processes its local segments, and the broker merges the partial results.

![](<../../.gitbook/assets/Multi-Stage-Pinot-Query-Engine-v1 (2).png>)

*Single-stage query engine (SSE)*

### Grouping sets

`GROUPING SETS`, `ROLLUP`, `CUBE`, `GROUPING()`, and `GROUPING_ID()` execute on both engines. To run them
on MSE, set `useMultistageEngine=true`. See [GROUP BY](sql-reference.md#group-by) for syntax, limits, and
MSE-specific restrictions.

During a rolling upgrade, existing queries that do not use grouping sets remain wire-compatible. Use grouping-set
queries only after all servers are upgraded. Older servers do not understand the grouping-set request metadata and
can return an error or incorrect result.

## Multi-stage engine (MSE)

MSE has been production-ready since Pinot 1.0.0. [Enable MSE](#how-to-enable-mse) for queries that use joins, window functions, subqueries, or set operations.

![](<../../.gitbook/assets/Multi-Stage-Query-Engine-2 (2).png>)

*Multi-stage query execution model*

### How queries are processed

MSE divides the query into [stages](multi-stage-query/understanding-stages.md). [Leaf stages](multi-stage-query/operator-types/leaf.md) read data from local segments. Intermediate stages perform operations such as joins and aggregations. The broker returns the final results.

### Null handling

Since Pinot 1.1.0, the multi-stage engine supports null handling when column-based null storing is enabled. Before 1.1.0, all columns were treated as non-nullable.

## How to enable MSE

### Option 1: Query Console

In the Pinot Query Console, select the **Use Multi-Stage Engine** checkbox.

![](<../../.gitbook/assets/pinot-query-console-multi-stage-enabled (2).png>)

*Pinot Query Console with Use Multi Stage Engine enabled*

### Option 2: Query option

Add the query option at the top of your query:

```sql
SET useMultistageEngine=true;
SELECT * FROM baseballStats LIMIT 10;
```

### Option 3: REST API

Pass the option in the JSON payload:

```bash
curl -X POST http://localhost:9000/sql -d '
{
  "sql": "select * from baseballStats limit 10",
  "trace": false,
  "queryOptions": "useMultistageEngine=true"
}'
```

## Engine support in function docs

The function index uses an engine column to indicate availability:

- `Both` — safe in either engine
- `Multi-stage only` — requires MSE
- `Varies` — depends on the specific implementation

## Running MSE in production

For memory limits, resource planning, and workload isolation, see [Run the Multi-Stage Engine in Production](../../operate-pinot/production-guides/run-multi-stage-engine-in-production.md). For queries with small, bounded inputs, see [MSE Lite Mode](multi-stage-query/multistage-lite-mode.md).

{% embed url="https://www.youtube.com/watch?v=wbo_vPVIBkA" fullWidth="false" %}
Apache Pinot 1.0 Multi-Stage Query Engine overview
{% endembed %}
