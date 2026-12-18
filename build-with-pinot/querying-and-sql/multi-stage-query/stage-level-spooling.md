---
description: Also know as reuse common expressions
---

# Stage-Level Spooling

{% hint style="warning" %}
Keep the default `auto` mode for general use. The `on` mode bypasses the planner's deadlock check and is not recommended as a broker-wide default.
{% endhint %}

## Overview [](#overview)

In the multi-stage query engine, it is common for queries to inadvertently read from the same table or execute the same join multiple times. This can happen, for example, when using `WITH` expressions or complex joins. Such redundant operations can lead to significant performance overhead, especially when dealing with large datasets or expensive operations like joins and aggregations.

To address this issue, Apache Pinot now supports **stage-level spooling**, which identifies and eliminates redundant stages in the query execution plan. This optimization ensures that equivalent stages are executed only once, reducing unnecessary computation and improving query performance, particularly on stages involving repeated table scans, joins, or aggregations.

## FAQs [](#faqs)

### How do I enable/disable this feature for specific queries? [](#q1-how-do-i-enabledisabled-this-feature-for-specific-queries)

Use `SET useSpools = 'off';` to disable spooling for a query, or `SET useSpools = 'auto';` to select the guarded mode explicitly.

### What happens if two stages are not equivalent? [](#q2-what-happens-if-two-stages-are-not-equivalent)

The query will run as usual, without any optimization.

### How can I verify if stage-level spooling is working for my query? [](#q3-how-can-i-verify-if-stage-level-spooling-is-working-for-my-query)

Use the stage stats visualizer or `EXPLAIN IMPLEMENTATION PLAN FOR` to see the query execution plan. Look for the stage ID for each send operator. If stage-level spooling is applied, you should see the same stage ID for equivalent stages.

To see the planner's decisions, add `SET spoolsFeedback = true;` before the query. The response includes `responseMetadata.spools` with the selected `mode` and a `substitutions` array. Each entry identifies the affected stages, reports its `outcome`, and includes a `reason` when available. At the broker level, the `SPOOLS_APPLIED` and `SPOOLS_REJECTED_BY_GUARD` meters count applied substitutions and those rejected by the deadlock check.

On builds that include [Apache Pinot #20517](https://github.com/apache/pinot/pull/20517), `REJECTED_REPLICATED_LEAF` means the candidate shared stage scans a table marked `is_replicated='true'`. That leaf uses the worker assignment of its receiver, so Pinot keeps separate leaf stages rather than sharing one across receivers. Stages above the replicated leaf can still be shared when the leaf keeps a single receiver. This restriction applies in both `auto` and `on` modes.

### Is this feature limited to WITH expressions? [](#q4-is-this-feature-limited-to-with-expressions)

No, it works for any query with equivalent stages, no matter how they are written.

### If a WITH expression is used twice in a query, will stage-level spooling always be applied? [](#q5-if-a-with-expression-is-used-twice-in-a-query-will-stage-level-spooling-always-be-applied)

No, the feature is only applied if the stages are equivalent after other optimizations are applied. See the limitations section for more details.

## Configuration [](#configuration)

Set the broker default with `pinot.broker.multistage.spools`. The `useSpools` query option overrides that setting:

| Mode | Behavior |
| --- | --- |
| `auto` (default) | Share an eligible equivalent stage only if it passes the planner's deadlock check. If the check rejects a proposed substitution, the planner keeps the separate stages. |
| `off` (`false`, `no`) | Do not share stages. Set this explicitly to retain the behavior of the former default. |
| `on` (`true`, `yes`) | Share eligible equivalent stages without the deadlock check. This preserves the behavior of `useSpools=true`. |

The spool mode applies only to the default multi-stage planner. Pinot ignores it when `usePhysicalOptimizer=true`.

## Example [](#example)

See the following example to understand how stage-level spooling works:

```sql
SET useSpools = false; -- disable stage-level spooling
SELECT *
FROM T1
JOIN T2 as t2first
    ON T1.col1 = t2first.col2
JOIN T2 as t2second
    ON t2first.col3 = t2second.col3
```

This query will generate the following plan:

```mermaid
flowchart BT
    J2([JOIN 2])
    J1([JOIN 1])
    S1([Scan T1])
    S2([Scan T2])
    S22([Scan T2])
    
    J2 --> J1
    S1 --> J2
    S2 --> J2
    S22 --> J1
```

When the planner can share the two scans, the plan looks like this:

```mermaid
flowchart BT
    J2([JOIN 2])
    J1([JOIN 1])
    S1([Scan T1])
    S2([Scan T2])
    
    J2 --> J1
    S1 --> J2
    S2 --> J2
    S2 --> J1
```

## Limitations [](#limitations)

### Equivalent stages [](#equivalent-stages)

In `auto` mode, detecting equivalent stages makes them candidates for spooling. The planner still checks each proposed substitution before applying it.

Two stages are considered equivalent if they:

* Have equivalent operators, such as matching filters or aggregations. Output columns normally need to match, except for eligible projections described below.
* Their children's stages are equivalent.
* Have different parents.
  * These two stages that are direct children of the same join or union are not equivalent.

These conditions are applied after most Pinot logical optimizations are done. This means that even if two stages are equivalent in the SQL sentence, they may not be equivalent in the final plan. This is very common when using `WITH` expressions, which are just syntactic sugar and are expanded into the main query before optimizations are applied.

Filter and projection pushdown can change which stages are eligible to share.

Filter pushdown is an optimization that pushes the filter deeper into the execution plan. For example, imagine a query like:

```sql
WITH with1 AS (
  SELECT col1, col2, col3, count(*) 
  FROM table1 
  GROUP BY col1, col2, col3
)
SELECT * FROM with1 as t2 
JOIN table2 as t2
ON t1.col2 = t2.col2
JOIN with1 as t3
ON t2.col3 = t3.col3
WHERE t1.col3 = 2
```

In that query, the filter `t1.col3 = 2` is defined after both joins, but given that the predicate only depends on `t1`, Pinot will push the filter and the plan will look like:

```sql
SELECT * FROM (
  SELECT col1, col2, 2, count(*) 
  FROM table1 
  WHERE col3 = 2
  GROUP BY col1, col2
) as t2 
JOIN table2 as t2
ON t1.col2 = t2.col2
JOIN (
  SELECT col1, col2, col3, count(*)
  FROM table1
  GROUP BY col1, col2
) as t3
ON t2.col3 = t3.col3
```

As you can see, in the query, both usages of the WITH expression have been expanded, and the WHERE filter has been pushed down into the first one. This makes both subqueries different, so stage-level spooling will not be applied.

Projection pushdown can give two reads of the same table different output columns. On builds that include [Apache Pinot #20405](https://github.com/apache/pinot/pull/20405), eligible stages that produce the same rows can still share a spool. For example, two stages that scan `(a, b)` and `(a, c)` can share a scan of `(a, b, c)`; the shared stage sends each receiver only the columns it needs. This works with hash, broadcast, or random distribution when the exchange is not pre-partitioned. Different filters, or a replicated leaf that would need more than one receiver, still prevent sharing.

The default multi-stage planner enables sharing across different output columns only when all servers advertise support for per-receiver projections. During a rolling upgrade, a broker that sees an older server only shares stages with matching output columns in the same order. There is no separate setting: the existing spool mode still applies.

Pinot decides to give higher priority to these optimizations than to stage-level spooling for several reasons. The main one is that these optimizations are more common and have a bigger impact on query performance. If you find use cases where you think stage-level spooling should have higher priority, please report them as a GitHub issue.

## Known issues [](#known-issues)

Here is a list of known issues that were detected during the design and early development of this feature.

### Blocks, timeouts and memory [](#blocks-timeouts-and-memory)

In some situations, a spooled stage may have parents that take a while to consume the data. During that time, the spooled stage will need to buffer the data, which can lead to memory pressure, timeouts, or other errors.

### Limited support on intermediate stages [](#limited-support-on-intermediate-stages)

Early adopters of stage-level spooling found some issues when multi-stage spooling was enabled in very large queries. Sometimes, the intermediate stages were not spooled, leading to planning time errors.

### Version support [](#version-support)

* This feature is available in Apache Pinot version **1.3.0** and later.
* The first version that can spool intermediate stages is **1.4.0**.
* Stage stats visualizer was introduced in Apache Pinot version **1.3.0**,
  * In 1.3.0, each spool is shown as a different node with the same stage ID, so the visualization is going to have the same shape of the JSON that stores the stats.
  * In **1.4.0,** the visualization spooled stages are shown as a single node with edges to the stages that read from them.

### References [](#references)

* [GitHub Issue #14196](https://github.com/apache/pinot/issues/14196): This is the GitHub issue that tracks the original design and work done to write this feature.
* [Design Document](https://docs.google.com/document/d/1HQhbpU8x4mcdt0mTEptOiu2cABNwrVUQXTh_nNB2pH8): a bit outdated but useful to understand how the feature works internally.

\
