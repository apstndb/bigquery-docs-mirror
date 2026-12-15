---
name: documents/docs.cloud.google.com/bigquery/docs/materialized-views-tutorial
uri: https://docs.cloud.google.com/bigquery/docs/materialized-views-tutorial
title: Accelerate analytics with materialized views
description: Create a partitioned materialized view and a materialized view over a CDC-enabled table in BigQuery to reduce query scan volume and limit data staleness.
data_source: docs.cloud.google.com
---

# Accelerate analytics with materialized views

This tutorial shows how to implement BigQuery materialized views to reduce query scan volume on large analytical tables and how to configure materialized views over streaming or change data capture (CDC) base tables to limit query latency and scan volume.

## Objectives

- Create a BigQuery dataset to store your tables and materialized views.
- Pre-aggregate a partitioned sample table from a public dataset into a materialized view and verify scan reduction with smart tuning.
- Create a CDC-enabled base table and a materialized view with `max_staleness` configured.
- Clean up the tutorial tables and materialized views.

## Costs

In this tutorial, you use the following billable components of Google Cloud:

- [BigQuery](https://cloud.google.com/bigquery/pricing)

To generate a cost estimate based on your projected usage, use the [pricing calculator](https://cloud.google.com/products/calculator) .

## Before you begin

Standard edition reservations don't support creating or refreshing materialized views. To complete this tutorial, use on-demand pricing or an Enterprise or Enterprise Plus edition reservation. For more information, see [Key constraints and BigQuery editions requirements](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#key_constraints) .

### Required roles

To get the permissions that you need to create datasets, tables, and materialized views in this tutorial, ask your administrator to grant you the following IAM roles on the project:

- [BigQuery Data Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.dataEditor) ( `roles/bigquery.dataEditor` )
- [BigQuery User](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.user) ( `roles/bigquery.user` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

These predefined roles contain the permissions required to create datasets, tables, and materialized views in this tutorial. To see the exact permissions that are required, expand the **Required permissions** section:

#### Required permissions

The following permissions are required to create datasets, tables, and materialized views in this tutorial:

- `bigquery.datasets.create`
- `bigquery.tables.create`
- `bigquery.tables.update`
- `bigquery.tables.updateData`
- `bigquery.tables.getData`
- `bigquery.tables.delete`
- `bigquery.jobs.create`

You might also be able to get these permissions with [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Create a dataset

When creating the dataset, use `mv_tutorial` for the dataset ID and select the **US** multi-region location so that the dataset matches the location of the public sample table.

Create a BigQuery dataset to contain your resources:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In the **Explorer** pane, click your project name.

4.  Click **View actions \> Create dataset** .

5.  On the **Create dataset** page, do the following:

    1.  For **Dataset ID** , type a name for the dataset.

    2.  For **Location type** , select **Region** or **Multi-region** .

        - If you selected **Region** , then select a location from the **Region** list.
        - If you selected **Multi-region** , then select **US** or **Europe** from the **Multi-region** list.

    3.  Click **Create dataset** .

### bq

1.  To create a new dataset, use the [`bq mk`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#mk-dataset) command with the `--location` flag:

    ```
    bq --location=LOCATION mk -d DATASET_ID
    ```

    Replace the following:

    - `LOCATION` : the dataset's [location](https://docs.cloud.google.com/bigquery/docs/locations) .
    - `DATASET_ID` : the ID of the dataset that you're creating.

2.  Confirm that the dataset was created:

    ```bash
    bq ls
    ```

## Pre-aggregate a sample table and measure scan reduction

Suppose your analytics team runs a business intelligence (BI) dashboard that tracks daily Wikipedia traffic trends by language edition ( `wiki` ). Querying a raw hourly event table directly scans billions of individual page-title rows on every dashboard load.

Because materialized views must belong to the same project or organization as the tables they reference, you can't create a materialized view in your project directly over `bigquery-public-data` . To work through this tutorial without scanning the entire 2.3 TB public table, create a partitioned sample table in your own project by copying a small date slice from the public table.

1.  **Create a partitioned base table in your project** . Copy a seven-day sample of data from the public Wikipedia pageviews dataset into a table in your `mv_tutorial` dataset:

    ```googlesql
    CREATE TABLE `PROJECT_ID.mv_tutorial.wiki_pageviews`
    PARTITION BY DATE(datehour)
    CLUSTER BY wiki AS
    SELECT
     datehour,
     wiki,
     title,
     views
    FROM
     `bigquery-public-data.wikipedia.pageviews_2023`
    WHERE
     datehour >= TIMESTAMP('2023-06-01')
     AND datehour < TIMESTAMP('2023-06-08');
    ```

    Replace `<var>PROJECT_ID</var>` with your Google Cloud project ID.

    Filtering on `datehour >= TIMESTAMP('2023-06-01') AND datehour < TIMESTAMP('2023-06-08')` uses partition pruning to scan only approximately 50 GB of data from the public dataset, avoiding scanning the entire 2.3 TB table.

2.  **Create a partitioned, clustered materialized view** that precomputes daily views by `view_date` and `wiki` :

    ```googlesql
    CREATE MATERIALIZED VIEW `PROJECT_ID.mv_tutorial.wikipedia_daily_traffic_mv`
    PARTITION BY DATE(view_date)
    CLUSTER BY wiki
    OPTIONS (
     enable_refresh = true,
     refresh_interval_minutes = 60
    ) AS
    SELECT
     TIMESTAMP_TRUNC(datehour, DAY) AS view_date,
     wiki,
     SUM(views) AS total_views,
     COUNT(*) AS hourly_record_count
    FROM
     `PROJECT_ID.mv_tutorial.wiki_pageviews`
    WHERE
     TIMESTAMP_TRUNC(datehour, DAY) >= TIMESTAMP('2023-06-01')
    GROUP BY
     view_date,
     wiki;
    ```

    Because the base table uses daily partitions on the `datehour` column, a partitioned materialized view must use the same granularity. Using `TIMESTAMP_TRUNC(datehour, DAY)` for `view_date` with `PARTITION BY DATE(view_date)` gives the materialized view daily partitions that match the base table.

3.  **Wait for or trigger the initial refresh** . After creating the materialized view, BigQuery starts an asynchronous background refresh. [Smart tuning](https://docs.cloud.google.com/bigquery/docs/materialized-views-use#smart_tuning) can't rewrite queries against the base table until this initial refresh completes.

    You can wait for the automatic background refresh to finish, or run the following statement to trigger an immediate manual refresh:

    ```googlesql
    CALL BQ.REFRESH_MATERIALIZED_VIEW('PROJECT_ID.mv_tutorial.wikipedia_daily_traffic_mv');
    ```

4.  **Query the base table or the materialized view** . Even when a dashboard or analyst queries the base table directly, [smart tuning](https://docs.cloud.google.com/bigquery/docs/materialized-views-use#smart_tuning) automatically rewrites eligible aggregation queries to read from `wikipedia_daily_traffic_mv` :

    ```googlesql
    SELECT
     TIMESTAMP_TRUNC(datehour, DAY) AS view_date,
     wiki,
     SUM(views) AS total_views
    FROM
     `PROJECT_ID.mv_tutorial.wiki_pageviews`
    WHERE
     TIMESTAMP_TRUNC(datehour, DAY) >= TIMESTAMP('2023-06-01')
     AND TIMESTAMP_TRUNC(datehour, DAY) < TIMESTAMP('2023-06-08')
     AND wiki IN ('en', 'es', 'de', 'ja')
    GROUP BY
     view_date,
     wiki
    ORDER BY
     total_views DESC;
    ```

    To enable smart tuning to rewrite the base table query to use the materialized view, the query must use the same timestamp truncation expression ( `TIMESTAMP_TRUNC(datehour, DAY)` ) defined in the materialized view.

5.  **Compare scan volume and cost impact** . Precomputing high-cardinality rows (such as individual article titles and hours) into daily summaries reduces the data scanned by each query. The following table illustrates the scan reduction for a production workload where a base table stores 1 TB of raw event data and a pre-aggregated materialized view stores 10 GB of summary rows:

    | Metric                                 | Direct base table query (without a materialized view) | Query routed to materialized view                             |
    |----------------------------------------|-------------------------------------------------------|---------------------------------------------------------------|
    | Bytes scanned per query                | 1 TB (scans raw event rows)                           | 10 GB (scans pre-aggregated summary rows)                     |
    | Daily scan volume (100 dashboard runs) | 100 TB per day                                        | 1 TB per day (99% reduction in query bytes scanned)           |
    | Background refresh overhead            | None                                                  | Incremental scan of newly appended base table partitions only |

    To verify that BigQuery rewrote your query to use the materialized view and to inspect the exact bytes saved, see [Monitor materialized view usage](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor#monitor_materialized_view_usage) .

## Create a materialized view over a streaming or CDC base table

When you ingest continuous updates into BigQuery using the [BigQuery Storage Write API](https://docs.cloud.google.com/bigquery/docs/write-api) streaming with [change data capture (CDC)](https://docs.cloud.google.com/bigquery/docs/change-data-capture) or Datastream, you must configure the `max_staleness` option on the materialized view. Because materialized views don't run the underlying CDC table's runtime merge jobs, set the materialized view's `max_staleness` value to at least twice the base table's `max_staleness` value. This tutorial uses `INSERT` statements to populate the base table instead of a CDC stream.

1.  **Create a CDC-enabled base table** with a 15-minute `max_staleness` interval, and insert sample rows:

    ```googlesql
    CREATE TABLE `PROJECT_ID.mv_tutorial.order_events` (
     order_id STRING,
     customer_id STRING,
     order_status STRING,
     order_date DATE,
     order_amount NUMERIC,
     updated_at TIMESTAMP,
     PRIMARY KEY (order_id) NOT ENFORCED
    )
    PARTITION BY order_date
    CLUSTER BY order_status
    OPTIONS (
     max_staleness = INTERVAL 15 MINUTE
    );

    INSERT INTO `PROJECT_ID.mv_tutorial.order_events` (
     order_id,
     customer_id,
     order_status,
     order_date,
     order_amount,
     updated_at
    )
    VALUES
     ('ord-1001', 'cust-01', 'COMPLETED', CURRENT_DATE(), NUMERIC '120.50', CURRENT_TIMESTAMP()),
     ('ord-1002', 'cust-02', 'COMPLETED', CURRENT_DATE(), NUMERIC '85.00', CURRENT_TIMESTAMP()),
     ('ord-1003', 'cust-03', 'PENDING', CURRENT_DATE(), NUMERIC '45.00', CURRENT_TIMESTAMP()),
     ('ord-1004', 'cust-01', 'COMPLETED', DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY), NUMERIC '210.00', CURRENT_TIMESTAMP()),
     ('ord-1005', 'cust-04', 'SHIPPED', DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY), NUMERIC '64.25', CURRENT_TIMESTAMP());
    ```

2.  **Create a materialized view over the CDC base table** with `max_staleness` set to `INTERVAL 30 MINUTE` (twice the base table's 15-minute staleness):

    ```googlesql
    CREATE MATERIALIZED VIEW `PROJECT_ID.mv_tutorial.daily_order_revenue_mv`
    PARTITION BY order_date
    CLUSTER BY order_status
    OPTIONS (
     enable_refresh = true,
     refresh_interval_minutes = 15,
     max_staleness = INTERVAL 30 MINUTE
    ) AS
    SELECT
     order_date,
     order_status,
     COUNT(1) AS order_count,
     SUM(order_amount) AS total_revenue
    FROM
     `PROJECT_ID.mv_tutorial.order_events`
    GROUP BY
     order_date,
     order_status;
    ```

3.  **Query the materialized view directly and verify execution** . Smart tuning isn't supported for materialized views over tables with active CDC, so your queries must reference the materialized view directly:

    ```googlesql
    SELECT
     order_date,
     order_status,
     order_count,
     total_revenue
    FROM
     `PROJECT_ID.mv_tutorial.daily_order_revenue_mv`
    WHERE
     order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY);
    ```

    The query returns one row for each combination of `order_date` and `order_status` . Results can be up to 30 minutes stale.

## Clean up

To avoid incurring ongoing storage or background refresh charges for the resources created in this tutorial, drop the materialized views and base tables when you finish testing:

```googlesql
DROP MATERIALIZED VIEW IF EXISTS `PROJECT_ID.mv_tutorial.wikipedia_daily_traffic_mv`;
DROP TABLE IF EXISTS `PROJECT_ID.mv_tutorial.wiki_pageviews`;
DROP MATERIALIZED VIEW IF EXISTS `PROJECT_ID.mv_tutorial.daily_order_revenue_mv`;
DROP TABLE IF EXISTS `PROJECT_ID.mv_tutorial.order_events`;
```

If you no longer need the `mv_tutorial` dataset, [delete the dataset](https://docs.cloud.google.com/bigquery/docs/managing-datasets#delete-datasets) .

## What's next

- [Create materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create)
- [Use materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-use)
- [Manage materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage)
- [Monitor materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor)
- [Troubleshoot materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot)
