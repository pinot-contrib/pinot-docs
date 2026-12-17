---
description: Understand the differences between the single-stage engine (SSE) and multi-stage engine (MSE) and when to use each.
---

# Query Engines (SSE vs MSE)

Pinot ships two supported query engines. The **single-stage engine (SSE)** uses a scatter-gather model and is the default for simple analytic queries. The **multi-stage engine (MSE)** supports distributed joins, window functions, subqueries, set operations, and many advanced SQL operations, including `GROUPING SETS`, `ROLLUP`, `CUBE`, `GROUPING()`, and `GROUPING_ID()`.

SSE is the default because it has lower overhead for the most common Pinot workloads; that default does not imply that MSE is experimental. MSE is Pinot's supported engine for queries that require relational operators beyond simple scatter-gather execution.

{% hint style="info" %}
**Timeline:** MSE was first introduced as an experimental feature (the "v2 query engine") in Pinot 0.11.0 and became production-ready in Pinot 1.0.0. Subsequent releases added null handling (1.1.0), performance improvements, and features such as [Lite Mode](multi-stage-query/multistage-lite-mode.md) (1.4.0). You may still see references to "v1" and "v2" in configuration properties such as `useMultistageEngine`.
{% endhint %}

## Quick decision

| If your query needs… | Use | Why |
| --- | --- | --- |
| Basic filtering, projection, aggregation | SSE | Lowest overhead; simple scatter-gather model |
| `GROUP BY GROUPING SETS`, `ROLLUP`, `CUBE`, `GROUPING()`, or `GROUPING_ID()` | SSE or MSE | Supported by both engines; use MSE when the query also needs multi-stage features |
| [SQL joins](joins.md) | MSE | Supports distributed joins, including [`FULL OUTER JOIN`](joins.md#full-join), between fact and dimension tables or two fact tables |
| Window functions | MSE | Window functions require multi-stage execution |
| Colocated or partitioned joins | MSE | Pinot can [partition inputs at query time](multi-stage-query/join-strategies/query-time-partition-join-strategy.md) or use [colocation](multi-stage-query/join-strategies/colocated-join-strategy.md) to reduce data movement |
| Fact-to-dimension enrichment | MSE | A [lookup join](multi-stage-query/join-strategies/lookup-join-strategy.md) against a [dimension table](../ingestion/batch-ingestion/dim-table.md) runs without shuffling the fact table |
| Joins, subqueries, or window functions at high QPS over bounded data | MSE with [Lite Mode](multi-stage-query/multistage-lite-mode.md) | Scatter-gather execution with a cap on rows per leaf stage |
| Complex operator trees or advanced SQL | MSE | Built for distributed query planning |

## Single-stage engine (SSE)

The single-stage engine uses a scatter-gather execution model. The broker receives a query, fans it out to the relevant servers, each server processes its local segments, and the broker merges the partial results.

![](<../../.gitbook/assets/Multi-Stage-Pinot-Query-Engine-v1 (2).png>)

*Single-stage query engine (SSE)*

**Choose SSE when:**

- The query is a plain scatter-gather read over one or more tables
- You only need functions available in both engines
- You want the lowest conceptual and operational overhead

SSE is the default fit for the most common Pinot workloads: filter, project, group, and aggregate.

### Grouping sets

`GROUPING SETS`, `ROLLUP`, `CUBE`, `GROUPING()`, and `GROUPING_ID()` execute on both engines. To run them
on MSE, set `useMultistageEngine=true`. See [GROUP BY](sql-reference.md#group-by) for syntax, limits, and
MSE-specific restrictions.

During a rolling upgrade, existing queries that do not use grouping sets remain wire-compatible. Use grouping-set
queries only after all servers are upgraded. Older servers do not understand the grouping-set request metadata and
can return an error or incorrect result.

## Multi-stage engine (MSE)

The multi-stage engine decouples the data exchange layer from the query engine layer. It breaks queries into multiple sub-plans ("stages") that run across different sets of servers.

![](<../../.gitbook/assets/Multi-Stage-Query-Engine-2 (2).png>)

*Multi-stage query execution model*

**Choose MSE when:**

- You need `JOIN`, window functions, subqueries, or grouping sets with other multi-stage features
- You need distributed query execution with intermediate stages
- You are running complex ANSI SQL

**Workloads better served by SSE or external query engines:**

- Simple scatter-gather queries (filter, aggregate, top-K): SSE handles these with lower overhead.
- Large-scale, long-running queries that scan entire datasets without selective filters: MSE keeps intermediate results in memory (see [Memory model](#memory-model)).
- Heavy ETL-style joins across many large tables: consider an external engine such as Trino or Spark for batch-oriented workloads.

### How queries are processed

Pinot breaks the query into [stages](multi-stage-query/understanding-stages.md) connected in a tree structure:

1. **Leaf stages**: run on the servers that host the table's segments. They scan, filter, project, and partially aggregate data, then send the results to the next stage.
2. **Intermediate stages**: process data received from other stages, for example joins, final aggregations, window functions, and sorts.
3. **Root stage**: runs on the broker and returns final results to the client.

Each stage is assigned a parallelism level, and multiple workers execute that stage in parallel.

### What MSE keeps from the single-stage engine

MSE does not replace Pinot's segment-level execution; it builds on it. A leaf stage is executed by a [leaf operator](multi-stage-query/operator-types/leaf.md) that compiles the leaf part of the plan into a single-stage query and runs it on the server's segments. As a result:

- **Indexes apply in the leaf stage.** Filters, projections, and aggregations pushed down to the leaf stage can use the same indexes and optimizations as SSE, including inverted, sorted, and range indexes. Filters that are *not* pushed down are evaluated in intermediate stages, which have no access to segments or indexes. See [how to know if indexes are used](multi-stage-query/operator-types/filter.md#how-to-know-if-indexes-are-used).
- **Segment pruning applies in the leaf stage.** Servers prune segments as they do for SSE. Brokers also prune segments and servers before dispatching leaf stages when [broker pruning](query-execution-controls/query-options.md#broker-pruning) is enabled, which is the default. This includes the inputs of [colocated joins](multi-stage-query/join-strategies/colocated-join-strategy.md). See [Segment Pruning](../../operate-pinot/tuning/segment-pruning.md).
- **Write join queries so filters reach the leaf stage.** Filter each table before joining, project only the columns you need, and check the plan with [`EXPLAIN PLAN FOR`](multi-stage-query/explain-plan-1.md). A filter that appears above a `PinotLogicalExchange` in the plan was not pushed down. See [Optimizing Joins](multi-stage-query/optimizing-joins.md).

### Joins and data movement

Moving rows between servers is what makes a join more expensive than a single-table query. Pinot offers several [join strategies](multi-stage-query/join-strategies/README.md). Choose one based on how your tables are laid out:

| Strategy | Shuffle | When it applies | How to use it |
| --- | --- | --- | --- |
| [Lookup join](multi-stage-query/join-strategies/lookup-join-strategy.md) | None | The right side is a [dimension table](../ingestion/batch-ingestion/dim-table.md) replicated to every server | `joinOptions(join_strategy='lookup')` hint |
| [Colocated join](multi-stage-query/join-strategies/colocated-join-strategy.md) | None | Both tables are partitioned on the join key with the same partition function and their partitions are colocated | Opt-in by broker config or query option |
| [Query-time partition join](multi-stage-query/join-strategies/query-time-partition-join-strategy.md) | Both sides, by join key: about `count(left) + count(right)` rows | Equi-joins between tables without compatible partitioning | Chosen by the planner |
| [Random + broadcast join](multi-stage-query/join-strategies/random-+-broadcast-join-strategy.md) | Right side copied to every worker: up to `count(left) + count(right) × workers` rows | Joins without an equality condition, or when the right side is much smaller than the left | Chosen by the planner when no partitioned strategy applies; can be requested with `joinOptions(join_strategy='dynamic_broadcast')` or distribution hints |

For low-latency joins on large fact tables, design the tables so a lookup or colocated join applies. Strategies that shuffle data scale out, but they add network transfer and memory use in proportion to the rows that cross the network. Always filter before the join.

### Latency and concurrency

MSE has more per-query overhead than SSE: the broker plans the query, dispatches stages to workers, and stages exchange data through in-memory or gRPC mailboxes. The overhead depends on the query shape:

- Queries with no shuffle, such as lookup joins, colocated joins, and single-table queries, stay closest to SSE latency.
- Queries that shuffle data pay for the transfer of every row that crosses the network. Their latency grows with the size of the filtered inputs.
- For high-QPS workloads that need MSE features over bounded data, [Lite Mode](multi-stage-query/multistage-lite-mode.md) runs MSE in a scatter-gather style and caps the rows that each leaf stage returns.

Measure each query's latency with [stage stats](multi-stage-query/understanding-stage-stats.md) before you put it into production. Use [workload isolation](../../operate-pinot/production-guides/run-multi-stage-engine-in-production.md#workload-isolation) so heavy joins don't compete with latency-sensitive traffic.

### Memory model

MSE keeps intermediate data in memory and does not spill to disk. This includes join hash tables and the data waiting in mailboxes. A query whose intermediate results do not fit in memory fails instead of slowing down. Pinot provides guardrails so that such a query fails quickly and predictably instead of affecting the rest of the cluster:

- `maxRowsInJoin` caps the size of a join's hash table and its output. The default is 1,048,576 rows. With the default `joinOverflowMode=THROW`, a query that exceeds the cap fails. With `BREAK`, it returns partial results and reports that the limit was reached. See [join hints](multi-stage-query/operator-types/hash_join.md#hints).
- Query timeouts, thread limits, quotas, and workload isolation bound the resources that any single query can use.

Size joins so that the build side of each hash join (the right input) is the smaller, filtered relation. For guardrail settings and capacity guidance, see [Run the Multi-Stage Engine in Production](../../operate-pinot/production-guides/run-multi-stage-engine-in-production.md).

### Choosing a join approach

MSE is the most general way to join data in Pinot. It supports distributed joins between tables of any type, with no changes to your ingestion pipeline. Start with an MSE join, and use a more specific approach when your tables or workload call for it:

| Order | Approach | Use when |
| --- | --- | --- |
| 1. Default | MSE join | You join fact tables with each other or with large dimension tables. Filter each input first, and use a [colocated join](multi-stage-query/join-strategies/colocated-join-strategy.md) if the tables are partitioned on the join key. Otherwise, the planner chooses a strategy such as a [query-time partition join](multi-stage-query/join-strategies/query-time-partition-join-strategy.md) |
| 2. If a dimension table exists | MSE [lookup join](multi-stage-query/join-strategies/lookup-join-strategy.md) | The right side is a [dimension table](../ingestion/batch-ingestion/dim-table.md) replicated to every server. The join runs in MSE without shuffling the fact table |
| 3. Fallback | Denormalize at ingestion, for example with a stream processor | An MSE join can't meet your latency or concurrency target, and the joined attributes rarely change |
| 3. Fallback | External engine such as Trino or Spark | You run batch or ETL-style joins that scan most of several large tables, or whose intermediate results don't fit in memory |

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

For operational guidance on resource planning, guardrails, and known limitations when running MSE in production, see [Run the Multi-Stage Engine in Production](../../operate-pinot/production-guides/run-multi-stage-engine-in-production.md).

{% embed url="https://www.youtube.com/watch?v=wbo_vPVIBkA" fullWidth="false" %}
Apache Pinot 1.0 Multi-Stage Query Engine overview
{% endembed %}
