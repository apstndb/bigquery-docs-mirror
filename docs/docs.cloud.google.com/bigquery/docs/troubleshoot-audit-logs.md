---
name: documents/docs.cloud.google.com/bigquery/docs/troubleshoot-audit-logs
uri: https://docs.cloud.google.com/bigquery/docs/troubleshoot-audit-logs
title: Troubleshoot BigQuery audit logs
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Troubleshoot BigQuery audit logs

You can diagnose and resolve common issues with BigQuery audit logs to maintain visibility into data access, query execution, and security events. Common problems include truncated log entries, missing `serviceData` payloads, and duplicate concurrent queries.

For an introduction to audit logging concepts, see [Introduction to auditing data compliance](https://docs.cloud.google.com/bigquery/docs/introduction-audit-workloads) . For instructions on querying exported logs, see [Audit data access](https://docs.cloud.google.com/bigquery/docs/audit-data-access) .

This section describes how to resolve common issues with BigQuery audit logs.

### Truncated log entries

Cloud Logging enforces a maximum size limit of 100 KB on individual log entries. When a log message exceeds this limit, the `protoPayload.metadata` submessage in the Cloud Logging `LogEntry` structure is truncated, and a truncation flag (such as `queryTruncated` , `sourceUrisTruncated` , `fieldsTruncated` , `policyTagsTruncated` , or `truncated` ) is set to `true` .

Truncation typically occurs in the following scenarios:

- **Large query text** : queries with very large SQL statements or deeply nested clauses exceed the size limit in `jobConfig.queryConfig.query` .
- **Broad schema scans or wide tables** : queries scanning hundreds of columns exceed the size limit in `TableDataRead.fields` .
- **Numerous source URIs** : load jobs reference extensive lists of Cloud Storage URIs.

To resolve or mitigate truncated log entries:

- **Retrieve the full job resource** : call the BigQuery API [`jobs.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/get) method using the `jobName` or `jobId` from the log entry to retrieve complete query and configuration details.
- **Query system information schema tables** : use [`INFORMATION_SCHEMA.JOBS`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) to inspect full query text, job statistics, and execution plans for jobs within your project or organization.
- **Use URI wildcards** : reduce the size of the metadata in load jobs by using wildcards (such as `gs://my-bucket/data/*.csv` ) instead of listing individual file paths.

### Missing serviceData and differences from information schema

When investigating audit log entries or comparing logs with information schema views, you might notice that some fields or jobs don't appear as expected:

- **`protoPayload.serviceData` is empty** : the `serviceData` field is only populated in the legacy `AuditData` (v1) format. Modern BigQuery audit logging populates the structured `protoPayload.metadata` field with `BigQueryAuditMetadata` (v2). For more information, see [Migrate BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration) .
- **`jobCompletedEvent` only records completed jobs** : audit logs in the Data Access stream emit `JobChange` events only when a job state changes (such as transitioning to `DONE` ). In contrast, `INFORMATION_SCHEMA.JOBS` tracks real-time job progression, including `PENDING` and `RUNNING` states.
- **Failed jobs and data access** : failed query jobs emit `JobChange` events with `errorResult` indicating the failure, but don't generate `TableDataRead` or `TableDataChange` entries because data was not read or modified.

### Identify duplicate concurrent queries

If you suspect duplicate concurrent queries are consuming excessive slots or resources, you can distinguish user-initiated query retries from internal system retries by examining audit logs:

- **User-initiated retries** : each manual query execution or script retry generates a distinct `jobName` (or `jobId` ), even if the query SQL text and user identity are identical. Querying `JobChange` events grouped by SQL hash or statement text within a short time window identifies repeated submissions.
- **Internal system retries** : internal execution retries executed by the BigQuery query engine share the same parent `jobName` and don't spawn new top-level jobs.

## What's next

- For schema references and API definitions, see the [BigQuery audit logs reference](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) .
- To learn how to migrate from legacy `AuditData` to `BigQueryAuditMetadata` , see [Migrate BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration) .
- For general BigQuery troubleshooting, see [Introduction to troubleshooting](https://docs.cloud.google.com/bigquery/docs/troubleshoot-intro) .
