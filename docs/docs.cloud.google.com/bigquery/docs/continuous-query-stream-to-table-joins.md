---
name: documents/docs.cloud.google.com/bigquery/docs/continuous-query-stream-to-table-joins
uri: https://docs.cloud.google.com/bigquery/docs/continuous-query-stream-to-table-joins
title: Use stream-to-table joins in continuous queries
description: Use stream-to-table joins in BigQuery continuous queries.
data_source: docs.cloud.google.com
---

# Use stream-to-table joins in continuous queries

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Note:** To request support or provide feedback for this feature, send an email to <bq-continuous-queries-feedback@google.com> .

You can use stream-to-table joins in [continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction) to analyze data from live event streams against [slowly changing dimension tables](https://en.wikipedia.org/wiki/Slowly_changing_dimension) without building lookup caches or restarting queries when data changes. Common use cases for stream-to-table joins include enriching incoming events data with user profiles and combining stream enrichment with [window aggregations](https://docs.cloud.google.com/bigquery/docs/window-aggregations) in one pipeline.

Unlike [stream-to-stream joins in continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-query-joins) , stream-to-table joins don't require a time-range join predicate. Every streaming event joins against the latest available snapshot of the dimension table at processing time.

## Limitations

The following limitations apply to stream-to-table joins in continuous queries:

- All standard [continuous query limitations](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction#limitations) apply.
- The `SNAPSHOT` function is supported only with continuous queries. Including it in a non-continuous query returns an error.
- Joins with BigQuery [change data capture (CDC)](https://docs.cloud.google.com/bigquery/docs/change-data-capture) tables don't include recently streamed row modifications that have yet to be applied by a background job.

## The `SNAPSHOT` function

Stream-to-table joins in continuous queries use the `SNAPSHOT` table-valued function (TVF) on the base dimension table to make it compatible with the real-time data stream in continuous queries.

When a continuous query starts, BigQuery captures an initial snapshot of the base dimension table before returning joined rows. As streaming events arrive, each event probes the active table snapshot and returns matched rows immediately. BigQuery periodically checks the dimension table and refreshes the snapshot in the background to stay within a specified `max_staleness` interval. If the dimension table hasn't changed since the previous scan, redundant data reloads are skipped automatically.

If a refresh is delayed and the active snapshot reaches the `max_staleness` limit, BigQuery temporarily buffers incoming stream events until the fresh snapshot is ready.

### Syntax

The `SNAPSHOT` TVF has the following syntax:

```sql
SNAPSHOT(
  TABLE TABLE_NAME,
  max_staleness => INTERVAL MAX_STALENESS_INTERVAL
)
```

Replace the following:

- ` ``TABLE_NAME`` ` : the name of the base BigQuery dimension table. Views, materialized views, subqueries, and Pub/Sub external tables aren't supported, but [Apache Iceberg managed tables](https://docs.cloud.google.com/bigquery/docs/biglake-iceberg-tables-in-bigquery) are.
- ` ``MAX_STALENESS_INTERVAL`` ` : an `INTERVAL` value that specifies the maximum acceptable age of the dimension table snapshot relative to processing time—for example, `INTERVAL 10 MINUTE` . The value must be a constant `INTERVAL` literal of at least five minutes, without year, month, or nanosecond components.

The output of the `SNAPSHOT` function matches all columns and data types of the input table.

## Join considerations

In stream-to-table joins, the stream must appear on the left side and the dimension table snapshot must appear on the right side. Updates to the dimension table affect future stream events after the next snapshot refresh; they don't retroactively update or return previously matched rows. Incompatible schema changes to the dimension table, such as dropping a referenced column, cancel the continuous query.

The following join types are supported:

- `INNER JOIN` : returns enriched rows only when a streaming event matches one or more rows in the active dimension table snapshot.
- `LEFT OUTER JOIN` : returns every streaming event. Dimension table columns are populated with the `NULL` value when no match exists in the active snapshot.

The following join types aren't supported:

- `RIGHT OUTER JOIN`
- `FULL OUTER JOIN`

Additionally, `EXISTS / NOT EXISTS` subqueries, `WHERE` clauses, `SELECT` statements, and `UNNEST` operations are all supported on the dimension table snapshot before the join. However, aggregations and joins between multiple dimension tables aren't supported.

## Examples

The following examples show several use cases for stream-to-table joins with continuous queries. Each example can only be run as a continuous query.

### Stream-to-table enrichment

The following example enriches an incoming stream of user watch events with profile attributes from a slowly changing `user_profiles` dimension table, including `NULL` values for unmatched stream events:

```sql
INSERT INTO `my_project.analytics.enriched_watch_events` (
  event_time,
  user_id,
  video_id,
  user_tier,
  country)
SELECT
  events.event_time,
  events.user_id,
  events.video_id,
  profiles.subscription_tier AS user_tier,
  profiles.country
FROM APPENDS(TABLE `my_project.raw.watch_events`) AS events
LEFT OUTER JOIN
  SNAPSHOT(
    TABLE `my_project.dimensions.user_profiles`,
    max_staleness => INTERVAL 1 HOUR)
  AS profiles
  ON events.user_id = profiles.user_id;
```

### Filtered multi-table stream enrichment

The following example enriches a real-time orders stream with two dimension tables (products and stores), applying a filter on the active product catalog before joining:

```sql
INSERT INTO `my_project.analytics.enriched_orders` (
  order_id,
  order_ts,
  product_name,
  category,
  store_region,
  total_amount)
WITH active_products AS (
  SELECT product_id, product_name, category
  FROM SNAPSHOT(
    TABLE `my_project.dimensions.products`,
    max_staleness => INTERVAL 15 MINUTE)
  WHERE is_active = TRUE)
SELECT
  o.order_id,
  o.order_ts,
  p.product_name,
  p.category,
  s.region AS store_region,
  o.quantity * o.unit_price AS total_amount
FROM APPENDS(TABLE `my_project.raw.orders`) AS o
INNER JOIN active_products AS p
  ON o.product_id = p.product_id
INNER JOIN
  SNAPSHOT(
    TABLE `my_project.dimensions.stores`,
    max_staleness => INTERVAL 30 MINUTE)
  AS s
  ON o.store_id = s.store_id;
```

### Stream enrichment and aggregation in a `TUMBLE` window

The following example combines a stream-to-table join with a `TUMBLE` windowed aggregation to compute per-campaign unique user click metrics every five minutes:

```sql
INSERT INTO `my_project.analytics.campaign_5m_metrics` (
  window_start,
  window_end,
  campaign_name,
  total_clicks,
  unique_users)
WITH enriched_clicks AS (
  SELECT
    c._CHANGE_TIMESTAMP AS event_ts,
    c.user_id,
    camp.campaign_name
  FROM APPENDS(TABLE `my_project.raw.ad_clicks`) AS c
  INNER JOIN
    SNAPSHOT(
      TABLE `my_project.dimensions.campaigns`,
      max_staleness => INTERVAL 10 MINUTE)
    AS camp
    ON c.campaign_id = camp.campaign_id)
SELECT
  window_start,
  window_end,
  campaign_name,
  COUNT(*) AS total_clicks,
  COUNT(DISTINCT user_id) AS unique_users
FROM TUMBLE(TABLE enriched_clicks, 'event_ts', INTERVAL 5 MINUTE)
GROUP BY window_start, window_end, campaign_name;
```

## Pricing

Stream-to-table joins in continuous queries follow standard [continuous query pricing](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction#pricing) . `SNAPSHOT` table scans and state maintenance consume slots in the same `CONTINUOUS` reservation. Longer `max_staleness` intervals reduce snapshot refresh frequency and slot consumption.

## Troubleshoot errors

The following table lists common error messages with their potential root cause and recommended solution:

| Error                                                                                                             | Root cause                                                                                                                              | Recommended solution                                                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SNAPSHOT TVF is only supported over a base table. Received a non-table expression.`                              | The `SNAPSHOT` function was applied to a view, materialized view, subquery, or Pub/Sub external table.                                  | Reference a standard BigQuery table inside the function, and apply filters or projections outside of it.                                                                |
| `max_staleness must be at least 5m`                                                                               | The `max_staleness` interval is less than the five-minute threshold.                                                                    | Change the interval to `INTERVAL 5 MINUTE` or greater.                                                                                                                  |
| `max_staleness with months precision is not allowed` or `max_staleness with nanoseconds precision is not allowed` | The `max_staleness` interval has unsupported precision.                                                                                 | Express the `max_staleness` interval in days, minutes, hours, or seconds.                                                                                               |
| `The left input to a stream-table join MUST be a stream`                                                          | The `SNAPSHOT` table was placed on the left side of the join.                                                                           | Adjust the join operation so the streaming input is on the left and the dimension table snapshot is on the right.                                                       |
| `Stream-table joins only support INNER, LEFT OUTER, and LEFT SEMI/ANTI joins`                                     | A `RIGHT OUTER JOIN` operation or `FULL OUTER JOIN` operation was used between a stream and a `SNAPSHOT` table.                         | Rewrite the query as an `INNER JOIN` or `LEFT OUTER JOIN` with the stream on the left.                                                                                  |
| `Continuous query contains unsupported operations on the static table input of a stream-table join`               | An unsupported operator, such as `GROUP BY` statement or a nested join, was placed inside the table snapshot before joining the stream. | Simplify to scan, filter, project, or unnest a single `SNAPSHOT` table, or pre-materialize the aggregated dimension table separately.                                   |
| `Watermark lag increases periodically on a stream-to-table join`                                                  | The dimension table snapshot refreshes are taking longer than expected, or the reservation is slot-constrained.                         | Increase the `max_staleness` interval to reduce refresh frequency, filter unnecessary columns and rows on the `SNAPSHOT` function input, or increase reservation slots. |

## What's next

- Learn more about [continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction) .
- Learn more about [window aggregation in continuous queries](https://docs.cloud.google.com/bigquery/docs/window-aggregations) .
