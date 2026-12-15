---
name: documents/docs.cloud.google.com/bigquery/docs/materialized-views-monitor
uri: https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor
title: Monitor materialized views
description: Describes how to monitor materialized views in BigQuery, including automatic refresh status, refresh jobs, and query usage.
data_source: docs.cloud.google.com
---

# Monitor materialized views

You can monitor [materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro) in BigQuery by querying `INFORMATION_SCHEMA` views and configuring log-based alerts in [Cloud Logging](https://docs.cloud.google.com/logging/docs/overview) :

- **Refresh health and status** : Query [`INFORMATION_SCHEMA.MATERIALIZED_VIEWS`](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor#view_last_refresh_status) and [`INFORMATION_SCHEMA.JOBS`](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor#list_automatic_refresh_jobs) to check the latest refresh watermark, slot usage, and refresh errors.
- **Automated failure alerts** : Configure [log-based metrics and alerting policies](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor#monitor_failed_materialized_views_refresh) to notify your team when background refresh jobs fail.
- **Smart tuning and query usage** : Query [`INFORMATION_SCHEMA.JOBS`](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor#monitor_materialized_view_usage) to inspect `materialized_view_statistics` , `total_bytes_billed` , and `query_info.performance_insights` so you can verify whether queries are rewritten to use your materialized views.

To create a list of materialized views in a dataset, see [List materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#list) .

## Before you begin

Grant Identity and Access Management (IAM) roles that give users the necessary permissions to perform each monitoring task in this document:

- **Query `INFORMATION_SCHEMA.MATERIALIZED_VIEWS` , `TABLES` , and `TABLE_OPTIONS`** : `bigquery.tables.get` and `bigquery.tables.list` (included in the `roles/bigquery.metadataViewer` , `roles/bigquery.dataViewer` , and `roles/bigquery.admin` predefined roles).
- **Query `INFORMATION_SCHEMA.JOBS` and `JOBS_BY_PROJECT`** : `bigquery.jobs.listAll` (included in the `roles/bigquery.resourceViewer` and `roles/bigquery.admin` predefined roles).
- **Create log-based metrics and alerting policies** : `roles/logging.configWriter` and `roles/monitoring.alertPolicyEditor` .

For more information about IAM roles and permissions in BigQuery, see [Access control with IAM](https://docs.cloud.google.com/bigquery/docs/access-control) .

## Materialized view `INFORMATION_SCHEMA` views

To discover materialized views, query the [`INFORMATION_SCHEMA.TABLES` view](https://docs.cloud.google.com/bigquery/docs/information-schema-tables) . To retrieve the properties of a materialized view, query the [`INFORMATION_SCHEMA.TABLE_OPTIONS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-table-options) .

Materialized views aren't listed in the [`INFORMATION_SCHEMA.VIEWS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-views) .

## Monitor automatic refresh

This section describes how to view [refresh details for materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#refresh) .

### View last refresh status

To retrieve the current status of materialized views, call the [`tables.get` method](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/get) , or query the [`INFORMATION_SCHEMA.MATERIALIZED_VIEWS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-materialized-views) .

For example:

```googlesql
SELECT
  table_name, last_refresh_time, refresh_watermark, last_refresh_status
FROM
  `DATASET_ID`.INFORMATION_SCHEMA.MATERIALIZED_VIEWS;
```

If the value for `last_refresh_status` isn't `NULL` , the last automatic refresh job failed. Manual refresh requests aren't reflected here. Changes to base tables can invalidate a materialized view definition, resulting in an error during automatic refresh. For more information, see [Incremental updates](https://docs.cloud.google.com/bigquery/docs/materialized-views-use#incremental_updates) . For example, if a column that is referenced by the materialized view gets dropped from the base table, the `last_refresh_status` field returns an `invalidQuery` error. For more information, see [Error messages](https://docs.cloud.google.com/bigquery/docs/error-messages) .

### List automatic refresh jobs

To list materialized view automatic refresh jobs, call the [`jobs.list` method](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/list) . To retrieve details about the jobs, call the [`jobs.get` method](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/get) . You can also query the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) to retrieve job details. Automatic refresh jobs contain the `materialized_view_refresh` prefix within the [job ID](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#FIELDS.id) and are started by a BigQuery administrator account.

For example:

```googlesql
SELECT
  job_id, total_slot_ms, total_bytes_processed,
  materialized_view_statistics.materialized_view[SAFE_OFFSET(0)].rejected_reason
  AS full_refresh_reason
FROM
  `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE
  job_id LIKE '%materialized_view_refresh_%'
LIMIT 10;
```

To monitor the cost of refresh jobs and adjust the automatic refresh interval if needed, view the `total_bytes_processed` and `total_slot_ms` fields.

For example, if the ingestion rate in the base tables is relatively small, consider refreshing the view less frequently. If the underlying data changes rapidly, consider refreshing more frequently.

If the base tables ingest data at predefined points in time, such as by using a nightly extract, transform, and load (ETL) pipeline, consider taking control of the materialized view maintenance schedule as follows:

1.  [Disable automatic refresh](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#automatic-refresh) .

2\. [Perform a manual refresh](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#manual-refresh) , either as part of the ETL pipeline, or by configuring a scheduled query at specific times of the day.

Table truncation, partition truncation, partition expiration, and `UPDATE` , `DELETE` , and `MERGE` data manipulation language (DML) statements on a base table can all invalidate their materialized views. If the materialized view is partitioned, the modified partitions are invalidated; otherwise, the entire materialized view is invalidated. Therefore, batch your DML statements and run the manual refresh at the end of your data pipeline or batch script.

For more information about pricing and BigQuery editions slot behavior for refresh jobs, see [Materialized views pricing and BigQuery editions](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro#pricing) .

### Monitor failed materialized view refreshes

You can create automation to monitor failed materialized view refreshes and send alerts using [BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) in [Cloud Logging](https://docs.cloud.google.com/logging/docs/overview) . BigQuery creates log entries for materialized view refresh jobs, including failures. [Logs Explorer](https://docs.cloud.google.com/logging/docs/view/logs-explorer-interface) in the Google Cloud console helps you retrieve, view, and analyze log entries. These entries are stored in [log buckets](https://docs.cloud.google.com/logging/docs/store-log-entries) , which are the containers that Cloud Logging uses to store your log data.

To create a metric and an alert, follow these steps:

### Console

Follow these steps to create a log-based metric that sends an alert when more than three materialized view refreshes fail in a 10-minute interval.

**Create a log-based metric**

1.  To set up Logs Explorer, follow the instructions in [View and analyze logs](https://docs.cloud.google.com/logging/docs/view/logs-explorer-interface#getting_started) .

2.  In Logs Explorer, confirm that the **Show query** setting is toggled on.

    When you use the Google Cloud console, the scope of the project is the single project that is selected in the console project picker. To learn how to add additional projects, see [Add projects to a metrics scope](https://docs.cloud.google.com/monitoring/settings/multiple-projects#add-monitored-project) .

3.  In the **Query** pane, paste the following query to capture all failed automatic materialized view refresh jobs in the current project's logging scope:

    ```
    severity: "ERROR"
    protoPayload.metadata.jobChange.after: "DONE"
    protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query =~ "CALL BQ.REFRESH_MATERIALIZED_VIEW\('.*'\)"
    protoPayload.resourceName =~ ".*materialized_view_refresh_[\w]"
    ```

4.  Click **Run query** .

5.  Click **Actions** , and then select **Create metric** .

6.  To create an alert based on the number of errors, for the metric type select **Counter** and enter a **Log-based metric name** and **Description** for your metric. You can leave the **Units** field blank.

7.  To define your metric filter in the **Filter selection** section, apply the following settings:

    - Use the **Select project or log bucket** menu to choose whether the metric counts the log entries in your Google Cloud project or only those log entries in a specific log bucket.
    - Create a filter that collects only the log entries that you want to count in your metric using the [logging query language](https://docs.cloud.google.com/logging/docs/view/logging-query-language) . You can also use regular expressions to create your metric's filters.
    - To see which log entries match your filter, click **Preview logs** .

8.  Click **Add label** .

9.  Enter a unique **Label name** and **Description** to help you identify your metric. Leave **Label type** as **String** , the default.

10. For **Field name** , enter the following string:

    ```
    protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query
    ```

11. For **Regular expression** , enter the following string:

    ```
    CALL BQ.REFRESH_MATERIALIZED_VIEW\('(.*)'\)
    ```

12. Click **Done** and click **Create metric** .

For more information about counter metrics, see [Configure counter metrics](https://docs.cloud.google.com/logging/docs/logs-based-metrics/counter-metrics) .

**Create an alert**

Complete the following steps to create an alert policy that specifies the conditions and sends an email when three materialized view refresh jobs fail within a 10-minute period. This option provides added flexibility when configuring an alerting policy. If you create a logs-based metric directly, an alert is sent each time a failed materialized view refresh error is present in the logs.

1.  In the Google Cloud console, go to the **Log-based Metrics** page.

2.  Adjacent to your user-defined logs-based metric for materialized view refreshes, click **More actions** \> **Create alert from metric** .

3.  In **Select a metric** , select the name of the metric you specified previously for **Log-based metric name** .

4.  In **Add filters** , add an additional filter to the alert based on the naming convention of the materialized view defined in the **Regular expression** field.

    This step is useful if you need to define a separate notification channel for multiple teams that use the same project but are logically divided by the materialized view naming convention. For more information about alert criteria, see [Filter charted data](https://docs.cloud.google.com/monitoring/charts/metrics-selector#filter-option) in "Select metrics when using Metrics Explorer".

    ![Screenshot showing the add metrics interface with a materialized view filter selected](https://docs.cloud.google.com/static/bigquery/images/select-metric.png)

5.  In the **Rolling window** setting of the **Transform data** section, specify a value greater than 10 minutes to ensure that multiple log entries matching your filter are counted, and click **Next** .

6.  Specify **Threshold value** , `3` for example, and optionally, configure the **Alert trigger** and **Threshold position** fields. Click **Next** .

7.  Choose a notification channel for alerting.

8.  Click **Create policy** .

9.  In the **Policies** section of the **Alerting** page, verify that your alert policy appears with its status set to **Enabled** .

When the number of failed materialized view refreshes exceeds your threshold, your notification channel is alerted.

### Terraform

You can create a custom metric, alert policy, notification channel, and logging scope by using Terraform. The following Terraform sample uses a query to monitor and log each failed materialized view refresh job.

```terraform
resource "google_logging_metric" "failed_mv_refresh_metric" {
  project = var.project_id
  name    = var.logging_metric_name
  filter = trimspace(<<EOT
    severity="ERROR"
    AND protoPayload.metadata.jobChange.after="DONE"
    AND protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query=~"CALL BQ.REFRESH_MATERIALIZED_VIEW\('.*'\)"
    AND protoPayload.resourceName=~".*materialized_view_refresh_[\\w]"
    EOT
    )
  metric_descriptor {
    metric_kind  = "DELTA"
    value_type   = "INT64"
    unit         = "1"
    display_name = "Failed Materialized View Refresh Count"

    labels {
      key          = "materialized_view_name"
      value_type   = "STRING"
      description  = "The name of the materialized view that failed to refresh."
    }
  }
  label_extractors = {
    "materialized_view_name" = "REGEXP_EXTRACT(protoPayload.metadata.jobChange.job.jobConfig.queryConfig.query, \"CALL BQ\\.REFRESH_MATERIALIZED_VIEW\\('(.*)'\\)\")"
  }
}
```

The following sample creates an alert that sends an email when the number of failed materialized view refresh jobs exceeds a threshold.

```terraform
resource "google_monitoring_alert_policy" "failed_mv_refresh_alert" {
  project      = var.project_id
  display_name = var.alert_policy_display_name
  combiner     = "OR"

  conditions {
    display_name = "Condition: Materialized View Refresh Failure Count Exceeds Threshold"

    condition_threshold {
      filter = "metric.type=\"logging.googleapis.com/user/${google_logging_metric.failed_mv_refresh_metric.name}\" AND resource.type=\"bigquery_project\""

      duration = "${var.alert_duration_seconds}s"

      comparison = "COMPARISON_GT"

      threshold_value = var.alert_threshold_count

      aggregations {
        alignment_period   = "${var.alert_rolling_window_seconds}s"
        per_series_aligner = "ALIGN_DELTA"
        cross_series_reducer = "REDUCE_SUM"
        group_by_fields        = []
      }

      trigger {
        count = 1
      }
    }
  }

  notification_channels = [
    google_monitoring_notification_channel.email_channel.id,
  ]
}
```

For additional examples, see the following:

- [google_logging_metric](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/logging_metric)
- [google_monitoring_alert_policy](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/monitoring_alert_policy)
- [google_monitoring_notification_channel](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/monitoring_notification_channel)
- [google_logging_log_scope](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/logging_log_scope)

For more information about counter metrics, see [Log-based metrics overview](https://docs.cloud.google.com/logging/docs/logs-based-metrics) .

## Monitor materialized view usage

To verify whether a query job used a materialized view (either directly or through [smart tuning](https://docs.cloud.google.com/bigquery/docs/materialized-views-use#smart_tuning) ) and to inspect billed bytes and performance insights, call the [`jobs.get` method](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/get) or query the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) .

The `materialized_view_statistics` column in `INFORMATION_SCHEMA.JOBS` contains a repeated `materialized_view` record for each candidate materialized view evaluated by the query optimizer, including the following fields:

- `chosen` : a Boolean value that indicates whether the query used the materialized view ( `true` ) or didn't use it ( `false` ).
- `rejected_reason` : if `chosen` is `false` , the [reason the optimizer rejected the materialized view](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#rejectedreason) .

### Audit a single query job

The following query inspects `total_bytes_billed` , `total_bytes_processed` , `query_info.performance_insights` , and the unnested `materialized_view_statistics` fields for a specific query job:

```googlesql
SELECT
  job.job_id,
  job.total_bytes_processed,
  job.total_bytes_billed,
  job.query_info.performance_insights,
  mv.table_reference.dataset_id AS mv_dataset,
  mv.table_reference.table_id AS mv_name,
  mv.chosen,
  mv.rejected_reason
FROM
  `region-REGION`.INFORMATION_SCHEMA.JOBS AS job,
  UNNEST(job.materialized_view_statistics.materialized_view) AS mv
WHERE
  job.creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
  AND job.job_id = 'QUERY_JOB_ID';
```

Replace the following:

- `REGION` : the dataset region—for example, `us` .
- `QUERY_JOB_ID` : the ID of the query job that you want to inspect.

### Audit materialized view usage over time

To track how frequently queries use a materialized view and the bytes billed for those queries over a multiday window, query the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) and exclude `SCRIPT` parent rows to avoid double-counting.

The following query summarizes total rewrites, rejections, and bytes billed for a materialized view over the past 7 days:

```googlesql
SELECT
  mv.table_reference.dataset_id AS mv_dataset,
  mv.table_reference.table_id AS mv_name,
  COUNTIF(mv.chosen) AS chosen_job_count,
  COUNTIF(NOT COALESCE(mv.chosen, FALSE)) AS rejected_job_count,
  MAX(IF(mv.chosen, job.creation_time, NULL)) AS latest_chosen_time,
  SUM(IF(mv.chosen, job.total_bytes_billed, 0))
    AS total_bytes_billed_when_chosen
FROM
  `region-REGION`.INFORMATION_SCHEMA.JOBS AS job,
  UNNEST(job.materialized_view_statistics.materialized_view) AS mv
WHERE
  job.creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job.statement_type = 'SELECT'
  AND mv.table_reference.dataset_id = 'DATASET_ID'
  AND mv.table_reference.table_id = 'MATERIALIZED_VIEW_NAME'
GROUP BY
  mv_dataset,
  mv_name;
```

Replace the following:

- `REGION` : the dataset region—for example, `us` .
- `DATASET_ID` : the ID of the dataset containing the materialized view.
- `MATERIALIZED_VIEW_NAME` : the name of the materialized view.

## Troubleshoot slow queries with materialized views

If your query uses materialized views and runs slower than expected, do the following:

1.  Verify that the intended materialized views are actually being used by the query. For detailed instructions, see [Monitor materialized view usage](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor#monitor_materialized_view_usage) .
2.  [Check the freshness of your materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor#view_last_refresh_status) .
3.  Review the materialized view definition and the data it references and consider [techniques to optimize your materialized view usage](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#best_practices_when_creating_materialized_views) .

For comprehensive troubleshooting of creation errors, refresh failures, and query performance issues, see [Troubleshoot materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot) .

## What's next

- [Introduction to materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [Create materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create)
- [Use materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-use)
- [Manage materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage)
- [Troubleshoot materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot)
