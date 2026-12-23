# Upsert Compaction Task

The Upsert Compaction Task allows you reclaim disk space occupied by older version of your records. 

This task is only supported for REALTIME tables with upsert enabled.

{% hint style="warning" %}
Do not configure `UpsertCompactionTask` when `upsertConfig.metadataTTL` is greater than zero. Pinot rejects this combination when it schedules the task because the compaction and metadata-TTL cleanup paths use incompatible definitions of valid records. Disable the task or unset `metadataTTL`; changing `metadataTTL` requires a server restart to take effect.
{% endhint %}

### Task overview

The Upsert Compaction Task selects completed segments for compaction based on the provided task configuration and generates a replacement segment for each segment that meets the selection criteria.

If a completed segment has no valid records, the controller can delete it directly without scheduling a compaction task. The [replica checks](#replica-agreement) still apply.

The Upsert Compaction Task uses the Minion Task Framework, and therefore consists of Generator and Executor classes.

* **UpsertCompactionTaskGenerator**:  Invoked by the Pinot Controller according the specified schedule. It’s `generateTasks` method:
  * Retrieves segment metadata for the table’s completed segments.
  * Retrieves validDocIds from the servers hosting the completed segments.
  * Processes validDocIds to determine which segments to compact or delete.
  * Generates tasks for completed segments that meet the compaction criteria.
* **UpsertCompactionTaskExecutor**: Invoked by a Pinot Minion.
  * Retrieves validDocIds for the segment specified in the task config.
  * Uses a `CompactedRecordReader` to generate a new segment with only the valid records.

### Replica agreement

Both `UpsertCompactionTask` and `UpsertCompactMergeTask` use the `validDocIdsValidationMode` task setting:

| Mode | Before scheduling a rewrite | Before rewriting on the minion |
| ---- | --------------------------- | ------------------------------- |
| `STRICT` (default) | All ONLINE replicas must respond, pass health and checksum checks, and report the same valid-document count. | All ONLINE replicas must pass the checks and agree on the actual valid document IDs. |
| `EXECUTOR_ONLY` | The controller can schedule from one healthy replica with a matching checksum and at least one valid document. | Same checks as `STRICT`. |

In both modes, the controller deletes a segment only after the replica checks confirm zero valid documents and every server assigned to the segment in Helix's ideal state has responded. Servers explicitly assigned `OFFLINE` are excluded from this response requirement. If a required server is unavailable, the controller keeps the segment and can reconsider it on a later run.

Remove `validDocIdsConsensusMode` from task configs when upgrading. It no longer changes behavior. The controller logs a warning for old values other than `EQUAL`, including `UNSAFE` and `MOST_VALID_DOCS`.

The controller meter `UpsertCompactMergeSegmentsSkipped` counts segments that fail replica checks in either task's generator, including segments that `EXECUTOR_ONLY` still schedules and empty segments that the controller keeps because an assigned server did not respond. Segments with no replica responses do not reach the check.

### Configuration

1. Start a Pinot Minion.

2. Set up your REALTIME table. Add "UpsertCompactionTask" in the task configs, like this:
```
"tableName": "upsert_enabled_REALTIME",
"tableType": "REALTIME",
...
...
"task": {
    "taskTypeConfigsMap": {
        "UpsertCompactionTask": {
            "schedule": "0 */5 * ? * *",
            "bufferTimePeriod": "7d",
            "invalidRecordsThresholdPercent": "30",
            "invalidRecordsThresholdCount": "100000"
        }
    }
}
```

3. Enable PinotTaskManager (disabled by default) by adding the `controller.task` properties below to your [controller conf](../reference/configuration-reference/controller.md), and then restart the controller (required).

```
controller.task.scheduler.enabled=true
controller.task.frequencyPeriod=1h  #Alternative to "schedule" in task config. 
```

| Property                     | Description                                                                                                                            | Default |
| ---------------------------- |----------------------------------------------------------------------------------------------------------------------------------------|---------|
| bufferTimePeriod | The minimum amount of time that has elapsed since the segment was consuming | 7d |
| invalidRecordsThresholdPercent             | A limit to the amount of older records allowed in the completed segment represented as a percentage of the total number of records in the segment (i.e. old records / total records). Must be configured if invalidRecordsThresholdCount isn’t configured. | 0       |
| invalidRecordsThresholdCount | A limit to the amount of older records allowed in the completed segment represented as a record count. Must be configured if invalidRecordsThresholdPercent isn’t configured. | 0 |

{% hint style="info" %}
**Original design doc**: [https://docs.google.com/document/d/1tDFjyun81KiMfAVO-A7ZFL1mGNm1VEkXDcxqOov8aeI/edit?usp=sharing](https://docs.google.com/document/d/1tDFjyun81KiMfAVO-A7ZFL1mGNm1VEkXDcxqOov8aeI/edit?usp=sharing)

**Issue**: [https://github.com/apache/pinot/issues/6912](https://github.com/apache/pinot/issues/6912)
{% endhint %}
