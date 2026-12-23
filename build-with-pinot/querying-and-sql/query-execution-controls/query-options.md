---
description: Query-level switches that shape execution, diagnostics, and resource use.
---

# Query Options

Query options are per-query switches that let you choose the execution engine, control runtime limits, and adjust diagnostics.

## The options that matter most

- `useMultistageEngine` selects the multi-stage engine for queries that need advanced SQL features.
- `timeoutMs` bounds how long Pinot should spend on the query.
- `clientQueryId` gives the query a stable identifier for tracking and cancellation.
- `explainPlanVerbose` asks Pinot for richer plan output.
- `maxExecutionThreads` limits concurrency for expensive queries.
- Group-by memory/accuracy knobs such as `numGroupsLimit`, `minSegmentGroupTrimSize`, `minServerGroupTrimSize`, and `accurateGroupByWithoutOrderBy` (see [Grouping algorithm](../grouping-algorithm.md)).

```sql
SET useMultistageEngine = true;
SET timeoutMs = 5000;
SET clientQueryId = 'query-2026-03-24-001';
SELECT city, COUNT(*)
FROM stores
GROUP BY city
LIMIT 10;
```

## Option names

Documented keys use **canonical camelCase** (for example `timeoutMs`, `useMultistageEngine`, `minSegmentGroupTrimSize`). Pinot resolves recognized option names **case-insensitively** to those canonical forms when parsing `SET` / `OPTION` clauses, so `SET timeoutms = 5000` is treated like `timeoutMs`.

Prefer the canonical names from the table below. For data queries, the cluster-level `pinot.broker.query.option.validationMode`
controls unknown keys supplied through SQL `SET` statements or the legacy `OPTION(...)` clause. Its default `NONE`
preserves them for compatibility; `WARN` logs unknown keys, and `REJECT` fails the query. A close typo can produce a
suggestion for the recognized option, such as `timeoutMs`. SQL queries also cannot set the internal
`rlsFilters*` options; the broker adds row-level-security options after parsing when required.

This validation is specific to the SQL DQL path. Free-form options remain backward compatible in the REST/JSON
`queryOptions` field, and DML `SET` properties such as `INSERT INTO FILE` task settings remain free-form. If an
integration relies on a custom option name, send it through the request's `queryOptions` field instead of placing it in
the SQL text.

For default `LIMIT` behavior, group-by tail trim, and `ORDER BY` vs unordered group-by, see [Querying Pinot](../querying-pinot.md#group-by-quirks-default-limit-trimming-order-by).

## SQL option policies

Operators can change `pinot.broker.query.option.validationMode` and `pinot.broker.query.option.legacySyntaxMode` through the [cluster config API](../../../reference/configuration-reference/cluster.md#update-cluster-configs). Both apply to running brokers without a restart. The former accepts `NONE` (default), `WARN`, or `REJECT` for unknown SQL option names on data queries. The latter accepts `ALLOW` (default), `IGNORE`, or `REJECT` for the legacy `OPTION(key=value)` suffix on all statement types, including DML. `REJECT` directs callers to use SQL `SET` instead. During a rolling upgrade, wait until every broker supports `legacySyntaxMode` before setting `IGNORE` or `REJECT`; older brokers continue applying the suffix.

For a request gateway that must prevent SQL text from overriding trusted request options, pass `sqlOptionsMode` in the request's `queryOptions` (REST) or gRPC metadata. `ALLOW` (default) merges SQL `SET` and legacy `OPTION(...)` values over request options, `IGNORE` drops SQL-embedded options, and `REJECT` returns `QUERY_VALIDATION` with the offending keys. For example, a REST request can include `"queryOptions": "sqlOptionsMode=IGNORE;timeoutMs=5000"` alongside its `sql` string. The mode is **not** honored when supplied inside the SQL itself. An invalid mode fails with `QUERY_VALIDATION`, even if the SQL contains no options.

## Resolve GROUP BY aliases before columns

In the multi-stage engine, `SET preferSelectAliasInGroupBy = true;` makes an unqualified name in `GROUP BY` resolve to a matching `SELECT` alias before an input column with the same name. By default, the input column wins. Qualify the input column with its table alias if you want to refer to that column explicitly.

The option changes resolution only when the alias would otherwise be shadowed by a column. An alias with no conflicting column, such as `UPPER(col1) AS u` followed by `GROUP BY u`, resolves normally with or without the option. If a conflicting alias that uses another `SELECT` alias or a `JOIN ... USING` column still fails to compile, use a distinct alias that does not match an input column.

The broker can set the default with `pinot.broker.multistage.prefer.select.alias.in.group.by` (default `false`). An explicit query option overrides that default. For multi-stage requests to the controller's `/sql` endpoint that omit the option, the controller can retry compilation with alias preference to find the referenced tables. The retry does not change the option sent to the broker; the broker applies its own default.

## AND restriction pushdown

`andRestrictionPushdownMode` controls whether an AND filter passes its candidate rows to the remaining filters so they can do less work. The per-query option overrides the server setting `pinot.server.query.executor.and.restriction.pushdown.mode`.

- `NEVER` (default): disables restriction pushdown for queries without row-level security.
- `AUTO`: materializes the restricted filter result for aggregation and group-by queries with a positive `LIMIT`, excluding `DISTINCT`. It leaves pushdown off for other queries without row-level security.
- `ALWAYS`: materializes the restricted filter result regardless of query shape. This can add work to queries that would otherwise stop at their limit.
- `STREAMING`: evaluates eligible filters incrementally for unordered selections with a positive, finite `LIMIT`. Pinot materializes the restricted result if the query or execution path does not support incremental evaluation.

```sql
SET andRestrictionPushdownMode = 'AUTO';
SELECT COUNT(*) FROM events WHERE tenantId = 42 AND (status = 'error' OR message LIKE '%timeout%');
```

When a row-level security filter applies, Pinot always restricts the rows before evaluating the user filter. `NEVER`, `AUTO`, and `STREAMING` can evaluate a single eligible `WHERE` predicate incrementally; other queries materialize the restricted result. None of these modes disables row-level security.

During a rolling upgrade, wait until all servers that can receive the query support `STREAMING` before selecting it. Older servers reject this value.

## Dictionary evaluation for expression filters

On builds that include [Apache Pinot #20464](https://github.com/apache/pinot/pull/20464), a server can evaluate an eligible filter expression once per dictionary value instead of once per candidate row. Opt in for one query:

```sql
SET expressionDictFilterMode = 'auto';
SELECT COUNT(*) FROM events WHERE BITAND(flags, 33) = 0;
```

The expression must use one single-value column with a dictionary-encoded forward index in an immutable segment. Functions must be deterministic and return null for null input. Pinot falls back to row-by-row evaluation for ineligible expressions or segments, including consuming segments and segments subject to a row-level security filter. In `auto` mode, Pinot can also keep row-by-row evaluation when another predicate in the same AND leaves few candidate rows.

| Query option | Behavior | Default |
| --- | --- | --- |
| `expressionDictFilterMode` | `off` evaluates per row; `auto` chooses the filter path when eligible. For diagnostics, `inverted` prefers an available inverted index and keeps the sorted path on sorted columns; `scan` scans dictionary IDs instead of using a sorted or inverted index when matching rows must be read. | Server setting, normally `off` |
| `expressionDictSizeThreshold` | Maximum number of dictionary values per segment eligible for this optimization. `0` disables dictionary evaluation. | Server setting, normally `10000` |

Explicit query options override the corresponding [server defaults](../../../reference/configuration-reference/server.md#server-configuration-properties).

## When to reach for options

Use query options when you want to change behavior without changing table configuration.

Typical cases include:

- lowering timeout for a user-facing request
- forcing multi-stage execution for a query that needs joins
- attaching a custom query ID for logs and cancellation
- widening or narrowing execution resources for a single query

## Where the deeper knobs live

Some query behavior is controlled by dedicated pages rather than a raw option list:

- use [Query quotas](query-quotas.md) for rate limiting
- use [Query cancellation](query-cancellation.md) when a query must be stopped
- use [Cursor pagination](query-using-cursors.md) when the result set is too large

## What this page covered

This page covered the main query-level switches, why you would set them, and which dedicated pages handle related controls.

## Next step

If you need to track or stop a query, read [Query cancellation](query-cancellation.md). If you need to shape result delivery, read [Cursor pagination](query-using-cursors.md).

## Related pages

### Late materialization for sorted ORDER BY

The single-stage sorted ORDER BY path automatically defers non-ORDER-BY output expressions until candidate rows have been selected. This can reduce projection work for wide selections with a small `LIMIT`; it does not avoid reading the ordering expressions. There is no `lateMaterializeSortedOrderBy` query option in builds containing [PR #20003](https://github.com/apache/pinot/pull/20003): it removes the earlier opt-in flag added by #19879. Remove that obsolete setting from query templates; it is not an opt-out switch.

The sorted path requires a sorted prefix of the ORDER BY expressions; only additional output expressions can be deferred. Pinot projects the ordering expressions during scanning and fetches the remaining expressions for selected document IDs. `allowReverseOrder` remains a separate control for descending iteration. This optimization can change `numEntriesScannedPostFilter`, so compare scan statistics with that change in mind rather than treating them as an unchanged work estimate.

*Sources: [PR #19879](https://github.com/apache/pinot/pull/19879), [PR #20003](https://github.com/apache/pinot/pull/20003)*

- [Querying Pinot](../querying-pinot.md)
- [SQL syntax](../sql-syntax.md)
- [Query quotas](query-quotas.md)
- [Correlation IDs](query-correlation-id.md)
---
description: This document contains all the available query options
---

# Query Options

## Supported Query Options

| Key | Description | Default Behavior |
| --- | --- | --- |
| **timeoutMs** | Timeout of the query in milliseconds | Use table/broker level timeout |
| **extraPassiveTimeoutMs** | For multi-stage queries, add this many milliseconds to the passive deadline Pinot uses while waiting on upstream stages or mailbox data. This does not change the active query deadline from `timeoutMs`; it only gives passive waits more time before Pinot treats them as timed out. This overrides the broker-level `pinot.broker.extraPassiveTimeoutMs` setting for the query. | Broker level config (default `100`) |
| **enableNullHandling** | Enables advanced null handling. See [Null value support](../null-value-support.md) for more information.(since 0.11.0) | `false` (disabled) |
| **explainPlanVerbose** | Return verbose result for `EXPLAIN` query (since 0.11.0) | `false` (not verbose) |
| **useMultistageEngine** | Use multi-stage engine to execute the query (since 0.11.0) | `false` (use single-stage engine) |
| **partitionPruningPreparationThreshold** | Minimum candidate segments at which the broker prepares partition-pruning predicate IDs once for this query. Overrides `routing.partitionPruningPreparationThreshold` in the table config and `pinot.broker.partition.pruning.preparation.threshold` in cluster config. A negative value disables preparation, not partition pruning. | Table setting, then cluster setting; `32` if unset |
| **sqlOptionsMode** | Request-level policy for options embedded in SQL `SET` or legacy `OPTION(...)`: `ALLOW`, `IGNORE`, or `REJECT`. Supply in REST `queryOptions` or gRPC metadata, not in SQL. See [SQL option policies](#sql-option-policies). | `ALLOW` (SQL options override request options) |
| **useApproximateFunction** | Set `true` to rewrite eligible exact distinct-count and percentile aggregates to SMART variants, or `false` to keep them exact for this query. This overrides the table setting (single-stage only), cluster config, and broker config in both query engines. The broker response sets `approximatedResult=true` when a SMART function actually becomes approximate, not merely when rewritten. Always-approximate functions do not set this field. See [Approximate aggregate guardrail](../../../reference/configuration-reference/cluster.md#approximate-aggregate-guardrail). | Table, cluster, or broker setting; `false` if unset everywhere |
| **useMSEToFillEmptyResponseSchema** | For single-stage queries that return zero rows, try the multi-stage engine compiler to populate a more accurate empty result schema instead of relying only on table metadata or the default single-stage fallback. This overrides the broker-level `pinot.broker.use.mse.to.fill.empty.response.schema` setting for the query. If the query does not compile in the multi-stage engine, Pinot falls back to the normal empty-response schema behavior. | `false` |
| **enableMaterializedViewRewrite** | For eligible single-stage queries, control whether broker-side materialized-view rewrite is allowed for this query. The option defaults to enabled when absent; set `SET enableMaterializedViewRewrite=false` to bypass MV rewrite for one query and force the base-table path. This only matters when brokers have `pinot.broker.query.enable.materialized.view.rewrite=true`. Pinot also uses this option internally for `MaterializedViewTask` materialization queries so they always read from the base table instead of rewriting back onto an MV. | `true` |
| **maxExecutionThreads** | Maximum threads to use to execute the query. Useful to limit the resource usage for expensive queries. When the query does not set this option, Pinot first checks `pinot.server.query.executor.default.execution.threads`; if that is unset or non-positive, Pinot falls back to `pinot.server.query.executor.max.execution.threads`. | Use the query value when set. Otherwise use the server default if configured, or fall back to Pinot's legacy automatic thread selection behind `pinot.server.query.executor.max.execution.threads`. |
| **numReplicaGroupsToQuery** | When replica-group based routing is enabled, use it to query multiple replica-groups (since 0.11.0) | `1` (only query servers within the same replica-group) |
| **useFixedReplica** | Route each segment to a consistent replica for the query instead of relying on the broker's normal per-query server selection. This overrides the table-level or broker-level fixed-replica setting for the query. When replica-group based routing is enabled, Pinot still honors `numReplicaGroupsToQuery`; fixed-replica routing only makes the replica choice deterministic within each queried replica-group. | Use the table-level or broker-level fixed-replica setting; when neither is set, `false` |
| **sortAggregateLimitThreshold** | For group-by query, in case of ordering by all group keys, use sort-aggregation when query `LIMIT` is below this threshold. Under such cases, sort-aggregation allows trimming that does not affect result correctness, and is often more efficient than hash aggregation due to significantly reduced memory pressure. Example query that uses sort-aggregation: `SELECT col1, COUNT(*) FROM t1 GROUP BY col1, col2 ORDER BY col1, col2 DESC LIMIT X; `, where `X` is smaller than this threshold. | `10000` |
| **sortAggregateSingleThreadedNumSegmentsThreshold** | When sort-aggregation is used under the above cases described in `sortAggregateLimitThreshold`, use single-threaded sequential combine instead of parallel pair-wise combine when the number of segments to merge is below this threshold. | Number of CPU cores |
| **numGroupsLimit** | For group-by queries, cap how many groups each Pinot query operator keeps before it stops admitting new groups. This applies to both leaf and intermediate stages in the multi-stage engine. When the limit is reached, Pinot keeps aggregating rows for groups it has already seen and sets `numGroupsLimitReached=true` in the response metadata. See [Grouping algorithm](../grouping-algorithm.md) for the related server config and trimming behavior. | Server level config (default `100000`) |
| **numGroupsWarningLimit** | For group-by queries, set the warning threshold for the number of groups a query operator accumulates. When the threshold is reached, Pinot logs a warning and sets `numGroupsWarningLimitReached=true` in the response metadata, but continues query execution. | Server level config (default `150000`) |
| **errorOnNumGroupsLimit** | For multi-stage GROUP BY, fail instead of returning partial results when an aggregate hits its group cap. On builds that include [Apache Pinot #20515](https://github.com/apache/pinot/pull/20515), this also applies at a leaf with an aggregate at its boundary. The `error_on_num_groups_limit` aggregate hint overrides this error option for that aggregate. To change the cap itself, see [the `num_groups_limit` aggregate hint](../multi-stage-query/operator-types/aggregate.md#num_groups_limit) for leaf support and precedence over `numGroupsLimit`. | `false` |
| **allowReverseOrder** | For single-stage selection queries, allow Pinot to read a sorted segment in descending order for `ORDER BY ... DESC` instead of scanning the segment in ascending order and reordering it. This can enable early termination when the full sorted prefix of the `ORDER BY` clause is descending and the query has a small `LIMIT`. If the segment cannot provide descending blocks, or if later `ORDER BY` expressions still require additional ordering work, Pinot falls back to the normal path and can still scan the full segment. | `false` |
| **minInitialIndexedTableCapacity** | For group-by queries, set the minimum initial capacity Pinot uses when creating `IndexedTable` instances to merge grouped results. Higher values can reduce rehashing for queries with many groups, but increase memory usage for smaller queries. This query option overrides both the server-side and broker-side defaults. | `128` |
| **minSegmentGroupTrimSize** | Minimum groups to keep when trimming groups at the segment level for group-by queries. See [#configuration-parameters](../grouping-algorithm.md#configuration-parameters) | Server level config |
| **minServerGroupTrimSize** | Minimum groups to keep when trimming groups at the server level for group-by queries. See [#configuration-parameters](../grouping-algorithm.md#configuration-parameters) | Server level config |
| **serverReturnFinalResult** | For aggregation and group-by queries, ask servers to directly return final results instead of intermediate results for aggregations. Can be applied when the group key is server partitioned, i.e. the column(s) is partitioned, and all the data for a partition is served by the same server. | `true` when a single server is queried, `false` otherwise |
| **serverReturnFinalResultKeyUnpartitioned** | For group-by queries, ask servers to directly return final results instead of intermediate results for aggregations. Different from **serverReturnFinalResult**, this option should be used when the group key is not server partitioned, but the aggregated column is server partitioned. It is particularly useful for distinct count queries. When this option is enabled, server will return final results, but won't directly trim the result to the query limit. | `false` |
| **skipIndexes** | Which indexes to skip usage of (i.e. scan instead), per-column. This is useful for side-by-side comparison/debugging. There can be cases where the use of an index is actually more expensive than performing a scan of the docs which match other filters. One such example could be a low-selectivity inverted index used in conjunction with another highly selective filter. Config can be specified using url parameter format: `skipIndexes='col1=inverted,range&col2=inverted'` Possible index types to skip are: `sorted, range, inverted, H3`. To find out which indexes are used to resolve a given query, use the `EXPLAIN` query. | `null/empty` (use all available indexes) |
| **vectorNprobe** | For IVF_FLAT, IVF_PQ, and IVF_ON_DISK vector search, set how many inverted lists Pinot probes per segment before collecting ANN candidates. Higher values usually improve recall at the cost of latency. Pinot ignores this option for HNSW indexes and for the exact-scan fallback path used on segments without a vector index. See [Vector index](../../indexing/vector-index.md) for the related index configuration. | `4` for IVF_FLAT, IVF_PQ, and IVF_ON_DISK; ignored for HNSW and exact-scan fallback |
| **vectorExactRerank** | For vector search that uses an ANN index, re-score the ANN candidates with exact distance from the forward index before Pinot returns the final top-K. This improves accuracy but does not turn ANN search into a full exact scan. See [Vector index](../../indexing/vector-index.md) for the related ANN search behavior. | `true` for IVF_PQ (PQ distances are approximate by construction); `false` for HNSW and IVF_FLAT |
| **vectorMaxCandidates** | When `vectorExactRerank=true`, set how many ANN candidates Pinot retrieves before exact reranking. Pinot always uses at least `topK`, and ignores this option when exact rerank is disabled. See [Vector index](../../indexing/vector-index.md) for tuning guidance. | `topK * 10` when exact rerank is enabled |
| **vectorDistanceThreshold** | For vector similarity queries, return all results within this distance threshold instead of limiting to top-K. This enables confidence-based retrieval where all results meeting a quality threshold are returned. Applies to `VECTOR_SIMILARITY` queries; the distance function used in the WHERE clause determines which threshold is applied. See [Vector Query Execution Semantics](../vector-query-execution.md) for usage examples. | Not set (uses top-K retrieval) |
| **vectorEfSearch** | For HNSW vector search, control how many nodes the graph traversal visits (search beam width). Higher values improve recall at the cost of query latency. Typical ranges: 100–150 for low latency, 200–300 for balanced, 400–800 for high recall. Pinot ignores this option for IVF indexes and the exact-scan fallback path. Applies to both mutable (consuming) and immutable (offline) HNSW segments. See [Vector index](../../indexing/vector-index.md) for tuning guidance. | From index config (defaults to `topK` when not set) |
| **vectorUseRelativeDistance** | For HNSW vector search, toggle competitive (relative-distance) pruning during graph traversal. Disabling this (`false`) can improve recall on some data distributions at the cost of higher latency. Pinot ignores this option for non-HNSW indexes. See [Vector index](../../indexing/vector-index.md) for tuning guidance. | `true` |
| **vectorUseBoundedQueue** | For HNSW vector search, toggle the bounded top-K collector during graph traversal. Disabling this (`false`) may improve recall in certain scenarios. Pinot ignores this option for non-HNSW indexes. See [Vector index](../../indexing/vector-index.md) for tuning guidance. | `true` |
| **vectorApproximateDistance** | Let `cosineDistance` reuse approximate distances from a matching COSINE HNSW search. This can change distance values and result ordering. See [Reuse approximate cosine distances](../../indexing/vector-index.md#reuse-approximate-cosine-distances). | `false` |
| **skipPlannerRules** | Which defaultly enabled query planner rules should be disabled. This is useful when `EXPLAIN PLAN FOR` suggests a rule evaluation is taking too long or when it is known that a rule produces sub-optimal plan for the query. Currently this only applies to rules in optProgram that are mostly logical transformations. Config can be specified using rule names delimited by comma: `skipPlannerRules='FilterProjectTranspose,PruneEmptySort'` The rule name used here is consistent with the output of `EXPLAIN PLAN FOR`, which is the rule description. | `null/empty` (no defaultly enabled rules are skipped) |
| **usePlannerRules** | Which query planner rules that are disabled by default should be used. This is useful when the defaultly disabled rules could help query execution. Config can be specified using rule names delimited by comma: `usePlannerRules='AggregateJoinTransposeExtended,SortProjectTranspose'`. By default this query option applies to the built-in disabled-rule set listed in [Default Disabled Rules](../default-disabled-rules.md), but brokers can replace that set with `pinot.broker.mse.planner.disabled.rules`. If a broker replaces the built-in set and you still want a rule such as `SortProjectTranspose` to remain opt-in, include it in the broker-configured disabled list as well. At this point, Pinot does not have a cost-based optimizer and the multi-stage query engine uses Calcite's HepPlanner for query optimization. The rules that are disabled by default are those that are only helpful under certain circumstances. For a more detailed description on what these rules do and when they are helpful, please see [Default Disabled Rules](../default-disabled-rules.md). | `null/empty` (no defaultly disabled rules are used) |
| **skipUpsert** | For upsert-enabled table, skip the effect of upsert and query all the records. See [upsert.md](../../ingestion/upsert-and-dedup/upsert.md) | `false` (exclude the replaced records) |
| **upsertViewFreshnessMs** | For upsert tables using `SNAPSHOT` consistency mode, override the query-time freshness window for the upsert view. By default, Pinot uses the table's `upsertViewRefreshIntervalMs`. Smaller values can refresh the view sooner for a query, and `0` forces a refresh for every query. See [upsert.md](../../ingestion/upsert-and-dedup/upsert.md) for the table-level setting and consistency-mode details. | Use the table's `upsertViewRefreshIntervalMs` |
| **skipUpsertView** | For debugging upsert tables, bypass the consistent upsert view maintained by `SYNC` or `SNAPSHOT` consistency mode and query as if the table were using `NONE` mode. See [upsert.md](../../ingestion/upsert-and-dedup/upsert.md) for the upsert-view behavior this skips. | `false` |
| **useStarTree** | Useful to debug the star-tree index (since 0.11.0) | `true` (use star-tree if available) |
| **AndScanReordering** | [See detailed description](../../../operate-pinot/performance-optimization-configurations.md) | disabled |
| **maxRowsInJoin** | Configure maximum rows allowed in a join operation. This limit is applied to both the hash table build phase for the join's right input as well as the number of joined rows emitted after matching with the join's left input. | default value read from cluster config``pinot.query.join.max.rows `` if not set, the default will be **2^20 (1024*1024)** |
| **inPredicatePruningThreshold** | Override the maximum number of values in an `IN` predicate for which Pinot attempts value-based or bloom-filter segment pruning. Set a larger positive value to permit pruning for larger lists, or a negative value to always attempt pruning regardless of list size. This controls whole-segment pruning only: a pruner either drops a segment that contains none of the values or keeps the complete segment; row filtering still happens during query execution. | Server `inpredicate.threshold` setting (default `10`) |
| **inPredicatePreSorted** | (Only apply to STRING columns) Indicates that the values in the IN clause is already sorted, so that Pinot doesn't need to sort them again at query time | `false` (values in IN predicate is not pre-sorted) |
| **inPredicateLookupAlgorithm** | (Only apply to STRING columns) The algorithm to use to look up the dictionary ids for the IN clause values. - `DIVIDE_BINARY_SEARCH`: Sort the IN clause values and do binary search on both dictionary and IN clause values at same time to reduce the value lookups - `SCAN`: Sort the IN clause values and scan both dictionary and IN clause values to get the matching dictionary ids - `PLAIN_BINARY_SEARCH`: Do not sort the IN clause values, but directly binary search each IN clause value in the dictionary | `DIVIDE_BINARY_SEARCH` |
| **maxServerResponseSizeBytes** | The maximum size in bytes of the serialized response of each server. Single-stage queries only. See [Server response size limits](response-size-limits.md). | No limit, unless the table config or the broker config sets one. |
| **maxQueryResponseSizeBytes** | The maximum size in bytes of the serialized responses of all servers together. The broker divides this value by the number of servers. Single-stage queries only. See [Server response size limits](response-size-limits.md). | No limit, unless the table config or the broker config sets one. |
| **filteredAggregationsSkipEmptyGroups** | Set to `true` to avoid computing groups that match the main query filter but none of the aggregation-specific `FILTER (WHERE ...)` clauses. This applies to filtered aggregations referenced only by `HAVING` or `ORDER BY` as well as those projected in `SELECT`. By default, Pinot computes all groups over the rows returned by the main filter, which is standard SQL behavior. Enabling this option can improve performance when empty groups are not required and the aggregation filters are much more selective than the main filter. For example, `SELECT groupKey, COUNT(*) FROM myTable GROUP BY groupKey HAVING SUM(X) FILTER (WHERE Y = 1) > 0 OPTION(filteredAggregationsSkipEmptyGroups=true)` can use the filtered execution path without materializing groups that have no matching `Y = 1` row. The corrected single-stage behavior for filtered aggregations used only in `HAVING` or `ORDER BY` may change results from older releases that silently evaluated those aggregations without their filters; see [Apache Pinot #19437](https://github.com/apache/pinot/pull/19437). | `false` (all groups are computed by default as required by standard SQL) |
| **dropResults** | Set dropResults=true in the config to drop the resultTable from the response. Use this option to troubleshoot a customer's query (which may have sensitive data in the result) using metadata only. | `false` |
| **skipUnavailableServers** | Set skipUnavailableServers=true in the config to continue sending queries to remaining servers if dispatching a query fails. | `false` |
| **ignoreMissingSegments** | Ignore `SERVER_SEGMENT_MISSING` exceptions when a routed segment is unavailable on a server. When enabled, Pinot filters those exceptions during server execution and broker-side reduce so the query can continue. This is useful during short routing propagation windows after segment deletion or movement, but the query can succeed while silently omitting data from the missing segments. | `false` |
| **sampler** | Selects a named table sampler from the table config. Use this to run a query against a sampled subset of segments, for example `SET sampler='small'`. See [Table](../../../reference/configuration-reference/table.md#table-samplers) for the table-level configuration. | `null/empty` (normal routing, no table sampler) |
| **clientQueryId** | Set to define a [custom correlation ID](query-correlation-id.md) for a query and to [cancel queries](query-cancellation.md). | `null/empty` |
| **applicationName** | Assign the query to a named application for application-level query quotas. Use this with the [Query Quotas](query-quotas.md) APIs when you want Pinot to rate-limit queries from a specific caller or workload. If no per-application quota is configured for the name, Pinot can fall back to the global application quota default when one exists. | `null/empty` (no application name) |
| **orderByGroupKeysRewriteMode** | For single-stage queries, append missing group keys to `ORDER BY` in ascending order. `AUTO` applies when there is no `HAVING`, `LIMIT` is below `sortAggregateLimitThreshold`, and any existing sort terms are group keys. `ON` also rewrites other ordinary grouped queries; `OFF` disables the rewrite. Modes are case-insensitive; an invalid mode returns `QUERY_VALIDATION`. Grouping sets, rollups, and cubes are excluded. | Broker setting; `AUTO` if unset |
| **accurateGroupByWithoutOrderBy** | For SSE `GROUP BY ... LIMIT` that still has no `ORDER BY` or `HAVING` after the broker rewrite, keep the lexicographically smallest group keys during server and broker reduction. This does not rank by an aggregate or override `numGroupsLimit`. | `false` |
| **optimizeMaxInitialResultHolderCapacity** | For single-stage `GROUP BY`, use equality and `IN` predicates on single-value grouping columns to reduce the initial result-holder capacity. Pinot still selects the group-key holder from the columns' full cardinality product so sparse dictionary IDs and numeric overflow remain correct. Predicates on multi-value grouping columns do not reduce the bound because every value in a matching row contributes a group. | `false` |
| **traceRuleProductions** | Trace planner rule productions. Specify `SET traceRuleProductions=true` to collect and return planner rules that successfully produced new relations and the relation subtree before and after the production in time order along with rule attempt timing. Useful for debugging query planning. | `false` |
| **excludeVirtualColumns** | When you want to ignore virtual columns (those starting with $) in a query — such as a NATURAL JOIN where they shouldn't be participating in join condition matching. This option helps remove all virtual columns from the schema during query planning and execution making NATURAL JOIN successful. This is currently implemented in MSE. | `false` (virtual columns are included by default for all queries during join-match) |
| **useSpools** | Set the [stage-level spooling mode](../multi-stage-query/stage-level-spooling.md) for the default multi-stage planner: `off`, `auto` (guarded), or `on` (unguarded). | Broker configuration (defaults to `auto`) |
| **fuseBroadcastJoins** | In the default multi-stage planner, keep eligible consecutive inner equijoins in one stage when the left input is randomly distributed and each right input is broadcast. This avoids reshuffling the first join's output. The `joinOptions(fuse_broadcast_joins='true')` or `'false'` hint overrides the query option. If the effective `useSpools` mode is `on` (including `true`), Pinot keeps the joins in separate stages. | `false` |
| **leafStageWorkersPerServer** | Maximum workers for an eligible multi-stage leaf scan. Accepts `1`–`16`. Pinot can split a plain, randomly distributed offline scan when multiple segments are routed to one server. The number of workers cannot exceed the number of segments. Scans with a leaf limit or table sampling are not split. | `1` |
| **spoolsFeedback** | Include stage-sharing decisions from the default multi-stage planner in `responseMetadata.spools`. See [Stage-Level Spooling](../multi-stage-query/stage-level-spooling.md). | `false` |
| **usePhysicalOptimizer** | Enable the Physical Optimizer for the multi-stage engine (MSE). The Physical Optimizer can automatically eliminate or simplify redundant Exchanges (shuffles) for arbitrarily complex queries without requiring query hints. Must be used with `useMultistageEngine=true`. See [physical-optimizer.md](../multi-stage-query/physical-optimizer.md) for details. (introduced in 1.4.0) | `false` (disabled) |
| **sealedInListThreshold** | In MSE planning, seal `IN` and `NOT IN` lists with at least this many values while Calcite optimizes the query, then restore them. This can reduce planning time for large lists, including lists in joins and expressions. Use `SET sealedInListThreshold=0;` (or a negative value) to disable sealing for a query. Sealed lists do not participate in value-level predicate simplification across plan nodes; contradictory predicates in separate clauses may be resolved at runtime instead of during planning. Overrides broker config `pinot.broker.multistage.sealed.in.list.threshold`; controller-side planning uses the default unless this query option is set. | Broker level config (default `20`) |
| **unnestColumnPruning** | For multi-stage `UNNEST` queries on the logical planner path, prune unused passthrough columns from the `UNNEST` output, including the source array when nothing downstream references it. This can reduce row width and exchange payload size, but it makes the broker emit a smaller `UNNEST` output schema, so only enable it after all servers in the cluster support the feature. Pinot ignores this option when `usePhysicalOptimizer=true`. | Broker level config (default `false`) |
| **sortExchangeCopyThreshold** | For multi-stage `ORDER BY ... LIMIT` queries, control when Pinot pushes the sort-and-limit operation below the sort exchange so each upstream worker sends only its top rows. Pinot applies the rewrite only when the effective fetch is at or below this integer threshold. If there is no `LIMIT`, or the effective fetch is larger than the threshold, Pinot keeps the normal sort exchange plan. | Broker level config (default `10000`) |
| **inferRealtimeSegmentPartition** | For partitioned realtime tables in the multi-stage engine, infer segment partitions from realtime segment names when Pinot cannot rely on the stored segment-partition metadata. Pinot still uses the table's `segmentPartitionConfig` for the partition column, function, and partition count. If Pinot cannot infer partitions for the routed realtime segments, it falls back to unpartitioned distribution. | `false` |
| **useLiteMode** | Enable Multistage Engine Lite Mode, which runs MSE queries using a scatter-gather paradigm (like the single-stage engine) with a configurable limit on rows returned by each leaf stage instance (default 100k). This allows safe access to MSE features like window functions, subqueries, and joins at high QPS with minimal reliability risks. Requires both `useMultistageEngine=true` and `usePhysicalOptimizer=true`. See [multistage-lite-mode.md](../multi-stage-query/multistage-lite-mode.md) for details. (introduced in 1.4.0) | `false` (disabled) |
| **liteModeLeafStageLimit** | For Multistage Engine Lite Mode, override the maximum number of records a leaf stage worker is allowed to return. The value must be a positive integer. See [multistage-lite-mode.md](../multi-stage-query/multistage-lite-mode.md) for Lite Mode behavior. | Broker level config (default `100000`) |
| **liteModeLeafStageFanOutAdjustedLimit** | For Multistage Engine Lite Mode, override the fan-out-adjusted leaf-stage limit with a positive integer. Pinot divides this value by the number of workers assigned to the leaf stage and uses the quotient as the per-worker hard limit instead of `liteModeLeafStageLimit`. See [multistage-lite-mode.md](../multi-stage-query/multistage-lite-mode.md) for Lite Mode behavior. | Broker level config (disabled when unset or non-positive) |
| **runInBroker** | For Multistage Engine Lite Mode, control where Pinot runs the non-leaf stages. When `true`, Pinot runs the non-leaf stages in the broker to preserve the scatter-gather execution model. When `false`, Pinot runs the non-leaf stages on servers instead. See [multistage-lite-mode.md](../multi-stage-query/multistage-lite-mode.md) for details. | Broker level config (default `true` when Lite Mode is enabled) |
| **useLeafServerForIntermediateStage** | For multi-stage queries, use the same servers chosen for leaf stages as the workers for intermediate stages instead of selecting from all enabled servers. This helps control fanout and reduce data shuffling. If every non-replicated leaf stage is empty because all segments were pruned or the table has no data, Pinot short-circuits and runs only the broker reduce stage locally instead of dispatching an intermediate stage to all enabled servers. | `false` |
| **streamStats** | For multi-stage queries, switch broker-to-server dispatch to the streaming `SubmitWithStream` stats path instead of the legacy unary submit path. This makes per-operator stage stats more reliable on error paths and adds `streamStatsCoverage` to the response so you can see whether each stage reported completely. Only enable this after every server in the cluster supports the streaming RPC because Pinot does not fall back automatically on mixed-version clusters. | Broker level config (default `false`) |
| **inferPartitionHint** | For multi-stage joins, tell Pinot to infer partition information from the joined tables so it can use colocated execution when the table partitioning and server assignment allow it. This overrides the broker-level `pinot.broker.multistage.infer.partition.hint` setting for the query. If a scan already has a partial `tableOptions` hint, explicit `partition_key` and `partition_function` values override the inferred values and are validated against the table metadata; scans hinted with `tableOptions(is_replicated='true')` are left untouched. See [Colocated join strategy](../multi-stage-query/join-strategies/colocated-join-strategy.md) for the conditions and alternatives such as explicit `tableOptions` hints. | Broker level config (default `false`) |
| **orderedPreferredPools** | Specify a prioritized list of server pools for broker query routing, provided as a vertical bar (`\|`) separated list of pool identifiers (integers). The broker uses the list as a routing hint, attempting to route queries to the specified pools in order and falling back gracefully to other available replicas if none of the preferred pools are available. Useful for canary deployments where directing traffic to specific replica groups is desired. Currently supported for Balanced and ReplicaGroup routing strategies with Adaptive Server Selection in non-MSE mode. (introduced in 1.4.0) | `null/empty` (no pool preference; use default routing) |
| **workloadName** | Assigns the query to a named workload for CPU and memory accounting and workload budget enforcement. This works with the host-side `accounting.workload.*` controls, and when the `workload` scheduler is enabled the same option also selects the scheduler-managed workload. See [Workload-Based Query Resource Isolation](../../../operate-pinot/tuning/workload-query-isolation.md) (introduced in 1.4.0) | `null/empty` (query belongs to the default workload with no budget enforcement) |
| **isSecondaryWorkload** | Marks the query as a secondary workload query. With the `binary_workload` scheduler, secondary queries run with limited threads. With the `workload` scheduler, maps to the configured secondary workload budget. See [Workload-Based Query Resource Isolation](../../../operate-pinot/tuning/workload-query-isolation.md) (introduced in 1.4.0) | `false` |
| **enableMultiClusterRouting** | Enable multi-cluster querying (federation) to route queries across multiple Pinot clusters. Requires broker to be configured with remote cluster connections using `MultiClusterHelixBrokerStarter`, and only applies to logical tables. See [Multi-Cluster Querying](../multi-cluster-querying.md) for details. | `false` (queries only execute against local cluster) |
| **sortedSelectionMergeMode** | For single-stage selection `ORDER BY` queries, choose a streaming k-way-merge combine that emits sorted blocks incrementally instead of the default combine that merges all segment rows before returning. Accepts `OFF`, `ON`, or `AUTO` (case-insensitive). `OFF` keeps the existing combine. `ON` always uses the streaming merge, including when no segment is sorted (children then materialize their top-K eagerly, which is strictly slower than `OFF`); it is intended for benchmarking, not production. `AUTO` uses the streaming merge only when at least `sortedSelectionMergeAutoMinSortedRatio` of the queried segments are physically sorted on the leading `ORDER BY` column, decided from segment metadata alone. `ON` and `AUTO` are experimental. The merge runs single-threaded on the consumer thread, so it trades `maxExecutionThreads` worth of parallel segment processing for incremental sorted output; it only pays off when segments are physically sorted on the leading `ORDER BY` column. | `OFF`. The server-wide default cannot be changed; only `AUTO`'s ratio and the block size have server overrides (see the next two rows). |
| **sortedSelectionMergeAutoMinSortedRatio** | Minimum fraction (a number in `[0, 1]`) of queried segments that must be physically sorted on the leading `ORDER BY` column for `sortedSelectionMergeMode=AUTO` to select the streaming merge. Overrides the server config `pinot.server.query.executor.sorted.selection.merge.auto.min.sorted.ratio`. | Server config value, or `0.8` if unset |
| **sortedSelectionMergeBlockSize** | Output block size, in rows, for the streaming selection `ORDER BY` combine. Must be a positive integer. Overrides the server config `pinot.server.query.executor.sorted.selection.merge.block.size`. | Server config value, or `10000` if unset |

### Cursor Pagination

| Key | Description | Default Behavior |
| --- | --- | --- |
| **getCursor** | When set to `true`, a cursor is returned instead of the complete result set. This allows clients to fetch query results incrementally, which is useful for large result sets. | `false` (return full result set) |
| **cursorNumRows** | Number of rows each cursor page should contain. Only applies when `getCursor=true`. | Broker level config |

### Explain Plan

| Key | Description | Default Behavior |
| --- | --- | --- |
| **explainAskingServers** | Controls the explain behavior in the multi-stage engine. When set to `true`, servers are asked to return the segment plan. When `false`, Pinot returns only the logical plan. This overrides the broker-level `pinot.query.multistage.explain.include.segment.plan` setting for the query. | Broker level config (default `false`) |

### Group-By Trim

| Key | Description | Default Behavior |
| --- | --- | --- |
| **minBrokerGroupTrimSize** | Minimum number of groups to keep when trimming groups at the broker level for group-by queries (SSE only). Similar to **minSegmentGroupTrimSize** and **minServerGroupTrimSize** but applied at the broker reduce phase. Setting to a non-positive value disables broker-level trim. See [#configuration-parameters](../grouping-algorithm.md#configuration-parameters) | Broker level config (default `5000`) |
| **mseMinGroupTrimSize** | For multi-stage group-by queries, set how many groups Pinot keeps when trimming intermediate-stage aggregation results. This provides the same override as the `mse_min_group_trim_size` aggregate hint described in [Grouping algorithm](../grouping-algorithm.md#configuration-parameters). | Server level config (default `5000`) |
| **groupTrimThreshold** | Threshold for group-by trimming at the broker level. Controls the maximum number of groups that can be held before trimming is triggered during the broker reduce phase. | Broker level config (default `1000000`) |

### Multi-Stage Engine Group-By Streaming

| Key | Description | Default Behavior |
| --- | --- | --- |
| **streamingGroupByFlushThreshold** | For GROUP BY queries in the multi-stage engine, flushes partial group-by results when the accumulated number of groups reaches this threshold. This bounds server memory usage for high-cardinality GROUP BY queries by periodically emitting intermediate results instead of buffering all groups in memory. When set to a positive value, Pinot uses the streaming operator only when a later aggregation stage can merge the partial results. If the leaf must return final results—for example, with `is_partitioned_by_group_by_keys` or `is_leaf_return_final_result`—Pinot falls back to the standard `GroupByCombineOperator`, so the threshold does not bound leaf aggregation memory for that query. When unset or 0, Pinot also uses the standard operator. This is a middle ground between completely skipping leaf-stage group by (`is_skip_leaf_stage_group_by=true`) and full leaf-stage group by (the default). Note: result trimming is disabled in streaming mode to prevent incorrect partial aggregates. Recommended for queries with GROUP BY cardinality exceeding typical memory limits. The broker-level `pinot.broker.mse.streaming.group.by.flush.threshold` setting supplies the default for queries that do not set this option; an explicit query-level value always wins, including `0` to disable streaming mode for one query. | Broker level config when `pinot.broker.mse.streaming.group.by.flush.threshold` is set to a positive value; otherwise `0` (disabled) |

#### Example: Streaming Group-By with Flush Threshold

For a high-cardinality GROUP BY query that might cause memory pressure, you can enable streaming mode:

```sql
-- Enable multi-stage engine with streaming group-by
SET useMultistageEngine = true;
SET streamingGroupByFlushThreshold = 5000;

-- Query with potentially high cardinality GROUP BY
SELECT user_id, country, COUNT(*) as event_count
FROM events
WHERE date = '2026-04-01'
GROUP BY user_id, country
LIMIT 100000;
```

In this example, the query will flush partial group-by results every time the number of accumulated groups reaches 5000, preventing unbounded memory growth. This is especially useful for queries where the GROUP BY cardinality is unknown or very high.

The flush threshold does not replace the per-segment group cap, `numGroupsLimit`. On builds that include [Apache Pinot #20514](https://github.com/apache/pinot/pull/20514), a streaming leaf reports group-limit, warning, and trimming flags raised by its segments. If a segment hits the hard cap and Pinot returns rows, the broker marks the response with `numGroupsLimitReached=true` and `partialResult=true`. A warning alone does not mark the result partial.

During a rolling upgrade, do not combine a positive flush threshold with `is_partitioned_by_group_by_keys` or `is_leaf_return_final_result` until all servers include the final-result fallback. Set `streamingGroupByFlushThreshold = 0` for those queries while older servers remain in the cluster.

### Multi-Stage Engine DISTINCT Streaming

| Key | Description | Default Behavior |
| --- | --- | --- |
| **streamingDistinctFlushThreshold** | For eligible `DISTINCT` queries in the multi-stage engine, flushes the leaf's accumulated distinct values when their count reaches this positive threshold. A downstream stage performs the final de-duplication. The streaming operator is used only when the query has no `ORDER BY`, the leaf `LIMIT` is greater than the threshold, and the leaf does not return final results through `is_partitioned_by_group_by_keys` or `is_leaf_return_final_result`. Otherwise, the option is a silent no-op. The broker setting `pinot.broker.mse.streaming.distinct.flush.threshold` supplies a default when the query does not set this option. | Broker default when positive; otherwise disabled |

Use this option when a large `DISTINCT` limit would make the leaf accumulate too many values:

```sql
SET useMultistageEngine = true;
SET streamingDistinctFlushThreshold = 5000;

SELECT DISTINCT user_id
FROM events
LIMIT 1000000;
```

The threshold bounds only the combined server-level table. Each segment can still materialize its own distinct table, and peak leaf memory also includes one such table per in-flight worker. Streaming also gives up the cross-segment early exit and can scan more segments in exchange for a lower accumulation ceiling. Do not use this option with the gRPC streaming query path, because that path has no downstream stage to remove duplicates across flushes.

### Join and Window Overflow

| Key | Description | Default Behavior |
| --- | --- | --- |
| **joinOverflowMode** | Controls behavior when a join operation exceeds **maxRowsInJoin**. Possible values: `THROW` (throw an exception) or `BREAK` (stop processing and return partial results). | `THROW` |
| **maxRowsInWindow** | Configure maximum rows allowed in a window function operation. This helps prevent excessive memory usage when processing large window frames. | Default value read from cluster config `pinot.query.window.max.rows`; if not set, defaults to **2^20 (1024*1024)** |
| **windowOverflowMode** | Controls behavior when a window operation exceeds **maxRowsInWindow**. Possible values: `THROW` (throw an exception) or `BREAK` (stop processing and return partial results). | `THROW` |

### Multi-Cluster Routing

| Key | Description | Default Behavior |
| --- | --- | --- |
| **enableMultiClusterRouting** | Enable multi-cluster querying (federation) to route queries across multiple Pinot clusters. Requires broker to be configured with remote cluster connections using `MultiClusterHelixBrokerStarter`, and only applies to logical tables. See [Multi-Cluster Querying](../multi-cluster-querying.md) for details. | `false` (queries only execute against local cluster) |

### Broker Pruning

| Key | Description | Default Behavior |
| --- | --- | --- |
| **useBrokerPruning** | When set to `true`, enables broker-side segment pruning for multi-stage leaf-stage routing. On the physical optimizer path, Pinot uses the broker default from `pinot.broker.multistage.use.broker.pruning`. On the logical planner path, Pinot uses the broker default from `pinot.broker.multistage.logical.planner.use.broker.pruning` for eligible non-partitioned leaves, partitioned leaves, logical tables, and colocated joins. In a filtered colocated join, a partition class is removed only when every member of the group prunes it. If Pinot cannot route the filter-bearing pruning request, it retries the query with unpruned routing instead of failing it. Query-level `useBrokerPruning` overrides the applicable broker default. | Physical optimizer path: broker config (default `true`); logical planner eligible leaf stages: broker config (default `true`) |

### Index-Based DISTINCT

| Key | Description | Default Behavior |
| --- | --- | --- |
| **useIndexBasedDistinctOperator** | When `true`, enables index-based DISTINCT operators when applicable. Pinot routes eligible single-column `SELECT DISTINCT jsonExtractIndex(col, path, type[, defaultValue[, jsonFilterExpression]])` queries to `JsonIndexDistinctOperator`, which reads distinct values directly from the JSON index instead of projecting every matching document. The queried JSON path must have a backing JSON index. Supported DISTINCT result types are `INT`, `LONG`, `FLOAT`, `DOUBLE`, `BIG_DECIMAL`, and `STRING`, plus their `_ARRAY` forms; `_ARRAY` results are flattened into scalar DISTINCT rows. Pinot also routes eligible single-column `SELECT DISTINCT col` queries on dictionary-encoded columns with an inverted index to `InvertedIndexDistinctOperator`. | `false` (disabled) |
| **jsonIndexDistinctSkipMissingPath** | Only applies to `JsonIndexDistinctOperator`. When `true`, Pinot skips missing-path handling for index-based `SELECT DISTINCT jsonExtractIndex(...)`: it does not add the 4-arg default, does not add `NULL` when null handling is enabled, and does not throw `Illegal Json Path` when some matching docs do not contain the extracted path. The result contains only values returned by the JSON index lookup. Requires `useIndexBasedDistinctOperator=true`. | `false` (use the 4-arg default when present; otherwise add `NULL` with null handling enabled, or throw `Illegal Json Path`) |
| **invertedIndexDistinctCostRatio** | Overrides the cost heuristic for `InvertedIndexDistinctOperator`. Pinot chooses the bitmap inverted-index path when `dictionaryCardinality * costRatio <= filteredDocCount`. Set this option to `0` to force the bitmap inverted-index path whenever the filter matches at least one row. Requires `useIndexBasedDistinctOperator=true`. | `null/empty` (use the built-in cardinality-based heuristic) |

On builds that include [Apache Pinot #20561](https://github.com/apache/pinot/pull/20561), the [single-column inverted-index fallback for a disabled forward index](../../indexing/forward-index.md#distinct) does not require `useIndexBasedDistinctOperator`. The cost ratio does not apply to that fallback, because there is no forward index to scan. JSON-index DISTINCT still requires the option.

### DISTINCT Early-Termination (Single-Stage Execution)

| Key | Description | Default Behavior |
| --- | --- | --- |
| **maxRowsInDistinct** | Maximum number of rows to scan across all segments in a DISTINCT query before early termination. When this limit is reached, the single-stage DISTINCT path stops scanning additional segments and returns partial results. See the response-shape notes below for how SSE and MSE surface this limit. | `null/empty` (no limit) |
| **maxRowsWithoutChangeInDistinct** | Maximum number of rows to scan in a DISTINCT query without producing any new distinct values before early termination. This option is useful when the distinct value set converges quickly. When this limit is reached, the single-stage DISTINCT path stops scanning and returns partial results. See the response-shape notes below for how SSE and MSE surface this limit. | `null/empty` (no limit) |
| **maxExecutionTimeMsInDistinct** | Wall-clock time budget in milliseconds for the combine operator in a DISTINCT query. When this time limit is exceeded, the single-stage DISTINCT path returns partial results. See the response-shape notes below for how SSE and MSE surface this limit. | `null/empty` (no limit) |

These budgets are still enforced by the single-stage DISTINCT execution path. When a multi-stage query uses a
single-stage leaf path for DISTINCT processing, Pinot now propagates the leaf-stage reason into the V2 response as
`partialResult=true` plus `earlyTerminationReasons`. Native multi-stage DISTINCT operators do not yet enforce these
bounds on their own.

#### Example DISTINCT Queries with Early Termination

```sql
-- Stop after scanning 100,000 rows
SELECT DISTINCT country FROM users
OPTION (maxRowsInDistinct=100000)

-- Stop after 10,000 rows without new distinct values
SELECT DISTINCT state FROM users
OPTION (maxRowsWithoutChangeInDistinct=10000)

-- Stop after 5 seconds of execution
SELECT DISTINCT user_id FROM events
OPTION (maxExecutionTimeMsInDistinct=5000)

-- Combine multiple limits
SELECT DISTINCT product_id FROM orders
OPTION (maxRowsInDistinct=50000, maxRowsWithoutChangeInDistinct=5000)
```

When any of these early-termination budgets is exceeded, Pinot surfaces the reason differently depending on the query
engine:

- Single-stage response fields:
- `partialResult` (boolean): Set to `true` when the result is partial due to early termination.
- `maxRowsInDistinctReached` (boolean): Set to `true` if `maxRowsInDistinct` limit was exceeded.
- `maxRowsWithoutChangeInDistinctReached` (boolean): Set to `true` if `maxRowsWithoutChangeInDistinct` limit was exceeded.
- `maxExecutionTimeInDistinctReached` (boolean): Set to `true` if `maxExecutionTimeMsInDistinct` limit was exceeded.
- Multi-stage response fields when the leaf stage early-terminates DISTINCT processing:
- `partialResult` (boolean): Set to `true`.
- `earlyTerminationReasons` (string array): Contains one or more reason names such as `DISTINCT_MAX_ROWS`, `DISTINCT_MAX_ROWS_WITHOUT_CHANGE`, or `DISTINCT_MAX_EXECUTION_TIME`.

#### Example SSE Response with Early Termination

```json
{
  "resultTable": {
    "dataSchema": {
      "columnNames": ["country"],
      "columnDataTypes": ["STRING"]
    },
    "rows": [
      ["USA"],
      ["Canada"],
      ["Mexico"]
    ]
  },
  "numDocsScanned": 100000,
  "numEntriesScannedInFilter": 100000,
  "numEntriesScannedPostFilter": 100000,
  "totalDocs": 10000000,
  "numSegmentsQueried": 10,
  "numSegmentsProcessed": 6,
  "partialResult": true,
  "maxRowsInDistinctReached": true,
  "maxRowsWithoutChangeInDistinctReached": false,
  "maxExecutionTimeInDistinctReached": false,
  "timeUsedms": 245
}
```

#### Example MSE Response with Propagated DISTINCT Early Termination

```json
{
  "resultTable": {
    "dataSchema": {
      "columnNames": ["country"],
      "columnDataTypes": ["STRING"]
    },
    "rows": [
      ["USA"],
      ["Canada"],
      ["Mexico"]
    ]
  },
  "partialResult": true,
  "earlyTerminationReasons": ["DISTINCT_MAX_ROWS"]
}
```
