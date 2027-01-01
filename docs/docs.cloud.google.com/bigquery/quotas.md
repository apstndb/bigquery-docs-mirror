---
name: documents/docs.cloud.google.com/bigquery/quotas
uri: https://docs.cloud.google.com/bigquery/quotas
title: Quotas and limits
description: Describes the quotas and limits that apply to BigQuery jobs, queries, tables, datasets, DML, UDFs, API requests.
data_source: docs.cloud.google.com
---

# Quotas and limits

BigQuery uses quotas and system limits to help maintain fairness and reduce spikes in resource use. Quotas and system limits restrict how much of a resource your Google Cloud projects, folders, and organizations can use.

*Quotas* have default values, but you can typically request adjustments. *System limits* are fixed values that can't be changed.

In most cases, if you try to use more of a resource than its quota or system limit allows, the system blocks access, and your task fails.

For more information about quotas and system limits, see the [Cloud Quotas overview](https://docs.cloud.google.com/docs/quotas/overview) .

### Quota and system limit errors

Some error messages specify quotas or limits that you can increase, while other error messages specify quotas or limits that you can't increase. Reaching a hard limit means that you need to implement temporary or permanent workarounds or best practices for your workload. Doing so is a best practice, even for quotas or limits that can be increased. For details about both types of errors, see [Troubleshoot quota and limit errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas) .

### Slot quota usage calculation

For projects using the capacity-based pricing model, including [BigQuery editions](https://docs.cloud.google.com/bigquery/docs/editions-intro) , the **Used** column for the **Total number of slots** quota reflects your total *allocated capacity* in a specific region. This value includes all of the baseline slots defined in your reservations plus any active capacity commitments. Because baseline slots are dedicated available resources, they appear as "used" by the quota system even when idle. For more information on how this differs from resource monitoring, see [Understand slot metrics](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring#understand_slot_metrics) .

By default, BigQuery quotas and limits apply on a [per-project](https://docs.cloud.google.com/bigquery/docs/projects) basis. Quotas and limits that apply on a different basis are indicated as such; for example, the maximum number of columns *per table* , or the maximum number of concurrent API requests *per user* . Specific policies vary depending on resource availability, user profile, Service Usage history, and other factors, and are subject to change without notice.

### Quota replenishment

Daily quotas are replenished at regular intervals throughout the day, reflecting their intent to guide rate limiting behaviors. Intermittent refresh is also done to avoid long disruptions when quota is exhausted. More quota is typically made available within minutes rather than globally replenished once daily.

### Request a quota increase

To adjust most quotas, use the Google Cloud console. For more information, see [Request a quota adjustment](https://docs.cloud.google.com/docs/quotas/help/request_increase) .

For step-by-step guidance through the process of requesting a quota increase in Google Cloud console, click **Guide me** :

### Cap quota usage

To learn how you can limit usage of a particular resource by creating a quota override, see [Create quota override](https://docs.cloud.google.com/docs/quotas/view-manage#capping_usage) .

### Required permissions

To view and update your BigQuery quotas in the Google Cloud console, you need the same permissions as for any Google Cloud quota. For more information, see [Google Cloud quota permissions](https://docs.cloud.google.com/docs/quotas/permissions) .

### Troubleshoot

For information about troubleshooting errors related to quotas and limits, see [Troubleshooting BigQuery quota errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas) .

## Get quota and system limit metric names

You can use the Google Cloud console or the Google Cloud CLI to find the metric names and quota IDs (also called *limit names* ) for your BigQuery quotas and system limits:

### Console

1.  In the Google Cloud console, go to the **Quotas & System Limits** page.

2.  Click **Filter** , select **Service** , and then select the BigQuery service that you want to inspect (for example, **BigQuery API** , **BigQuery Reservation API** , or **BigQuery Storage API** ).

3.  In the table header, click **Column display options** , select **Metric** and **Limit name** , and then click **OK** .

### gcloud

Run the [`gcloud beta quotas info list`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/quotas/info/list) command:

```bash
gcloud beta quotas info list --project=PROJECT_ID_OR_NUMBER \
    --service=SERVICE_NAME \
    --format="table(metric, name, quota_id, dimensions)"
```

Replace the following:

- `PROJECT_ID_OR_NUMBER` : your Google Cloud project ID or project number.
- `SERVICE_NAME` : the name of the BigQuery service that you want to inspect:
- Core BigQuery API: `bigquery.googleapis.com`
- Storage Read API and Storage Write API (gRPC): `bigquerystorage.googleapis.com`
- BigQuery Reservation API: `bigqueryreservation.googleapis.com`
- BigQuery Migration API: `bigquerymigration.googleapis.com`
- BigQuery Data Transfer Service API: `bigquerydatatransfer.googleapis.com`
- BigQuery Connection API: `bigqueryconnection.googleapis.com`
- BigLake API: `biglake.googleapis.com`
- BigQuery sharing (formerly Analytics Hub) API: `analyticshub.googleapis.com`
- BigQuery Data Policy API: `bigquerydatapolicy.googleapis.com`

## Jobs

Quotas and limits apply to jobs that BigQuery runs on your behalf whether they are run by using Google Cloud console, the bq command-line tool, or programmatically using the REST API or client libraries.

### Pending jobs

The following limit applies to pending jobs in BigQuery:

| System limit                   | Default                             | Notes                                                                                                                                                                                                                               |
|--------------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of pending jobs | 50,000 jobs per project, per region | The concurrent number of jobs that can be in the pending state. This limit cannot be increased. For more information, see [Troubleshooting BigQuery quota errors.](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas) |

### Query jobs

The following quotas apply to query jobs created automatically by running interactive queries, scheduled queries, and jobs submitted by using the [`jobs.query`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query) and query-type [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) API methods.

For troubleshooting information, see the BigQuery [Troubleshooting page](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas) .

| Quota                                                                                                                                                                                                                             | Metric and quota ID                                                                                                                                         | Default             | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Query usage per day](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/usage)                                                                         | **Metric:** `bigquery.googleapis.com/quota/query/usage` **Quota ID:** `QueryUsagePerDay`                                                                    | 200 Tebibytes (TiB) | This quota applies only to [the on-demand query pricing model.](https://cloud.google.com/bigquery/pricing#on_demand_pricing) Your project can run up to 200 TiB in queries per day. You can change this limit anytime. See [Create custom query quotas](https://docs.cloud.google.com/bigquery/docs/custom-quotas) to learn more about cost controls.                                                                                                                                                           |
| [Query usage per day per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/usage)                                                                | **Metric:** `bigquery.googleapis.com/quota/query/usage` **Quota ID:** `QueryUsagePerUserPerDay`                                                             | Unlimited           | This quota applies only to [the on-demand query pricing model.](https://cloud.google.com/bigquery/pricing#on_demand_pricing) There is no default limit on how many TiB in queries a user can run per day. You can set the limit anytime. Regardless of the per user limit, the total usage for all users in the project combined can never exceed the query usage per day limit. See [Create custom query quotas](https://docs.cloud.google.com/bigquery/docs/custom-quotas) to learn more about cost controls. |
| [GoogleSQL federated query cross-region bytes per day](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/cloud_sql_federated_query_cross_region_bytes) | **Metric:** `bigquery.googleapis.com/quota/query/cloud_sql_federated_query_cross_region_bytes` **Quota ID:** `CloudSqlFederatedQueryCrossRegionBytesPerDay` | 1 TB                | If the [BigQuery query processing location](https://docs.cloud.google.com/bigquery/docs/locations) and the Cloud SQL instance location are different, then your query is a cross-region query. Your project can run up to 1 TB in cross-region queries per day. See [Cloud SQL federated queries](https://docs.cloud.google.com/bigquery/docs/cloud-sql-federated-queries) .                                                                                                                                    |
| [BigQuery Omni transferred bytes per day](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/cross_cloud_transfer_bytes)                                | **Metric:** `bigquery.googleapis.com/quota/query/cross_cloud_transfer_bytes` **Quota ID:** `CrossCloudTransferBytesPerDay`                                  | 1 TB                | You can transfer up to 1 TB of data per day from [an Amazon S3 bucket or from Azure Blob Storage](https://docs.cloud.google.com/bigquery/docs/omni-aws-cross-cloud-transfer) .                                                                                                                                                                                                                                                                                                                                  |
| [BigQuery Omni total query result size per day](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/omni_query_bytes)                                    | **Metric:** `bigquery.googleapis.com/quota/query/omni_query_bytes` **Quota ID:** `OmniQueriesBytesPerDay`                                                   | 1 TB                | The total query result sizes for a project is 1 TB per day. For more information, see [BigQuery Omni limitations](https://docs.cloud.google.com/bigquery/docs/omni-introduction#limitations) .                                                                                                                                                                                                                                                                                                                  |

The following system limits apply to query jobs created automatically by running interactive queries, scheduled queries, and jobs submitted by using the [`jobs.query`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query) and query-type [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) API methods:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>System limit</th>
<th>Value</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>BigQuery Omni transferred bytes per job</td>
<td>60 GB</td>
<td>The maximum transfer size per job is 60 GB when you run <code>CREATE TABLE AS SELECT</code> (CTAS) or <code>INSERT INTO SELECT</code> statements in BigQuery Omni regions to <a href="https://docs.cloud.google.com/bigquery/docs/load-data-using-cross-cloud-transfer#filter-data">filter data</a> during a cross-cloud transfer. This limit also applies to <a href="https://docs.cloud.google.com/bigquery/docs/biglake-intro#cross-cloud_joins">BigQuery Omni joins</a> , which runs an Omni CTAS query in the background to transfer data into a temporary table in your BigQuery region. To request an increase, <a href="https://docs.cloud.google.com/bigquery/docs/getting-support">contact Support</a> . For more information, see <a href="https://docs.cloud.google.com/bigquery/docs/biglake-intro#cross-cloud_join_costs">BigQuery Omni join costs</a> .</td>
</tr>
<tr class="even">
<td>Bytes transferred by global queries per day per region pair</td>
<td>180 TB</td>
<td>You can transfer up to 180 TB of data per day between each pair of regions with <a href="https://docs.cloud.google.com/bigquery/docs/global-queries">global queries</a> . To request a quota increase, <a href="https://docs.cloud.google.com/bigquery/docs/getting-support">contact Support</a> .</td>
</tr>
<tr class="odd">
<td>Global queries copy jobs per project</td>
<td>10,000</td>
<td>You can execute up to 10,000 copy jobs per project when you run <a href="https://docs.cloud.google.com/bigquery/docs/global-queries">global queries</a> that copy data between regions. One global query might trigger multiple copy jobs. To request a quota increase, <a href="https://docs.cloud.google.com/bigquery/docs/getting-support">contact Support</a> .</td>
</tr>
<tr class="even">
<td>Bytes transferred by a single copy job in a global query</td>
<td>100 GB</td>
<td>By default, a single copy job that is a part of a <a href="https://docs.cloud.google.com/bigquery/docs/global-queries">global query</a> can transfer a maximum of 100 GB. To request a limit increase, <a href="https://docs.cloud.google.com/bigquery/docs/getting-support">contact Support</a> .</td>
</tr>
<tr class="odd">
<td>Global project-level options updates</td>
<td>5</td>
<td><p>When you run a DDL statement that changes <a href="https://docs.cloud.google.com/bigquery/docs/default-configuration#global-settings">global configuration options</a> , you can run up to five statements every 10 seconds. This limit applies to the following DDL statements:</p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_project_set_options_statement"><code>ALTER PROJECT SET OPTIONS</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_organization_set_options_statement"><code>ALTER ORGANIZATION SET OPTIONS</code></a></li>
</ul></td>
</tr>
<tr class="even">
<td>Maximum number of queued interactive queries</td>
<td>1,000 queries</td>
<td>Your project can queue up to 1,000 interactive queries. Additional interactive queries that exceed this limit return a quota error. To troubleshoot these errors, see <a href="https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#interactive-query-queue-resolution">Avoid limits for high-volume interactive queries</a> .</td>
</tr>
<tr class="odd">
<td>Maximum number of queued batch queries</td>
<td>20,000 queries</td>
<td>Your project can queue up to 20,000 batch queries. Additional batch queries that exceed this limit return a quota error.</td>
</tr>
<tr class="even">
<td>Maximum number of concurrent interactive queries against Bigtable external data sources</td>
<td>16 queries</td>
<td>Your project can run up to sixteen concurrent queries against a <a href="https://docs.cloud.google.com/bigquery/external-data-bigtable">Bigtable external data source</a> .</td>
</tr>
<tr class="odd">
<td>Maximum number of concurrent queries that contain remote functions</td>
<td>10 queries</td>
<td>You can run up to ten concurrent queries with <a href="https://docs.cloud.google.com/bigquery/docs/remote-functions">remote functions</a> per project.</td>
</tr>
<tr class="even">
<td>Maximum number of concurrent multi-statement queries</td>
<td>1,000 multi-statement queries</td>
<td>Your project can run up to 1,000 concurrent <a href="https://docs.cloud.google.com/bigquery/docs/multi-statement-queries">multi-statement queries</a> . For other quotas and limits related to multi-statement queries, see <a href="https://docs.cloud.google.com/bigquery/quotas#multi_statement_query_limits">Multi-statement queries</a> .</td>
</tr>
<tr class="odd">
<td>Maximum number of concurrent legacy SQL queries that contain UDFs</td>
<td>6 queries</td>
<td>Your project can run up to six concurrent legacy SQL queries with user-defined functions (UDFs). This limit includes both <a href="https://docs.cloud.google.com/bigquery/docs/running-queries#queries">interactive</a> and <a href="https://docs.cloud.google.com/bigquery/docs/running-queries#batch">batch</a> queries. Interactive queries that contain UDFs also count toward the concurrent limit for interactive queries. This limit does not apply to GoogleSQL queries.</td>
</tr>
<tr class="even">
<td>Daily query size limit</td>
<td>Unlimited</td>
<td>By default, there is no daily query size limit. However, you can set limits on the amount of data users can query by creating <a href="https://docs.cloud.google.com/bigquery/docs/custom-quotas">custom quotas</a> to control <a href="https://docs.cloud.google.com/bigquery/quotas#query_usage_per_day">query usage per day</a> or <a href="https://docs.cloud.google.com/bigquery/quotas#query_usage_per_day_per_user">query usage per day per user</a> .</td>
</tr>
<tr class="odd">
<td>Daily destination table update limit</td>
<td>See <a href="https://docs.cloud.google.com/bigquery/quotas#load_job_per_table.long">Maximum number of table operations per day</a> .</td>
<td>Updates to destination tables in a query job count toward the limit on the maximum number of table operations per day for the destination tables. Destination table updates include append and overwrite operations that are performed by queries that you run by using the Google Cloud console, using the bq command-line tool, or calling the <a href="https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query"><code>jobs.query</code></a> and query-type <a href="https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert"><code>jobs.insert</code></a> API methods.</td>
</tr>
<tr class="even">
<td>Query/multi-statement query execution-time limit</td>
<td>6 hours</td>
<td><p>A query or multi-statement query can execute for up to 6 hours, and then it fails. However, BigQuery might internally retry a query job due to transient issues, such as server restarts. BigQuery can try a query up to three times, and each attempt can run for up to 6 hours. As a result, it's possible for a query to have a total runtime of more than 6 hours (up to 18 hours). To check whether a job was retried, you can look for these signals:</p>
<ul>
<li><strong>Google Cloud console</strong> : In the <strong>Jobs explorer</strong> , <a href="https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#compare-two-jobs">compare two jobs</a> . In the <strong>Query level analysis</strong> section, check the <strong>Retry</strong> field on the <strong>Metrics</strong> tab.</li>
<li><strong><code>INFORMATION_SCHEMA</code></strong> : In the <a href="https://docs.cloud.google.com/bigquery/docs/information-schema-jobs"><code>INFORMATION_SCHEMA.JOBS</code></a> views, check the <code>final_execution_duration_ms</code> column. If the difference between <code>start_time</code> and <code>end_time</code> is significantly larger than <code>final_execution_duration_ms</code> , then the query was retried.</li>
<li><strong>BigQuery API</strong> : In the <a href="https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#JobStatistics"><code>JobStatistics</code></a> object, check the <code>finalExecutionDurationMs</code> field. If the difference between <code>startTime</code> and <code>endTime</code> is significantly larger than <code>finalExecutionDurationMs</code> , then the query was retried.</li>
</ul>
<p>For more information, see <a href="https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#execution_duration">Execution duration</a> in the query troubleshooting documentation. The <a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create"><code>CREATE MODEL</code></a> job timeout defaults to 24 hours, with the exception of time series, AutoML, and hyperparameter tuning jobs, which time out at 48 hours.</p></td>
</tr>
<tr class="odd">
<td>Maximum number of resources referenced per query</td>
<td>1,000 resources</td>
<td>A query can reference up to 1,000 total of unique <a href="https://docs.cloud.google.com/bigquery/docs/tables-intro">tables</a> , unique <a href="https://docs.cloud.google.com/bigquery/docs/views-intro">views</a> , unique <a href="https://docs.cloud.google.com/bigquery/docs/user-defined-functions">user-defined functions</a> (UDFs), and unique <a href="https://docs.cloud.google.com/bigquery/docs/table-functions">table functions</a> after full expansion. This limit includes the following:
<ul>
<li>Tables, views, UDFs, and table functions directly referenced by the query.</li>
<li>Tables, views, UDFs, and table functions referenced by other views/UDFs/table functions referenced in the query.</li>
</ul></td>
</tr>
<tr class="even">
<td>Maximum SQL query character length</td>
<td>1,024k characters</td>
<td>A SQL query can be up to 1,024k characters long. This limit includes comments and whitespace characters. If your query is longer, you receive the following error: <code>The query is too large.</code> To stay within this limit, consider replacing large arrays or lists with query parameters and breaking a long query into multiple queries in the session.</td>
</tr>
<tr class="odd">
<td>Maximum unresolved legacy SQL query length</td>
<td>256 KB</td>
<td>An unresolved legacy SQL query can be up to 256 KB long. If your query is longer, you receive the following error: <code>The query is too large.</code> To stay within this limit, consider replacing large arrays or lists with query parameters.</td>
</tr>
<tr class="even">
<td>Maximum unresolved GoogleSQL query length</td>
<td>1 MB</td>
<td>An unresolved GoogleSQL query can be up to 1 MB long. If your query is longer, you receive the following error: <code>The query is too large.</code> To stay within this limit, consider replacing large arrays or lists with query parameters.</td>
</tr>
<tr class="odd">
<td>Maximum resolved legacy and GoogleSQL query length</td>
<td>12 MB</td>
<td>The limit on resolved query length includes the length of all views and wildcard tables referenced by the query.</td>
</tr>
<tr class="even">
<td>Maximum number of GoogleSQL query parameters</td>
<td>10,000 parameters</td>
<td>A GoogleSQL query can have up to 10,000 parameters.</td>
</tr>
<tr class="odd">
<td>Maximum <code>secureContext</code> parameter size and count</td>
<td>10,000 parameters, 1 MiB per value, 10 MiB total</td>
<td>When you use the <a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/security_functions#secure_context"><code>SECURE_CONTEXT</code></a> function (Preview), <code>secureContext.secureParameterEntries</code> can contain up to 10,000 key-value pairs and up to 10 MiB combined across all values. Keys must be 1-127 characters long and match the regular expression <code>^[a-zA-Z </code><em><code>][a-zA-Z0-9</code></em><code> ]*$</code> , and each value must be a <code>STRING</code> up to 1 MiB.</td>
</tr>
<tr class="even">
<td>Maximum request size</td>
<td>10 MB</td>
<td>The request size can be up to 10 MB, including additional properties such as query parameters and <code>secureContext</code> parameters.</td>
</tr>
<tr class="odd">
<td>Maximum response size</td>
<td>10 GB compressed</td>
<td>Sizes vary depending on compression ratios for the data. The actual response size might be significantly larger than 10 GB. The maximum response size is unlimited when <a href="https://docs.cloud.google.com/bigquery/docs/writing-results#large-results">writing large query results to a destination table</a> .</td>
</tr>
<tr class="even">
<td>Maximum row size</td>
<td>100 MB</td>
<td>The maximum row size is approximate, because the limit is based on the internal representation of row data. The maximum row size limit is enforced during certain stages of query job execution.</td>
</tr>
<tr class="odd">
<td>Maximum columns in a table, query result, or view definition</td>
<td>10,000 columns</td>
<td>A table, query result, or view definition can have up to 10,000 columns. This includes nested and repeated columns. Deleted columns can continue to count towards the total number of columns. If you've deleted columns, then you might receive quota errors until the total resets.</td>
</tr>
<tr class="even">
<td>Maximum concurrent slots for on-demand pricing</td>
<td>2,000 slots per project<br />
20,000 slots per organization</td>
<td>With on-demand pricing, your project can have up to 2,000 concurrent slots. There is also a 20,000 concurrent slots cap at the organization level. BigQuery tries to allocate slots fairly between projects within an organization if their total demand is higher than 20,000 slots. BigQuery slots are shared among all queries in a single project. BigQuery might exceed this limit to accelerate your queries. The capacity is subject to availability. To check how many slots you're using, see <a href="https://docs.cloud.google.com/bigquery/docs/monitoring">Monitoring BigQuery using Cloud Monitoring</a> .</td>
</tr>
<tr class="odd">
<td>Maximum CPU usage per scanned data for on-demand pricing</td>
<td>256 CPU seconds per MiB scanned</td>
<td>With on-demand pricing, your query can use up to approximately 256 CPU seconds per MiB of scanned data. If your query is too CPU-intensive for the amount of data being processed, the query fails with a <code>billingTierLimitExceeded</code> error. For more information, see <a href="https://docs.cloud.google.com/bigquery/docs/error-messages">Error messages</a> .</td>
</tr>
<tr class="even">
<td>Multi-statement transaction table mutations</td>
<td>100 tables</td>
<td>A <a href="https://docs.cloud.google.com/bigquery/docs/transactions">transaction</a> can mutate data in at most 100 tables.</td>
</tr>
<tr class="odd">
<td>Multi-statement transaction partition modifications</td>
<td>100,000 partition modifications</td>
<td>A <a href="https://docs.cloud.google.com/bigquery/docs/transactions">transaction</a> can perform at most 100,000 partition modifications.</td>
</tr>
<tr class="even">
<td>BigQuery Omni maximum query result size</td>
<td>20 GiB uncompressed</td>
<td>The maximum result size is 20 GiB logical bytes when querying <a href="https://docs.cloud.google.com/bigquery/docs/query-azure-data">Microsoft Azure</a> or <a href="https://docs.cloud.google.com/bigquery/docs/query-aws-data">AWS</a> data. If your query result is larger than 20 GiB, consider exporting the results to <a href="https://docs.cloud.google.com/bigquery/docs/omni-aws-export-results-to-s3">Amazon S3</a> or <a href="https://docs.cloud.google.com/bigquery/docs/omni-azure-export-results-to-azure-storage">Blob Storage</a> . For more information, see <a href="https://docs.cloud.google.com/bigquery/docs/omni-introduction#limitations">BigQuery Omni Limitations</a> .</td>
</tr>
<tr class="odd">
<td>BigQuery Omni maximum row size</td>
<td>10 MiB</td>
<td>The maximum row size is 10 MiB when querying <a href="https://docs.cloud.google.com/bigquery/docs/query-azure-data">Microsoft Azure</a> or <a href="https://docs.cloud.google.com/bigquery/docs/query-aws-data">AWS</a> data. For more information, see <a href="https://docs.cloud.google.com/bigquery/docs/omni-introduction#limitations">BigQuery Omni Limitations</a> .</td>
</tr>
<tr class="even">
<td>Global queries transfer</td>
<td>2 GiB/s</td>
<td>The bandwidth of transfer used by <a href="https://docs.cloud.google.com/bigquery/docs/global-queries">global queries</a> , per project, per region pair</td>
</tr>
</tbody>
</table>

Although scheduled queries use features of the [BigQuery Data Transfer Service](https://docs.cloud.google.com/bigquery/docs/dts-introduction) , scheduled queries are not transfers, and are not subject to [load job limits](https://docs.cloud.google.com/bigquery/quotas#load_jobs) .

### Extract jobs

The following quotas apply to jobs that [extract data](https://docs.cloud.google.com/bigquery/docs/exporting-data) from BigQuery by using the bq command-line tool, Google Cloud console, or the extract-type [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) API method:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Quota</th>
<th>Metric and quota ID</th>
<th>Default</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><a href="https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&amp;metric=bigquery.googleapis.com/quota/extract/bytes">Maximum number of extracted bytes per day</a></td>
<td><strong>Metric:</strong> <code>bigquery.googleapis.com/quota/extract/bytes</code><br />
<br />
<strong>Quota ID:</strong> <code>ExtractBytesPerDay</code></td>
<td>50 TiB</td>
<td>The 50 TiB per day limit ( <code>ExtractBytesPerDay</code> ) is an abuse-prevention limit that applies only to extract jobs using the free shared slot pool. You can extract up to 50 TiB of data per day from a project at no cost using the shared slot pool. You can <a href="https://docs.cloud.google.com/bigquery/docs/exporting-data#view_current_quota_usage">set up a Cloud Monitoring</a> alert policy that provides notification of the number of bytes extracted. Extract jobs are exempt from the 50 TiB daily limit and can exceed it if you do one of the following:
<ul>
<li>Create a <a href="https://docs.cloud.google.com/bigquery/docs/reservations-intro#reservations">slot reservation</a> or use an existing reservation, and then <a href="https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments">assign</a> your project to the reservation with job type <code>PIPELINE</code> . Because extract jobs use dedicated or autoscaled slot capacity instead of the shared pool, they bypass the 50 TiB daily quota. You are billed using <a href="https://cloud.google.com/bigquery/pricing#capacity_compute_analysis_pricing">capacity-based pricing</a> . <code>EXPORT DATA</code> statements aren't supported for <code>PIPELINE</code> reservations.</li>
<li>Use the <a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements#export_data_statement"><code>EXPORT DATA</code></a> SQL statement. Because the statement runs as a query job using query capacity rather than the shared extract pool, it is exempt from the extract bytes quota. You are billed using either <a href="https://cloud.google.com/bigquery/pricing#on_demand_pricing">on-demand</a> or <a href="https://cloud.google.com/bigquery/pricing#capacity_compute_analysis_pricing">capacity-based pricing</a> , depending on how your project is configured.</li>
<li>Use the <a href="https://docs.cloud.google.com/bigquery/docs/reference/storage">Storage Read API</a> . Because streaming reads read directly from BigQuery storage, they bypass extract job quotas. You are billed using the price for <a href="https://cloud.google.com/bigquery/pricing#data_extraction_pricing">streaming reads</a> . The expiration time is guaranteed to be at least <a href="https://docs.cloud.google.com/bigquery/docs/reference/storage#create_a_session">6 hours</a> from session creation time.</li>
</ul></td>
</tr>
<tr class="even">
<td><a href="https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&amp;metric=bigquery.googleapis.com/quota/extract/count">Maximum number of extract jobs per day</a></td>
<td><strong>Metric:</strong> <code>bigquery.googleapis.com/quota/extract/count</code><br />
<br />
<strong>Quota ID:</strong> <code>ExtractJobsPerDay</code></td>
<td>100,000 extract jobs</td>
<td>The 100,000 extract jobs per day limit is an abuse-prevention limit that applies only to extract jobs using the free shared slot pool. You can run up to 100,000 extract jobs per day in a project at no cost using the shared slot pool. Extract jobs are exempt from the 100,000 daily jobs limit and can exceed it if you do one of the following:
<ul>
<li>Create a <a href="https://docs.cloud.google.com/bigquery/docs/reservations-intro#reservations">slot reservation</a> or use an existing reservation, and then <a href="https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments">assign</a> your project to the reservation with job type <code>PIPELINE</code> . Because extract jobs use dedicated or autoscaled capacity instead of the shared pool, they completely bypass the daily extract job limit. You are billed using <a href="https://cloud.google.com/bigquery/pricing#capacity_compute_analysis_pricing">capacity-based pricing</a> .</li>
<li>Use the <a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements#export_data_statement"><code>EXPORT DATA</code></a> SQL statement. Because the statement runs as a query job, it is exempt from daily extract job limits. You are billed using either <a href="https://cloud.google.com/bigquery/pricing#on_demand_pricing">on-demand</a> or <a href="https://cloud.google.com/bigquery/pricing#capacity_compute_analysis_pricing">capacity-based pricing</a> , depending on how your project is configured.</li>
<li>Use the <a href="https://docs.cloud.google.com/bigquery/docs/reference/storage">Storage Read API</a> . Because streaming reads read directly from BigQuery storage, they bypass extract job quotas. You are billed using the price for <a href="https://cloud.google.com/bigquery/pricing#data_extraction_pricing">streaming reads</a> . The expiration time is guaranteed to be at least <a href="https://docs.cloud.google.com/bigquery/docs/reference/storage#create_a_session">6 hours</a> from session creation time.</li>
</ul></td>
</tr>
</tbody>
</table>

The following system limits apply to extract jobs:

| System limit                                                                                                                      | Value    | Notes                                                                                                                                                                                                                                                                                                                                                                                           |
|-----------------------------------------------------------------------------------------------------------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum table size extracted to a single file                                                                                     | 1 GB     | You can extract up to 1 GB of table data to a single file. To extract more than 1 GB of data, use a [wildcard](https://docs.cloud.google.com/bigquery/docs/exporting-data#exporting_data_into_one_or_more_files) to extract the data into multiple files. When you extract data to multiple files, the size of the files varies. In some cases, the size of the output files is more than 1 GB. |
| [Wildcard URIs](https://docs.cloud.google.com/bigquery/docs/exporting-data#exporting_data_into_one_or_more_files) per extract job | 500 URIs | An extract job can have up to 500 wildcard URIs.                                                                                                                                                                                                                                                                                                                                                |

For more information about viewing your current extract job usage, see [View current quota usage](https://docs.cloud.google.com/bigquery/docs/exporting-data#view_current_quota_usage) . For troubleshooting information, see [Export troubleshooting](https://docs.cloud.google.com/bigquery/docs/exporting-data#troubleshooting) .

### Load jobs

The following limits apply when you [load data](https://docs.cloud.google.com/bigquery/loading-data-into-bigquery) into BigQuery, using the Google Cloud console, the bq command-line tool, or the load-type [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) API method.

| System limit                                               | Default                        | Notes                                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Load jobs per table per day                                | 1,500 jobs                     | Load jobs, including failed load jobs, count toward the limit on the number of table operations per day for the destination table. For information about limits on the number of table operations per day for standard tables and partitioned tables, see [Tables](https://docs.cloud.google.com/bigquery/quotas#table_limits) . |
| Load jobs per day                                          | 100,000 jobs                   | Your project is replenished with a maximum of 100,000 load jobs quota every 24 hours. Failed load jobs count toward this limit. In some cases, it is possible to run more than 100,000 load jobs in 24 hours if a prior day's quota is not fully used.                                                                           |
| Maximum columns per table                                  | 10,000 columns                 | A table can have up to 10,000 columns. This includes nested and repeated columns.                                                                                                                                                                                                                                                |
| Maximum size per load job                                  | 15 TB                          | The total size for all of your CSV, JSON, Avro, Parquet, and ORC input files can be up to 15 TB. This limit does not apply for jobs with a reservation.                                                                                                                                                                          |
| Maximum number of source URIs in job configuration         | 10,000 URIs                    | A job configuration can have up to 10,000 source URIs.                                                                                                                                                                                                                                                                           |
| Maximum number of files per load job                       | 10,000,000 files               | A load job can have up to 10 million total files, including all files matching all wildcard URIs.                                                                                                                                                                                                                                |
| Maximum number of files in the source Cloud Storage bucket | Approximately 60,000,000 files | A load job can read from a Cloud Storage bucket containing up to approximately 60,000,000 files.                                                                                                                                                                                                                                 |
| Load job execution-time limit                              | 6 hours                        | A load job fails if it executes for longer than six hours.                                                                                                                                                                                                                                                                       |
| Avro: Maximum size for file data blocks                    | 16 MB                          | The size limit for Avro file data blocks is 16 MB.                                                                                                                                                                                                                                                                               |
| CSV: Maximum cell size                                     | 100 MB                         | CSV cells can be up to 100 MB in size.                                                                                                                                                                                                                                                                                           |
| CSV: Maximum row size                                      | 100 MB                         | CSV rows can be up to 100 MB in size.                                                                                                                                                                                                                                                                                            |
| CSV: Maximum file size - compressed                        | 4 GB                           | The size limit for a compressed CSV file is 4 GB.                                                                                                                                                                                                                                                                                |
| CSV: Maximum file size - uncompressed                      | 5 TB                           | The size limit for an uncompressed CSV file is 5 TB.                                                                                                                                                                                                                                                                             |
| Newline-delimited JSON (ndJSON): Maximum row size          | 100 MB                         | ndJSON rows can be up to 100 MB in size.                                                                                                                                                                                                                                                                                         |
| ndJSON: Maximum file size - compressed                     | 4 GB                           | The size limit for a compressed ndJSON file is 4 GB.                                                                                                                                                                                                                                                                             |
| ndJSON: Maximum file size - uncompressed                   | 5 TB                           | The size limit for an uncompressed ndJSON file is 5 TB.                                                                                                                                                                                                                                                                          |

If you regularly exceed the load job limits due to frequent updates, consider [streaming data into BigQuery](https://docs.cloud.google.com/bigquery/docs/streaming-data-into-bigquery) instead.

For information on viewing your current load job usage, see [View current quota usage](https://docs.cloud.google.com/bigquery/docs/batch-loading-data#view_current_quota_usage) .

#### BigQuery Data Transfer Service load job quota considerations

Load jobs created by BigQuery Data Transfer Service transfers are included in BigQuery's quotas on load jobs. It's important to consider how many transfers you enable in each project to prevent transfers and other load jobs from producing `quotaExceeded` errors.

You can use the following equation to estimate how many load jobs are required by your transfers:

`Number of daily jobs = Number of transfers x Number of tables x Schedule frequency x Refresh window`

Where:

- `Number of transfers` is the number of transfer configurations you enable in your project.

- `Number of tables` is the number of tables created by each specific transfer type. The number of tables varies by transfer type:

  - Campaign Manager transfers create approximately 25 tables.
  - Google Ads transfers create approximately 60 tables.
  - Google Ad Manager transfers create approximately 40 tables.
  - Google Play transfers create approximately 25 tables.
  - Search Ads 360 transfers create approximately 50 tables.
  - YouTube transfers create approximately 50 tables.

- `Schedule frequency` describes how often the transfer runs. Transfer run schedules are provided for each transfer type:

  - [Campaign Manager](https://docs.cloud.google.com/bigquery/docs/doubleclick-campaign-transfer#connector_overview)
  - [Google Ads](https://docs.cloud.google.com/bigquery/docs/adwords-transfer#connector_overview)
  - [Google Ad Manager](https://docs.cloud.google.com/bigquery/docs/doubleclick-publisher-transfer)
  - [Google Merchant Center](https://docs.cloud.google.com/bigquery/docs/merchant-center-transfer#supported_reports) (beta)
  - [Google Play](https://docs.cloud.google.com/bigquery/docs/play-transfer)
  - [Search Ads 360](https://docs.cloud.google.com/bigquery/docs/search-ads-transfer#connector_overview) (beta)
  - [YouTube Channel](https://docs.cloud.google.com/bigquery/docs/youtube-channel-transfer)
  - [YouTube Content Owner](https://docs.cloud.google.com/bigquery/docs/youtube-content-owner-transfer)

- `Refresh window` is the number of days to include in the data transfer. If you enter 1, there is no daily backfill.

### Copy jobs

The following limits apply to BigQuery jobs for [copying tables](https://docs.cloud.google.com/bigquery/docs/managing-tables#copy-table) , including jobs that create a copy, clone, or snapshot of a standard table, table clone, or table snapshot. The limits apply to jobs created by using the Google Cloud console, the bq command-line tool, or the [`jobs.insert` method](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) that specifies the [`copy` field](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#JobConfiguration.FIELDS.copy) in the job configuration. Copy jobs count toward these limits whether they succeed or fail.

| System limit                                         | Default             | Notes                                                                                                   |
|------------------------------------------------------|---------------------|---------------------------------------------------------------------------------------------------------|
| Copy jobs per destination table per day              |                     | See [Table operations per day](https://docs.cloud.google.com/bigquery/quotas#load_job_per_table.long) . |
| Copy jobs per day                                    | 100,000 jobs        | Your project can run up to 100,000 copy jobs per day.                                                   |
| Cross-region copy jobs per destination table per day | 100 jobs            | Your project can run up to 100 cross-region copy jobs for a destination table per day.                  |
| Cross-region copy jobs per day                       | 2,000 jobs          | Your project can run up to 2,000 cross-region copy jobs per day.                                        |
| Number of source tables to copy                      | 1,200 source tables | You can copy from up to 1,200 source tables per copy job.                                               |

For information on viewing your current copy job usage, see [Copy jobs - View current quota usage](https://docs.cloud.google.com/bigquery/docs/managing-tables#view_current_quota_usage) . For information on troubleshooting copy jobs, see [Maximum number of copy jobs per day per project quota errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-maximum-number-of-copy-jobs-per-day-per-project-quota) .

The following limits apply to [copying datasets](https://docs.cloud.google.com/bigquery/docs/copying-datasets) :

| System limit                                                                                       | Default       | Notes                                                                                                                                                                                                                                                                                                                                                                                                             |
|----------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of tables in the source dataset                                                     | 25,000 tables | A source dataset can have up to 25,000 tables.                                                                                                                                                                                                                                                                                                                                                                    |
| Maximum number of tables that can be copied per run to a destination dataset in the same region    | 20,000 tables | Your project can copy a maximum of 20,000 tables per run to a destination dataset within the same region. If a source dataset contains more than 20,000 tables, the BigQuery Data Transfer Service schedules sequential runs, each copying up to 20,000 tables, until all tables are copied. These runs are separated by a default interval of 24 hours, which users can customize down to a minimum of 12 hours. |
| Maximum number of tables that can be copied per run to a destination dataset in a different region | 1,000 tables  | Your project can copy a maximum of 1,000 tables per run to a destination dataset in a different region. If a source dataset contains more than 1,000 tables, the BigQuery Data Transfer Service schedules sequential runs, each copying up to 1,000 tables, until all tables are copied. These runs are separated by a default interval of 24 hours, which users can customize down to a minimum of 12 hours.     |

## Reservations

The following quotas apply to [reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro) :

| Quota                                                                                                                                                                                                                                                                                                                                                                                                                                          | Metric and quota ID                                                                                                                                                                                                                                                   | Default                      | Notes                                                                                                                                                                                                                                                              |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Total number of slots for the EU region](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_slots_eu)                                                                                                                                                                                                                                               | **Metric:** `bigqueryreservation.googleapis.com/total_slots_eu` **Quota ID:** `TotalSlotsPerProjectEU`                                                                                                                                                                | 5,000 slots                  | The maximum number of BigQuery slots you can purchase in the EU multi-region by using the Google Cloud console.                                                                                                                                                    |
| [Total number of slots for the US region](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_slots_us)                                                                                                                                                                                                                                               | **Metric:** `bigqueryreservation.googleapis.com/total_slots_us` **Quota ID:** `TotalSlotsPerProjectUS`                                                                                                                                                                | 10,000 slots                 | The maximum number of BigQuery slots you can purchase in the US multi-region by using the Google Cloud console.                                                                                                                                                    |
| [Total number of slots for the `us-east1` region](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_slots)                                                                                                                                                                                                                                          | **Metric:** `bigqueryreservation.googleapis.com/total_slots` **Quota ID:** `TotalSlotsPerProject`                                                                                                                                                                     | 4,000 slots                  | The maximum number of BigQuery slots that you can purchase in the listed region by using the Google Cloud console.                                                                                                                                                 |
| [Total number of slots for the following regions](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_slots) : `asia-south1` , `asia-southeast1` , `europe-west2` , `us-central1` , `us-west1`                                                                                                                                                        | **Metric:** `bigqueryreservation.googleapis.com/total_slots` **Quota ID:** `TotalSlotsPerProject`                                                                                                                                                                     | 2,000 slots                  | The maximum number of BigQuery slots that you can purchase in each of the listed regions by using the Google Cloud console.                                                                                                                                        |
| [Total number of slots for the following regions](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_slots) : `asia-east1` , `asia-northeast1` , `asia-northeast3` , `asia-southeast2` , `australia-southeast1` , `europe-north1` , `europe-west1` , `europe-west3` , `europe-west4` , `northamerica-northeast1` , `us-east4` , `southamerica-east1` | **Metric:** `bigqueryreservation.googleapis.com/total_slots` **Quota ID:** `TotalSlotsPerProject`                                                                                                                                                                     | 1,000 slots                  | The maximum number of BigQuery slots you can purchase in each of the listed regions by using the Google Cloud console.                                                                                                                                             |
| [Total number of slots for BigQuery Omni regions](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_slots_aws-us-east-1)                                                                                                                                                                                                                            | **Metric:** `bigqueryreservation.googleapis.com/total `*`slots`*` `` OMNI_REGION` (for example, `bigqueryreservation.googleapis.com/total_slots_aws-us-east-1` ) **Quota ID:** `TotalSlotsPerProject `` OMNI_REGION` (for example, `TotalSlotsPerProjectAwsUSEast1` ) | 100 slots                    | The maximum number of BigQuery slots you can purchase in the [BigQuery Omni](https://docs.cloud.google.com/bigquery/docs/locations#omni-loc) regions by using the Google Cloud console.                                                                            |
| [Total number of slots for all other regions](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_slots)                                                                                                                                                                                                                                              | **Metric:** `bigqueryreservation.googleapis.com/total_slots` **Quota ID:** `TotalSlotsPerProject`                                                                                                                                                                     | 500 slots                    | The maximum number of BigQuery slots you can purchase in each other region by using the Google Cloud console.                                                                                                                                                      |
| [Number of administration projects for slot reservations](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/total_admin_projects)                                                                                                                                                                                                                         | **Metric:** `bigqueryreservation.googleapis.com/total_admin_projects` **Quota ID:** `TotalAdminProjectsPerOrganization`                                                                                                                                               | 10 projects per organization | The maximum number of [administration projects](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) within an organization that can contain a reservation or an active commitment for slots for a given location / region. |

The following system limits apply to [reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro) :

| System limit                                                                                                                       | Value                                          | Notes                                                                                                                                                                                                                                                   |
|------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of [standard](https://docs.cloud.google.com/bigquery/docs/editions-intro) edition reservations                      | 10 reservations per project                    | The maximum number of standard edition reservations per administration project within an organization for a given location / region.                                                                                                                    |
| Maximum number of [Enterprise or Enterprise Plus](https://docs.cloud.google.com/bigquery/docs/editions-intro) edition reservations | 200 reservations per project                   | The maximum number of Enterprise or Enterprise Plus edition reservations per administration project within an organization for a given location / region.                                                                                               |
| Maximum number of [reservation groups](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#groups)        | 10 reservation groups per project per location | By default, the maximum number of reservation groups per administration project within an organization for a given location is 10. To request an increase, [contact Cloud Customer Care](https://docs.cloud.google.com/bigquery/docs/getting-support) . |
| Maximum number of slots in a reservation that is associated with a reservation assignment with a `CONTINUOUS` job type.            | 500 slots                                      | When you want to create a reservation assignment that has a `CONTINUOUS` job type, the associated reservation can't have more than 500 slots.                                                                                                           |

## Datasets

The following limits apply to BigQuery [datasets](https://docs.cloud.google.com/bigquery/docs/datasets) :

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>System limit</th>
<th>Default</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Maximum number of datasets</td>
<td>Unlimited</td>
<td>There is no limit on the number of datasets that a project can have.</td>
</tr>
<tr class="even">
<td>Number of tables per dataset</td>
<td>Unlimited</td>
<td>When you use an API call, enumeration performance slows as you approach 50,000 tables in a dataset. The Google Cloud console can display up to 50,000 tables for each dataset.</td>
</tr>
<tr class="odd">
<td>Number of authorized resources in a dataset's access control list</td>
<td>2,500 resources</td>
<td><p>A dataset's access control list can have up to 2,500 total authorized resources, including <a href="https://docs.cloud.google.com/bigquery/docs/authorized-views">authorized views</a> , <a href="https://docs.cloud.google.com/bigquery/docs/authorized-datasets">authorized datasets</a> , and <a href="https://docs.cloud.google.com/bigquery/docs/authorized-functions">authorized functions</a> . If you exceed this limit due to a large number of authorized views, consider grouping the views into authorized datasets. As a best practice, group related views into authorized datasets when you design new BigQuery architectures, especially multi-tenant architectures.</p></td>
</tr>
<tr class="even">
<td>Number of dataset update operations per dataset per 10 seconds</td>
<td>5 operations</td>
<td>Your project can make up to five dataset update operations every 10 seconds. The dataset update limit includes all metadata update operations performed by the following:
<ul>
<li>Google Cloud console</li>
<li>The bq command-line tool</li>
<li>BigQuery client libraries</li>
<li>The following API methods:
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/datasets/insert"><code>datasets.insert</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/datasets/patch"><code>datasets.patch</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/datasets/update"><code>datasets.update</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/datasets/delete"><code>datasets.delete</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/undelete"><code>datasets.undelete</code></a></li>
</ul></li>
<li>The following DDL statements:
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_schema_statement"><code>CREATE SCHEMA</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_schema_set_options_statement"><code>ALTER SCHEMA</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#drop_schema_statement"><code>DROP SCHEMA</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#undrop_schema_statement"><code>UNDROP SCHEMA</code></a></li>
</ul></li>
</ul></td>
</tr>
<tr class="odd">
<td>Maximum length of a dataset description</td>
<td>16,384 characters</td>
<td>When you add a description to a dataset, the text can be at most 16,384 characters.</td>
</tr>
</tbody>
</table>

## Tables

### All tables

The following limits apply to all BigQuery tables.

> **Note:** Quotas and limits are associated with table names. Therefore, when you truncate the table, or drop the table and then recreate it, the quota or limit doesn't reset because the table name hasn't changed.

| System limit                           | Default           | Notes                                                                                                                                                                                                                        |
|----------------------------------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum length of a column name        | 300 characters    | Your column name can be at most 300 characters.                                                                                                                                                                              |
| Maximum length of a column description | 1,024 characters  | When you add a description to a column, the text can be at most 1,024 characters.                                                                                                                                            |
| Maximum depth of nested records        | 15 levels         | Columns of type `RECORD` can contain nested `RECORD` types, also called *child* records. The maximum nested depth limit is 15 levels. This limit is independent of whether the records are scalar or array-based (repeated). |
| Maximum length of a table description  | 16,384 characters | When you add a description to a table, the text can be at most 16,384 characters.                                                                                                                                            |

For troubleshooting information related to table quotas or limits, see the [BigQuery Troubleshooting page](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas) .

### Standard tables

The following limits apply to BigQuery standard (built-in) [tables](https://docs.cloud.google.com/bigquery/docs/tables) :

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>System limit</th>
<th>Default</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Table modifications per day</td>
<td>1,500 modifications</td>
<td><p>Your project can make up to 1,500 table modifications per table per day. A <a href="https://docs.cloud.google.com/bigquery/quotas#load_jobs">load job</a> , <a href="https://docs.cloud.google.com/bigquery/quotas#copy_jobs">copy job</a> , or <a href="https://docs.cloud.google.com/bigquery/quotas#query_jobs">query job</a> that appends or overwrites table data counts as one modification to the table. This limit cannot be changed.</p>
<p>This limit is enforced as a rate limit throughout the day, not as a single quota allocated all at once. BigQuery replenishes the available quota periodically. High-frequency bursts of operations can exhaust the available quota, resulting in <code>quotaExceeded</code> errors even if your total daily volume is well below the daily limit of 1,500 modifications.</p>
<p>To optimize high-frequency ingestion, consider batching operations, spacing out jobs evenly over time, or migrating to the <a href="https://docs.cloud.google.com/bigquery/docs/write-api">BigQuery Storage Write API (gRPC)</a> .</p>
<p>DML statements are excluded and don't count toward the number of table modifications per day.</p>
<p>Streaming data is excluded and doesn't count toward the number of table modifications per day.</p></td>
</tr>
<tr class="even">
<td>Maximum rate of table metadata update operations per table</td>
<td>5 operations per 10 seconds</td>
<td>Your project can make up to five table metadata update operations per 10 seconds per table. This limit applies to all table metadata update operations, performed by the following:
<ul>
<li>Google Cloud console</li>
<li>The bq command-line tool</li>
<li>BigQuery client libraries</li>
<li>The following API methods:
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/tables/insert"><code>tables.insert</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/tables/patch"><code>tables.patch</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/tables/update"><code>tables.update</code></a></li>
</ul></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language">DDL</a> statements on tables</li>
</ul>
This limit also includes the combined total of all load jobs, copy jobs, and query jobs that append to or overwrite a destination table or that use a <a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax">DML</a> <code>DELETE</code> , <code>INSERT</code> , <code>MERGE</code> , <code>TRUNCATE TABLE</code> , or <code>UPDATE</code> statements to write data to a table. Note that while DML statements count toward this limit, they are not subject to it if it is reached. DML operations have <a href="https://docs.cloud.google.com/bigquery/quotas#data-manipulation-language-statements">dedicated rate limits</a> .
<p>If you exceed this limit, you get an error message like <code>Exceeded rate limits: too many table update operations for this table</code> . This error is transient; you can retry with an exponential backoff.</p>
<p>To identify the operations that count toward this limit, you can <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#bigqueryauditmetadata_format">Inspect your logs</a> . Refer to <a href="https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-maximum-update-table-metadata-limit">Troubleshoot quota errors</a> for guidance on diagnosing and resolving this error.</p></td>
</tr>
<tr class="odd">
<td>Maximum number of columns per table</td>
<td>10,000 columns</td>
<td>Each table, query result, or view definition can have up to 10,000 columns. This includes nested and repeated columns.</td>
</tr>
</tbody>
</table>

### External tables

The following limits apply to BigQuery tables with data stored on Cloud Storage in Parquet, ORC, Avro, CSV, or JSON format:

| System limit                                                    | Default                         | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-----------------------------------------------------------------|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of source URIs per external table                | 10,000 URIs                     | Each external table can have up to 10,000 source URIs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Maximum number of files per external table                      | 10,000,000 files                | An external table can have up to 10 million files, including all files matching all wildcard URIs.                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Maximum size of stored data on Cloud Storage per external table | 600 TB                          | An external table can have up to 600 terabytes across all input files. This limit applies to the file sizes as stored on Cloud Storage; this size is not the same as the size used in the query [pricing](https://cloud.google.com/bigquery/pricing#on_demand_pricing) formula. For [externally partitioned](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries-gcs) tables, the limit is applied after [partition pruning](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries-gcs#partition_pruning) . |
| Maximum number of files in the source Cloud Storage bucket      | Approximately 300,000,000 files | An external table can reference a Cloud Storage bucket containing up to approximately 300,000,000 files. For [externally partitioned](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries-gcs) tables, this limit is applied before [partition pruning](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries-gcs#partition_pruning) .                                                                                                                                                                      |

### Partitioned tables

The following limits apply to BigQuery [partitioned tables](https://docs.cloud.google.com/bigquery/docs/partitioned-tables) .

> **Note:** These limits don't apply to [Hive-partitioned external tables](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries) .

Daily partition modification limits apply to the combined total of all [load jobs](https://docs.cloud.google.com/bigquery/quotas#load_jobs) , [copy jobs](https://docs.cloud.google.com/bigquery/quotas#copy_jobs) , and [query jobs](https://docs.cloud.google.com/bigquery/quotas#query_jobs) that append to or overwrite a destination partition.

A single job can affect multiple partitions. For example, query jobs and load jobs can write to multiple partitions. BigQuery uses the number of partitions that a job modifies to determine how much of the daily partition modification limit the job consumes. Streaming writes don't count toward daily partition modification limits, but streamed tables remain subject to the maximum limit of 10,000 partitions per partitioned table.

For strategies to stay within the limits for partitioned tables, see [Maximum number of partitions per partitioned table limit errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-max-partitions-per-table) and [Number of partition modifications for column-partitioned tables quota errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-number-column-partition-quota) .

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>System limit</th>
<th>Default</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Number of partitions per partitioned table</td>
<td>10,000 partitions</td>
<td><p>Each partitioned table can have up to 10,000 partitions, excluding the <code>__NULL__</code> and <code>__UNPARTITIONED__</code> partitions. Because this limit applies per table rather than per project, it doesn't appear on the <strong>Quotas &amp; System Limits</strong> page in the Google Cloud console. To monitor the number of partitions per table, query the <a href="https://docs.cloud.google.com/bigquery/docs/information-schema-partitions"><code>INFORMATION_SCHEMA.PARTITIONS</code> view</a> .</p>
<p>Load jobs, query jobs, multi-table copy jobs, and DML statements enforce this limit synchronously and fail if they increase the table's partition count above 10,000. When you stream data by using the <a href="https://docs.cloud.google.com/bigquery/docs/write-api-grpc">Storage Write API (gRPC)</a> or the <a href="https://docs.cloud.google.com/bigquery/docs/write-api-rest">Storage Write API (REST)</a> , BigQuery buffers incoming rows in the <code>__UNPARTITIONED__</code> partition and extracts partitions asynchronously. To prevent data from becoming stuck in the streaming buffer, background partition extraction doesn't reject writes when a table reaches 10,000 partitions. However, a table with more than 10,000 partitions is in an unsupported state. Exceeding 10,000 partitions degrades background storage compaction and query performance. In addition, subsequent load jobs, query jobs, multi-table copy jobs, and DML statements that add partitions fail.</p>
<p>To stay within this limit, use <a href="https://docs.cloud.google.com/bigquery/docs/clustered-tables">clustering</a> with a coarser partitioning granularity or set a <a href="https://docs.cloud.google.com/bigquery/docs/managing-partitioned-tables#partition-expiration">partition expiration</a> . For troubleshooting steps, see <a href="https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-max-partitions-per-table">Maximum number of partitions per partitioned table limit errors</a> .</p></td>
</tr>
<tr class="even">
<td>Number of partitions modified by a single job</td>
<td>4,000 partitions</td>
<td>Each job operation (query or load) can affect up to 4,000 partitions. BigQuery rejects any query or load job that attempts to modify more than 4,000 partitions.</td>
</tr>
<tr class="odd">
<td>Number of partition modifications during ingestion-time per partitioned table per day</td>
<td>11,000 modifications</td>
<td><p>Your project can make up to 11,000 partition modifications per day.</p>
<p>A partition modification is when you append, update, delete, or truncate data in a partitioned table. A partition modification is counted for each type of data modification that you make. For example, deleting one row would count as one partition modification, just as deleting an entire partition would also count as one modification. If you delete a row from one partition and then insert it into another partition, this would count as two partition modifications.</p>
<p>Modifications using DML statements or the streaming API don't count toward the number of partition modifications per day.</p></td>
</tr>
<tr class="even">
<td>Number of partition modifications per column-partitioned table per day</td>
<td>30,000 modifications</td>
<td><p>Your project can make up to 30,000 partition modifications per day for a column-partitioned table.</p>
<p>DML statements don't count toward the number of partition modifications per day.</p>
<p>Streaming data doesn't count toward the number of partition modifications per day.</p></td>
</tr>
<tr class="odd">
<td>Maximum rate of table metadata update operations per partitioned table</td>
<td>50 modifications per 10 seconds</td>
<td>Your project can make up to 50 modifications per partitioned table every 10 seconds. This limit applies to all partitioned table metadata update operations, performed by the following:
<ul>
<li>Google Cloud console</li>
<li>The bq command-line tool</li>
<li>BigQuery client libraries</li>
<li>The following API methods:
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/tables/insert"><code>tables.insert</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/tables/patch"><code>tables.patch</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/v2/tables/update"><code>tables.update</code></a></li>
</ul></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language">DDL</a> statements on tables</li>
</ul>
This limit also includes the combined total of all load jobs, copy jobs, and query jobs that append to or overwrite a destination table or that use a <a href="https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax">DML</a> <code>DELETE</code> , <code>INSERT</code> , <code>MERGE</code> , <code>TRUNCATE TABLE</code> , or <code>UPDATE</code> statements to write data to a table.
<p>If you exceed this limit, you get an error message like <code>Exceeded rate limits: too many partitioned table update operations for this table</code> . This error is transient; you can retry with an exponential backoff.</p>
<p>To identify the operations that count toward this limit, you can <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#bigqueryauditmetadata_format">Inspect your logs</a> .</p></td>
</tr>
<tr class="even">
<td>Number of possible ranges for range partitioning</td>
<td>10,000 ranges</td>
<td>A range-partitioned table can have up to 10,000 possible ranges. This limit applies to the partition specification when you create the table. After you create the table, the limit also applies to the actual number of partitions.</td>
</tr>
</tbody>
</table>

### Table clones

The following limits apply to BigQuery [table clones](https://docs.cloud.google.com/bigquery/docs/table-clones-intro) :

| System limit                                            | Default                         | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------------------|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of clones and snapshots in a chain       | 3 table clones or snapshots     | Clones and snapshots in combination are limited to a depth of 3. When you clone or snapshot a base table, you can clone or snapshot the result only two more times; attempting to clone or snapshot the result a third time results in an error. For example, you can create clone A of the base table, create snapshot B of clone A, and create clone C of snapshot B. To make additional duplicates of the third-level clone or snapshot, use a [copy operation](https://docs.cloud.google.com/bigquery/docs/managing-tables#copy-table) instead. |
| Maximum number of clones and snapshots for a base table | 1,000 table clones or snapshots | You can have no more than 1,000 existing clones and snapshots combined of a given base table. For example, if you have 600 snapshots and 400 clones, you reach the limit.                                                                                                                                                                                                                                                                                                                                                                           |

### Table snapshots

The following limits apply to BigQuery [table snapshots](https://docs.cloud.google.com/bigquery/docs/table-snapshots-intro) :

| System limit                                                          | Default                         | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|-----------------------------------------------------------------------|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of concurrent table snapshot jobs                      | 100 jobs                        | Your project can run up to 100 concurrent table snapshot jobs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Maximum number of table snapshot jobs per day                         | 50,000 jobs                     | Your project can run up to 50,000 table snapshot jobs per day.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Maximum number of table snapshot jobs per table per day               | 50 jobs                         | Your project can run up to 50 table snapshot jobs per table per day.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Maximum number of metadata updates per table snapshot per 10 seconds. | 5 updates                       | Your project can update a table snapshot's metadata up to five times every 10 seconds.                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Maximum number of clones and snapshots in a chain                     | 3 table clones or snapshots     | Clones and snapshots in combination are limited to a depth of 3. When you clone or snapshot a base table, you can clone or snapshot the result only two more times; attempting to clone or snapshot the result a third time results in an error. For example, you can create clone A of the base table, create snapshot B of clone A, and create clone C of snapshot B. To make additional duplicates of the third-level clone or snapshot, use a [copy operation](https://docs.cloud.google.com/bigquery/docs/managing-tables#copy-table) instead. |
| Maximum number of clones and snapshots for a base table               | 1,000 table clones or snapshots | You can have no more than 1,000 existing clones and snapshots combined of a given base table. For example, if you have 600 snapshots and 400 clones, you reach the limit.                                                                                                                                                                                                                                                                                                                                                                           |

## Views

The following quotas and limits apply to [views](https://docs.cloud.google.com/bigquery/docs/views-intro) and [materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro) .

### Logical views

The following limits apply to BigQuery standard [views](https://docs.cloud.google.com/bigquery/docs/views-intro) :

| System limit                                              | Default           | Notes                                                                                                                                                                                                      |
|-----------------------------------------------------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of nested view levels                      | 16 levels         | BigQuery supports up to 16 levels of nested views. Creating views up to this limit is possible, but querying is limited to 15 levels. If the limit is exceeded, BigQuery returns an `INVALID_INPUT` error. |
| Maximum length of a GoogleSQL query used to define a view | 256 K characters  | A single GoogleSQL query that defines a view can be up to 256 K characters long. This limit applies to a single query and does not include the length of the views referenced in the query.                |
| Maximum number of authorized views per dataset            |                   | See [Datasets](https://docs.cloud.google.com/bigquery/quotas#auth_views_in_dataset_acl) .                                                                                                                  |
| Maximum length of a view description                      | 16,384 characters | When you add a description to a view, the text can be at most 16,384 characters.                                                                                                                           |

### Materialized views

The following limits apply to BigQuery [materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro) :

| System limit                                       | Default                | Notes                                                                                                                                                 |
|----------------------------------------------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Base table references (same project)               | 100 materialized views | Each base table can be referenced by up to 100 materialized views from the same project.                                                              |
| Base table references (entire organization)        | 500 materialized views | Each base table can be referenced by up to 500 materialized views from the entire organization.                                                       |
| Maximum number of authorized views per dataset     |                        | See [Datasets](https://docs.cloud.google.com/bigquery/quotas#auth_views_in_dataset_acl) .                                                             |
| Maximum length of a materialized view description  | 16,384 characters      | When you add a description to a materialized view, the text can be at most 16,384 characters.                                                         |
| Materialized view refresh job execution-time limit | 12 hours               | A [materialized view refresh job](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor) can run for up to 12 hours before it fails. |

## Search indexes

The following limits apply to BigQuery [search indexes](https://docs.cloud.google.com/bigquery/docs/search-intro) :

| System limit                                                                                                           | Default                                             | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Number of `CREATE INDEX` or `ALTER INDEX` DDL statements per project per region per day                                | 500 operations                                      | Your project can issue up to 500 `CREATE INDEX` or `ALTER INDEX` DDL operations every day within a region.                                                                                                                                                                                                                                                                                                                                  |
| Number of search index DDL statements per table per day                                                                | 20 operations                                       | Your project can issue up to 20 `CREATE INDEX` , `ALTER INDEX` , or `DROP INDEX` DDL operations per table per day.                                                                                                                                                                                                                                                                                                                          |
| Maximum total size of table data per organization allowed for search index creation that does not run in a reservation | 100 TB in multi-regions; 20 TB in all other regions | You can create a search index for a table if the overall size of tables with indexes in your organization is below your region's limit: 100 TB for the `US` and `EU` multi-regions, and 20 TB for all other regions. If your index-management jobs run in [your own reservation](https://docs.cloud.google.com/bigquery/docs/search-index#use_your_own_reservation) , then this limit doesn't apply.                                        |
| Number of columns indexed with column granularity per table                                                            | 63 columns per table                                | A table can have up to 63 columns with `index_granularity` set to `COLUMN` . Columns indexed with `COLUMN` granularity from setting the `default_index_column_granularity` option count towards this limit. There is no limit on the number of columns that are indexed with `GLOBAL` granularity. For more information, see [index with column granularity](https://docs.cloud.google.com/bigquery/docs/search-index#column-granularity) . |

## AI indexes

The following limits apply to BigQuery [AI indexes](https://docs.cloud.google.com/bigquery/docs/ai-index-overview) :

| System limit                                                                   | Default          | Notes                                                                                                          |
|--------------------------------------------------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------|
| Base table maximum number of rows for on-demand projects                       | 1,000,000 rows   | A table can have at most 1,000,000 rows to create an AI index in a project without a `BACKGROUND` reservation. |
| Base table maximum number of rows for projects with a `BACKGROUND` reservation | 100,000,000 rows | A table can have at most 100,000,000 rows to create an AI index in a project with a `BACKGROUND` reservation.  |

## Vector indexes

The following limits apply to BigQuery [vector indexes](https://docs.cloud.google.com/bigquery/docs/vector-search-intro) :

| System limit                                                                                                           | Default                                                          | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Base table minimum number of rows                                                                                      | 5,000 rows                                                       | A table must have at least 5,000 rows to create a vector index.                                                                                                                                                                                                                                                                                                                                                                               |
| Base table maximum number of rows for index type `IVF`                                                                 | 10,000,000,000 rows                                              | A table can have at most 10,000,000,000 rows to create an `IVF` vector index                                                                                                                                                                                                                                                                                                                                                                  |
| Base table maximum number of rows for index type `TREE_AH`                                                             | 200,000,000 rows                                                 | A table can have at most 200,000,000 rows to create an `TREE_AH` vector index                                                                                                                                                                                                                                                                                                                                                                 |
| Base table maximum number of rows for partitioned index type `TREE_AH`                                                 | 10,000,000,000 rows in total 200,000,000 rows for each partition | A table can have at most 10,000,000,000 rows, and each partition can have at most 200,000,000 rows to create a `TREE_AH` partitioned vector index.                                                                                                                                                                                                                                                                                            |
| Maximum size of the array in the indexed column                                                                        | 4,096 elements                                                   | The column to index can have at most 4,096 elements in the array.                                                                                                                                                                                                                                                                                                                                                                             |
| Minimum table size for vector index population                                                                         | 10 MB                                                            | If you create a vector index on a table that is under 10 MB, then the index is not populated. Similarly, if you delete data from a vector-indexed table such that the table size is under 10 MB, then the vector index is temporarily disabled. This happens regardless of whether you use your own reservation for your index-management jobs. Once a vector-indexed table's size again exceeds 10 MB, its index is populated automatically. |
| Number of `CREATE VECTOR INDEX` DDL statements per project per region per day                                          | 500 operations                                                   | For each project, you can issue up to 500 `CREATE VECTOR INDEX` operations per day for each region.                                                                                                                                                                                                                                                                                                                                           |
| Number of vector index DDL statements per table per day                                                                | 10 operations                                                    | You can issue up to 10 `CREATE VECTOR INDEX` or `DROP VECTOR INDEX` operations per table per day.                                                                                                                                                                                                                                                                                                                                             |
| Maximum total size of table data per organization allowed for vector index creation that does not run in a reservation | 6 TB                                                             | You can create a vector index for a table if the total size of tables with indexes in your organization is under 6 TB. If your index-management jobs run in [your own reservation](https://docs.cloud.google.com/bigquery/docs/vector-index#use_your_own_reservation) , then this limit doesn't apply.                                                                                                                                        |

## Routines

The following quotas and limits apply to [routines](https://docs.cloud.google.com/bigquery/docs/routines) .

### User-defined functions

The following limits apply to both temporary and persistent [user-defined functions (UDFs)](https://docs.cloud.google.com/bigquery/docs/user-defined-functions) in GoogleSQL queries.

> **Note:** UDFs and the tables they reference count toward the limit on the [number of resources referenced in a query](https://docs.cloud.google.com/bigquery/quotas#tables_referenced_per_query) .

| System limit                                               | Default      | Notes                                                                                                                                                                                                                                                                       |
|------------------------------------------------------------|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum output per row                                     | 5 MB         | The maximum amount of data that your JavaScript UDF can output when processing a single row is approximately 5 MB.                                                                                                                                                          |
| Maximum concurrent legacy SQL queries with Javascript UDFs | 6 queries    | Your project can have up to six concurrent legacy SQL queries that contain UDFs in JavaScript. This limit includes both interactive and [batch](https://docs.cloud.google.com/bigquery/docs/running-queries#batch) queries. This limit does not apply to GoogleSQL queries. |
| Maximum JavaScript UDF resources per query                 | 50 resources | A query job can have up to 50 JavaScript UDF resources, such as inline code blobs or external files.                                                                                                                                                                        |
| Maximum size of inline code blob                           | 32 KB        | An inline code blob in a UDF can be up to 32 KB in size.                                                                                                                                                                                                                    |
| Maximum size of each external code resource                | 1 MB         | The maximum size of each JavaScript code resource is one MB.                                                                                                                                                                                                                |

The following limits apply to persistent UDFs:

| System limit                                                            | Default          | Notes                                                                                                                                                                                                                                                                                                                                                |
|-------------------------------------------------------------------------|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum length of a UDF name                                            | 256 characters   | A UDF name can be up to 256 characters long.                                                                                                                                                                                                                                                                                                         |
| Maximum number of arguments                                             | 256 arguments    | A UDF can have up to 256 arguments.                                                                                                                                                                                                                                                                                                                  |
| Maximum length of an argument name                                      | 128 characters   | A UDF argument name can be up to 128 characters long.                                                                                                                                                                                                                                                                                                |
| Maximum depth of a UDF reference chain                                  | 16 references    | A UDF reference chain can be up to 16 references deep.                                                                                                                                                                                                                                                                                               |
| Maximum depth of a `STRUCT` type argument or output                     | 15 levels        | A `STRUCT` type UDF argument or output can be up to 15 levels deep.                                                                                                                                                                                                                                                                                  |
| Maximum number of fields in `STRUCT` type arguments or output per UDF   | 1,024 fields     | A UDF can have up to 1024 fields in `STRUCT` type arguments and output.                                                                                                                                                                                                                                                                              |
| Maximum number of JavaScript libraries in a `CREATE FUNCTION` statement | 50 libraries     | A `CREATE FUNCTION` statement can have up to 50 JavaScript libraries.                                                                                                                                                                                                                                                                                |
| Maximum length of included JavaScript library paths                     | 5,000 characters | The path for a JavaScript library included in a UDF can be up to 5,000 characters long.                                                                                                                                                                                                                                                              |
| Maximum update rate per UDF per 10 seconds                              | 5 updates        | Your project can update a UDF up to five times every 10 seconds.                                                                                                                                                                                                                                                                                     |
| Maximum number of authorized UDFs per dataset                           |                  | See [Datasets](https://docs.cloud.google.com/bigquery/quotas#auth_views_in_dataset_acl) .                                                                                                                                                                                                                                                            |
| Python UDFs: image storage bytes per project per region                 | 10 GiB           | The total size in bytes of all container images used by Python UDFs in a specific project and region.                                                                                                                                                                                                                                                |
| Python UDFs: mutation limit                                             | 30 per minute    | You can create or update Python UDFs up to 30 times per minute per region per project. For more information, see [Maximum Python UDF mutations per minute](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-python-udf-mutation-limit) .                                                                                           |
| Python UDFs: maximum concurrent builds                                  | 50 builds        | You can have up to 50 concurrent Python UDF builds in progress per project per region. Additional builds wait and fail if they can't start within the one-hour retry window. For more information, see [Maximum concurrent Python UDF builds](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-max-concurrent-python-udf-builds) . |
| Python UDFs: maximum number of concurrent python UDFs                   | 10               | You can run up to 10 concurrent queries that reference Python UDFs per project.                                                                                                                                                                                                                                                                      |

### Remote functions

The following limits apply to [remote functions](https://docs.cloud.google.com/bigquery/docs/remote-functions) in BigQuery.

For troubleshooting information, see [Maximum number of concurrent queries that contain remote functions](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-maximum-number-of-concurrent-remote-functions) .

| System limit                                                          | Default    | Notes                                                                                                                                                                                                                                                                                                                             |
|-----------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of concurrent queries that contain remote functions    | 10 queries | You can run up to ten concurrent queries with [remote functions](https://docs.cloud.google.com/bigquery/docs/remote-functions) per project.                                                                                                                                                                                       |
| Maximum input size                                                    | 5 MB       | The maximum total size of all input arguments from a single row is 5 MB.                                                                                                                                                                                                                                                          |
| HTTP response size limit (Cloud Run functions 1st gen)                | 10 MB      | HTTP response body from your Cloud Run function 1st gen is up to 10 MB. Exceeding this value causes query failures.                                                                                                                                                                                                               |
| HTTP response size limit (Cloud Run functions 2nd gen or Cloud Run)   | 15 MB      | HTTP response body from your Cloud Run function 2nd gen or Cloud Run is up to 15 MB. Exceeding this value causes query failures.                                                                                                                                                                                                  |
| Max HTTP invocation time limit (Cloud Run functions 1st gen)          | 9 minutes  | You can set your own time limit for your Cloud Run function 1st gen for an individual HTTP invocation, but the max time limit is [9 minutes](https://docs.cloud.google.com/functions/quotas#time_limits) . Exceeding the time limit set for your Cloud Run function 1st gen can cause HTTP invocation failures and query failure. |
| HTTP invocation time limit (Cloud Run functions 2nd gen or Cloud Run) | 20 minutes | The time limit for an individual HTTP invocation to your Cloud Run function 2nd gen or Cloud Run. Exceeding this value can cause HTTP invocation failures and query failure.                                                                                                                                                      |
| Maximum number of HTTP invocation retry attempts                      | 20         | The maximum number of retry attempts for an individual HTTP invocation to your Cloud Run function 1st gen, 2nd gen, or Cloud Run. Exceeding this value can cause HTTP invocation failures and query failure.                                                                                                                      |

### Table functions

The following limits apply to BigQuery [table functions](https://docs.cloud.google.com/bigquery/docs/table-functions) :

| System limit                                                                             | Default        | Notes                                                                                                                                                        |
|------------------------------------------------------------------------------------------|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum length of a table function name                                                  | 256 characters | The name of a table function can be up to 256 characters in length.                                                                                          |
| Maximum length of an argument name                                                       | 128 characters | The name of a table function argument can be up to 128 characters in length.                                                                                 |
| Maximum number of arguments                                                              | 256 arguments  | A table function can have up to 256 arguments.                                                                                                               |
| Maximum depth of a table function reference chain                                        | 16 references  | A table function reference chain can be up to 16 references deep.                                                                                            |
| Maximum depth of argument or output of type `STRUCT`                                     | 15 levels      | A `STRUCT` argument for a table function can be up to 15 levels deep. Similarly, a `STRUCT` record in a table function's output can be up to 15 levels deep. |
| Maximum number of fields in argument or return table of type `STRUCT` per table function | 1,024 fields   | A `STRUCT` argument for a table function can have up to 1,024 fields. Similarly, a `STRUCT` record in a table function's output can have up to 1,024 fields. |
| Maximum number of columns in return table                                                | 1,024 columns  | A table returned by a table function can have up to 1,024 columns.                                                                                           |
| Maximum length of return table column names                                              | 128 characters | Column names in returned tables can be up to 128 characters long.                                                                                            |
| Maximum number of updates per table function per 10 seconds                              | 5 updates      | Your project can update a table function up to five times every 10 seconds.                                                                                  |

### Stored procedures for Apache Spark

The following limits apply for [BigQuery stored procedures for Apache Spark](https://docs.cloud.google.com/bigquery/docs/spark-procedures) :

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>System limit</strong></th>
<th><strong>Default</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Maximum number of concurrent stored procedure queries</td>
<td>50</td>
<td>You can run up to 50 concurrent stored procedure queries for each project.</td>
</tr>
<tr class="even">
<td>Maximum number of in-use CPUs</td>
<td>12,000</td>
<td>You can use up to 12,000 CPUs for each project. Queries that have already been processed don't consume this limit.
<p>You can use up to 2,400 CPUs for each location for each project, except in the following locations:</p>
<ul>
<li><code>asia-south2</code></li>
<li><code>australia-southeast2</code></li>
<li><code>europe-central2</code></li>
<li><code>europe-west8</code></li>
<li><code>northamerica-northeast2</code></li>
<li><code>southamerica-west1</code></li>
</ul>
<p>In these locations, you can use up to 500 CPUs for each location for each project.</p>
<p>If you run concurrent queries in a multi-region location and a single region location that is in the same geographic area, then your queries might consume the same concurrent CPU quota.</p></td>
</tr>
<tr class="odd">
<td>Maximum total size of in-use standard persistent disks</td>
<td>204.8 TB</td>
<td><p>You can use up to 204.8 TB standard persistent disks for each location for each project. Queries that have already been processed don't consume this limit.</p>
<p>If you run concurrent queries in a multi-region location and a single region location that is in the same geographic area, then your queries might consume the same standard persistent disk quota.</p></td>
</tr>
</tbody>
</table>

## Notebooks

All [Dataform quotas and limits](https://docs.cloud.google.com/dataform/docs/quotas) and [Colab Enterprise quotas and limits](https://docs.cloud.google.com/colab/docs/quotas) apply to [notebooks in BigQuery](https://docs.cloud.google.com/bigquery/docs/programmatic-analysis) . The following limits also apply:

| **System limit**                                  | **Default** | **Notes**                                                                                                                                                                                                                                                                                     |
|---------------------------------------------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum notebook size                             | 20 MB       | A notebook's size is the total of its content, metadata, and encoding overhead. You can view the size of notebook content by expanding the notebook header, clicking **View** , and then clicking **Notebook info** .                                                                         |
| Maximum number of requests per second to Dataform | 100         | Notebooks are created and managed through Dataform. Any action that creates or modifies a notebook counts against this quota. This quota is shared with saved queries. For example, if you make 50 changes to notebooks and 50 changes to saved queries within 1 second, you reach the quota. |

## Saved queries

All [Dataform quotas and limits](https://docs.cloud.google.com/dataform/docs/quotas) apply to [saved queries](https://docs.cloud.google.com/bigquery/docs/saved-queries-introduction) . The following limits also apply:

| **System limit**                                  | **Default** | **Notes**                                                                                                                                                                                                                                                                                        |
|---------------------------------------------------|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum saved query size                          | 10 MB       |                                                                                                                                                                                                                                                                                                  |
| Maximum number of requests per second to Dataform | 100         | Saved queries are created and managed through Dataform. Any action that creates or modifies a saved query counts against this quota. This quota is shared with notebooks. For example, if you make 50 changes to notebooks and 50 changes to saved queries within 1 second, you reach the quota. |

## Data manipulation language

The following limits apply for BigQuery [data manipulation language (DML)](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-manipulation-language) statements:

| System limit                                         | Default                        | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|------------------------------------------------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DML statements per day                               | Unlimited                      | The number of DML statements your project can run per day is unlimited. DML statements *do not* count toward the number of [table modifications per day](https://docs.cloud.google.com/bigquery/quotas#load_job_per_table.long) or the number of [partitioned table modifications per day](https://docs.cloud.google.com/bigquery/quotas#load_job_per_partitioned_table.long) for partitioned tables. DML statements have the following [limitations](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-manipulation-language#dml-limitations) to be aware of.                                                      |
| Concurrent `INSERT` DML statements per table per day | 1,500 statements               | The first 1,500 `INSERT` statements run immediately after they are submitted. After this limit is reached, the concurrency of `INSERT` statements that write to a table is limited to 10. Additional `INSERT` statements are added to a `PENDING` queue. Up to 100 `INSERT` statements can be queued against a table at any given time. When an `INSERT` statement completes, the next `INSERT` statement is removed from the queue and run. If you must run DML `INSERT` statements more frequently, consider streaming data to your table using the [Storage Write API (gRPC)](https://docs.cloud.google.com/bigquery/docs/write-api) . |
| Concurrent mutating DML statements per table         | 2 statements                   | BigQuery runs up to two concurrent mutating DML statements ( `UPDATE` , `DELETE` , and `MERGE` ) for each table. Additional mutating DML statements for a table are queued.                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Queued mutating DML statements per table             | 20 statements                  | A table can have up to 20 mutating DML statements in the queue waiting to run. If you submit additional mutating DML statements for the table, then those statements fail.                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Maximum time in queue for DML statement              | 7 hours                        | An interactive priority DML statement can wait in the queue for up to seven hours. If the statement has not run after seven hours, it fails.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Maximum rate of DML statements for each table        | 25 statements every 10 seconds | Your project can run up to 25 DML statements every 10 seconds for each table. Both `INSERT` and mutating DML statements contribute to this limit.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

For more information about mutating DML statements, see [`INSERT` DML concurrency](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-manipulation-language#insert_dml_concurrency) and [`UPDATE, DELETE, MERGE` DML concurrency](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-manipulation-language#update_delete_merge_dml_concurrency) .

## Multi-statement queries

The following limits apply to [multi-statement queries](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries) in BigQuery.

| System limit                                         | Default                       | Notes                                                                                                                                        |
|------------------------------------------------------|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of concurrent multi-statement queries | 1,000 multi-statement queries | Your project can run up to 1,000 concurrent [multi-statement queries](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries) . |
| Cumulative time limit                                | 24 hours                      | The cumulative time limit for a multi-statement query is 24 hours.                                                                           |
| Statement time limit                                 | 6 hours                       | The time limit for an individual statement within a multi-statement query is 6 hours.                                                        |

## Recursive CTEs in queries

The following limits apply to [recursive common table expressions (CTEs)](https://docs.cloud.google.com/bigquery/docs/recursive-ctes) in BigQuery.

| System limit    | Default        | Notes                                                                                                                                                                                                                                                                                  |
|-----------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Iteration limit | 500 iterations | The recursive CTE can execute this number of iterations. If this limit is exceeded, an error is produced. To work around iteration limits, see [Troubleshoot iteration limit errors](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/recursive-ctes#troubleshoot) . |

## Row-level security

The following limits apply for BigQuery [row-level access policies](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro) :

| **System limit**                                                             | **Default**   | **Notes**                                                                                                       |
|------------------------------------------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------|
| Maximum number of row-access policies per table                              | 400 policies  | A table can have up to 400 row-access policies.                                                                 |
| Maximum number of row-access policies per query                              | 6000 policies | A query can access up to a total of 6000 row-access policies.                                                   |
| Maximum number of `CREATE` / `DROP` DDL statements per policy per 10 seconds | 5 statements  | Your project can make up to five `CREATE` or `DROP` statements per row-access policy resource every 10 seconds. |
| `DROP ALL ROW ACCESS POLICIES` statements per table per 10 seconds           | 5 statements  | Your project can make up to five `DROP ALL ROW ACCESS POLICIES` statements per table every 10 seconds.          |

## Data policies

The following limits apply for [column-level access control](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro) and [column-level dynamic data masking](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro) :

| System limit                                        | Default                              | Notes                                                                                                                                                                                                                                                                   |
|-----------------------------------------------------|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of data policies per policy tag      | 8 policies per policy tag            | Up to eight data policies per policy tag. One of these policies can be used for [column-level access controls](https://docs.cloud.google.com/bigquery/docs/column-level-security#set_up_column-level_access_control) . Duplicate masking expressions are not supported. |
| Maximum number of taxonomies per project per region | 40 taxonomies per project per region | You can create up to 40 policy tag taxonomies per project in each region.                                                                                                                                                                                               |
| Maximum number of policy tags per taxonomy          | 100 policy tags per taxonomy         | A taxonomy can contain up to 100 policy tags.                                                                                                                                                                                                                           |
| Maximum depth of the policy tags tree               | 5 levels                             | A policy tag hierarchy can be up to five levels deep from the root node to the lowest-level subtag. The limit of 100 policy tags per taxonomy still applies.                                                                                                            |
| Length of a policy tag name                         | 200 bytes                            | A policy tag display name can be up to 200 bytes.                                                                                                                                                                                                                       |

## BigQuery ML

The following limits apply to BigQuery ML.

### Query jobs

All [query job quotas and limits](https://docs.cloud.google.com/bigquery/quotas#query_jobs) apply to GoogleSQL query jobs that use BigQuery ML statements and functions.

### `CREATE MODEL` statements

The following limits apply to [`CREATE MODEL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create) jobs:

| System limit                                                                                                                                                  | Default                  | Notes                                                                                                                                                                                                                                                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`CREATE MODEL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create) statement queries per 48 hours for each project | 20,000 statement queries | Some models are trained by utilizing [Vertex AI services](https://docs.cloud.google.com/vertex-ai/docs/start/introduction-unified-platform) , which have their own [resource and quota management](https://docs.cloud.google.com/vertex-ai/docs/quotas) . |
| Execution-time limit                                                                                                                                          | 24 hours or 48 hours     | [`CREATE MODEL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create) job timeout defaults to 24 hours, with the exception of time series, AutoML, and hyperparameter tuning jobs which timeout at 48 hours.      |

### Generative AI functions

The following limits apply to functions that use Agent Platform large language models (LLMs). For more information, see [Function quota definitions](https://docs.cloud.google.com/bigquery/quotas#function_quota_definitions) .

#### Requests per minute limits

The following limits apply to Agent Platform models that use a requests per minute limit.

| Function                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Model                                                                                                                                                      | Region                                                                                                                                                                  | Requests per minute                                                                                                                                                                                                                                                                                | Rows per job                                                                                                                                                |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`AI.GENERATE_TEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text) [`ML.GENERATE_TEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text) [`AI.GENERATE_TABLE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-table) [`AI.GENERATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate) [`AI.GENERATE_BOOL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-bool) [`AI.GENERATE_DOUBLE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-double) [`AI.GENERATE_INT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-int) | [Supported Gemini 3 and later models](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)                                        | `US` , `EU` , and `global` multi-regional endpoints For more information, see [Locations](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations) | No set quota. Quota determined by [dynamic shared quota (DSQ) <sup>1</sup>](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/dynamic-shared-quota) and [Provisioned Throughput <sup>2</sup>](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/provisioned-throughput/overview) | N/A for Provisioned Throughput 7,600,000 to 10,000,000 for DSQ, depending on the model, for a call with an average of 500 input tokens and 50 output tokens |
| [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if) [`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score) [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | [Supported Gemini 3 and later models](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)                                        | `US` , `EU` , and `global` multi-regional endpoints For more information, see [Locations](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations) | No set quota. Quota determined by [dynamic shared quota (DSQ) <sup>1</sup>](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/dynamic-shared-quota)                                                                                                                                       | 10,000,000 for a call with an average of 500 tokens in each input row and 50 output tokens.                                                                 |
| [`AI.AGG`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Various Gemini models                                                                                                                                      | See [Locations](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg#locations)                                                  | No set quota. Quota determined by [dynamic shared quota (DSQ) <sup>1</sup>](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/dynamic-shared-quota) .                                                                                                                                     | 20,000,000                                                                                                                                                  |
| [`AI.GENERATE_TEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text) [`ML.GENERATE_TEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Anthropic Claude                                                                                                                                           | See [Quotas by model and region](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/use-claude#quotas)                                    | See [Quotas by model and region](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/use-claude#quotas)                                                                                                                                                               | The requests per minute value \* 60 \* 6                                                                                                                    |
| Llama                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | See [Llama model region availability and quotas](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/llama/use-llama#regions-quotas) | See [Llama model region availability and quotas](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/llama/use-llama#regions-quotas)              |                                                                                                                                                                                                                                                                                                    |                                                                                                                                                             |
| Mistral AI                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | See [Mistral AI model region availability and quotas](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/mistral#regions-quotas)    | See [Mistral AI model region availability and quotas](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/mistral#regions-quotas)                 |                                                                                                                                                                                                                                                                                                    |                                                                                                                                                             |
| [`AI.GENERATE_EMBEDDING `<sup>`5`</sup>](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) [`AI.EMBED`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed) [`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity) [`AI.SEARCH`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search) [`VECTOR_SEARCH`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/search_functions#vector_search) [`ML.GENERATE_EMBEDDING `<sup>`5`</sup>](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-embedding)                                                                                                             | `text-embedding` `text-multilingual-embedding`                                                                                                             | [All regions that support remote models](https://docs.cloud.google.com/bigquery/docs/locations#locations-for-remote-models)                                             | 1,500 <sup>3,4</sup>                                                                                                                                                                                                                                                                               | 80,000,000 for a call with an average of 50 tokens in each input row 14,000,000 for a call with an average of 600 tokens in each input row                  |
| `multimodalembedding`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | [Supported European single regions](https://docs.cloud.google.com/bigquery/docs/locations#regions)                                                         | 120 <sup>3</sup>                                                                                                                                                        | 43,200                                                                                                                                                                                                                                                                                             |                                                                                                                                                             |
| Regions other than [supported European single regions](https://docs.cloud.google.com/bigquery/docs/locations#regions)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | 600 <sup>3</sup>                                                                                                                                           | 216,000                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                    |                                                                                                                                                             |
| `gemini-embedding-001`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | [All regions that support remote models](https://docs.cloud.google.com/bigquery/docs/locations#locations-for-remote-models)                                | No set quota. Quota determined by [dynamic shared quota (DSQ) <sup>1</sup>](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/dynamic-shared-quota) .          | 40,000,000 for DSQ, for a call with an average of 300 tokens in each input row                                                                                                                                                                                                                     |                                                                                                                                                             |
| `gemini-embedding-2`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | `US` , `EU` , and `global`                                                                                                                                 | No set quota. Quota determined by [dynamic shared quota (DSQ) <sup>1</sup>](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/dynamic-shared-quota) .          | N/A                                                                                                                                                                                                                                                                                                |                                                                                                                                                             |

<sup>1</sup> When you use DSQ, there are no predefined quota limits on your usage. Instead, DSQ provides access to a large shared pool of resources, which are dynamically allocated based on real-time availability of resources and the customer demand for the given model. When more customers are active, each customer gets less throughput. Similarly, when fewer customers are active, each customer might get higher throughput.

<sup>2</sup> Provisioned Throughput is a fixed-cost, fixed-term subscription available in several term-lengths. Provisioned Throughput lets you reserve throughput for supported generative AI models on Agent Platform.

<sup>3</sup> To increase the quota, request a [QPM quota adjustment](https://docs.cloud.google.com/docs/quotas/view-manage#requesting_higher_quota) in Agent Platform. Allow 30 minutes for the increased quota value to propagate.

<sup>4</sup> You can increase the quota for Agent Platform `text-embedding` and `text-multilingual-embedding` models to 10,000 RPM without manual approval. This results in increased throughput of 500,000,000 rows per job or more, based on a call with an average of 50 tokens in each input row.

<sup>5</sup> This function is limited to a maximum of 5 concurrently running jobs per project.

For more information about quota for Agent Platform LLMs, see [Generative AI on Agent Platform quota limits](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/quotas) .

#### Tokens per day limits

The following daily limits apply to token usage for large language models accessed through BigQuery generative AI functions. These limits apply globally across all regions, and you can [request an adjustment](https://docs.cloud.google.com/docs/quotas/view-manage#requesting_higher_quota) to them. For more information, see [Control costs with token quotas](https://docs.cloud.google.com/bigquery/docs/control-genai-costs) .

| Quota                                                                                                                                                                              | Metric and quota ID                                                                                               | Default         | Notes                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-----------------|-------------------------------------------------------------------------------------------------|
| [AI input tokens per day](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/ai_input_tokens)            | **Metric:** `bigquery.googleapis.com/quota/query/ai_input_tokens` **Quota ID:** `GenAiInputTokensPerDay`          | 200,000,000,000 | Input tokens (including cached tokens) used by the LLM. Applies per day, per project.           |
| [AI input tokens per day per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/ai_input_tokens)   | **Metric:** `bigquery.googleapis.com/quota/query/ai_input_tokens` **Quota ID:** `GenAiInputTokensPerUserPerDay`   | 150,000,000,000 | Input tokens (including cached tokens) used by the LLM. Applies per day, per project, per user. |
| [AI output tokens per day](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/ai_output_tokens)          | **Metric:** `bigquery.googleapis.com/quota/query/ai_output_tokens` **Quota ID:** `GenAiOutputTokensPerDay`        | 20,000,000,000  | Output and thought tokens used by the LLM. Applies per day, per project.                        |
| [AI output tokens per day per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/query/ai_output_tokens) | **Metric:** `bigquery.googleapis.com/quota/query/ai_output_tokens` **Quota ID:** `GenAiOutputTokensPerUserPerDay` | 15,000,000,000  | Output and thought tokens used by the LLM. Applies per day, per project, per user.              |

### Cloud AI service functions

The following limits apply to functions that use Cloud AI services:

| **Function**                                                                                                                                                        | **Requests per minute** | **Rows per job**                                                          | **Number of concurrently running jobs** |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|---------------------------------------------------------------------------|-----------------------------------------|
| [`ML.PROCESS_DOCUMENT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-process-document) with documents averaging fifty pages | 600                     | 100,000 (based on an average of 50 pages in each input document)          | 5                                       |
| [`ML.TRANSCRIBE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-transcribe)                                                  | 200                     | 10,000 (based on an average length of 1 minute for each input audio file) | 5                                       |
| [`ML.ANNOTATE_IMAGE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-annotate-image)                                          | 1,800                   | 648,000                                                                   | 5                                       |
| [`ML.TRANSLATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-translate)                                                    | 6,000                   | 2,160,000                                                                 | 5                                       |
| [`ML.UNDERSTAND_TEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-understand-text)                                        | 600                     | 21,600                                                                    | 5                                       |

For more information about quota for Cloud AI service APIs, see the following documents:

- [Cloud Translation API quota and limits](https://docs.cloud.google.com/translate/quotas)
- [Vision API quota and limits](https://docs.cloud.google.com/vision/quotas)
- [Natural Language API quota and limits](https://docs.cloud.google.com/natural-language/quotas)
- [Document AI quota and limits](https://docs.cloud.google.com/document-ai/quotas)
- [Speech-to-Text quota and limits](https://docs.cloud.google.com/speech-to-text/quotas)

### Function quota definitions

The following list describes the quotas that apply to generative AI and Cloud AI service functions:

- Functions that call an Agent Platform model use one Agent Platform quota, which is queries per minute (QPM). In this context, the queries are request calls from the function to the Agent Platform model's API. The QPM quota applies to a base model and all versions, identifiers, and tuned versions of that model. For more information on the Agent Platform model quotas, see [Generative AI on Agent Platform quota limits](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/quotas) .

- Functions that call a Cloud AI service use the target service's request quotas. Check the given Cloud AI service's quota reference for details.

- BigQuery ML uses the following quotas:

  - **Requests per minute** . This quota is the limit on the number of request calls per minute that functions can make to the Agent Platform model's or Cloud AI service's API. This limit applies to each project and is shared among all jobs using the same model endpoint.

    Calls to Agent Platform Gemini models have no predefined quota limits on your usage, because Gemini models use [dynamic shared quota (DSQ)](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/dynamic-shared-quota) . DSQ provides access to a large shared pool of resources, which are dynamically allocated based on real-time availability of resources and the customer demand for the given model.

  - **Tokens per minute** . This quota is the limit on the number of tokens per minute that functions can send to the Agent Platform model's API. This limit applies to each project.

    For functions that call an Agent Platform foundation model, the number of tokens per minute varies depending on the Agent Platform model endpoint, version, and region, as well as criteria such as resource availability, user profile, and service usage history. This quota is conceptually the same as the QPM quota used by Agent Platform.

  - **Rows per job** . The `Rows per job` value serves as a performance benchmark, approximating the processing capacity when a single job has exclusive use of the project's model endpoint resources. The actual number of processed rows depends on many factors, including the size of the input request to the model, the size of output responses from the model, and availability of dynamic shared quota. The following examples show some common scenarios:

    - For Gemini endpoints, the number of rows processable by the `AI.GENERATE_TEXT` or `ML.GENERATE_TEXT` function depends on input and output token counts. For example, the `gemini-3.5-flash` endpoint can process several million rows per job when calls average 2,000 input tokens and a maximum of 50 output tokens, decreasing to roughly 1 million rows when calls average 10,000 input tokens and a maximum of 3,000 output tokens.

    - The `ML.PROCESS_DOCUMENT` function can process more rows per job for short documents as opposed to long documents.

    - The `ML.TRANSCRIBE` function can process more rows per job for short audio clips as opposed to long audio clips.

  - **Number of concurrently running jobs** . This quota is the limit per project on the number of SQL queries that can run at the same time for the given function.

The following examples show how to interpret quota limitations in typical situations:

- I have a quota of 1,000 QPM in Agent Platform, so a query with 100,000 rows should take around 100 minutes. Why is the job running longer?

  Job runtimes can vary even for the same input data. In Agent Platform, remote procedure calls (RPCs) have different priorities in order to avoid quota drainage. When there isn't enough quota, RPCs with lower priorities wait and possibly fail if it takes too long to process them.

- How should I interpret the rows per job quota?

  In BigQuery, a query can execute for up to six hours. The maximum supported rows is a function of this timeline and your Agent Platform QPM quota, in order to make sure that BigQuery can complete query processing in six hours. Since typically a query can't use the whole quota, this is a lower number than your QPM quota multiplied by 360.

- What happens if I run a batch inference job on a table with more rows than the rows per job quota, for example 10,000,000 rows?

  BigQuery only processes the number of rows specified by the rows per job quota. You are only charged for the successful API calls for that number of rows, instead of the full 10,000,000 rows in your table. For the rest of the rows, BigQuery responds to the request with a `A retryable error occurred: the maximum size quota per query has reached` error, which is returned in the `status` column of the result. You can use this set of [SQL scripts](https://github.com/GoogleCloudPlatform/bigquery-ml-utils/tree/master/sql_scripts/remote_inference) or this [Dataform package](https://github.com/dataform-co/dataform-bqml) to iterate through inference calls until all rows are successfully processed.

- I have many more rows to process than the rows per job quota. Will splitting my rows across multiple queries and running them simultaneously help?

  No, because these queries are consuming the same BigQuery ML requests per minute quota and Agent Platform QPM quota. If there are multiple queries that all stay within the rows per job quota and number of concurrently running jobs quota, the cumulative processing exhausts the requests per minute quota.

## BigQuery Graph

The following limits apply to [BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) :

| System limit                                         | Default          | Notes                                                                                          |
|------------------------------------------------------|------------------|------------------------------------------------------------------------------------------------|
| Maximum number of tables referenced by a graph       | 1,000 tables     | A graph can reference up to 1,000 total node and edge tables in its node and edge definitions. |
| Maximum number of key columns per node or edge table | 16 columns       | You can define a key that uses up to 16 columns on a node or edge table of a graph.            |
| Maximum number of columns per node reference         | 16 columns       | A source key or destination key can reference up to 16 columns from a node table in a graph.   |
| Maximum number of columns per edge reference         | 16 columns       | An edge's source key or destination key can reference up to 16 columns from the edge table.    |
| Maximum number of labels on a graph                  | 1,000 labels     | You can define up to 1,000 total node and edge labels on a graph.                              |
| Maximum number of labels defined per node or edge    | 20 labels        | You can define up to 20 labels on a node or edge in a graph.                                   |
| Maximum number of properties defined on a graph      | 5,000 properties | You can define up to 5,000 properties on a graph.                                              |
| Maximum number of properties defined per label       | 1,000 properties | You can define up to 1,000 properties per label on a graph.                                    |

## BI Engine

The following limits apply to [BigQuery BI Engine](https://docs.cloud.google.com/bigquery/docs/bi-engine-intro) .

| System limit                                                                                                                            | Default   | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum reservation size per project per location ( [BigQuery BI Engine](https://docs.cloud.google.com/bigquery/docs/bi-engine-intro) ) | 250 GiB   | 250 Gib is the default maximum reservation size per project per location. You can [request an increase](https://docs.google.com/forms/d/1KX2E2ggOy1eUNB0Hjf9l9l0Sm0TbmPuS0XvyZtdnRes/viewform) of the maximum reservation capacity for your projects. Reservation increases are available in most regions, and might take 3 or more business days depending on the size of the increase requested. Please contact your Google Cloud representative or Cloud Customer Care for urgent requests. |
| Maximum number of rows per query                                                                                                        | 7 billion | Maximum number of rows per query.                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

## BigQuery sharing (formerly Analytics Hub)

The following limits apply to [BigQuery sharing (formerly Analytics Hub)](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction) :

| System limit                                         | Default               | Notes                                                                                                       |
|------------------------------------------------------|-----------------------|-------------------------------------------------------------------------------------------------------------|
| Maximum number of data exchanges per project         | 500 exchanges         | You can create up to 500 data exchanges in a project.                                                       |
| Maximum number of listings per data exchange         | 1,000 listings        | You can create up to 1,000 listings in a data exchange.                                                     |
| Maximum number of linked datasets per shared dataset | 1,000 linked datasets | All BigQuery sharing subscribers, combined, can have a maximum of 1,000 linked datasets per shared dataset. |

## Knowledge Catalog automatic discovery

The following limits apply to [Knowledge Catalog automatic discovery](https://docs.cloud.google.com/knowledge-catalog/docs/cloud-storage-discovery) :

| System limit                                                                                          | Default                         | Notes                                                                |
|-------------------------------------------------------------------------------------------------------|---------------------------------|----------------------------------------------------------------------|
| Maximum BigQuery, BigLake, or external tables per Cloud Storage bucket that a discovery scan supports | 1000 BigQuery tables per bucket | You can create up to 1,000 BigQuery tables per Cloud Storage bucket. |

## API quotas and limits

These quotas and limits apply to [BigQuery API](https://docs.cloud.google.com/bigquery/docs/reference/libraries-overview) requests.

### BigQuery API

The following quotas apply to [BigQuery API](https://docs.cloud.google.com/bigquery/docs/reference/rest) (core) requests:

| Quota                                                                                                                                                                                       | Metric and quota ID                                                                                                                                                                                                                                                                          | Default                                              | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Requests per day](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/unlimited_requests)                                     | **Metric:** `bigquery.googleapis.com/unlimited_requests` **Quota ID:** `UnlimitedRequestsPerDayPerProject`                                                                                                                                                                                   | Unlimited                                            | Your project can make an unlimited number of BigQuery API requests per day.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| [Maximum `tabledata.list` bytes per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/tabledata/list_bytes_us) | **Metrics:** `bigquery.googleapis.com/quota/tabledata/list_bytes_us` , `bigquery.googleapis.com/quota/tabledata/list_bytes_eu` , `bigquery.googleapis.com/quota/tabledata/list_bytes_regional` **Quota IDs:** `ListBytesPerSecondUs` , `ListBytesPerSecondEu` , `ListBytesPerSecondRegional` | 7.5 GB in multi-regions; 3.7 GB in all other regions | Your project can return a maximum of 7.5 GB of table row data per minute using [`tabledata.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tabledata/list) in the `us` and `eu` multi-regions, and 3.7 GB of table row data per minute in all other regions. This quota applies to the project that contains the table being read. Other APIs including [`jobs.getQueryResults`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/getQueryResults) and fetching results from [`jobs.query`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query) and [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) can also consume this quota. For troubleshooting information, see the [Troubleshooting page](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-maximum-tabledata-list-bytes-per-second-per-project-quota) . The [BigQuery Storage Read API](https://docs.cloud.google.com/bigquery/docs/reference/storage) can sustain significantly higher throughput than `tabledata.list` . If you need more throughput than allowed under this quota, consider using the BigQuery Storage Read API. |

The following system limits apply to [BigQuery API](https://docs.cloud.google.com/bigquery/docs/reference/rest) (core) requests:

> **Note:** While most BigQuery API core methods have a maximum of 100 API requests per user per method, some core methods can have different rate limits.

| System limit                                                                                                                           | Value          | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|----------------------------------------------------------------------------------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of API requests per second per user per method                                                                          | 100 requests   | A user can make up to 100 API requests per second to an API method. If a user makes more than 100 requests per second to a method, then throttling can occur. This limit does not apply to [streaming inserts](https://docs.cloud.google.com/bigquery/streaming-data-into-bigquery) . For troubleshooting information, see the [Troubleshooting page](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-maximum-api-request-limit) . |
| Maximum number of concurrent API requests per user                                                                                     | 300 requests   | If a user makes more than 300 concurrent requests, throttling can occur. This limit does not apply to streaming inserts.                                                                                                                                                                                                                                                                                                                              |
| Maximum request header size                                                                                                            | 16 KiB         | Your BigQuery API request can be up to 16 KiB, including the request URL and all headers. This limit does not apply to the request body, such as in a `POST` request.                                                                                                                                                                                                                                                                                 |
| Maximum [`jobs.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/get) requests per second                       | 1,000 requests | Your project can make up to 1,000 `jobs.get` requests per second.                                                                                                                                                                                                                                                                                                                                                                                     |
| Maximum [`jobs.query`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query) response size                         | 20 MB          | By default, there is no maximum row count for the number of rows of data returned by `jobs.query` per page of results. However, you are limited to the 20-MB maximum response size. You can alter the number of rows to return by using the `maxResults` parameter.                                                                                                                                                                                   |
| Maximum [`jobs.getQueryResults`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/getQueryResults) row size          | 20 MB          | The maximum row size is approximate because the limit is based on the internal representation of row data. The limit is enforced during transcoding.                                                                                                                                                                                                                                                                                                  |
| Maximum [`projects.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/projects/list) requests per second             | 10 requests    | A user can make up to 10 `projects.list` requests per second.                                                                                                                                                                                                                                                                                                                                                                                         |
| Maximum number of [`tabledata.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tabledata/list) requests per second | 1,000 requests | Your project can make up to 1,000 `tabledata.list` requests per second.                                                                                                                                                                                                                                                                                                                                                                               |
| Maximum rows per [`tabledata.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tabledata/list) response             | 100,000 rows   | A `tabledata.list` call can return up to 100,000 table rows. For more information, see [Reference: API limits and criteria](https://docs.cloud.google.com/bigquery/docs/paging-results#api-limits) .                                                                                                                                                                                                                                                  |
| Maximum [`tabledata.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tabledata/list) row size                      | 100 MB         | The maximum row size is approximate because the limit is based on the internal representation of row data. The limit is enforced during transcoding.                                                                                                                                                                                                                                                                                                  |
| Maximum [`tables.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/insert) requests per second             | 10 requests    | A user can make up to 10 `tables.insert` requests per second. The `tables.insert` method creates a new, empty table in a dataset.                                                                                                                                                                                                                                                                                                                     |

### BigQuery Connection API

The following quotas apply to [BigQuery Connection API](https://docs.cloud.google.com/bigquery/docs/working-with-connections) requests:

| Quota                                                                                                                                                                                                             | Metric and quota ID                                                                                                            | Default                           | Notes                                                                                                                                                                                  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Read requests per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryconnection.googleapis.com&metric=bigqueryconnection.googleapis.com/read_requests)                                    | **Metric:** `bigqueryconnection.googleapis.com/read_requests` **Quota ID:** `ReadRequestsPerMinutePerProject`                  | 1,000 requests per minute         | Your project can make up to 1,000 requests per minute to BigQuery Connection API methods that read connection data.                                                                    |
| [Write requests per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryconnection.googleapis.com&metric=bigqueryconnection.googleapis.com/write_requests)                                  | **Metric:** `bigqueryconnection.googleapis.com/write_requests` **Quota ID:** `WriteRequestsPerMinutePerProject`                | 100 requests per minute           | Your project can make up to 100 requests per minute to BigQuery Connection API methods that create or update connections.                                                              |
| [BigQuery Omni connections created per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryconnection.googleapis.com&metric=bigqueryconnection.googleapis.com/bq_omni_connection_creations) | **Metric:** `bigqueryconnection.googleapis.com/bq_omni_connection_creations` **Quota ID:** `BQOmniConnectionsCreatedPerMinute` | 10 connections created per minute | Your project can create up to 10 BigQuery Omni connections total across both AWS and Azure per minute.                                                                                 |
| [BigQuery Omni connection uses](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryconnection.googleapis.com&metric=bigqueryconnection.googleapis.com/bq_omni_connection_uses)                     | **Metric:** `bigqueryconnection.googleapis.com/bq_omni_connection_uses` **Quota ID:** `BQOmniConnectionUsesPerMinute`          | 500 connection uses per minute    | Your project can use a BigQuery Omni connection up to 500 times per minute. This applies to operations which use your connection to access your AWS account, such as querying a table. |

### BigQuery Migration API

The following quotas apply to the [BigQuery Migration API](https://docs.cloud.google.com/bigquery/docs/reference/migration/rpc) . The following default values apply in most cases. The defaults for your project might be different:

| Quota                                                                                                                                                                                                                             | Metric and quota ID                                                                                                                             | Default         | Notes                                                                        |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|------------------------------------------------------------------------------|
| [EDWMigration Service List Requests per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/edwmigration_service_list_requests)            | **Metric:** `bigquerymigration.googleapis.com/edwmigration_service_list_requests` **Quota ID:** `ListRequestsPerMinutePerProject`               | 12,000 requests | Your project can make up to 12,000 Migration API List requests per minute.   |
| [EDWMigration Service List Requests per minute per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/edwmigration_service_list_requests)   | **Metric:** `bigquerymigration.googleapis.com/edwmigration_service_list_requests` **Quota ID:** `ListRequestsPerMinutePerProjectPerUser`        | 2,500 requests  | Each user can make up to 2,500 Migration API List requests per minute.       |
| [EDWMigration Service Get Requests per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/edwmigration_service_get_requests)              | **Metric:** `bigquerymigration.googleapis.com/edwmigration_service_get_requests` **Quota ID:** `GetRequestsPerMinutePerProject`                 | 25,000 requests | Your project can make up to 25,000 Migration API Get requests per minute.    |
| [EDWMigration Service Get Requests per minute per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/edwmigration_service_get_requests)     | **Metric:** `bigquerymigration.googleapis.com/edwmigration_service_get_requests` **Quota ID:** `GetRequestsPerMinutePerProjectPerUser`          | 2,500 requests  | Each user can make up to 2,500 Migration API Get requests per minute.        |
| [EDWMigration Service Other Requests per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/edwmigration_service_other_requests)          | **Metric:** `bigquerymigration.googleapis.com/edwmigration_service_other_requests` **Quota ID:** `OtherRequestsPerMinutePerProject`             | 25 requests     | Your project can make up to 25 other Migration API requests per minute.      |
| [EDWMigration Service Other Requests per minute per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/edwmigration_service_other_requests) | **Metric:** `bigquerymigration.googleapis.com/edwmigration_service_other_requests` **Quota ID:** `OtherRequestsPerMinutePerProjectPerUser`      | 5 requests      | Each user can make up to 5 other Migration API requests per minute.          |
| [Interactive SQL translation requests per minute](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/sql_translation_translate_requests)          | **Metric:** `bigquerymigration.googleapis.com/sql_translation_translate_requests` **Quota ID:** `TranslationRequestsPerMinutePerProject`        | 200 requests    | Your project can make up to 200 SQL translation service requests per minute. |
| [Interactive SQL translation requests per minute per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquerymigration.googleapis.com&metric=bigquerymigration.googleapis.com/sql_translation_translate_requests) | **Metric:** `bigquerymigration.googleapis.com/sql_translation_translate_requests` **Quota ID:** `TranslationRequestsPerMinutePerProjectPerUser` | 50 requests     | Each user can make up to 50 SQL translation service requests per minute.     |

The following system limits apply to the [BigQuery Migration API](https://docs.cloud.google.com/bigquery/docs/reference/migration/rpc) :

| System limit                                                    | Value                                           | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|-----------------------------------------------------------------|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Individual file size for batch SQL translation                  | 10 MB                                           | Each individual source and metadata file can be up to 10 MB. This limit does not apply to the metadata zip file produced by the BigQuery migration extractor tool.                                                                                                                                                                                                                                                                                                           |
| Total size of source files for batch SQL translation            | 1 GB                                            | The total size of all input files uploaded to Cloud Storage can be up to 1 GB. This includes all source files, and all metadata files if you choose to include them.                                                                                                                                                                                                                                                                                                         |
| Input string size for interactive SQL translation               | 1 MB                                            | The string that you enter for interactive SQL translation must not exceed 1 MB. When running interactive translations using the Translation API, this limit applies to the total size of all string inputs.                                                                                                                                                                                                                                                                  |
| Maximum configuration file size for interactive SQL translation | 50 MB                                           | Individual metadata files (compressed) and YAML config files in Cloud Storage must not exceed 50 MB. If the file size exceeds 50 MB, the interactive translator skips that configuration file during translation and produces an error message. One method to reduce the metadata file size is to use the `—database` or `–schema` flags to filter on databases when you [generate the metadata](https://docs.cloud.google.com/bigquery/docs/generate-metadata#run-dumper) . |
| Maximum number of Gemini suggestions per hour                   | 1,000 (can accumulate up to 10,000 if not used) | If necessary, you can request a quota increase by contacting [Cloud Customer Care](https://cloud.google.com/support-hub) .                                                                                                                                                                                                                                                                                                                                                   |

### BigQuery Reservation API

The following quotas apply to [BigQuery Reservation API](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc) requests:

| Quota                                                                                                                                                                                                                                        | Metric and quota ID                                                                                                                                              | Default      | Notes                                                                                                                                                                                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Requests per minute per region](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/requests)                                                            | **Metric:** `bigqueryreservation.googleapis.com/requests` **Quota ID:** `RequestsPerMinutePerProjectPerRegion`                                                   | 100 requests | Your project can make a total of up to 100 calls to BigQuery Reservation API methods per minute per region.                                                                                                             |
| [Number of `SearchAllAssignments` calls per minute per region](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/search_all_assignments_requests)       | **Metric:** `bigqueryreservation.googleapis.com/search_all_assignments_requests` **Quota ID:** `SearchAllAssignmentsRequestsPerMinutePerProjectPerRegion`        | 100 requests | Your project can make up to 100 calls to the [`SearchAllAssignments`](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rest/v1/projects.locations/searchAllAssignments) method per minute per region. |
| [Requests for `SearchAllAssignments` per minute per region per user](https://console.cloud.google.com/iam-admin/quotas?service=bigqueryreservation.googleapis.com&metric=bigqueryreservation.googleapis.com/search_all_assignments_requests) | **Metric:** `bigqueryreservation.googleapis.com/search_all_assignments_requests` **Quota ID:** `SearchAllAssignmentsRequestsPerMinutePerProjectPerUserPerRegion` | 10 requests  | Each user can make up to 10 calls to the [`SearchAllAssignments`](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rest/v1/projects.locations/searchAllAssignments) method per minute per region.     |

### BigQuery Data Policy API

The following limits apply for the [Data Policy API](https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest) ( [preview](https://cloud.google.com/products/#product-launch-stages) ):

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>System limit</th>
<th>Default</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Maximum number of <a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/list"><code>dataPolicies.list</code></a> calls.</td>
<td>400 requests per minute per project<br />
<br />
600 requests per minute per organization</td>
<td></td>
</tr>
<tr class="even">
<td>Maximum number of <a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/testIamPermissions"><code>dataPolicies.testIamPermissions</code></a> calls.</td>
<td>400 requests per minute per project<br />
<br />
600 requests per minute per organization</td>
<td></td>
</tr>
<tr class="odd">
<td>Maximum number of read requests.</td>
<td>1200 requests per minute per project<br />
<br />
1800 requests per minute per organization</td>
<td>This includes calls to <a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/get"><code>dataPolicies.get</code></a> and <a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/getIamPolicy"><code>dataPolicies.getIamPolicy</code></a> .</td>
</tr>
<tr class="even">
<td>Maximum number of write requests.</td>
<td>600 requests per minute per project<br />
<br />
900 requests per minute per organization</td>
<td><p>This includes calls to:</p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/create"><code>dataPolicies.create</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/delete"><code>dataPolicies.delete</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/setIamPolicy"><code>dataPolicies.setIamPolicy</code></a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v1beta1/projects.locations.dataPolicies/patch"><code>dataPolicies.patch</code></a></li>
</ul></td>
</tr>
</tbody>
</table>

### IAM API

The following quotas apply when you use [Identity and Access Management](https://docs.cloud.google.com/iam/docs) features in BigQuery to retrieve and set IAM policies, and to test IAM permissions. [Data control language (DCL) statements](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-control-language) count towards `SetIAMPolicy` quota.

> **Note:** If you are encountering IAM request constraints, we recommend that you evaluate whether your project can use [IAM permission inheritance](https://docs.cloud.google.com/iam/docs/resource-hierarchy-access-control) to alleviate the constraint.

| Quota                                                                                                                                                                                                                | Metric and quota ID                                                                                                                                                                                                                                                                                      | Default                               | Notes                                                                                                                                      |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| [`IamPolicy` requests per minute per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/iam_policy_requests)                                     | **Metric:** `bigquery.googleapis.com/iam_policy_requests` **Quota ID:** `IamPolicyRequestsPerMinutePerUser`                                                                                                                                                                                              | 1,500 requests per minute per user    | Each user can make up to 1,500 requests per minute per project.                                                                            |
| [`IamPolicy` requests per minute per project](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/iam_policy_requests)                                  | **Metric:** `bigquery.googleapis.com/iam_policy_requests` **Quota ID:** `IamPolicyRequestsPerMinutePerProject`                                                                                                                                                                                           | 3,000 requests per minute per project | Your project can make up to 3,000 requests per minute.                                                                                     |
| [Single-region `SetIAMPolicy` requests per minute per project](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/set_iam_policy_requests)             | **Metric:** `bigquery.googleapis.com/set_iam_policy_requests` **Quota ID:** `SetIamPolicyRequestsPerMinutePerProject`                                                                                                                                                                                    | 1,000 requests per minute per project | Your [single-region](https://docs.cloud.google.com/bigquery/docs/locations#regions) project can make up to 1,000 requests per minute.      |
| [Multi-region `SetIAMPolicy` requests per minute per project](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/set_iam_policy_requests_global)       | **Metric:** `bigquery.googleapis.com/set_iam_policy_requests_global` **Quota ID:** `SetIamPolicyRequestsPerMinutePerProjectGlobal`                                                                                                                                                                       | 2,000 requests per minute per project | Your [multi-region](https://docs.cloud.google.com/bigquery/docs/locations#multi-regions) project can make up to 2,000 requests per minute. |
| [Omni-region `SetIAMPolicy` requests per minute per project](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/set_iam_policy_requests_aws-us-east-1) | **Metric:** `bigquery.googleapis.com/set_iam_policy_requests_ `` OMNI_REGION` (for example, `bigquery.googleapis.com/set_iam_policy_requests_aws-us-east-1` ) **Quota ID:** `SetIamPolicyRequestsPerMinutePerProject `` OMNI_REGION` (for example, `SetIamPolicyRequestsPerMinutePerProjectAwsUsEast1` ) | 200 requests per minute per project   | Your [Omni-region](https://docs.cloud.google.com/bigquery/docs/locations#omni-loc) project can make up to 200 requests per minute.         |

### Storage Read API

The following quotas apply to [BigQuery Storage Read API](https://docs.cloud.google.com/bigquery/docs/reference/storage) requests:

| Quota                                                                                                                                                                                                    | Metric and quota ID                                                                                                                                                                                                                                                                                                                                                                      | Default                                | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Read data plane requests per minute per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquerystorage.googleapis.com&metric=bigquerystorage.googleapis.com/data_plane_requests)       | **Metric:** `bigquerystorage.googleapis.com/data_plane_requests` **Quota ID:** `DataPlaneRequestsPerMinutePerProjectPerUser`                                                                                                                                                                                                                                                             | 25,000 requests                        | Each user can make up to 25,000 `ReadRows` calls per minute per project.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| [Maximum concurrent read connections](https://console.cloud.google.com/iam-admin/quotas?service=bigquerystorage.googleapis.com&metric=bigquerystorage.googleapis.com/read/max_concurrent_connections_us) | **Metrics:** `bigquerystorage.googleapis.com/read/max_concurrent_connections_us` , `bigquerystorage.googleapis.com/read/max_concurrent_connections_eu` , `bigquerystorage.googleapis.com/read/max_concurrent_connections_region` **Quota IDs:** `MaxConcurrentReadConnectionsPerProjectUS` , `MaxConcurrentReadConnectionsPerProjectEU` , `MaxConcurrentReadConnectionsPerProjectRegion` | 2,000 in multi-regions; 400 in regions | Maximum number of concurrent `ReadRows` connections per project. The default is 2,000 connections in the `us` and `eu` multi-regions, and 400 connections in other regions. Actual connection availability can fluctuate based on overall region-wide service load and demand. This dynamic adjustment ensures fair resource distribution and maintains service stability for all users. When a stream is closed for fairness or when you reach the connection limit, you receive a `RESOURCE_EXHAUSTED` error (HTTP 429). Quota increase requests (QIRs) are reviewed based on the project's past usage patterns and the general availability of resources within the region. |
| [Read control plane requests per minute per user](https://console.cloud.google.com/iam-admin/quotas?service=bigquerystorage.googleapis.com&metric=bigquerystorage.googleapis.com/control_plane_requests) | **Metric:** `bigquerystorage.googleapis.com/control_plane_requests` **Quota ID:** `ControlPlaneRequestsPerMinutePerProjectPerUser`                                                                                                                                                                                                                                                       | 5,000 requests                         | Each user can make up to 5,000 Storage Read API metadata operation calls per minute per project. The metadata calls include the `CreateReadSession` and `SplitReadStream` methods.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

The following system limits apply to [BigQuery Storage Read API](https://docs.cloud.google.com/bigquery/docs/reference/storage) requests:

| System limit                    | Value  | Notes                                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum row/filter length       | 1 MB   | When you use the Storage Read API `CreateReadSession` call, you are limited to a maximum length of 1 MB for each row or filter.                                                                                                                                                                                                                             |
| Maximum serialized data size    | 128 MB | When you use the Storage Read API `ReadRows` call, the serialized representation of the data in an individual `ReadRowsResponse` message cannot be larger than 128 MB.                                                                                                                                                                                      |
| Maximum per-stream memory usage | 1.5 GB | The maximum per-stream memory is approximate because the limit is based on the internal representation of the row data. Streams utilizing more than 1.5 GB memory for a single row might fail. For more information, see [Troubleshoot resources exceeded issues](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-resources-exceeded) . |

### Storage Write API (gRPC)

The following quotas apply to [Storage Write API (gRPC)](https://docs.cloud.google.com/bigquery/docs/write-api) requests. The following quotas can be applied at the folder level. These quotas are then aggregated and shared across all child projects. To enable this configuration, contact [Cloud Customer Care](https://console.cloud.google.com/support/) .

> **Note:** Projects that have opted in folder level quota enforcement can only check folder level quota usage and limit in the folder's Google Cloud console quotas page. Project level quota usage and limit won't be displayed. In this case, the project level [monitoring metrics](https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b#gcp-bigquerystorage) is still a good source for the project level usage.

> **Note:** Due to performance optimization, BigQuery might report greater concurrent connections quota usage than the actual quota usage. The deviation can be up to 1% of the total quota or 100 connections, whichever is smaller, multiplied by a factor of 1-4. That means the reported usage can deviate by at most 400 connections in multi-regions with a 10,000 default quota, and 40 connections in small regions with a 1,000 default quota. The quota enforcement is always based on the actual usage, not the reported value.

If you plan to [request a quota adjustment](https://docs.cloud.google.com/docs/quotas/help/request_increase) , include the quota error message in your request to expedite processing. BigQuery might reduce your provisioned quota if your quota is significantly under-utilized for more than one year.

| Quota                                                                                                                                                                                       | Metric and quota ID                                                                                                                                                                                                                                                                                                                                                                          | Default                                                                   | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Concurrent write connections](https://console.cloud.google.com/iam-admin/quotas?service=bigquerystorage.googleapis.com&metric=bigquerystorage.googleapis.com/write/max_active_streams)     | **Metrics:** `bigquerystorage.googleapis.com/write/max_active_streams` , `bigquerystorage.googleapis.com/write/max_active_streams_eu` , `bigquerystorage.googleapis.com/write/max_active_streams_region` **Quota IDs:** `ConcurrentWriteConnectionsPerProject` , `ConcurrentWriteConnectionsPerProjectEU` , `ConcurrentWriteConnectionsPerProjectRegion`                                     | 5,000 in a region; 20,000 in a multi-region                               | The concurrent connections quota is based on the client project that initiates the Storage Write API (gRPC) request, not the project containing the BigQuery dataset resource. The initiating project is the project associated with the [API key](https://docs.cloud.google.com/docs/authentication/api-keys) or the [service account](https://docs.cloud.google.com/iam/docs/understanding-service-accounts) . Your project can operate on 5,000 concurrent connections in a region, or 20,000 concurrent connections in the `US` and `EU` multi-regions. A connection should be long lived and used to send as many requests as possible. Use of short-lived connections is discouraged and could cause inflated concurrent connection quota usage. For quota accounting purposes, we suggest a connection lifetime of at least several minutes. When you use the [default stream](https://docs.cloud.google.com/bigquery/docs/write-api#default_stream) in Java or Go, we recommend using [Storage Write API (gRPC) multiplexing](https://docs.cloud.google.com/bigquery/docs/write-api-best-practices#connection_pool_management) to write to multiple destination tables with shared connections in order to reduce the number of overall connections that are needed. If you are using the [Beam connector with at-least-once semantics](https://beam.apache.org/documentation/io/built-in/google-bigquery/#at-least-once-semantics) , you can set [UseStorageApiConnectionPool](https://beam.apache.org/releases/javadoc/current/org/apache/beam/sdk/io/gcp/bigquery/BigQueryOptions.html#setUseStorageApiConnectionPool-java.lang.Boolean-) to `TRUE` to enable multiplexing. You can view usage quota and limits metrics for your projects in [Cloud Monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard#view_quota_usage_and_limits) . Select the concurrent connections limit name based on your region. The options are `ConcurrentWriteConnectionsPerProject` , `ConcurrentWriteConnectionsPerProjectEU` , and `ConcurrentWriteConnectionsPerProjectRegion` for `us` , `eu` , and other regions, respectively. It is strongly recommended that you set up [alerts](https://docs.cloud.google.com/monitoring/alerts/using-quota-metrics) to monitor your quota usage and limits. In addition, if your traffic patterns experience spikes and/or regular organic growth, it might be beneficial to consider over-provisioning your quota by 25 - 50% in order to handle unexpected demand. |
| [Throughput](https://console.cloud.google.com/iam-admin/quotas?service=bigquerystorage.googleapis.com&metric=bigquerystorage.googleapis.com/write/append_bytes)                             | **Metrics:** `bigquerystorage.googleapis.com/write/append_bytes` , `bigquerystorage.googleapis.com/write/append_bytes_eu` , `bigquerystorage.googleapis.com/write/append_bytes_region` **Quota IDs:** `AppendBytesThroughputPerProject` , `AppendBytesThroughputPerProjectEU` , `AppendBytesThroughputPerProjectRegion`                                                                      | 3 GB per second throughput in multi-regions; 300 MB per second in regions | You can stream up to 3 GBps in the `us` and `eu` multi-regions, and 300 MBps in other regions per project. You can view usage quota and limits metrics for your projects in [Cloud Monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard#view_quota_usage_and_limits) . Select the throughput limit name based on your region. The options are `AppendBytesThroughputPerProject` , `AppendBytesThroughputPerProjectEU` , and `AppendBytesThroughputPerProjectRegion` for `us` , `eu` , and other regions, respectively. Write throughput quota is metered based on the project where the target dataset resides, not the client project. It is strongly recommended that you set up [alerts](https://docs.cloud.google.com/monitoring/alerts/using-quota-metrics) to monitor your quota usage and limits. In addition, if your traffic patterns experience spikes and/or regular organic growth, it might be beneficial to consider over-provisioning your quota by 25 - 50% in order to handle unexpected demand.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| [`CreateWriteStream` requests](https://console.cloud.google.com/iam-admin/quotas?service=bigquerystorage.googleapis.com&metric=bigquerystorage.googleapis.com/write/create_stream_requests) | **Metrics:** `bigquerystorage.googleapis.com/write/create_stream_requests` , `bigquerystorage.googleapis.com/write/create_stream_requests_eu` , `bigquerystorage.googleapis.com/write/create_stream_requests_region` **Quota IDs:** `CreateWriteStreamRequestsPerMinutePerProject` , `CreateWriteStreamRequestsPerMinutePerProjectEU` , `CreateWriteStreamRequestsPerMinutePerProjectRegion` | 10,000 streams every hour, per project per region                         | You can call `CreateWriteStream` up to 10,000 times per hour per project per region. Consider using the [default stream](https://docs.cloud.google.com/bigquery/docs/write-api#default_stream) if you don't need exactly-once semantics. This quota is per hour but the metric shown in the Google Cloud console is per minute.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| [Pending stream bytes](https://console.cloud.google.com/iam-admin/quotas?service=bigquerystorage.googleapis.com&metric=bigquerystorage.googleapis.com/write/pending_stream_bytes)           | **Metrics:** `bigquerystorage.googleapis.com/write/pending_stream_bytes` , `bigquerystorage.googleapis.com/write/pending_stream_bytes_eu` , `bigquerystorage.googleapis.com/write/pending_stream_bytes_region` **Quota IDs:** `PendingWriteStreamBytesPerProject` , `PendingWriteStreamBytesPerProjectEU` , `PendingWriteStreamBytesPerProjectRegion`                                        | 10 TB in multi-regions; 1 TB in regions                                   | For every commit that you trigger, you can commit up to 10 TB in the `us` and `eu` multi-regions, and 1 TB in other regions. There is no quota reporting on this quota.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

The following system limits apply to [Storage Write API (gRPC)](https://docs.cloud.google.com/bigquery/docs/write-api) requests:

| System limit              | Value                    | Notes                                                                       |
|---------------------------|--------------------------|-----------------------------------------------------------------------------|
| Batch commits             | 10,000 streams per table | You can commit up to 10,000 streams in each `BatchCommitWriteStreams` call. |
| `AppendRows` request size | 20 MB                    | The maximum request size is 20 MB.                                          |

## Streaming inserts

The following quotas and limits apply when you stream data into BigQuery by using the [BigQuery Storage Write API (REST)](https://docs.cloud.google.com/bigquery/docs/streaming-data-into-bigquery) . For information about strategies to stay within these limits, see [Troubleshooting quota errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-streaming-insert-quota) . If you exceed these quotas, BigQuery returns a `quotaExceeded` error. BigQuery might reduce your provisioned quota if your quota is significantly under-utilized for more than one year.

| Quota                                                                                                                                                                                                                       | Metric and quota ID                                                                                                                                                                                                     | Default           | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Maximum bytes per second per project in the `us` and `eu` multi-regions](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/streaming/insert_bytes_us) | **Metrics:** `bigquery.googleapis.com/quota/streaming/insert_bytes_us` , `bigquery.googleapis.com/quota/streaming/insert_bytes_eu` **Quota IDs:** `StreamingInsertBytesPerSecondUs` , `StreamingInsertBytesPerSecondEu` | 1 GB per second   | Your project can stream up to 1 GB per second. This quota is cumulative within a given multi-region. In other words, the sum of bytes per second streamed to all tables for a given project within a multi-region is limited to 1 GB. Exceeding this limit causes `quotaExceeded` errors. If necessary, you can request a quota increase by contacting [Cloud Customer Care](https://cloud.google.com/support-hub) . Request any increase as early as possible, at minimum two weeks before you need it. Quota increase takes time to become available, especially in the case of a significant increase.                                                       |
| [Maximum bytes per second per project in all other locations](https://console.cloud.google.com/iam-admin/quotas?service=bigquery.googleapis.com&metric=bigquery.googleapis.com/quota/streaming/insert_bytes)                | **Metric:** `bigquery.googleapis.com/quota/streaming/insert_bytes` **Quota ID:** `StreamingInsertBytesPerSecond`                                                                                                        | 300 MB per second | Your project can stream up to 300 MB per second in all locations except the `us` and `eu` multi-regions. This quota is cumulative within a given multi-region. In other words, the sum of bytes per second streamed to all tables for a given project within a region is limited to 300 MB. Exceeding this limit causes `quotaExceeded` errors. If necessary, you can request a quota increase by contacting [Cloud Customer Care](https://cloud.google.com/support-hub) . Request any increase as early as possible, at minimum two weeks before you need it. Quota increase takes time to become available, especially in the case of a significant increase. |

The following system limits apply when you stream data into BigQuery by using the [BigQuery Storage Write API (REST)](https://docs.cloud.google.com/bigquery/docs/streaming-data-into-bigquery) :

| System limit             | Value          | Notes                                                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum row size         | 10 MB          | Exceeding this value causes `invalid` errors.                                                                                                                                                                                                                                                                                                                                                            |
| HTTP request size limit  | 10 MB          | Exceeding this value causes `invalid` errors. Internally the request is translated from HTTP JSON into an internal data structure. The translated data structure has its own enforced size limit. It's hard to predict the size of the resulting internal data structure, but if you keep your HTTP requests to 10 MB or less, the chance of hitting the internal limit is low.                          |
| Maximum rows per request | 50,000 rows    | A maximum of 500 rows is recommended. Batching can increase performance and throughput to a point, but at the cost of per-request latency. Too few rows per request and the overhead of each request can make ingestion inefficient. Too many rows per request and the throughput can drop. Experiment with representative data (schema and data sizes) to determine the ideal batch size for your data. |
| `insertId` field length  | 128 characters | Exceeding this value causes `invalid` errors.                                                                                                                                                                                                                                                                                                                                                            |

For additional streaming quota, see [Request a quota increase](https://docs.cloud.google.com/bigquery/quotas#requesting_a_quota_increase) .

## Bandwidth

The following quotas apply to the [cross-region dataset replication](https://docs.cloud.google.com/bigquery/docs/data-replication#dataset_replication) bandwidth:

| Quota                                                                                                                                                                                                                                  | Default                                       | Notes                                                                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Maximum initial backfill cross-region dataset replication bandwidth for each [region](https://docs.cloud.google.com/bigquery/docs/locations#regions) that has cross-region data egress from the primary replica to secondary replicas. | 10 physical GiBps per region per organization |                                                                                                         |
| Maximum ongoing cross-region dataset replication bandwidth for each [region](https://docs.cloud.google.com/bigquery/docs/locations#regions) that has cross-region data egress from the primary replica to secondary replicas.          | 5 physical GiBps per region per organization  |                                                                                                         |
| Maximum turbo cross-region dataset replication bandwidth for each [region](https://docs.cloud.google.com/bigquery/docs/locations#regions) that has cross-region data egress from the primary replica to secondary replicas.            | 5 physical GiBps per region per organization  | Turbo cross-region dataset replication bandwidth quota doesn't apply to the initial backfill operation. |

When a project's cross-region dataset replication bandwidth exceeds a certain quota, cross-region dataset replication from affected projects might stop with the `rateLimitExceeded` error that includes details of the exceeded quota.

The following quotas apply to the cross region table copy bandwidth:

| Quota                                                                                                                                                                                     | Default                                            | Notes |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|-------|
| Maximum copy bandwidth for each [region](https://docs.cloud.google.com/bigquery/docs/locations#regions) that has cross-region data egress from the source table to the destination table. | 2 physical GiBps per region pair per organization. |       |
