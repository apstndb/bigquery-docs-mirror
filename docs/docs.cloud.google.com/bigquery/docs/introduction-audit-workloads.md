---
name: documents/docs.cloud.google.com/bigquery/docs/introduction-audit-workloads
uri: https://docs.cloud.google.com/bigquery/docs/introduction-audit-workloads
title: Introduction to auditing data compliance
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Introduction to auditing data compliance

Auditing BigQuery resources lets you evaluate security, maintain data governance, and comply with regulatory policies. Auditing answers the question: **Who did what, where, and when?**

Auditing and monitoring serve distinct purposes in BigQuery:

- **Auditing** evaluates principal activity and resource state for security and compliance, such as tracking dataset and table access, Identity and Access Management (IAM) role changes, and policy tag modifications.
- **Monitoring** tracks the operational health, query and job execution performance, slot and reservation utilization, and cost of your workloads. For more information, see [Introduction to BigQuery monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring) . Unlike many Google Cloud services that write operational application and job execution logs to [Cloud Logging](https://docs.cloud.google.com/logging/docs) , BigQuery writes operational job telemetry to [information schema views](https://docs.cloud.google.com/bigquery/docs/information-schema-intro) and uses Logging primarily to emit [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit) ( `cloudaudit.googleapis.com` ).

## Related governance capabilities

In addition to audit logging, BigQuery integrates with other Google Cloud services to support end-to-end data governance:

- **Data lineage** : track upstream and downstream dependencies and inspect how data moves and transforms across tables, views, and pipelines. Data lineage is a feature of Knowledge Catalog that appears within BigQuery. For more information, see [Knowledge Catalog overview](https://docs.cloud.google.com/knowledge-catalog/docs/introduction) and [Use Knowledge Catalog in BigQuery](https://docs.cloud.google.com/bigquery/docs/use-knowledge-catalog) .
- **Sensitive Data Protection** : discover, classify, and inspect whether tables or columns contain sensitive data or personally identifiable information (PII). For more information, see [Using Sensitive Data Protection to scan BigQuery data](https://docs.cloud.google.com/bigquery/docs/scan-with-dlp) .

## Types of auditing in BigQuery

You can perform three main types of auditing in BigQuery:

- **Audit access modifications** : track who modified access permissions, which resources (datasets and tables) were affected, and which principals gained or lost access. This includes dataset and table IAM role grants, role revocations, and access control list (ACL) changes.
- **Audit policy tags and column-level security** : track when policy tags and dynamic data masking rules are attached, updated, or removed, and verify which principals accessed masked or restricted columns. To audit IAM access changes on policy tags, see [Audit policy tags](https://docs.cloud.google.com/bigquery/docs/auditing-policy-tags) . To audit dynamic data masking rules, see [BigQuery Data Policy audit logging](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging) .
- **Audit data access and table usage** : track who read or queried your tables, views, columns, and datasets, and when that access occurred. This activity is recorded in Data Access audit logs.

## Audit logs versus information schema views

BigQuery projects contain audit logs for the resources that are directly within the project. Other Google Cloud resources, such as folders, organizations, and billing accounts, contain their own audit logs.

Audit logs are the authoritative source of truth for user identity, authentication, and API method calls. Use audit logs as your primary source for security investigations and compliance audits.

In contrast, [information schema views](https://docs.cloud.google.com/bigquery/docs/information-schema-intro) provide operational telemetry about jobs, datasets, tables, and reservations. Information schema views answer questions about query execution dynamics, runtime performance, and resource utilization.

Audit logs contain log entries for API calls, but they don't describe the internal execution dynamics or performance impact of those calls. For example, you can find slot usage, execution stages, and bytes billed in information schema views, but not in audit logs.

BigQuery doesn't emit Data Access audit log entries in the following scenarios:

- **Job execution and status**
  - **Failed queries and jobs** : If a job fails before or during execution, `TableDataRead` and `TableDataChange` events aren't logged.
  - **Incomplete or disrupted jobs** : Events such as `JobChange` completion events ( `jobCompletedEvent` ) only record completed jobs. Disruptions or errors during job execution or log generation can also prevent audit log entries from being written. To track all submitted jobs regardless of completion status, use [`INFORMATION_SCHEMA` views](https://docs.cloud.google.com/bigquery/docs/information-schema-intro) , such as [`INFORMATION_SCHEMA.JOBS`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) .
  - **Multi-statement queries and stored procedures** : The parent job generates `JobInsertion` and `JobChange` events, but it doesn't generate `TableDataRead` or `TableDataChange` entries. Instead, BigQuery runs each statement as a separate [child job](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries#enumerate_child_jobs_of_a_multi-statement_query) (with job IDs prefixed with `script_job_` ) that emits those data access entries. To trace data access back to the parent job, check the `jobStats.parentJobName` field on each child job's audit log entries.
- **Table reads and cached results**
  - **Cached query results** : Query results served from [cached query results](https://docs.cloud.google.com/bigquery/docs/cached-results) don't generate `TableDataRead` entries because the underlying tables aren't read.
  - **Wildcard table queries** : Querying wildcard tables generates a single `TableDataRead` entry rather than a separate entry for each queried table.
- **Data writes, deletions, and expirations**
  - **Streaming writes** : Data appended to a table by using legacy streaming inserts ( `tabledata.insertAll` ) doesn't generate `TableDataChange` entries.
  - **Recursive dataset deletions** : Removing a dataset and its contents in a single API call doesn't generate deletion entries for each contained resource. The dataset removal appears in the Admin Activity log.
  - **Partition expirations** : Partitioned tables don't generate `TableDataChange` entries when individual partitions expire.

For details, see [Data access audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#data_access) . To analyze query performance, slot utilization, and operational health, see [Introduction to BigQuery monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring) .

## Audit log types

BigQuery emits the following types of [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit) :

- **Admin Activity logs** : record operations that modify the configuration or metadata of BigQuery resources, such as creating, updating, or deleting datasets, tables, and slot commitments.
- **Data Access logs** : record operations that read or write user-provided data, such as running queries, exporting data, and reading table contents.
- **System Event logs** : record administrative actions performed by Google systems, rather than direct user actions.
- **Policy Denied logs** : record security violations or requests that are blocked by security policies, such as VPC Service Controls perimeter violations.

All of these logs are enabled by default for BigQuery except for some BigQuery services.

- For more information, see [Configure Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access) .
- For pricing information, see [Google Cloud Observability pricing](https://cloud.google.com/products/observability/pricing) .

## Audit log format

Google Cloud services write audit logs in a structured JSON format based on the [`LogEntry`](https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry) structure. This structure contains the name of the log, the resource that generated the log entry, the timestamp (UTC), and basic request metadata.

The details of the logged event are contained in a subfield called the *payload* field. For audit logs, the payload field is named `protoPayload` . The value of this field is an [`AuditLog`](https://docs.cloud.google.com/logging/docs/reference/audit/auditlog/rest/Shared.Types/AuditLog) structure, indicated by `@type` set to `type.googleapis.com/google.cloud.audit.AuditLog` .

For operations on datasets, tables, and jobs, BigQuery writes audit logs in two different formats, although both share the `AuditLog` base type:

- **Older format ( `AuditData` )** : details about the operation are written to the `protoPayload.serviceData` field using the [`AuditData`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/AuditData) structure, and `resource.type` is set to `bigquery_resource` .
- **Newer format ( `BigQueryAuditMetadata` )** : details about the operation are written to the `protoPayload.metadata` field using the [`BigQueryAuditMetadata`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata) structure, and `resource.type` is set to either `bigquery_project` (for jobs) or `bigquery_dataset` (for storage).

Google recommends consuming logs in the newer format. For more information, see [Audit logs migration guide](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration) .

The following example shows an abbreviated log entry for a failed operation:

```json
{
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "status": {
      "code": 5,
      "message": "Not found: Dataset myproject:mydataset was not found in location US"
    },
    "authenticationInfo": { ... },
    "requestMetadata":  { ... },
    "serviceName": "bigquery.googleapis.com",
    "methodName": "google.cloud.bigquery.v2.JobService.InsertJob",
    "metadata": { ... }
  },
  "resource": {
    "type": "bigquery_project",
    "labels": { ... }
  },
  "severity": "ERROR",
  "logName": "projects/myproject/logs/cloudaudit.googleapis.com%2Fdata_access"
}
```

For operations on BigQuery reservations, the `protoPayload` field uses the `AuditLog` structure, and the `protoPayload.request` and `protoPayload.response` fields contain additional details. You can find the field definitions in the [BigQuery Reservation API](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rpc) . For more information, see [Monitor BigQuery reservations](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring) . While BigQuery Storage API Data Access logs and BigLake metastore audit logs use `BigQueryAuditMetadata` , reservations and companion services (BigQuery Data Policy, BigQuery Data Transfer Service, BigQuery sharing, and BigQuery Migration Service) use the standard `AuditLog` format. For service-specific details, see the [telemetry map](https://docs.cloud.google.com/bigquery/docs/monitoring#telemetry-map) and the [BigQuery audit logs reference](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) .

## Limitations

Log entries have a size limit of 100,000 bytes. If a log entry exceeds this limit, Logging truncates the payload. For more information, see [Truncated log entry](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#truncated_log_entry) .

## Visibility and access control

BigQuery audit logs can include sensitive information, such as SQL query text, schema definitions, and resource identifiers for tables and datasets. To manage access to this information, see the Cloud Logging [access control documentation](https://docs.cloud.google.com/logging/docs/access-control) . Cloud Audit Logs also redacts caller identities and IP addresses for certain failed read-only permission-denied requests and cross-project accesses. For more information, see [Caller identities and resource names](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#ids) .

## Audit log exports and SQL analysis

You can use a Logging sink to route Cloud Audit Logs to BigQuery, Cloud Storage, or Pub/Sub for long-term retention. Exporting audit logs to BigQuery lets you run SQL queries over the `protopayload_auditlog.metadataJson` column for historical analysis. For more information, see [Cloud Logging exports](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#stackdriver_logging_exports) .

## Telemetry map

The following table maps BigQuery features and resources to their operational monitoring telemetry, audited API services and resources, and audit log reference documentation. You can use it to find the telemetry that you need to troubleshoot issues, optimize performance, control costs, audit usage, and maintain compliance.

In the following table, an asterisk ( `*` ) in an `INFORMATION_SCHEMA` view name indicates scope-specific view variants, such as `_BY_PROJECT` , `_BY_USER` , `_BY_FOLDER` , and `_BY_ORGANIZATION` .

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>Feature or resource</th>
<th>Operational monitoring</th>
<th>Cloud Audit Logs</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th>Queries and jobs</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-jobs"><code>JOBS*</code></a> : real-time and historical job execution, slot milliseconds, bytes billed, execution stages, and all submitted jobs regardless of completion status</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline"><code>JOBS_ TIMELINE*</code></a> : per-timeslice job state and slot usage</li>
</ul>
<p><strong>Console:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer">Jobs explorer</a> in the Google Cloud console</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/admin-resource-charts">Administrative resource charts</a></li>
</ul>
<p><strong>Metrics:</strong> <a href="https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b#gcp-bigquery">Cloud Monitoring metrics</a> , such as <code>query/count</code> , <code>query/ execution_times</code> , and <code>job/ num_in_flight</code> .</p></td>
<td><p><strong>API service:</strong> <code>bigquery .googleapis.com</code> .</p>
<p><strong>Audited resources:</strong> jobs in <code>JobService</code> (monitored resource: <code>bigquery_project</code> ).</p>
<p><strong>Audit logs:</strong> Data Access logs using <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata"><code>BigQuery AuditMetadata</code></a> ( <code>JobInsertion</code> and <code>JobChange</code> events), recording who submitted or canceled a job, job status, statement type, and referenced tables or views. See <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#data_access">BigQuery audit logs reference</a> .</p></td>
</tr>
<tr class="even">
<th>Tables and views</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-tables"><code>TABLES</code></a> : table metadata</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-views"><code>VIEWS</code></a> : view definitions and metadata</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage"><code>TABLE_ STORAGE*</code></a> : logical and physical bytes and storage billing</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-partitions"><code>PARTITIONS</code></a> : partition row counts and storage size</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-streaming"><code>STREAMING_ TIMELINE*</code></a> : streaming insert throughput and errors</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-write-api"><code>WRITE_API_ TIMELINE*</code></a> : write stream throughput and errors</li>
</ul>
<p><strong>Metrics:</strong> <a href="https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b#gcp-bigquery">Monitoring metrics</a> , such as <code>storage/ stored_bytes</code> and <code>storage/ table_count</code> .</p></td>
<td><p><strong>API services:</strong> <code>bigquery .googleapis.com</code> and <code>bigquerystorage .googleapis.com</code> . Data Access logs for BigQuery Storage API use <code>bigquery .googleapis.com</code> , while Policy Denied logs use <code>bigquerystorage .googleapis.com</code> .</p>
<p><strong>Audited resources:</strong> tables, views, and materialized views in <code>TableService</code> and <code>TableDataService</code> ; and storage read sessions and write streams in <code>BigQueryRead</code> and <code>BigQueryWrite</code> (monitored resources: <code>bigquery_dataset</code> and <code>bigquery_table</code> ).</p>
<p><strong>Audit logs:</strong> Data Access logs using <code>BigQuery AuditMetadata</code> ( <code>TableDataRead</code> and <code>TableDataChange</code> events for table reads, modifications, referenced fields, source job, and BigQuery Storage API stream reads and writes), plus Admin Activity, Data Access, and System Event logs for <code>TableCreation</code> , <code>TableChange</code> , and <code>TableDeletion</code> events, including table Identity and Access Management (IAM) policy changes and table expirations. See <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs">BigQuery audit logs reference</a> .</p></td>
</tr>
<tr class="odd">
<th>Datasets</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-datasets-schemata"><code>SCHEMATA</code></a> : dataset metadata and default expiration</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-datasets-schemata-options"><code>SCHEMATA_ OPTIONS</code></a> : dataset options and labels</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-schemata-replicas"><code>SCHEMATA_ REPLICAS</code></a> : cross-region replication status</li>
</ul></td>
<td><p><strong>API service:</strong> <code>bigquery .googleapis.com</code> .</p>
<p><strong>Audited resources:</strong> datasets, dataset IAM policies, and dataset ACLs in <code>DatasetService</code> and <code>IAMPolicy</code> (monitored resource: <code>bigquery_dataset</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs using <code>BigQuery AuditMetadata</code> ( <code>DatasetCreation</code> , <code>DatasetChange</code> , and <code>DatasetDeletion</code> events), including dataset IAM policy changes in <code>bindingDeltas</code> and ACL updates in <code>accessChanges</code> . See <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs">BigQuery audit logs reference</a> .</p></td>
</tr>
<tr class="even">
<th>Slots and reservations</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-reservations"><code>RESERVATIONS*</code></a> : current reservation configurations</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-reservation-timeline"><code>RESERVATIONS_ TIMELINE*</code></a> : per-minute reservation metadata and autoscale details</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-assignments"><code>ASSIGNMENTS*</code></a> : project, folder, and organization assignments</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-capacity-commitments"><code>CAPACITY_ COMMITMENTS*</code></a> : slot capacity commitments</li>
</ul>
<p><strong>Console:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/admin-resource-charts">Administrative resource charts</a> in the Google Cloud console</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/slot-estimator">Slot estimator</a></li>
</ul>
<p><strong>Metrics:</strong> <a href="https://docs.cloud.google.com/bigquery/docs/reservations-monitoring">Monitoring metrics</a> , such as <code>slots/ allocated</code> and <code>slots/ total_available</code> .</p></td>
<td><p><strong>API service:</strong> <code>bigqueryreservation .googleapis.com</code> for the BigQuery Reservation API.</p>
<p><strong>Audited resources:</strong> reservations, capacity commitments, and reservation assignments in <code>Reservation Service</code> (monitored resource: <code>bigquery_project</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs for creating, modifying, deleting, and listing reservations, capacity commitments, and project or folder assignments. See <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/index-reservation">BigQuery Reservation API audit logging</a> .</p></td>
</tr>
<tr class="odd">
<th>Column-level security and data masking</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-column-field-paths"><code>COLUMN_ FIELD_PATHS</code></a> : nested column paths, policy tags, and data policy assignments</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-columns"><code>COLUMNS</code></a> : column schemas and data types</li>
</ul></td>
<td><p><strong>API services:</strong> <code>datacatalog .googleapis.com</code> for Data Catalog policy tags, <code>bigquerydatapolicy .googleapis.com</code> for the BigQuery Data Policy API, and <code>bigquery .googleapis.com</code> .</p>
<p><strong>Audited resources:</strong> taxonomies and policy tags in <code>PolicyTagManager</code> , data policies in <code>DataPolicyService</code> , and policy-tagged table columns (monitored resources: <code>audited_resource</code> and <code>bigquery_dataset</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs for taxonomy and policy tag management and IAM policy changes ( <a href="https://docs.cloud.google.com/bigquery/docs/auditing-policy-tags">Audit policy tags</a> ); data policy management and grantee updates ( <a href="https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging">BigQuery Data Policy audit logging</a> ); and <code>TableDataRead .fields</code> logs for reads on protected columns ( <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs">BigQuery audit logs reference</a> ).</p></td>
</tr>
<tr class="even">
<th>Routines, including UDFs and stored procedures</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-routines"><code>ROUTINES</code></a> : routine definitions and metadata</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-routine-options"><code>ROUTINE_ OPTIONS</code></a> : routine options</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-parameters"><code>PARAMETERS</code></a> : routine input and output parameters</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-jobs"><code>JOBS*</code></a> : routine execution jobs</li>
</ul></td>
<td><p><strong>API service:</strong> <code>bigquery .googleapis.com</code> .</p>
<p><strong>Audited resources:</strong> user-defined functions (UDFs), table functions, and stored procedures in <code>RoutineService</code> (monitored resources: <code>bigquery_dataset</code> and <code>bigquery_project</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs using <code>BigQuery AuditMetadata</code> ( <code>RoutineCreation</code> , <code>RoutineChange</code> , and <code>RoutineDeletion</code> events), plus child job events for stored procedure runs. See <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs">BigQuery audit logs reference</a> .</p></td>
</tr>
<tr class="odd">
<th>External connections</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-object-privileges"><code>OBJECT_ PRIVILEGES</code></a> : connection privileges</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-jobs"><code>JOBS*</code></a> : federated queries and remote function jobs that use connections</li>
</ul></td>
<td><p><strong>API service:</strong> <code>bigqueryconnection .googleapis.com</code> for the BigQuery Connection API.</p>
<p><strong>Audited resources:</strong> connections and connection IAM policies in <code>Connection Service</code> (monitored resource: <code>audited_resource</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs for connection creation, credential updates, deletion, listing, and IAM policy changes. See <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/index-connection">BigQuery Connection API audit logging</a> .</p></td>
</tr>
<tr class="even">
<th>BigQuery sharing</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-shared-dataset-usage"><code>SHARED_ DATASET_ USAGE</code></a> : subscriber usage of shared dataset tables</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-datasets-schemata-links"><code>SCHEMATA_ LINKS</code></a> : linked datasets and shared resources</li>
</ul>
<p><strong>Dashboard:</strong> <a href="https://docs.cloud.google.com/bigquery/docs/analytics-hub-monitor-listings">sharing usage metrics dashboard</a> .</p></td>
<td><p><strong>API service:</strong> <code>analyticshub .googleapis.com</code> .</p>
<p><strong>Audited resources:</strong> data exchanges, listings, subscriptions, and exchange or listing IAM policies in <code>AnalyticsHub Service</code> (monitored resource: <code>audited_resource</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs for data exchange and listing creation, updates, deletion, IAM policy changes, and subscriber operations. See <a href="https://docs.cloud.google.com/bigquery/docs/analytics-hub-audit-logging">Sharing audit logging</a> .</p></td>
</tr>
<tr class="odd">
<th>BigQuery Data Transfer Service</th>
<td><p><strong>Metrics and logs:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/dts-monitor">Monitoring transfer metrics</a></li>
<li>Operational transfer run logs in Logging under <code>resource.type= "bigquery_dts_config"</code></li>
</ul></td>
<td><p><strong>API service:</strong> <code>bigquerydatatransfer .googleapis.com</code> for the BigQuery Data Transfer Service API.</p>
<p><strong>Audited resources:</strong> transfer configurations, transfer runs, and data sources in <code>DataTransfer Service</code> (monitored resource: <code>audited_resource</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs for creating, updating, deleting, listing, and starting transfer configurations and runs. See <a href="https://docs.cloud.google.com/bigquery/docs/audit-logging">BigQuery Data Transfer Service audit logging</a> .</p></td>
</tr>
<tr class="even">
<th>Lakehouse catalogs and tables</th>
<td><p><strong>Information schema views:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-tables"><code>TABLES</code></a> : table metadata</li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-jobs"><code>JOBS*</code></a> : external object storage query statistics ( <code>metadata_cache_ statistics</code> and <code>object_storage_ stats</code> )</li>
</ul></td>
<td><p><strong>API services:</strong> <code>biglake .googleapis.com</code> and <code>bigquery .googleapis.com</code> .</p>
<p><strong>Audited resources:</strong> metastore catalogs, databases, tables, and partitions in <code>MetastoreService</code> and <code>HiveMetastore Service</code> , and Apache Iceberg catalogs, namespaces, and tables in <code>IcebergCatalog Service</code> (monitored resources: <code>audited_resource</code> and <code>bigquery_dataset</code> ).</p>
<p><strong>Audit logs:</strong> Admin Activity and Data Access logs for catalog, database, namespace, table, partition, and catalog IAM policy operations. See <a href="https://docs.cloud.google.com/bigquery/docs/biglake-audit-logging">Lakehouse audit logging</a> .</p></td>
</tr>
<tr class="odd">
<th>BigQuery Migration Service</th>
<td><p><strong>Status and reports:</strong></p>
<ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/batch-sql-translator">Batch SQL translation</a> job status in the Google Cloud console</li>
<li>Workflow and subtask status in the BigQuery Migration API</li>
<li>Translation summary reports in Cloud Storage</li>
</ul></td>
<td><p><strong>API service:</strong> <code>bigquerymigration .googleapis.com</code> for the BigQuery Migration API.</p>
<p><strong>Audited resources:</strong> migration workflows, migration subtasks, and SQL translation requests in <code>MigrationService</code> and <code>SqlTranslation Service</code> (monitored resource: <code>audited_resource</code> ).</p>
<p><strong>Audit logs:</strong> Data Access logs for creating, starting, listing, viewing, and deleting migration workflows and subtasks, and translating SQL queries. See <a href="https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/audit-logging-bq-migration">BigQuery Migration Service audit logging</a> .</p></td>
</tr>
</tbody>
</table>

## What's next

- To learn how to audit activities related to policy tags, see [Audit policy tags](https://docs.cloud.google.com/bigquery/docs/auditing-policy-tags) .
- To explore audited API methods, resources, and payload definitions, see the [BigQuery audit logs reference](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) .
- To track dependencies and data movement across tables and views, see [Knowledge Catalog overview](https://docs.cloud.google.com/knowledge-catalog/docs/introduction) .
- To monitor query performance and resource utilization, see [Introduction to BigQuery monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring) .
