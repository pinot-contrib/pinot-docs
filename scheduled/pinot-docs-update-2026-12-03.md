# Pinot docs update — 2026-12-03 UTC

## Catch-up check — 2026-12-03T02:15:18Z

This run processed the delayed 2026-12-01T05:12:41.254Z heartbeat against the live shared checkpoint. The complete GitHub inventory matched all 12 first-parent commits after `2026-11-30T19:27:41Z` on `master`. Five additional dependency updates merged during the run and were included.

- [Pinot #20416](https://github.com/apache/pinot/pull/20416): AWS SDK BOM version bump only; no Pinot API, configuration, or workflow change.
- [Pinot #20415](https://github.com/apache/pinot/pull/20415): Mockito test dependency version bump only.
- [Pinot #19448](https://github.com/apache/pinot/pull/19448) → [docs #1235](https://github.com/pinot-contrib/pinot-docs/pull/1235) merged; [upstream link verified](https://github.com/apache/pinot/pull/19448#issuecomment-7365334703): Documented how to build the thin plugin distribution, its shared dependency layout, and its Spark/Hadoop and plugin-selection limitations.
- [Pinot #20440](https://github.com/apache/pinot/pull/20440) → [docs #1233](https://github.com/pinot-contrib/pinot-docs/pull/1233) merged; [upstream link verified](https://github.com/apache/pinot/pull/20440#issuecomment-7365334701): Documented when the broker reports the originating worker failure and when cancellation remains visible, including the mixed-version fallback.
- [Pinot #20439](https://github.com/apache/pinot/pull/20439): Reuses a searcher for unfiltered HNSW queries on consuming segments. The configured commit-based visibility and query interface remain unchanged.
- [Pinot #20430](https://github.com/apache/pinot/pull/20430) → [docs #1234](https://github.com/pinot-contrib/pinot-docs/pull/1234) merged; [upstream link verified](https://github.com/apache/pinot/pull/20430#issuecomment-7365334738): Documented that the existing broker query log length now applies to received and completion records, after redaction, with no default change.
- [Pinot #20423](https://github.com/apache/pinot/pull/20423): File-backed cursor-store input hardening; clients already pass the broker-issued request ID, and valid cursor requests are unchanged.
- [Pinot #20435](https://github.com/apache/pinot/pull/20435): AWS SDK BOM version bump only; no Pinot API, configuration, or workflow change.
- [Pinot #20437](https://github.com/apache/pinot/pull/20437): LZ4 library version bump only; no Pinot codec setting or workflow change.
- [Pinot #20438](https://github.com/apache/pinot/pull/20438): Nimbus JOSE/JWT dependency version bump only; no Pinot authentication settings changed.
- [Pinot #20443](https://github.com/apache/pinot/pull/20443): Flink dependency patch bump only; no connector configuration or compatibility guidance changed.
- [Pinot #20444](https://github.com/apache/pinot/pull/20444): Scala Maven plugin version bump only; no source-build workflow change.

Local changed-file validation and hosted docs and GitBook checks passed on all three follow-ups. No pending follow-ups. Shared checkpoint advanced to `2026-12-03T02:17:55Z`. Slack summary delivered.

## Hourly check — 2026-12-03T02:39:16.086Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T03:41:46.779Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T04:39:47.298Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T05:38:47.904Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T06:34:48.794Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T07:33:23.578Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T08:34:55.589Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T09:30:55.193Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T10:34:56.835Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T11:37:27.215Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T12:41:28.771Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T02:17:55Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T13:38:59.994Z

The paginated GitHub inventory matched four first-parent merges after `2026-12-03T02:17:55Z`. Each changed only a version in the root `pom.xml`.

- [Pinot #20449](https://github.com/apache/pinot/pull/20449): JavaCC Maven plugin version only; no parser syntax or build instructions changed.
- [Pinot #20450](https://github.com/apache/pinot/pull/20450): Build Helper Maven plugin version only; no build command or supported configuration changed.
- [Pinot #20452](https://github.com/apache/pinot/pull/20452): AWS SDK BOM version only; no Pinot connector configuration or workflow changed.
- [Pinot #20453](https://github.com/apache/pinot/pull/20453): Checkstyle version only; no style rules or contributor commands changed.

No pending follow-ups or new docs PRs. The checkpoint advanced to `2026-12-03T13:22:26Z`. No Slack summary was sent.

## Hourly check — 2026-12-03T14:42:00.539Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T13:22:26Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T15:46:30.759Z

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T13:22:26Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## Hourly check — 2026-12-03T18:49:34.026Z

The paginated GitHub inventory matched one first-parent merge after `2026-12-03T13:22:26Z`.

- [Pinot #20411](https://github.com/apache/pinot/pull/20411): The Confluent JSON plugin security fix updates a transitive dependency and its license entry only; no documented setup, configuration, or operator action changed.

No pending follow-ups or new docs PRs. The checkpoint advanced to `2026-12-03T18:48:24Z`. No Slack summary was sent.

## Hourly check — 2026-12-03T19:45:34.193Z

The paginated GitHub inventory matched one first-parent merge after `2026-12-03T18:48:24Z`.

- [Pinot #20448](https://github.com/apache/pinot/pull/20448) → [docs #1236](https://github.com/pinot-contrib/pinot-docs/pull/1236): Documented the corrected raw multi-value entry count for newly sealed realtime segments and when older segments need a rebuild rather than a reload. The local docs validator, hosted docs checks, and both GitBook checks passed. The docs PR was squash-merged and its [upstream comment](https://github.com/apache/pinot/pull/20448#issuecomment-7390262925) verified.

No pending follow-ups. The checkpoint advanced to `2026-12-03T18:53:33Z`. Slack summary delivered.

## 20:45 UTC — hourly check

The paginated GitHub inventory matched the first-parent history on `master`: no new merges after `2026-12-03T18:53:33Z`. No pending follow-ups, new docs PRs, or Slack summary. The checkpoint is unchanged.

## 21:46 UTC — hourly check

The paginated GitHub inventory and first-parent history on `master` agree: no merges after `2026-12-03T18:53:33Z`. No pending follow-ups or new docs PRs. The checkpoint is unchanged; no Slack summary was sent.

## 22:50 UTC — hourly check

The paginated GitHub inventory matched one first-parent merge after `2026-12-03T18:53:33Z`.

- [Pinot #20451](https://github.com/apache/pinot/pull/20451): The Maven exec plugin version changed, but its use for creating and removing the distribution build symlink did not. No Pinot docs change needed.

No pending follow-ups or new docs PRs. The checkpoint advanced to `2026-12-03T22:21:17Z`; no Slack summary was sent.

## 23:46 UTC — hourly check

The paginated GitHub inventory and first-parent history on `master` agree: no merges after `2026-12-03T22:21:17Z`. No pending follow-ups or new docs PRs. The checkpoint is unchanged; no Slack summary was sent.
