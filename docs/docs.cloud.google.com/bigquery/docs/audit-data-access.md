---
name: documents/docs.cloud.google.com/bigquery/docs/audit-data-access
uri: https://docs.cloud.google.com/bigquery/docs/audit-data-access
title: Audit data access
description: View, export, and query BigQuery audit logs by using Logs Explorer, Cloud Logging sinks, and GoogleSQL.
data_source: docs.cloud.google.com
---

# Audit data access

BigQuery automatically sends audit logs to Cloud Logging. You can use audit logs to monitor BigQuery data access, investigate security events, verify compliance controls, and analyze query and table usage patterns over time.

This guide explains three methods for auditing BigQuery data access:

- **View recent logs in Cloud Logging Logs Explorer** : inspect recent log entries directly within the Google Cloud console without exporting data.
- **Export logs and query in BigQuery** : route logs to a BigQuery dataset using a log sink to run SQL analysis over historical audit entries.
- **Configure an aggregated log sink** : route logs across multiple projects, folders, or an entire organization into a centralized BigQuery audit dataset.

## Choose an auditing method

The following table summarizes the auditing methods and when to choose each:

| Method                   | Primary use case                                                                | Retention                                                      | Query tool                            |
|--------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------|---------------------------------------|
| **Logs Explorer**        | Immediate debugging, recent administrative events, single-record lookup         | Default Cloud Logging retention (30 days for Data Access logs) | Logs Explorer filter bar              |
| **Log sink to BigQuery** | Historical audits, security compliance, table and column access tracking        | Configurable BigQuery table or partition expiration            | GoogleSQL queries                     |
| **Aggregated log sink**  | Multi-project auditing, organization-wide governance, centralized SIEM analysis | Centralized BigQuery table retention                           | GoogleSQL across projects and folders |

For more information about audit log types and message structures, see [Introduction to auditing data compliance](https://docs.cloud.google.com/bigquery/docs/introduction-audit-workloads) and the [BigQuery audit logs reference](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) .

## Before you begin

> **Important:** Enabling Data Access audit logs might result in charges to your Google Cloud project for additional log usage. See [Google Cloud Observability pricing](https://docs.cloud.google.com/stackdriver/pricing#logs-pricing-summary) .

Core BigQuery Data Access audit logs are enabled by default and can't be disabled. However, Data Access audit logs are disabled by default for some related BigQuery services.

To enable Data Access audit logs for related services, follow the Cloud Logging instructions for the [Google Cloud console](https://docs.cloud.google.com/logging/docs/audit/configure-data-access#config-console) or the [Google Cloud CLI and API](https://docs.cloud.google.com/logging/docs/audit/configure-data-access#getiampolicy-setiampolicy) .

- For the BigQuery Reservation API, enable the `ADMIN_READ` permission type for the `bigquery.googleapis.com` service.
- BigQuery Data Transfer Service inherits its configuration from your [default audit log configuration](https://docs.cloud.google.com/logging/docs/audit/configure-data-access#config-console-default) .

To configure Data Access audit logs, see the required [IAM permissions](https://docs.cloud.google.com/logging/docs/audit/configure-data-access#access-control) . To view Data Access audit logs in the `_Default` bucket, you need the **Private Logs Viewer** ( `roles/logging.privateLogViewer` ) role. For more information, see [Required roles](https://docs.cloud.google.com/logging/docs/audit#roles) .

## Filter on BigQuery APIs

Filter on the BigQuery services that you want to audit.

The following list shows the service names for BigQuery and related features:

- `bigquery.googleapis.com` : BigQuery core service (jobs, datasets, tables, and views)
- `bigqueryconnection.googleapis.com` : BigQuery Connection service
- `bigquerydatapolicy.googleapis.com` : BigQuery Data Policy service
- `bigquerydatatransfer.googleapis.com` : BigQuery Data Transfer Service
- `bigquerymigration.googleapis.com` : BigQuery Migration Service
- `bigqueryreservation.googleapis.com` : BigQuery Reservation service
- `bigquerystorage.googleapis.com` : BigQuery Storage API (Storage Read and Storage Write)
- `analyticshub.googleapis.com` : BigQuery sharing data exchanges and listings
- `biglake.googleapis.com` : BigLake service for external catalogs
- `datacatalog.googleapis.com` : Data Catalog policy tags and taxonomy governance

## View recent audit logs in Logs Explorer

To quickly view and filter recent audit logs without exporting data, use the Cloud Logging Logs Explorer in the Google Cloud console:

1.  In the Google Cloud console, go to the **Logs Explorer** page.

2.  In the query pane, enter a filter for BigQuery audit logs. For example, to view all BigQuery Data Access audit logs in the current project, enter the following query:

    ```
    logName="projects/PROJECT_ID/logs/cloudaudit.googleapis.com%2Fdata_access"
    resource.type=("bigquery_project" OR "bigquery_dataset")
    ```

    Replace `PROJECT_ID` with your Google Cloud project ID.

3.  To filter for a specific service, add the `serviceName` field. For example, to view Data Policy audit logs:

    ```
    logName="projects/PROJECT_ID/logs/cloudaudit.googleapis.com%2Fdata_access"
    protoPayload.serviceName="bigquerydatapolicy.googleapis.com"
    ```

4.  Click **Run query** .

For more information about building filter expressions, see [Build queries in the Logs Explorer](https://docs.cloud.google.com/logging/docs/view/building-queries) .

## Export audit logs to BigQuery

To analyze audit logs over long periods or across thousands of events, create a logging sink that routes audit logs from Cloud Logging to a BigQuery dataset.

Before you create the logging sink, ensure you have an existing BigQuery dataset to receive the exported audit logs.

To create a log sink, select one of the following options:

### Console

1.  In the Google Cloud console, go to the **Log Router** page.

2.  Click **Create sink** .

3.  In the **Sink details** panel, enter a name and description for the sink, and then click **Next** .

4.  In the **Sink destination** panel, do the following:

    - For **Select sink service** , select **BigQuery dataset** .
    - For **Select BigQuery dataset** , choose the destination dataset that you created.
    - Optional: to use date-partitioned tables rather than daily sharded tables, select **Use partitioned tables** .
    - Click **Next** .

5.  In the **Choose logs to include in sink** panel, enter a filter expression to select only `BigQueryAuditMetadata` records:

    ```
    protoPayload.metadata."@type"="type.googleapis.com/google.cloud.audit.BigQueryAuditMetadata"
    ```

6.  Click **Create sink** .

### Google Cloud CLI

1.  To create a log sink using the Google Cloud CLI, run the [`gcloud logging sinks create`](https://docs.cloud.google.com/sdk/gcloud/reference/logging/sinks/create) command:

    ```bash
    gcloud logging sinks create SINK_NAME \
        bigquery.googleapis.com/projects/PROJECT_ID/datasets/DATASET_NAME \
        --log-filter='protoPayload.metadata."@type"="type.googleapis.com/google.cloud.audit.BigQueryAuditMetadata"' \
        --use-partitioned-tables
    ```

    Replace the following:

    - `SINK_NAME` : the name of the log sink.
    - `PROJECT_ID` : your Google Cloud project ID.
    - `DATASET_NAME` : the destination dataset name.

2.  After the sink is created, grant the sink service account the **BigQuery Data Editor** ( `roles/bigquery.dataEditor` ) role on the destination dataset. For more information, see [Control access to datasets](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam#grant_access_to_a_dataset) .

## Configure an aggregated log sink

If your organization has multiple Google Cloud projects, you can aggregate audit logs from all projects into a single centralized BigQuery audit dataset.

To create an aggregated sink at the organization level, you must have the **Logging Admin** ( `roles/logging.admin` ) role on the organization.

To create an aggregated log sink, select one of the following options:

### Console

1.  In the Google Cloud console, go to the **Log Router** page.

2.  In the project picker, select your organization or folder.

3.  Click **Create sink** .

4.  In the **Sink details** panel, enter a name and description for the sink, and then click **Next** .

5.  In the **Sink destination** panel, do the following:

    - For **Select sink service** , select **BigQuery dataset** and then **Use a BigQuery dataset in a project** (which switches the service to **Other resource** ), or select **Other resource** directly.
    - In **Sink destination** , enter `bigquery.googleapis.com/projects/ `` DESTINATION_PROJECT_ID `` /datasets/ `` CENTRAL_AUDIT_DATASET` .
    - Optional: to use date-partitioned tables rather than daily sharded tables, select **Use partitioned tables** .
    - Click **Next** .

6.  In the **Choose logs to include in sink** panel, select **Include logs ingested by this organization and all child resources** (or **Include logs ingested by this folder and all child resources** for a folder).

7.  In the **Build inclusion filter** editor, enter the `BigQueryAuditMetadata` filter expression:

    ```
    protoPayload.metadata."@type"="type.googleapis.com/google.cloud.audit.BigQueryAuditMetadata"
    ```

8.  Click **Create sink** , and then grant the sink's writer identity the **BigQuery Data Editor** ( `roles/bigquery.dataEditor` ) role on the destination dataset.

### Google Cloud CLI

1.  Run the following command using the Google Cloud CLI:

    ```bash
    gcloud logging sinks create ORG_SINK_NAME \
        bigquery.googleapis.com/projects/DESTINATION_PROJECT_ID/datasets/CENTRAL_AUDIT_DATASET \
        --organization=ORGANIZATION_ID \
        --include-children \
        --log-filter='protoPayload.metadata."@type"="type.googleapis.com/google.cloud.audit.BigQueryAuditMetadata"' \
        --use-partitioned-tables
    ```

    Replace the following:

    - `ORG_SINK_NAME` : the name of the organization-level log sink.
    - `DESTINATION_PROJECT_ID` : the project where the centralized dataset resides.
    - `CENTRAL_AUDIT_DATASET` : the destination dataset name.
    - `ORGANIZATION_ID` : your Google Cloud organization ID.

    The `--include-children` flag ensures that logs from all child folders and projects within the organization are routed to the central sink.

2.  After creating the organization sink, retrieve the generated writer service account and grant it the **BigQuery Data Editor** ( `roles/bigquery.dataEditor` ) role on the central dataset:

    ```bash
    gcloud logging sinks describe ORG_SINK_NAME --organization=ORGANIZATION_ID
    ```

    Copy the `writerIdentity` service account email from the output, and then grant permissions on the destination dataset.

For more information, see [Collate and route organization-level logs](https://docs.cloud.google.com/logging/docs/export/aggregated_sinks) .

## Query exported audit logs using GoogleSQL

When audit logs are exported to BigQuery, Cloud Logging writes log entries into tables named after the log type, such as `cloudaudit_googleapis_com_data_access` and `cloudaudit_googleapis_com_activity` .

Because the `protoPayload.metadata` field contains structured JSON, you can use [BigQuery JSON functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/json_functions) to query and extract audit details. Each example filters log entries from the last 7 days to limit the bytes scanned. Adjust the `INTERVAL 7 DAY` clause to match your reporting window.

These queries assume that your log sink uses partitioned tables ( `--use-partitioned-tables` ). If your sink uses date-sharded tables instead, append `_*` to the table name (for example, `cloudaudit_googleapis_com_data_access_*` ).

### Table access history

To identify which projects and principals accessed a specific table and when the most recent access occurred, query the `cloudaudit_googleapis_com_data_access` table:

```sql
SELECT DISTINCT
  SPLIT(
    JSON_VALUE(protopayload_auditlog.metadataJson, '$.tableDataRead.jobName'),
    '/'
  )[SAFE_OFFSET(1)] AS accessing_project_id,
  protopayload_auditlog.authenticationInfo.principalEmail AS accessing_user,
  protopayload_auditlog.resourceName AS table_name,
  timestamp AS accessing_time
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access`
WHERE
  timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND protopayload_auditlog.resourceName = 'projects/TARGET_PROJECT/datasets/TARGET_DATASET/tables/TARGET_TABLE'
  AND JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableDataRead') IS NOT NULL
ORDER BY
  accessing_time DESC;
```

For reads that don't run as a query job (such as `tabledata.list` or BigQuery Storage Read API reads) or when the `jobName` field is redacted on cross-project reads, the `accessing_project_id` value is `NULL` .

To count how many times a specific table was read during the same window, run the following query:

```sql
SELECT
  COUNT(*) AS total_access_count
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access`
WHERE
  timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND protopayload_auditlog.resourceName = 'projects/TARGET_PROJECT/datasets/TARGET_DATASET/tables/TARGET_TABLE'
  AND JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableDataRead') IS NOT NULL;
```

Replace the following:

- `PROJECT_ID` : the project containing your audit log dataset.
- `DATASET_NAME` : the audit log dataset name.
- `TARGET_PROJECT` : the project containing the table that you are auditing.
- `TARGET_DATASET` : the dataset containing the table that you are auditing.
- `TARGET_TABLE` : the name of the table that you are auditing.

### Column-level access history

To identify which columns were accessed during table reads, extract the `fields` array from the `tableDataRead` object by using `JSON_VALUE_ARRAY` :

```sql
SELECT
  timestamp,
  protopayload_auditlog.authenticationInfo.principalEmail AS user_email,
  protopayload_auditlog.resourceName AS table_resource,
  column_name
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access`,
  UNNEST(JSON_VALUE_ARRAY(protopayload_auditlog.metadataJson, '$.tableDataRead.fields')) AS column_name
WHERE
  timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableDataRead') IS NOT NULL
  AND protopayload_auditlog.resourceName = 'projects/TARGET_PROJECT/datasets/TARGET_DATASET/tables/TARGET_TABLE'
ORDER BY
  timestamp DESC;
```

> **Note:** If a log entry exceeds the 100 KB size limit, the `fields` array is truncated and the `$.tableDataRead.fieldsTruncated` field is set to `true` .

### Dataset and table IAM and access drift

To audit Identity and Access Management (IAM) policy changes ( `SetIamPolicy` ) and dataset access control list (ACL) updates ( `datasets.update` ) on datasets and tables, query the Admin Activity stream ( `cloudaudit_googleapis_com_activity` ):

```sql
SELECT
  timestamp,
  protopayload_auditlog.authenticationInfo.principalEmail AS caller,
  protopayload_auditlog.methodName,
  protopayload_auditlog.resourceName,
  JSON_QUERY(protopayload_auditlog.metadataJson, '$.datasetChange.bindingDeltas') AS dataset_binding_deltas,
  JSON_QUERY(protopayload_auditlog.metadataJson, '$.datasetChange.accessChanges') AS dataset_access_changes,
  JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableChange.bindingDeltas') AS table_binding_deltas
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_activity`
WHERE
  timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND protopayload_auditlog.serviceName = 'bigquery.googleapis.com'
  AND (
    JSON_QUERY(protopayload_auditlog.metadataJson, '$.datasetChange.bindingDeltas') IS NOT NULL
    OR JSON_QUERY(protopayload_auditlog.metadataJson, '$.datasetChange.accessChanges') IS NOT NULL
    OR JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableChange.bindingDeltas') IS NOT NULL
  )
ORDER BY
  timestamp DESC;
```

### Most popular datasets

To see aggregate query and modification activity per dataset, run the following query over the Data Access stream:

```sql
SELECT
  REGEXP_EXTRACT(protopayload_auditlog.resourceName, '^projects/[^/]+/datasets/([^/]+)/tables') AS datasetRef,
  COUNT(DISTINCT REGEXP_EXTRACT(protopayload_auditlog.resourceName, '^projects/[^/]+/datasets/[^/]+/tables/(.*)$')) AS active_tables,
  COUNTIF(JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableDataRead') IS NOT NULL) AS dataReadEvents,
  COUNTIF(JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableDataChange') IS NOT NULL) AS dataChangeEvents
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access`
WHERE
  timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND (
    JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableDataRead') IS NOT NULL
    OR JSON_QUERY(protopayload_auditlog.metadataJson, '$.tableDataChange') IS NOT NULL
  )
GROUP BY
  datasetRef
ORDER BY
  dataReadEvents DESC;
```

### Expired tables

To audit tables that were automatically deleted because their expiration time was reached, query the System Event stream ( `cloudaudit_googleapis_com_system_event` ):

```sql
SELECT
  protopayload_auditlog.resourceName AS resourceName,
  receiveTimestamp AS logTime
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_system_event`
WHERE
  timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND protopayload_auditlog.methodName = 'InternalTableExpired'
ORDER BY
  logTime DESC;
```

### Job cost and usage

To aggregate completed query counts and billed bytes by hour from exported audit logs, query the `jobChange` event in the Data Access stream:

```sql
SELECT
  TIMESTAMP_TRUNC(
    TIMESTAMP(
      JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.job.jobStats.endTime')
    ),
    HOUR
  ) AS time_window,
  COUNT(1) AS query_count,
  ROUND(
    SUM(
      CAST(
        JSON_VALUE(
          protopayload_auditlog.metadataJson,
          '$.jobChange.job.jobStats.queryStats.totalBilledBytes'
        ) AS INT64
      )
    ) / POWER(2, 40),
    4
  ) AS total_billed_tib
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access`
WHERE
  timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.after') = 'DONE'
  AND JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.job.jobConfig.type') = 'QUERY'
GROUP BY
  time_window
ORDER BY
  time_window DESC;
```

For current on-demand query rates, see [BigQuery pricing](https://docs.cloud.google.com/bigquery/pricing) . To track all submitted jobs regardless of completion status—including failed or canceled jobs—use [`INFORMATION_SCHEMA.JOBS`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) .

## What's next

- To learn more about migrating from legacy log formats, see [Audit logs migration guide](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration) .
- To troubleshoot common audit log issues, see [Troubleshoot BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/troubleshoot-audit-logs) .
- To inspect full message schemas and API definitions, see the [BigQuery audit logs reference](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) .
