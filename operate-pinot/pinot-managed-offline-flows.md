# Pinot managed Offline flows

Managed offline flows allow you to transition data from real-time to offline tables. This feature automatically manage the movement of the data to a corresponding OFFLINE table, so you don't have to write any offline jobs.

The most common use case for Pinot is providing real-time analytics based on streaming data with a real-time table. However, there's a few reasons you might want to also have that data available in an offline table, including the following examples:

* In real-time tables, you can't easily replace segments or remove duplicate columns because all data must come in through streaming.
* In real-time tables, there's no way to backfill a specific day's data, whereas for offline tables, you can run a one-off backfill job.
* In real-time tables, the data tends to be highly granular. Offline tables let you look at bigger windows of data, including rollups for the time column, aggregations across common dimensions, better compression, and dedup.

## How it works

There are two parts to the process: task generation and task execution.

### Task generation

The task generator (running on the Pinot controller) creates tasks to be run by a [Pinot minion](../basics/components/cluster/minion.md).

The task generator determines the window start and end time based on the provided configuration. It then checks to see if any of the completed segments are eligible by checking their start and end time, beginning with the segment with the earliest time. Eligible segments must overlap with that window, as shown in the diagram below:

![Real-Time to Offline Job - Selecting eligible segments](../.gitbook/assets/realtime-offline.png) _Real-time to offline job Selecting eligible segments_

There must be at least one completed/flushed segment in the real-time table, otherwise the task won't try to create any offline segments.

As long as some segments match the window, a task will be created and sent to the Minion. If no matching segments are found for the window, the generator will move to the next time window and repeat the process.

When the generator is checking the most recently completed segment, it will make sure that the segment crosses over the end of the window to make sure that the consuming segment doesn't contain some portion of the window.

### Task execution

Once the minion receives a task to execute, it does the following steps:

1. Downloads the existing segments.
2. Filter records based on the time window
3. Round the time value in the records (optional)
4. Partition the records if partitioning is enabled in the table config
5. Merge records based on the merge type
6. Sort records if sorting is enabled in the table config
7. Uploads new segments to the Pinot controller.

For upsert-enabled tables, the task fetches valid document IDs from the servers to exclude stale versions of updated records, ensuring only the latest version of each record is included in the offline segments.

Managed offline flows moves records from the real-time table to the offline table one `time window` at a time. For example, if the real-time table has records with timestamp starting 10-24-2020T13:56:00, then the Pinot managed offline flows will move records for the time window \[10-24-2020, 10-25-2020) in the first run, followed by \[10-25-2020, 10-26-2020) in the next run, followed by \[10-26-2020, 10-27-2020) in the next run, and so on. This **window length** of one day is just the default, and it can be configured to any length of your choice.

The task only moves completed (`ONLINE`) segments of the real-time table. If the window's data falls into the `CONSUMING` segment, the task skips that run will be skipped.

![Managed offline flows](../.gitbook/assets/realtime-offline.png)

### Configure the real-time to offline job

1. Start a Pinot minion (link).
2. Add `RealtimeToOfflineSegmentsTask` to the task configuration of your real-time table. For details on each property, see the [configuration section below](#tasktypeconfigsmaprealtimetoofflinesegmentstask-configuration).

```
"tableName": "myTable_REALTIME",
"tableType": "REALTIME",
...
...
"task": {
    "taskTypeConfigsMap": {
      "RealtimeToOfflineSegmentsTask": {
        "bucketTimePeriod": "6h",
        "bufferTimePeriod": "5d",
        "roundBucketTimePeriod": "1h",
        "mergeType": "rollup",
        "score.aggregationType": "max",
        "userSketch.aggregationType": "distinctCountThetaSketch",
        "aggregationFunctionParameters.userSketch.nominalEntries": "4096",
        "maxNumRecordsPerSegment": "100000"
      }
    }
  }
```

3. For upsert tables, ensure snapshot recovery is enabled in the upsert config:

```json
"upsertConfig": {
    "mode": "FULL",
    "snapshot": "ENABLE"
}
```

The task fetches valid document IDs from servers to filter out stale records. This requires `snapshot` to not be set to `DISABLE`. See [upsert snapshot](../build-with-pinot/ingestion/upsert-and-dedup/upsert.md#enable-validdocids-snapshots-for-upsert-metadata-recovery) for details.

4. Create the corresponding offline table.
5. Enable the `PinotTaskManager` periodic task using one of the two methods described in [Auto-schedule](../basics/components/cluster/minion.md#auto-schedule).
6. Restart the controller.

## `taskTypeConfigsMap.RealtimeToOfflineSegmentsTask` configuration

```

| Property                     | Description                                                                                                                                                                                                                                                                                                                                                                           | Default   |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| bucketTimePeriod             | Time window size for each run. For example, if set to `1h`, each task will process one hour of data at a time. Adjust this to change the time window.                                                                                                                                                                                                                                 | 1d        |
| bufferTimePeriod             | Buffer time. The job won't schedule tasks unless the time window is older than this buffer. Configure this property according to how late you expect your data. For example, if your system can emit events later than three days, set this to `3d` to make sure those are included. Note that once a given time window has been processed, it will never be processed again.         | 2d        |
| roundBucketTimePeriod        | Determines whether to round the time value before merging the rows. This is useful if time column is highly granular in the real-time table and not needed. In the offline table, you can roll up the time values. For example, if you have milliseconds granularity in real-time table, but you're okay with minute level granularity in the application, set this property to `1m`. | None      |
| mergeType                    | Set to one of the following options: - `concat`: No aggregations - `rollup`: Perform metrics aggregations across common dimensions and time - `dedup`: Deduplicate rows with the same values                                                                                                                                                                                          | concat    |
| {metricName}.aggregationType | If you set `mergeType` to `rollup`, this property determines the aggregation function to apply to the specified metric. Only applicable for `rollup` case. Supported values include `sum`, `max`, `min`, `avg`, `distinctCountHLL`, `distinctCountThetaSketch`, `distinctCountTupleSketch`, `distinctCountCpcSketch`, `distinctCountULL`, `firstWithTime`, and `lastWithTime`.                                       | sum       |
| aggregationFunctionParameters.{metricName}.nominalEntries | Configure the nominal entries for a `Theta` or `Tuple` DataSketch metric, providing more control over how sketches are merged in different time buckets. This can reduce storage when historical data does not require high precision.                                                                                                                                                | `16384` |
| aggregationFunctionParameters.{metricName}.samplingProbability | Configure the sampling probability for a `Theta` sketch metric, providing more control over sampling when merging different time buckets. This can reduce storage when historical data does not require high precision.                                                                                                                                    | `1.0` (no sampling) |
| aggregationFunctionParameters.{metricName}.lgK | Configure the `lgK` value for a `CPC` DataSketch metric, providing more control over how sketches are merged in different time buckets. This can reduce storage when historical data does not require high precision.                                                                                                                                                 | `12` |
| maxNumRecordsPerSegment      | Determines the maximum number of records allowed in a  generated segment. Useful if the time window has many records, but you don't want them all in the same segment.                                                                                                                                                                                                                | 5,000,000 |
| numSegmentsBatchPerServerRequest | For upsert tables only. Number of segments to include in each batch when fetching valid document IDs from servers. Tune this if you have a large number of segments per time window.                                                                                                                                                                                              | 500       |
```

For `avg`, declare the metric as a `BYTES` column in the schema and store serialized `AvgPair` values (`sum + count`), such as values produced by an `AVG` ingestion aggregation or star-tree. The task combines the stored sums and counts instead of averaging scalar averages, so the final `AVG` stays correct after moving data into offline rollup segments. Pinot also validates bytes-backed rollup aggregations against the schema before scheduling the task, so `avg` and other serialized aggregations must target `BYTES` columns.

For `firstWithTime` and `lastWithTime`, the configured column must be a metric column, and the table time column must have a DateTime spec in the schema. Ordering is exact within a single rollup pass because Pinot uses the original pre-rounding time, but ordering becomes approximate across multi-pass merges or re-merges because earlier passes keep only the rounded bucket time. If multiple rows in a rollup group have the same timestamp, either value can be chosen. Upgrade all minions before enabling these aggregation types, or older minions will fail the task.
