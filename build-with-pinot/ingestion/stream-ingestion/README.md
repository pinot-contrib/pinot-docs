---
description: This guide shows you how to ingest a stream of records into a Pinot table.
---

# Stream Ingestion

Apache Pinot lets users consume data from streams and push it directly into the database. This process is called stream ingestion. Stream ingestion makes it possible to query data within seconds of publication.

Stream ingestion provides support for checkpoints for preventing data loss.

To set up Stream ingestion, perform the following steps, which are described in more detail in this page:

1. Create schema configuration
2. Create table configuration
3. Create ingestion configuration
4. Upload table and schema spec

Here's an example where we assume the data to be ingested is in the following format:

```bash
{"studentID":205,"firstName":"Natalie","lastName":"Jones","gender":"Female","subject":"Maths","score":3.8,"timestamp":1571900400000}
{"studentID":205,"firstName":"Natalie","lastName":"Jones","gender":"Female","subject":"History","score":3.5,"timestamp":1571900400000}
{"studentID":207,"firstName":"Bob","lastName":"Lewis","gender":"Male","subject":"Maths","score":3.2,"timestamp":1571900400000}
{"studentID":207,"firstName":"Bob","lastName":"Lewis","gender":"Male","subject":"Chemistry","score":3.6,"timestamp":1572418800000}
{"studentID":209,"firstName":"Jane","lastName":"Doe","gender":"Female","subject":"Geography","score":3.8,"timestamp":1572505200000}
{"studentID":209,"firstName":"Jane","lastName":"Doe","gender":"Female","subject":"English","score":3.5,"timestamp":1572505200000}
{"studentID":209,"firstName":"Jane","lastName":"Doe","gender":"Female","subject":"Maths","score":3.2,"timestamp":1572678000000}
{"studentID":209,"firstName":"Jane","lastName":"Doe","gender":"Female","subject":"Physics","score":3.6,"timestamp":1572678000000}
{"studentID":211,"firstName":"John","lastName":"Doe","gender":"Male","subject":"Maths","score":3.8,"timestamp":1572678000000}
{"studentID":211,"firstName":"John","lastName":"Doe","gender":"Male","subject":"English","score":3.5,"timestamp":1572678000000}
{"studentID":211,"firstName":"John","lastName":"Doe","gender":"Male","subject":"History","score":3.2,"timestamp":1572854400000}
{"studentID":212,"firstName":"Nick","lastName":"Young","gender":"Male","subject":"History","score":3.6,"timestamp":1572854400000}
```

## Create schema configuration

The schema defines the fields along with their data types. The schema also defines whether fields serve as `dimensions`, `metrics`, or `timestamp`. For more details on schema configuration, see [First table and schema](../../../basics/getting-started/first-table-and-schema.md#4-save-the-schema).

For our sample data, the schema configuration looks like this:

{% code title="/tmp/pinot-quick-start/transcript-schema.json" %}
```bash
{
  "schemaName": "transcript",
  "dimensionFieldSpecs": [
    {
      "name": "studentID",
      "dataType": "INT"
    },
    {
      "name": "firstName",
      "dataType": "STRING"
    },
    {
      "name": "lastName",
      "dataType": "STRING"
    },
    {
      "name": "gender",
      "dataType": "STRING"
    },
    {
      "name": "subject",
      "dataType": "STRING"
    }
  ],
  "metricFieldSpecs": [
    {
      "name": "score",
      "dataType": "FLOAT"
    }
  ],
  "dateTimeFieldSpecs": [{
    "name": "timestamp",
    "dataType": "LONG",
    "format" : "1:MILLISECONDS:EPOCH",
    "granularity": "1:MILLISECONDS"
  }]
}
```
{% endcode %}

## Create table configuration with ingestion configuration

The next step is to create a table where all the ingested data will flow and can be queried. For details about each table component, see the [table](../../../reference/configuration-reference/table.md) reference.

The table configuration contains an ingestion configuration (`ingestionConfig`), which specifies how to ingest streaming data into Pinot. For details, see the [ingestion configuration](../../../reference/configuration-reference/ingestion.md) reference.

### Example table config with `ingestionConfig`

For our sample data and schema, the table config will look like this:

```json
{
  "tableName": "transcript",
  "tableType": "REALTIME",
  "segmentsConfig": {
    "timeColumnName": "timestamp",
    "timeType": "MILLISECONDS",
    "schemaName": "transcript",
    "replicasPerPartition": "1"
  },
  "tenants": {},
  "tableIndexConfig": {
    "loadMode": "MMAP",
  },
  "metadata": {
    "customConfigs": {}
  },
  "ingestionConfig": {
    "streamIngestionConfig": {
        "streamConfigMaps": [
          {
            "realtime.segment.flush.threshold.rows": "0",
            "stream.kafka.decoder.prop.format": "JSON",
            "key.serializer": "org.apache.kafka.common.serialization.ByteArraySerializer",
            "stream.kafka.decoder.class.name": "org.apache.pinot.plugin.inputformat.json.JSONMessageDecoder",
            "streamType": "kafka",
            "value.serializer": "org.apache.kafka.common.serialization.ByteArraySerializer",
            "realtime.segment.flush.threshold.segment.rows": "50000",
            "stream.kafka.broker.list": "localhost:9876",
            "realtime.segment.flush.threshold.time": "3600000",
            "stream.kafka.consumer.factory.class.name": "org.apache.pinot.plugin.stream.kafka30.KafkaConsumerFactory",
            "stream.kafka.consumer.prop.auto.offset.reset": "smallest",
            "stream.kafka.topic.name": "transcript-topic"
          }
        ]
      },
      "transformConfigs": [],
      "continueOnError": true,
      "rowTimeValueCheck": true,
      "segmentTimeValueCheck": false
    },
    "isDimTable": false
  }
}
```

### Example `ingestionConfig` with multiple stream configs

> **⚠️ Important Bug Fix**: A few issues were identified in the previous implementation, which have been fixed via [PR #17953](https://github.com/apache/pinot/pull/17953) and [PR #17217](https://github.com/apache/pinot/pull/17217). These fixes are not present in Pinot 1.4.0. If you plan to use this feature, make sure to cherry-pick these PRs or use Pinot 1.5.0 release.

Pinot allows `streamConfigMaps` to contain more than one stream config. For the example below, assume the sample data is duplicated to two Kafka topics, `transcript-topic1` and `transcript-topic2`, and the table should ingest from both topics:

```json
{
  "tableName": "transcript",
  "tableType": "REALTIME",
  "segmentsConfig": {
    "timeColumnName": "timestamp",
    "timeType": "MILLISECONDS",
    "schemaName": "transcript",
    "replicasPerPartition": "1"
  },
  "tenants": {},
  "tableIndexConfig": {
    "loadMode": "MMAP",
  },
  "metadata": {
    "customConfigs": {}
  },
  "ingestionConfig": {
    "streamIngestionConfig": {
        "streamConfigMaps": [
          {
            "realtime.segment.flush.threshold.rows": "0",
            "stream.kafka.decoder.prop.format": "JSON",
            "key.serializer": "org.apache.kafka.common.serialization.ByteArraySerializer",
            "stream.kafka.decoder.class.name": "org.apache.pinot.plugin.inputformat.json.JSONMessageDecoder",
            "streamType": "kafka",
            "value.serializer": "org.apache.kafka.common.serialization.ByteArraySerializer",
            "realtime.segment.flush.threshold.segment.rows": "50000",
            "stream.kafka.broker.list": "localhost:9876",
            "realtime.segment.flush.threshold.time": "3600000",
            "stream.kafka.consumer.factory.class.name": "org.apache.pinot.plugin.stream.kafka30.KafkaConsumerFactory",
            "stream.kafka.consumer.prop.auto.offset.reset": "smallest",
            "stream.kafka.topic.name": "transcript-topic1"
          },
          {
            "realtime.segment.flush.threshold.rows": "0",
            "stream.kafka.decoder.prop.format": "JSON",
            "key.serializer": "org.apache.kafka.common.serialization.ByteArraySerializer",
            "stream.kafka.decoder.class.name": "org.apache.pinot.plugin.inputformat.json.JSONMessageDecoder",
            "streamType": "kafka",
            "value.serializer": "org.apache.kafka.common.serialization.ByteArraySerializer",
            "realtime.segment.flush.threshold.segment.rows": "50000",
            "stream.kafka.broker.list": "localhost:9876",
            "realtime.segment.flush.threshold.time": "3600000",
            "stream.kafka.consumer.factory.class.name": "org.apache.pinot.plugin.stream.kafka30.KafkaConsumerFactory",
            "stream.kafka.consumer.prop.auto.offset.reset": "smallest",
            "stream.kafka.topic.name": "transcript-topic2"
          }
        ]
      },
      "transformConfigs": [],
      "continueOnError": true,
      "rowTimeValueCheck": true,
      "segmentTimeValueCheck": false
    },
    "isDimTable": false
  }
}
```

When `streamConfigMaps` contains multiple entries, Pinot validates the combined configuration before allowing the table to be created or updated:

* Each entry must still be a valid stream config on its own.
* All entries must use the same `streamType`.
* Segment flush settings must match across all entries:
  * `realtime.segment.flush.threshold.rows`
  * `realtime.segment.flush.threshold.time`
  * `realtime.segment.flush.threshold.variance.fraction`
  * `realtime.segment.flush.threshold.segment.size`
  * `realtime.segment.flush.threshold.segment.rows`
* Topic names must be unique across the entries.
* Multiple stream configs are not supported together with `pauselessConsumptionEnabled=true`.
* Multiple stream configs are not supported for upsert tables.

Once validated, Pinot applies the rest of the ingestion config normally:

* Transform functions apply to records from every configured stream.
* Existing instance-assignment strategies continue to work as usual.
* [Partition changes](../../../build-with-pinot/ingestion/stream-ingestion#handle-partition-changes-in-streams) are handled the same way as for a single stream config.
* Underlying ingestion still works in `LOWLEVEL` mode, where:
  * `transcript-topic1` segments are named like `transcript__0__0__20250101T0000Z`
  * `transcript-topic2` segments are named like `transcript__10000__0__20250101T0000Z`

## Upload schema and table config

Now that we have our table and schema configurations, let's upload them to the Pinot cluster. As soon as the configs are uploaded, Pinot will start ingesting available records from the topic.

{% tabs %}
{% tab title="Docker" %}
```
docker run \
    --network=pinot-demo \
    -v /tmp/pinot-quick-start:/tmp/pinot-quick-start \
    --name pinot-streaming-table-creation \
    apachepinot/pinot:latest AddTable \
    -schemaFile /tmp/pinot-quick-start/transcript-schema.json \
    -tableConfigFile /tmp/pinot-quick-start/transcript-table-realtime.json \
    -controllerHost pinot-quickstart \
    -controllerPort 9000 \
    -exec
```
{% endtab %}

{% tab title="Launcher Script" %}
```bash
bin/pinot-admin.sh AddTable \
    -schemaFile /path/to/transcript-schema.json \
    -tableConfigFile /path/to/transcript-table-realtime.json \
    -exec
```
{% endtab %}
{% endtabs %}

## Tune the stream config

### Skip ahead when a partition falls too far behind

If a realtime partition is too far behind, Pinot can skip the backlog at segment-commit time and start the next segment from the latest stream offset instead of the previous segment's `nextOffset`.

Use the following stream configs inside `streamConfigMaps`:

```json
{
  "realtime.segment.offsetAutoReset.enable": "true",
  "realtime.segment.offsetAutoReset.offsetThreshold": "1000000",
  "realtime.segment.offsetAutoReset.timeThresholdSeconds": "3600"
}
```

Pinot checks the thresholds when it seals a consuming segment:

* If `latestOffset - nextOffset` exceeds `realtime.segment.offsetAutoReset.offsetThreshold`, Pinot skips to the latest offset.
* If the next offset is older than `realtime.segment.offsetAutoReset.timeThresholdSeconds`, Pinot also skips to the latest offset.
* Set at least one threshold to a positive value. If both thresholds are unset or non-positive, Pinot keeps the normal `nextOffset`.

This is useful when you prefer to drop an ingestion backlog instead of replaying a partition that has fallen far behind.

### Handle decode errors during stream consumption

By default, Pinot logs decode errors and silently drops the problematic row so that ingestion continues uninterrupted. However, in some scenarios you may prefer to stop ingestion immediately when a decode error occurs so you can investigate and resolve the issue.

You can control this behavior using the `stopOnDecodeError` configuration parameter in your stream config:

```json
{
  "tableName": "transcript",
  "tableType": "REALTIME",
  ...
  "ingestionConfig": {
    "streamIngestionConfig": {
      "streamConfigMaps": [{
        "streamType": "kafka",
        "stream.kafka.topic.name": "transcript-topic",
        "stopOnDecodeError": "true",
        ...
      }]
    }
  },
  ...
}
```

**Configuration options:**

- `"stopOnDecodeError": "true"` - Consumption will immediately stop when a decode error occurs, and the error will be logged with full stack trace. This allows you to investigate the root cause in the server logs before resuming.
- `"stopOnDecodeError": "false"` (default) - The first decode error will be logged, and subsequent errors will be silently dropped. The row with the decode error is skipped, and ingestion continues normally.

Use `"stopOnDecodeError": "true"` when:
- Data quality is critical and you need to catch decode errors immediately
- You're developing or testing a new decoder implementation
- You want to investigate unexpected data format issues

Use `"stopOnDecodeError": "false"` (default) when:
- You expect occasional malformed messages in your stream
- You want ingestion to be resilient and continue despite individual bad records
- Data loss from a few dropped rows is acceptable

### Throttle stream consumption

There are some scenarios where the message rate in the input stream can come in bursts which can lead to long GC pauses on the Pinot servers or affect the ingestion rate of other real-time tables on the same server. If this happens to you, throttle the consumption rate during stream ingestion to better manage overall performance.

There are two independent throttling mechanisms available:

1. Message-rate–based throttling (table level, records/sec)

2. Byte-rate–based throttling (server level, bytes/sec)

Both mechanisms can be enabled simultaneously.

#### Message-rate–based throttling (table level)

Stream consumption throttling can be tuned using the stream config `partition.consumption.rate.limit` for a direct per-partition cap or `topic.consumption.rate.limit` for a topic-wide cap that Pinot divides by the topic partition count.

Here is the sample configuration on how to configure the consumption throttling:

```json
{
  "tableName": "transcript",
  "tableType": "REALTIME",
  ...
  "ingestionConfig": {
    "streamIngestionConfig":,
    "streamConfigMaps": {
      "streamType": "kafka",
      "stream.kafka.topic.name": "transcript-topic",
      ...
      "topic.consumption.rate.limit": 1000
    }
  },
  ...
```

Some things to keep in mind while tuning this config are:

* When you use `topic.consumption.rate.limit`, Pinot divides the topic-wide rate by the number of partitions in the topic and applies the result to each partition consumer. This doesn't take replication factor into account.\
  \
  **Example**\
  topic.consumption.rate.limit - 1000\
  num partitions in Kafka topic - 4\
  replication factor in table - 3\
  \
  Pinot will impose a fixed limit of 1000 / 4 = 250 records per second on each partition. \\
* In case of multi-tenant deployment (where you have more than 1 table in the same server instance), you need to make sure that the rate limit on one table doesn't step on/starve the rate limiting of another table. So, when there is more than 1 table on the same server (which is most likely to happen), you may need to re-tune the throttling threshold for all the streaming tables.\\
* The `pinot.server.consumption.rate.limit` setting must be configured in the server's instance configuration, not in the table configuration. This server-wide rows/sec cap is enforced in addition to any table-level `partition.consumption.rate.limit` or `topic.consumption.rate.limit` cap.

    \
    \\

Once throttling is enabled for a table, you can verify by searching for a log that looks similar to:

{% code overflow="wrap" %}
```markdown
A consumption rate limiter is set up for topic <topic_name> in table <tableName> with rate limit: <rate_limit> (topic rate limit: <topic_rate_limit>, partition count: <partition_count>)
```
{% endcode %}

In addition, you can monitor `CONSUMPTION_RATE_LIMIT` (`consumptionRateLimit`) for the effective per-partition configured cap and `CONSUMPTION_QUOTA_UTILIZATION` (`consumptionQuotaUtilization`) for the per-partition utilization.

Note that any configuration change for `topic.consumption.rate.limit` in the stream config will **NOT** take effect immediately. The new configuration will be picked up from the next consuming segment. In order to enforce the new configuration, you need to trigger forceCommit APIs. Refer to [Pause Stream Ingestion](../../../build-with-pinot/ingestion/stream-ingestion#pause-stream-ingestion) for more details.

```
$ curl -X POST {controllerHost}/tables/{tableName}/forceCommit
```

#### Byte-rate–based throttling (server level)

In addition to message-rate throttling, Pinot supports byte-based stream consumption throttling at the server level.

This throttling mechanism limits the total number of bytes consumed per second by a Pinot server, across all real-time tables and partitions hosted on that server.

##### When to use byte-based throttling

Byte-based throttling is especially useful when:

* Message sizes vary significantly
* Ingestion pressure is driven by payload size rather than record count
* You want to cap network, direct memory, or disk IO usage at the server level
* Multiple real-time tables coexist on the same server

##### Configuration

Byte-based throttling is configured via cluster config, not via table or stream configs.

**Config key**

```pinot.server.consumption.rate.limit.bytes```

The value is specified in bytes per second.

##### Updating the configuration

The configuration can be updated dynamically using the Cluster Config API.

This limits each Pinot server to consume at most 3,000,000 bytes/sec (~3 MB/sec) across all real-time tables.

**Example using curl**
```
curl -X POST
'{controllerHost}/cluster/configs'
-H 'Content-Type: application/json'
-d '{
"pinot.server.consumption.rate.limit.bytes": "3000000"
}'
```

##### How byte-based throttling works

* The byte rate limit is enforced per server
* The limit applies collectively to all consuming partitions and tables hosted on that server
* This throttling is independent of table-level message-rate throttling

##### Interaction with message-rate throttling

If both throttles are enabled:

* Table-level `topic.consumption.rate.limit` controls records/sec per table
* Server-level `pinot.server.consumption.rate.limit.bytes` controls bytes/sec per server
* Pinot enforces both limits
* Consumption is throttled as soon as either limit is reached

This allows precise control when both message count and payload size matter.

##### Dynamic updates and propagation

* Byte-based throttling is updated dynamically via the Cluster Config Change Listener
* No server restart is required
* Changes take effect automatically as servers receive the updated cluster config

##### Verifying throttling

Once enabled, Pinot logs messages indicating that a server-level byte consumption limiter has been applied.

You can also monitor throttling behavior using these metrics:

* `SERVER_CONSUMPTION_RATE_LIMIT` (`serverConsumptionRateLimit`) reports the configured server-wide cap. Pinot sets it to `-1` when server-level rate limiting is disabled.
* `SERVER_CONSUMPTION_QUOTA_UTILIZATION` (`serverConsumptionQuotaUtilization`) reports the server-wide utilization percentage.

If you previously read the server-wide value from `consumptionQuotaUtilization{table="realtimeRowsConsumed"}`, switch dashboards and alerts to `serverConsumptionQuotaUtilization`.


## Custom ingestion support

You can also write an ingestion plugin if the platform you are using is not supported out of the box. For a walkthrough, see [Stream Ingestion Plugin](../../../developers/plugin-architecture/write-custom-plugins/write-your-stream.md).

## Pause stream ingestion

There are some scenarios in which you may want to pause the real-time ingestion while your table is available for queries. For example, if there is a problem with the stream ingestion and, while you are troubleshooting the issue, you still want the queries to be executed on the already ingested data. For these scenarios, you can first issue a Pause request to a Controller host. After troubleshooting with the stream is done, you can issue another request to Controller to resume the consumption.

```bash
$ curl -X POST {controllerHost}/tables/{tableName}/pauseConsumption
$ curl -X POST "{controllerHost}/tables/{tableName}/resumeConsumption?comment=maintenance-complete"
```

For tables with many consuming segments, you can batch the pause request so the controller commits fewer segments at a time:

```bash
$ curl -X POST "{controllerHost}/tables/{tableName}/pauseConsumption?batchSize=50&batchStatusCheckIntervalSec=5&batchStatusCheckTimeoutSec=180"
```

`batchSize` limits how many consuming segments Pinot commits in one batch. `batchStatusCheckIntervalSec` and `batchStatusCheckTimeoutSec` control how often and how long the controller waits for each batch to finish before moving on or failing the pause request.

When you resume a table that ingests from multiple topics without specifying a new offset, Pinot checks each partition's saved offset against the earliest offset still available for that partition. Pinot resumes from the saved offset if the stream still retains it, even when the topic is configured to start new partitions at `largest`. If the saved offset has expired, Pinot reports stream data loss and resumes from the earliest offset still available.

When a `Pause` request is issued, the controller instructs the real-time servers hosting your table to commit their consuming segments immediately. However, the commit process may take some time to complete. Note that `Pause` and `Resume` requests are async. An `OK` response means that instructions for pausing or resuming has been successfully sent to the real-time server. If you want to know if the consumption has actually stopped or resumed, issue a pause status request.

```bash
$ curl -X GET {controllerHost}/tables/{tableName}/pauseStatus
```

The pause status response includes the current `pauseFlag`, the set of `consumingSegments`, the stored `reasonCode`, any persisted `comment`, and the controller-side `timestamp` for the current pause state. When topic-level pause APIs have paused only some stream topics, Pinot also returns `indexOfInactiveTopics` with the zero-based topic indexes that remain inactive. When no explicit comment was stored, Pinot returns a default paused or unpaused message.

On a single-topic table, pausing the only topic pauses the entire table. See [Pause or resume individual topics](../../../reference/api-reference/controller-api.md#pause-or-resume-individual-topics) for status behavior and upgrade guidance.

It's worth noting that consuming segments on real-time servers are stored in volatile memory, and their resources are allocated when the consuming segments are first created. These resources cannot be altered if consumption parameters are changed midway through consumption. It may take hours before these changes take effect. Furthermore, if the parameters are changed in an incompatible way (for example, changing the underlying stream with a completely new set of offsets, or changing the stream endpoint from which to consume messages), it will result in the table getting into an error state.

The pause and resume feature is helpful in these instances. When a pause request is issued by the operator, consuming segments are committed without starting new mutable segments. Instead, new mutable segments are started only when the resume request is issued. This mechanism provides the operators as well as developers with more flexibility. It also enables Pinot to be more resilient to the operational and functional constraints imposed by underlying streams.

There is another feature called `Force Commit` which utilizes the primitives of the pause and resume feature. When the operator issues a force commit request, the current mutable segments will be committed and new ones started right away. Operators can now use this feature for all compatible table config parameter changes to take effect immediately.

```bash
$ curl -X POST {controllerHost}/tables/{tableName}/forceCommit
```

Optional filters and batching (do not combine `partitions` and `segments`):

```bash
$ curl -X POST "{controllerHost}/tables/{tableName}/forceCommit?partitions=0,1&batchSize=50&batchStatusCheckIntervalSec=5&batchStatusCheckTimeoutSec=180"
$ curl -X POST "{controllerHost}/tables/{tableName}/forceCommit?segments=table__0__12__20250610T2140Z,table__1__12__20250610T2140Z"
```

Real-time tables can also be paused automatically by Pinot itself. In particular, when a table exceeds `quota.storage`, the controller marks it paused with reason code `STORAGE_QUOTA_EXCEEDED` and stops creating new consuming segments during periodic validation. Once the table is back within quota, Pinot clears that pause state and allows segment creation to resume. If you want to resume sooner after fixing the quota issue, you can still call `resumeConsumption` manually.

(v 0.12.0+) Once submitted, the forceCommit API returns a jobId that can be used to get the current progress of the forceCommit operation. A sample response and status API call:

```bash
$ curl -X POST {controllerHost}/tables/{tableName}/forceCommit
{
  "forceCommitJobId": "6757284f-b75b-45ce-91d8-a277bdbc06ae",
  "forceCommitStatus": "SUCCESS",
  "jobMetaZKWriteStatus": "SUCCESS"
}

$ curl -X GET {controllerHost}/tables/forceCommitStatus/6757284f-b75b-45ce-91d8-a277bdbc06ae
{
  "jobId": "6757284f-b75b-45ce-91d8-a277bdbc06ae",
  "segmentsForceCommitted": "[\"airlineStats__0__0__20230119T0700Z\",\"airlineStats__1__0__20230119T0700Z\",\"airlineStats__2__0__20230119T0700Z\"]",
  "submissionTimeMs": "1674111682977",
  "numberOfSegmentsYetToBeCommitted": 0,
  "jobType": "FORCE_COMMIT",
  "segmentsYetToBeCommitted": [],
  "tableName": "airlineStats_REALTIME"
}
```

{% hint style="info" %}
The forceCommit request just triggers a regular commit before the consuming segments reach the end criteria, so it follows the same mechanism as regular commit. It is a one-shot request and is not retried automatically upon failure. It is idempotent enough that you may keep issuing it until success if needed.

**HTTP 200 is async acceptance**, not proof that commits finished. `forceCommitStatus=SUCCESS` means the controller initiated the operation; wait until `numberOfSegmentsYetToBeCommitted` is `0` on the status API. `jobMetaZKWriteStatus=FAILED` means commit may still run but Pinot could not persist a trackable job id.

A ZK status entry records submission time and the consuming segments included. Pending progress is derived by comparing that list to the latest IdealState / metadata. The status entry is not deleted on success or failure and can become stale; Pinot keeps a bounded number of force-commit jobs in ZK (default 100 via `controller.force.commit.maxJobsInZK`).

Full parameter tables, mutual exclusion of `partitions` vs `segments`, and failure modes: [Force commit API](../../../reference/api-reference/controller-api.md#post-tablestablenameforcecommit).
{% endhint %}

For incompatible parameter changes, an option is added to the resume request to handle the case of a completely new set of offsets. Operators can now follow a three-step process: First, issue a pause request. Second, change the consumption parameters. Finally, issue the resume request with the appropriate option. These steps will preserve the old data and allow the new data to be consumed immediately. All through the operation, queries will continue to be served.

```bash
$ curl -X POST {controllerHost}/tables/{tableName}/resumeConsumption?consumeFrom=smallest
$ curl -X POST {controllerHost}/tables/{tableName}/resumeConsumption?consumeFrom=largest
```

## Handle partition changes in streams

If a Pinot table is configured to consume using a [Low Level](../../../build-with-pinot/ingestion/stream-ingestion/README.md#create-table-configuration-with-ingestion-configuration) (partition-based) stream type, then it is possible that the partitions of the table change over time. In Kafka, for example, the number of partitions may increase. In Kinesis, the number of partitions may increase _or_ decrease -- some partitions could be merged to create a new one, or existing partitions split to create new ones.

Pinot runs a periodic task called `RealtimeSegmentValidationManager` that monitors such changes and starts consumption on new partitions (or stops consumptions from old ones) as necessary. Since this is a controller [periodic task](../../../basics/components/cluster/controller.md#running-the-periodic-task-manually), it may take some time for Pinot to recognize new partitions and start consuming from them. This may delay the data in new partitions appearing in the results that pinot returns.

If you want to recognize the new partitions sooner, then [manually trigger](../../../basics/components/cluster/controller.md#running-the-periodic-task-manually) the periodic task so as to recognize such data immediately.

For Kafka low-level consumers, the same task can also repair a partition when Pinot is missing the `CONSUMING` segment for a Kafka partition that still exists upstream. Operators can either wait for the next `RealtimeSegmentValidationManager` run or trigger it manually. When Pinot recreates the missing consuming segment, it uses the repair offset selected by validation. If Pinot still has LLC metadata for that partition, it can resume from the stored end offset; otherwise, it typically starts from Kafka's earliest retained offset for that partition, so recovery is limited by Kafka retention.

## Infer ingestion status of real-time tables

Often, it is important to understand the rate of ingestion of data into your real-time table. This is commonly done by looking at the consumption lag of the consumer. The lag itself can be observed in many dimensions. Pinot supports observing consumption lag along the offset dimension and time dimension, whenever applicable (as it depends on the specifics of the connector).

The ingestion status of a connector can be observed by querying either the `/consumingSegmentsInfo` API or the table's `/debug` API, as shown below:

{% code overflow="wrap" lineNumbers="true" %}
```shell
# GET /tables/{tableName}/consumingSegmentsInfo
curl -X GET "http://<controller_url:controller_admin_port>/tables/meetupRsvp/consumingSegmentsInfo" -H "accept: application/json"

# GET /debug/tables/{tableName}
curl -X GET "http://localhost:9000/debug/tables/meetupRsvp?type=REALTIME&verbosity=1" -H "accept: application/json"
```
{% endcode %}

A sample response from a Kafka-based real-time table is shown below. The ingestion status is displayed for each of the CONSUMING segments in the table.

```json
{
  "_segmentToConsumingInfoMap": {
    "meetupRsvp__0__0__20221019T0639Z": [
      {
        "serverName": "Server_192.168.0.103_7000",
        "consumerState": "CONSUMING",
        "lastConsumedTimestamp": 1666161593904,
        "decoderClassName": "org.apache.pinot.plugin.inputformat.json.JSONMessageDecoder", // <-- Decoder actually in use
        "partitionToOffsetMap": { // <<-- Deprecated. See currentOffsetsMap for same info
          "0": "6"
        },
        "partitionOffsetInfo": {
          "currentOffsetsMap": {
            "0": "6" // <-- Current consumer position
          },
          "latestUpstreamOffsetMap": {
            "0": "6"  // <-- Upstream latest position
          },
          "recordsLagMap": {
            "0": "0"  // <-- Lag, in terms of #records behind latest
          },
          "recordsAvailabilityLagMap": {
            "0": "2"  // <-- Lag, in terms of time
          }
        }
      }
    ],
```

| Term                      | Description                                                                                                                                                                                                                                                                |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| decoderClassName          | Fully qualified class name of the `StreamMessageDecoder` actually instantiated for the consuming segment (the source of truth for what is decoding the segment). Useful for confirming which decoder a table resolved to. Absent (null) when the response comes from an older server that does not report it, for example during a rolling upgrade.                                                                                                                                   |
| currentOffsetsMap         | Current consuming offset position per partition                                                                                                                                                                                                                            |
| latestUpstreamOffsetMap   | (Wherever applicable) Latest offset found in the upstream topic partition                                                                                                                                                                                                  |
| recordsLagMap             | (Whenever applicable) Defines how far behind the current record's offset / pointer is from upstream latest record. This is calculated as the difference between the `latestUpstreamOffset` and `currentOffset` for the partition when the lag computation request is made. |
| recordsAvailabilityLagMap | (Whenever applicable) Defines how soon after record ingestion was the record consumed by Pinot. This is calculated as the difference between the time the record was consumed and the time at which the record was ingested upstream.                                      |

When Pinot cannot compute a lag value, it returns the string sentinel `NOT_CALCULATED` instead of a numeric placeholder. This happens, for example, when the stream connector cannot provide the latest upstream offset for a partition or when the last consumed record does not have a valid upstream ingestion timestamp. Pinot uses the same sentinel in both the `/consumingSegmentsInfo` and `/debug` responses.

## Monitor real-time ingestion

Real-time ingestion includes 3 stages of message processing: Decode, Transform, and Index.

In each of these stages, a failure can happen which may or may not result in an ingestion failure. The following metrics are available to investigate ingestion issues:

1. Decode stage -> an error here is recorded as `INVALID_REALTIME_ROWS_DROPPED`
2. Transform stage -> possible errors here are:
   1. When a message gets dropped due to the [FILTER](../../../build-with-pinot/ingestion/ingestion-level-transformations.md#filtering) transform, it is recorded as `REALTIME_ROWS_FILTERED`
   2. When the transform pipeline sets the `$INCOMPLETE_RECORD_KEY$` key in the message, it is recorded as `INCOMPLETE_REALTIME_ROWS_CONSUMED` , only when `continueOnError` configuration is enabled. If the `continueOnError` is not enabled, the ingestion fails.
3. Index stage -> When there is failure at this stage, the ingestion typically stops and marks the partition as ERROR.

There is yet another metric called `ROWS_WITH_ERROR` which is the sum of all error counts in the 3 stages above.

Furthermore, the metric `REALTIME_CONSUMPTION_EXCEPTIONS` gets incremented whenever there is a transient/permanent stream exception seen during consumption.

These metrics can be used to understand why ingestion failed for a particular table partition before diving into the server logs.
