# Server Startup Status Checkers

## Overview

When operating Pinot in a production environment, it's not always ideal to have servers immediately available for querying when they have started up. This is especially so for real-time servers that may have to re-consume some amount of data before they are "caught up". Pinot offers several strategies for determining when a server is up, healthy, and available for querying.

### Health Checks

Pinot servers have several endpoints for determining the health of the servers.&#x20;

By default, the admin API port is `8097;` for example, `<host>:8097/health:`

`GET /health/liveness` answers "is this server up." This only ensures that the server was able to start, and you can connect to it.

`GET /health/readiness` answers "is this server up and ready to serve data." The checkers below determine if the "readiness" aspect returns `OK`.

`GET /health` performs the same check as the readiness endpoint.

## No Consuming Status Check (Default Behavior)

It's possible to operate Pinot with no checkers at all by disabling the following configurations, but this is not recommended. Instead, the defaults here are the following:

```
# this is the default, 10 minutes.
pinot.server.startup.timeoutMs=600000
# this is the default. you do not have to specify this.
pinot.server.startup.enableServiceStatusCheck=true
```

Pinot will wait up to 10 minutes for all server startup operations to complete. This will wait for the server's Ideal State to match its External State before marking the server as healthy. This could be mean downloading segments, building indices, and creating consumption streams. It is recommended to start with the default time and add more time as needed.

Waiting for Ideal State to match External State is not configurable. If `enableServiceStatusCheck=true`, this will always be one of the checks.

## Monitoring Startup Checker Timing

Pinot exposes server-level startup gauges so you can see which checks are still blocking readiness and how long each one took to first report healthy:

* `STARTUP_STATUS_CHECK_IN_PROGRESS` is `1` while startup service-status polling is running and `0` after it finishes.
* `STARTUP_CURRENT_STATE_MATCH_TIME_MS` records how long it took the ideal-state/current-state check to first report `GOOD`.
* `STARTUP_EXTERNAL_VIEW_MATCH_TIME_MS` records how long it took the ideal-state/external-view check to first report `GOOD`.
* `STARTUP_REALTIME_CONSUMPTION_CATCHUP_TIME_MS` records how long it took the realtime catchup check to first report `GOOD` when you use the offset-based or freshness-based checker.

Pinot does not emit `STARTUP_REALTIME_CONSUMPTION_CATCHUP_TIME_MS` for the static wait mode because that path becomes healthy strictly from wall-clock time elapsed, not from observed catchup progress.

## Static Consumption Wait

The most basic startup check is the static one. It is configured by the following:

```
# this is the default, 10 minutes.
pinot.server.startup.timeoutMs=600000
# this is the default. you do not have to specify this.
pinot.server.startup.enableServiceStatusCheck=true
# the default is 0, and the server will not wait
pinot.server.starter.realtimeConsumptionCatchupWaitMs=60000
```

In the above example, a Pinot server will wait 60 seconds for all consuming segments before becoming healthy and available for serving queries. This gives the servers 1 minute to consume data un-throttled before being marked as healthy. Overall, the server will still only wait 10 minutes for all startup actions to complete. So make sure `realtimeConsumptionCatchupWaitMs` < `timeoutMs`.

## Offset Based Segment Checker

The offset-based checker captures the latest available stream offset for each consuming segment at startup. A segment qualifies as caught up when its consumer position reaches that offset. Once all segments are caught up, the checker reports healthy.

For transactional topics on the Kafka 4.x connector, the offset-based checker and the offset check in the freshness-based checker count progress past transaction control records, even when a poll returns no records to ingest. A trailing commit marker no longer keeps the offset check waiting for another data record. This does not change where Pinot resumes fetching records or the end offset it commits for a segment.

```
# this is the default, 10 minutes.
pinot.server.startup.timeoutMs=600000
# this is the default. you do not have to specify this.
pinot.server.startup.enableServiceStatusCheck=true
# the default is 0, and the server will not wait
pinot.server.starter.realtimeConsumptionCatchupWaitMs=60000
# this is disabled by default.
pinot.server.starter.enableRealtimeOffsetBasedConsumptionStatusChecker=true
```

There are some caveats to note here:

* `realtimeConsumptionCatchupWaitMs` must still be set. This checker will only wait as long as the value for `realtimeConsumptionCatchupWaitMs`.
* This checker will not ever recompute end offsets after it starts. With high real-time volume, you will still be behind. This means if your server takes 8 minutes to startup and have this checker become healthy, you will be 8 minutes behind and rapidly consuming data once the server starts serving queries.

## Freshness Based Segment Checker

The strictest checker Pinot offers is the freshness based one. This works similarly to the offset checker but with an extra condition. The actual events in that stream must meet a minimum freshness before the server is marked as healthy. This checker provides the best freshness guarantees for real-time data at the expense of longer startup time.

```
# this is the default, 10 minutes.
pinot.server.startup.timeoutMs=600000

# this is the default. you do not have to specify this.
pinot.server.startup.enableServiceStatusCheck=true

# the default is 0, and the server will not wait
pinot.server.starter.realtimeConsumptionCatchupWaitMs=60000

# this is disabled by default.
pinot.server.starter.enableRealtimeFreshnessBasedConsumptionStatusChecker=true

# this is the default. The server wants events to be no more than 10
# seconds old.
pinot.server.starter.realtimeMinFreshnessMs=10000

# this is the default. the server will keep waiting for segments to catch up
# even if they are not making progress.
pinot.server.starter.realtimeFreshnessIdleTimeoutMs=0

# the server will still start and serve queries if it not caught up
pinot.server.starter.exitServerOnStartupStatusFailure=false
```

In the example above, the Pinot server waits up to 1 minute for the consuming streams to meet the freshness check, which looks for data within 10 seconds of the current time. It also accepts a segment whose consumer position has reached the latest available stream offset. This lets low-volume streams pass even when no recent events are available.

There are still some caveats that apply here:

* `realtimeConsumptionCatchupWaitMs` must still be set. This checker will only wait as long as the value for `realtimeConsumptionCatchupWaitMs`.
* your events must implement `getMetadataAtIndex` to pass the event timestamp correctly. The current kafka, kinesis, and pulsar implementations already do this using the event ingestion time. But if your data takes multiple hops, it will only count the freshness from the last hop.

## Recommend Configurations

#### QA

```
pinot.server.startup.enableServiceStatusCheck=true
pinot.server.starter.enableRealtimeFreshnessBasedConsumptionStatusChecker=true

# these should be set to your environment based on how long
# catching up typically takes.
pinot.server.startup.timeoutMs=<your_timeout_ms>
pinot.server.starter.realtimeConsumptionCatchupWaitMs=<your_timeout_ms>
pinot.server.starter.realtimeMinFreshnessMs=<your_desired_freshness>

pinot.server.starter.realtimeFreshnessIdleTimeoutMs=1000
pinot.server.startup.exitOnServiceStatusCheckFailure=false
```

The recommended configurations in QA attempt to balance performing valid checks with fast and successful startup. We do not exit the server if startup status is failing to avoid crashloops, but we also do not wait indefinitely to catch up if events are not being consumed. A stuck partition will lead to ingestion lag here.

#### Production

```
pinot.server.startup.enableServiceStatusCheck=true
pinot.server.starter.enableRealtimeFreshnessBasedConsumptionStatusChecker=true

# these should be set to your environment based on how long
# catching up typically takes.
pinot.server.startup.timeoutMs=<your_timeout_ms>
pinot.server.starter.realtimeConsumptionCatchupWaitMs=<your_timeout_ms>
pinot.server.starter.realtimeMinFreshnessMs=<your_desired_freshness>

pinot.server.starter.realtimeFreshnessIdleTimeoutMs=0
pinot.server.startup.exitOnServiceStatusCheckFailure=true
```

The recommended configurations in production optimize for the highest availability, correctness, and lowest ingestion lag. We wait indefinitely for segment freshness to match the minimum criteria, and we stop the server if status checks are not met by the timeout.

It is important to get your timeout configuration correct, otherwise servers will indefinitely stop if they cannot meet the freshness threshold in the allotted time.
