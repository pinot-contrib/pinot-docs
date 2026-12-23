# Plugins

Starting from the 0.3.X release, Pinot supports a plug-and-play architecture. This means that starting from version 0.3.0, Pinot can be easily extended to support new tools, like streaming services, storage systems, input formats, and metrics providers.

![](<../../.gitbook/assets/Pinot Dependency Graph.svg>)

Plugins are collected in folders, based on their purpose. Pinot organizes its plugins into **eleven plugin families**, each targeting a specific extensibility need. The table below summarizes every family, its SPI module, and the implementations that ship with Pinot.

## Plugin Families at a Glance

| Plugin Family | SPI Interface / Module | Built-in Implementations |
| --- | --- | --- |
| **Input Format** | `RecordReader` / `StreamMessageDecoder` | Avro, CSV, JSON, ORC, Parquet, Thrift, Protobuf, Arrow, CLP-Log, Confluent Avro, Confluent JSON, Confluent Protobuf |
| **Filesystem** | `PinotFS` | S3, GCS, HDFS, ADLS |
| **Stream Ingestion** | `StreamConsumerFactory` | Kafka 3.0, Kafka 4.0, Kinesis, Pulsar |
| **Batch Ingestion** | `IngestionJobRunner` | Standalone, Hadoop, Spark 3 |
| **Metrics** | `PinotMetricsFactory` | Dropwizard, Yammer, Compound |
| **Segment Writer** | `SegmentWriter` | File-based |
| **Segment Uploader** | `SegmentUploader` | Default |
| **Minion Tasks** | `PinotTaskGenerator` / `PinotTaskExecutor` | MergeRollup, Purge, RealtimeToOfflineSegments, SegmentGenerationAndPush, UpsertCompaction, UpsertCompactMerge, RefreshSegment |
| **Environment** | `PinotEnv` | Azure |
| **Time Series Language** | `TimeSeriesLogicalPlanner` | M3QL |
| **OpChain Converter** | `OpChainConverter` | Default |

---

### Input Format

Input format plugins read data from files or streams during data ingestion. Batch ingestion uses `RecordReader` implementations, while real-time ingestion uses `StreamMessageDecoder` implementations.

{% content-ref url="../../build-with-pinot/ingestion/pinot-input-formats.md" %}
[pinot-input-formats.md](../../build-with-pinot/ingestion/pinot-input-formats.md)
{% endcontent-ref %}

### Filesystem

Filesystem plugins provide a storage abstraction layer so that Pinot segments can be stored on and fetched from different storage backends.

{% content-ref url="../../build-with-pinot/ingestion/file-systems/" %}
[pinot-file-system](../../build-with-pinot/ingestion/file-systems/)
{% endcontent-ref %}

### Stream Ingestion

Stream ingestion plugins allow Pinot to consume data from real-time streaming platforms.

{% content-ref url="../../build-with-pinot/ingestion/stream-ingestion/" %}
[pinot-stream-ingestion](../../build-with-pinot/ingestion/stream-ingestion/)
{% endcontent-ref %}

### Batch Ingestion

Batch ingestion plugins run data ingestion jobs on different execution frameworks.

{% content-ref url="../../build-with-pinot/ingestion/batch-ingestion" %}
[batch-ingestion](../../build-with-pinot/ingestion/batch-ingestion)
{% endcontent-ref %}

### Metrics

Metrics plugins control which metrics library Pinot uses to collect and expose internal metrics via JMX. Pinot ships with Dropwizard (default), Yammer, and a Compound implementation that can fan out to multiple registries simultaneously.

{% content-ref url="write-custom-plugins/metrics-plugin.md" %}
[metrics-plugin.md](write-custom-plugins/metrics-plugin.md)
{% endcontent-ref %}

### Segment Writer

The Segment Writer plugin provides an API for programmatically collecting `GenericRow` records and building Pinot segments without going through a full batch ingestion job. The built-in file-based implementation buffers rows as Avro records on local disk.

{% content-ref url="write-custom-plugins/segment-writer-plugin.md" %}
[segment-writer-plugin.md](write-custom-plugins/segment-writer-plugin.md)
{% endcontent-ref %}

### Segment Uploader

The Segment Uploader plugin handles uploading completed segment tar files to the Pinot cluster. The default implementation supports all push modes configured via `batchConfigMaps` in the table config.

{% content-ref url="write-custom-plugins/segment-uploader-plugin.md" %}
[segment-uploader-plugin.md](write-custom-plugins/segment-uploader-plugin.md)
{% endcontent-ref %}

### Minion Tasks

Minion task plugins define background processing tasks that run on Pinot Minion nodes. Built-in tasks include segment merge/rollup, purge, real-time to offline conversion, upsert compaction, and more.

{% content-ref url="../../basics/components/cluster/minion.md" %}
[minion.md](../../basics/components/cluster/minion.md)
{% endcontent-ref %}

### Environment

Environment plugins allow Pinot to integrate with cloud-specific features and configurations. The Azure environment plugin provides Azure-specific functionality.

### Time Series Language

Time series language plugins allow Pinot to support custom time series query languages like PromQL or M3QL.

{% content-ref url="write-custom-plugins/time-series-language-plugin.md" %}
[time-series-language-plugin.md](write-custom-plugins/time-series-language-plugin.md)
{% endcontent-ref %}

### OpChain Converter

OpChain Converter plugins provide custom implementations for converting logical query plans into executable OpChain objects in the multi-stage query engine. This enables alternative execution backends and plan-to-execution strategies.

{% content-ref url="write-custom-plugins/opchain-converter-plugin.md" %}
[opchain-converter-plugin.md](write-custom-plugins/opchain-converter-plugin.md)
{% endcontent-ref %}

---

## Developing Plugins

Plugins can be developed with no restriction. There are some standards that have to be followed, though. The plugin has to implement the interfaces from [pinot-spi](https://github.com/apache/pinot/tree/master/pinot-spi/src/main/java/org/apache/pinot/spi).

### Planner rule customizers

The multi-stage query engine also exposes an advanced planner SPI for broker-side Calcite rule customization. Implement `org.apache.pinot.query.planner.spi.RuleSetCustomizer` from `pinot-query-planner-spi` when you need to append, remove, reorder, or replace rules in Pinot's per-phase logical planning pipeline.

Discovery uses Java `ServiceLoader`. Pinot first loads `RuleSetCustomizer` implementations on the broker application classpath, then scans each loaded plugin classloader. A plugin JAR should include the standard Pinot plugin packaging plus a `META-INF/services/org.apache.pinot.query.planner.spi.RuleSetCustomizer` file listing the implementation class.

At rule match time, planner rules can read per-query planner options through the Calcite planner context. Pinot exposes `PlannerContext` from both planner variants, so rule code can unwrap it directly and inspect `getOptions()`:

```java
PlannerContext plannerContext =
    call.getPlanner().getContext().unwrap(PlannerContext.class);
String workerRuntime = plannerContext.getOptions().get("workerRuntime");
```

Use this path for query-scoped planner behavior. Rules that need broker-wide planner defaults can still unwrap `QueryEnvironment.Config` from the same Calcite context.

Initialization is one-time. `PinotRuleSet.defaultInstance()` builds the broker process-wide rule set lazily, and each discovered customizer runs once for every planner `Phase` before Pinot freezes those rule lists for the rest of the process. Load the plugin before broker startup, and restart the broker after adding or changing a planner-rules plugin.

This SPI is more upgrade-sensitive than the stable ingestion, filesystem, and metrics plugin families. Pinot keeps `Phase` append-only for binary compatibility, but new phases can be added and the built-in rule ordering can change between releases. Revalidate customizers on every Pinot upgrade, especially if they depend on a specific built-in rule name or order.

### Materialized view DDL handlers

Controller-managed `CREATE MATERIALIZED VIEW ... AS <query>` also has an advanced extension point. Implement `org.apache.pinot.sql.ddl.compile.MaterializedViewDdlHandler` from `pinot-sql-ddl` when a downstream distribution needs a different materialized-view engine contract than the built-in single-source `MaterializedViewTask` path.

The handler owns three decisions:

- `validateDefinedQuery(...)` decides whether the `AS <query>` shape is valid for the target engine.
- `supportsSchemaInference(...)` decides whether Pinot may infer MV columns from the `SELECT` projection when the DDL omits an explicit column list.
- `applyTaskConfig(...)` routes the MV properties onto the `TableConfigBuilder` and returns the task type stamped onto the table.

Register the handler once at controller startup through `DdlCompiler.setMaterializedViewDdlHandler(...)`. If no handler is registered, Pinot keeps the default behavior: JOINs are rejected, schema inference is allowed for the single-source path, and the MV runs under `MaterializedViewTask`.

If a custom handler stamps a task type other than the built-in `MaterializedViewTask`, it also owns that task type's runtime contract. In practice that means the custom task generator/executor, its validation rules, and any definition-metadata persistence or consistency tracking required by that alternate MV implementation.

For a custom refresh task, implement `getCustomRefreshSources(...)` to return the complete, nonempty set of source tables for controller authorization. Return `null` only for tasks the handler does not own. Use `normalizeRefreshTask(...)` to canonicalize the task config without modifying the input. Normalizing an already canonical config must leave it unchanged. The custom task type and its `definedSQL` cannot be changed after creation.

Custom multi-stage refreshes also need a broker handler that validates the named view and its sources before dispatch. The broker calls `AccessControl.canRefreshMaterializedView(...)` with the requester identity, first for the destination alone and then for the destination and all sources found during compilation, planning, and routing. By default, the hook still requires unrestricted table reads. A provider that authorizes a specific requester must authenticate them, authorize complete reads of the sources, and ensure view readers cannot see data that their source permissions would deny. Regular query authorization still applies.

The broker passes the same requester identity to the five-argument `prepareMaterializedViewRefresh(...)` hook. The custom handler must also authorize sources in the stored definition that planning removes. Existing four-argument handlers remain supported. The broker rejects row-filtered refreshes and requires a complete result with operator statistics from every dispatched worker. During a rolling upgrade, resume these refreshes only after all servers that can execute them support streaming operator statistics. The built-in refresh task still uses the single-stage engine.

For the default OSS materialized-view surface, see [Materialized Views](../../build-with-pinot/querying-and-sql/materialized-views.md).

### WorkerManager leaf-stage segment hooks

Advanced multi-stage routing customizations can subclass `org.apache.pinot.query.routing.WorkerManager`. Pinot lets a subclass influence worker placement through `getCandidateServers(...)` and `getCandidateServersForReplicatedLeaf(...)`. To filter non-replicated leaf-stage segments, override `filterLeafStageSegments(DispatchablePlanContext, DispatchablePlanMetadata)`. Both the V1 planner and the V2 physical optimizer call this hook after assigning workers. If you used the unreleased V2-only `filterTableScanSegments(...)` hook, move that logic to `filterLeafStageSegments(...)`.

Read request options from `context.getPlannerContext().getOptions()`. For a physical scan, use `metadata.getWorkerIdToSegmentsMap()`. For a logical scan, use `metadata.getWorkerIdToTableSegmentsMap()`; `metadata.getLogicalTableRouteInfo()` identifies the logical route. Treat the supplied segment lists as read-only. Write the filtered assignment back through the corresponding setter, filtering both required and optional segments and keeping every assigned worker ID, even if both lists become empty. Preserve the time boundary.

For replicated or broadcast leaf assignments, override `filterReplicatedLeafStageSegments(...)` and use `getReplicatedSegments()` and `setReplicatedSegments(...)`. The V2 physical optimizer does not assign replicated leaf stages. Both planners reject filters that narrow the dimension side of a lookup join. These hooks filter the broker assignment, not the final server scan: upsert servers can add recently loaded segments to keep updated rows visible.

Treat this as an upgrade-sensitive code-level extension, not as a stable standalone plugin family. Revalidate custom `WorkerManager` subclasses on every Pinot upgrade, especially if they depend on a specific leaf-stage planning path or `DispatchablePlanMetadata` shape.

### Segment serving lifecycle callback

Custom segment and storage implementations can run post-registration work by overriding `IndexSegment.onSegmentAdded()` or `SegmentDirectory.onSegmentAdded()`. Pinot invokes the `IndexSegment` callback after the segment is registered and swapped into the server's serving set, so queries can already reach the segment. The built-in immutable segment implementations forward this callback to their `SegmentDirectory`.

Both methods default to no-ops. Pinot calls the callback at most once for each segment instance, only after successful registration. Treat it as best-effort: an exception is logged and does not roll back registration or fail the Helix ONLINE state transition.

The callback runs inline on the segment registration thread, which is a Helix state-transition thread. Return promptly; bound any remote I/O with a timeout or perform it asynchronously. An asynchronous task must not assume that the segment or directory remains alive after the callback returns.

Custom segment or index extensions that depend on `pinot-segment-spi` are a
separate, more upgrade-sensitive path than the stable plugin families listed
above. Revalidate these extensions on every Pinot upgrade. For example, Pinot
1.6.0 adds two required `IndexType` methods for custom index implementations:
`requiresDictionary(FieldSpec, C)` and
`shouldInvalidateOnDictionaryChange(FieldSpec, C)`. See the
[upgrade notes](../../operate-pinot/upgrade-notes.md) before upgrading custom
segment/index extensions.

For custom forward indexes, make `ForwardIndexReaderContext.close()` idempotent: calling it more than once must not release the same resource twice. The query task closes any reader contexts that are still registered when it ends, including on cancellation, timeout, or before the reader reaches the end of the scan.

Treat the inputs to `IndexType.createIndexHandler(...)` as read-only. During a reload check or a reload, Pinot can share the column index-config map and schema across handlers. The map includes empty configs for segment columns not covered by the table config, such as virtual columns.

For forward-index extensions, `ForwardIndexConfig.getDefault(...)` can return a shared instance, and the map returned by `getConfigs()` is read-only. If you need to change entries, copy the map into a mutable map and pass that copy to a builder for a new config.

The current `latest` branch also tightens the `JsonIndexReader` contract for
custom JSON index readers and any code that calls the SPI directly:
`getMatchingDocIds(...)` now returns `ImmutableRoaringBitmap`, and Pinot treats
that result as read-only. A custom reader may return a bitmap that is borrowed
from the index's underlying storage, so callers must not mutate it and should
copy it with `toMutableRoaringBitmap()` before making in-place changes.
Existing readers can still return `MutableRoaringBitmap` through the covariant
override, but custom JSON index extensions should still be revalidated on every
upgrade.

### Index reader document limits

On builds that include [Apache Pinot #20537](https://github.com/apache/pinot/pull/20537), index-reader methods that return documents now take `numDocs`, the number of documents the caller counted for that segment. Rebuild custom readers and their callers together against the new SPI. For example, implement `InvertedIndexReader.getDocIds(int dictId, int numDocs)` and pass the count from the query plan, not the segment's current live count.

On consuming segments, exclude document IDs at or above `numDocs` from results, including ranges, scores, and counts. Immutable readers can ignore the bound because the caller counts the whole segment. Immutable-only range indexes and methods already restricted to caller-supplied documents, such as filtered vector search, do not take the new argument. Copy any bitmap you plan to modify unless the reader guarantees a fresh copy.

If you maintain a custom filter operator, change old calls to `BitmapDocIdSet.create(docIds, numDocs)` to `create(docIds)`. The old two-argument call can still compile, but the second argument now counts entries scanned; it does not bound the document IDs.

{% content-ref url="write-custom-plugins/" %}
[write-custom-plugins](write-custom-plugins/)
{% endcontent-ref %}
