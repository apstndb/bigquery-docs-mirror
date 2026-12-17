---
name: documents/docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration
uri: https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration
title: Migrate BigQuery audit logs
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Migrate BigQuery audit logs

BigQuery provides two versions of audit logs: an older version that uses the `AuditData` payload, and a newer version that uses `BigQueryAuditMetadata` . This document describes how to migrate logs interface filters, BigQuery log exports, and SQL queries over exported logs from the older format to the newer format.

For an introduction to BigQuery audit logging, see [Introduction to auditing data compliance](https://docs.cloud.google.com/bigquery/docs/introduction-audit-workloads) . For instructions on creating log sinks and running modern analysis queries, see [Audit data access](https://docs.cloud.google.com/bigquery/docs/audit-data-access) .

## Key differences between message formats

The following table summarizes the structural differences between [`AuditData`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/AuditData) (v1) and [`BigQueryAuditMetadata`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata) (v2):

| Attribute           | `AuditData` (v1, older)                                           | `BigQueryAuditMetadata` (v2, newer)                                                   |
|---------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Payload field**   | `protoPayload.serviceData`                                        | `protoPayload.metadata`                                                               |
| **Exported column** | `protopayload_auditlog.servicedata_v1_bigquery`                   | `protopayload_auditlog.metadataJson` ( `STRING` holding JSON)                         |
| **Resource type**   | `bigquery_resource`                                               | `bigquery_project` (jobs) or `bigquery_dataset` (tables and datasets)                 |
| **Event focus**     | Request and response payloads                                     | Resource state transitions and granular interactions                                  |
| **Feature support** | Legacy operations only (basic dataset, table, and job operations) | All features (including table and column data access, policy tags, and session reads) |

BigQuery provides two primary message formats for audit logs:

- **`BigQueryAuditMetadata` (newer format)** : provides fine-grained, structured JSON records of events and resource interactions in the `protoPayload.metadata` field. It reports dataset and table modifications, job lifecycle transitions, table and column data access, and scheduled table expiration. The `resource.type` is set to either `bigquery_project` (for jobs and project-level actions) or `bigquery_dataset` (for dataset and table operations). Google recommends using `BigQueryAuditMetadata` for all new auditing workflows.
- **`AuditData` (older format)** : reports request and response payloads in the `protoPayload.serviceData` field, with `resource.type` set to `bigquery_resource` . The `AuditData` format is retained for backwards compatibility but is not populated for newer BigQuery features.

## Logs interface filters

Updating filters requires changing the paths to the fields that you want to filter on. The changes include the `resource.type` , `resourceName` , and `methodName` fields.

### Resource type filters

To select all BigQuery-related records, update the filter from:

```
resource.type = "bigquery_resource"
```

to:

```
resource.type = ("bigquery_project" OR "bigquery_dataset")
```

### Table modification filters

To filter table inserts on the method name, update the filter from:

```
protoPayload.methodName = "tableservice.insert"
```

to:

```
protoPayload.methodName = "google.cloud.bigquery.v2.TableService.InsertTable"
```

You can also select all table inserts regardless of the method:

```
protoPayload.metadata.tableCreation.reason != ""
```

Or filter on a specific reason for a table creation:

```
protoPayload.metadata.tableCreation.reason = "JOB"
```

New logs have separate method names for patch and update operations:

```
protoPayload.methodName = ("google.cloud.bigquery.v2.TableService.UpdateTable" OR "google.cloud.bigquery.v2.TableService.PatchTable")
```

However, you can find all table updates by using the `protoPayload.metadata.tableChange.reason` field.

### Resource name and job filters

With the newer logs, you can find all records for a specific table by using the `protoPayload.resourceName` field. For example:

```
protoPayload.resourceName = "projects/myproject/datasets/mydataset/tables/mytable"
```

If you use a `resourceName` filter with older logs to find all events for a specific job ID, with newer logs filter on the specific event instead. To find all source tables read for a specific job:

```
protoPayload.metadata.tableDataRead.jobName = "projects/myproject/jobs/myjob"
```

To find destination table modifications for a specific job:

```
protoPayload.metadata.tableChange.jobName = "projects/myproject/jobs/myjob"
```

To migrate a filter that finds all completed "CREATE TABLE AS SELECT" DDL jobs, update the filter from:

```
protoPayload.serviceData.jobCompletedEvent.job.jobConfiguration.query.statementType = "CREATE_TABLE_AS_SELECT"
```

to:

```
protoPayload.metadata.jobChange.after = "DONE"
protoPayload.metadata.jobChange.job.jobConfig.queryConfig.statementType = "CREATE_TABLE_AS_SELECT"
```

## Logs routing (exports)

To export all records for core BigQuery operations, use the metadata type filter in your logging sink:

```
protoPayload.metadata."@type"="type.googleapis.com/google.cloud.audit.BigQueryAuditMetadata"
```

## Querying logs exported to BigQuery

In addition to the filter changes, there are structural differences in exported tables. In `BigQueryAuditMetadata` , the `metadata` field is exported as a single JSON string column ( `protopayload_auditlog.metadataJson` ). To query the contents, use [BigQuery JSON functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/json_functions) .

### Example: DDL queries

The following examples compare counting completed "CREATE TABLE AS SELECT" DDL jobs across formats.

#### Older format ( `AuditData` )

```sql
SELECT
  COUNT(*)
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access_YYYYMMDD`
WHERE
  protopayload_auditlog.servicedata_v1_bigquery.jobCompletedEvent.job.jobConfiguration.query.statementType = "CREATE_TABLE_AS_SELECT";
```

#### Newer format ( `BigQueryAuditMetadata` )

```sql
SELECT
  COUNT(*)
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access_YYYYMMDD`
WHERE
  JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.after') = 'DONE'
  AND JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.job.jobConfig.queryConfig.statementType') = "CREATE_TABLE_AS_SELECT";
```

### Example: Hourly cost breakdown

The following examples compare calculating estimated query costs grouped by hour.

#### Older format ( `AuditData` )

```sql
SELECT
  TIMESTAMP_TRUNC(protopayload_auditlog.servicedata_v1_bigquery.jobCompletedEvent.job.jobStatistics.endTime, HOUR) AS time_window,
  FORMAT('%9.2f', 5.0 * (SUM(protopayload_auditlog.servicedata_v1_bigquery.jobCompletedEvent.job.jobStatistics.totalBilledBytes) / POWER(2, 40))) AS Estimated_USD_Cost
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access_YYYYMMDD`
WHERE
  protopayload_auditlog.servicedata_v1_bigquery.jobCompletedEvent.eventName = 'query_job_completed'
GROUP BY
  time_window
ORDER BY
  time_window DESC;
```

#### Newer format ( `BigQueryAuditMetadata` )

```sql
SELECT
  TIMESTAMP_TRUNC(TIMESTAMP(JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.job.jobStats.endTime')), HOUR) AS time_window,
  FORMAT('%9.2f', 5.0 * (SUM(CAST(JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.job.jobStats.queryStats.totalBilledBytes') AS INT64)) / POWER(2, 40))) AS Estimated_USD_Cost
FROM
  `PROJECT_ID.DATASET_NAME.cloudaudit_googleapis_com_data_access_YYYYMMDD`
WHERE
  JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.after') = 'DONE'
  AND JSON_VALUE(protopayload_auditlog.metadataJson, '$.jobChange.job.jobConfig.type') = "QUERY"
GROUP BY
  time_window
ORDER BY
  time_window DESC;
```

## What's next

- For modern query examples including table and column access tracking, see [Audit data access](https://docs.cloud.google.com/bigquery/docs/audit-data-access) .
- For schema references and API definitions, see the [BigQuery audit logs reference](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) .
- To troubleshoot issues with audit logs, see [Troubleshoot BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/troubleshoot-audit-logs) .
