---
name: documents/docs.cloud.google.com/bigquery/docs/reference/auditlogs
uri: https://docs.cloud.google.com/bigquery/docs/reference/auditlogs
title: BigQuery audit logs reference
description: Reference for BigQuery audit logs, including audited API operations, BigQueryAuditMetadata and AuditLog message formats, log streams, and identity redaction rules.
data_source: docs.cloud.google.com
---

# BigQuery audit logs reference

This reference document describes the audited API operations, message formats ( `BigQueryAuditMetadata` , `AuditData` , and `AuditLog` ), log streams, and caller identity redaction rules for BigQuery.

For conceptual guidance and operational workflows, see the following guides:

- [Introduction to auditing data compliance](https://docs.cloud.google.com/bigquery/docs/introduction-audit-workloads)
- [Audit data access](https://docs.cloud.google.com/bigquery/docs/audit-data-access)
- [Migrate BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration)
- [Troubleshoot BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/troubleshoot-audit-logs)

## View feature-specific audit logs

For audit log details about specific BigQuery features and companion services, see the following guides:

- [Data Policy audit logs](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging)
- [Data Transfer Service audit logs](https://docs.cloud.google.com/bigquery/docs/audit-logging)
- [Sharing audit logs](https://docs.cloud.google.com/bigquery/docs/analytics-hub-audit-logging)
- [BigLake API audit logs](https://docs.cloud.google.com/bigquery/docs/biglake-audit-logging)
- [BigQuery Migration API audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/audit-logging-bq-migration)
- [BigQuery Connection API audit logging](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/index-connection)
- [BigQuery Reservation API audit logging](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/index-reservation)

Cloud Audit Logs for BigQuery let you track administrative and data-access operations on your resources to help you monitor access and configuration changes. You can query these logs in the Logs Explorer and check which BigQuery API methods generate Cloud Audit Logs.

For more information about Cloud Audit Logs, see the following documents:

- [Types of audit logs](https://docs.cloud.google.com/logging/docs/audit#types)
- [Audit log entry structure](https://docs.cloud.google.com/logging/docs/audit#audit_log_entry_structure)
- [Storing and routing audit logs](https://docs.cloud.google.com/logging/docs/audit#storing_and_routing_audit_logs)
- [Cloud Logging pricing summary](https://docs.cloud.google.com/stackdriver/pricing#logs-pricing-summary)

> **Note:** Data Access audit logs for BigQuery are enabled by default and can't be disabled using IAM `AuditConfig` . To exclude these logs from being ingested into Cloud Logging, add an [exclusion filter](https://docs.cloud.google.com/logging/docs/routing/overview#exclusions) to your `_Default` sink (for example, `LOG_ID("cloudaudit.googleapis.com/data_access") AND protoPayload.serviceName="bigquery.googleapis.com"` ).

## Service name

To view the BigQuery audit logs, do the following:

1.  In the Google Cloud console, go to the Logs Explorer page:

2.  Copy and paste the following query into the **Query** field of the Logs Explorer, and then click **Run query** .

    ```
    protoPayload.serviceName="bigquery.googleapis.com"
    ```

## Methods by permission type

> Some BigQuery methods listed under `ADMIN_WRITE` below (including job methods such as `InsertJob` , `Query` , and `CancelJob` , and legacy `tabledataservice.list` ) emit Data Access audit logs. Excluding `cloudaudit.googleapis.com/data_access` in a `_Default` sink also drops those logs.

Each IAM permission has a `type` property, whose value is an enum that can be one of four values: `ADMIN_READ` , `ADMIN_WRITE` , `DATA_READ` , or `DATA_WRITE` . When you call a method, BigQuery generates an audit log whose category is dependent on the `type` property of the permission required to perform the method. Methods that require an IAM permission with the `type` property value of `DATA_READ` , `DATA_WRITE` , or `ADMIN_READ` generate [Data Access](https://docs.cloud.google.com/logging/docs/audit#data-access) audit logs. Methods that require an IAM permission with the `type` property value of `ADMIN_WRITE` generate [Admin Activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity) audit logs.

API methods in the following list that are marked with (LRO) are long-running operations (LROs). These methods usually generate two audit log entries: one when the operation starts and another when it ends. For more information see [Audit logs for long-running operations](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#lro) .

API methods marked with (enabled by default) generate Data Access audit logs automatically and can't be disabled using IAM `AuditConfig` .

| Permission type | Methods                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ADMIN_WRITE`   | `datasetservice.delete` `datasetservice.insert` `datasetservice.update` `google.cloud.bigquery.v2.DatasetService.DeleteDataset` `google.cloud.bigquery.v2.DatasetService.InsertDataset` `google.cloud.bigquery.v2.DatasetService.PatchDataset` `google.cloud.bigquery.v2.DatasetService.UndeleteDataset` `google.cloud.bigquery.v2.JobService.CancelJob` `google.cloud.bigquery.v2.JobService.InsertJob` (LRO) `google.cloud.bigquery.v2.JobService.Query` (LRO) `google.cloud.bigquery.v2.RoutineService.DeleteRoutine` `google.cloud.bigquery.v2.RoutineService.InsertRoutine` `google.cloud.bigquery.v2.RowAccessPolicyService.BatchDeleteRowAccessPolicies` `google.cloud.bigquery.v2.RowAccessPolicyService.CreateRowAccessPolicy` `google.cloud.bigquery.v2.RowAccessPolicyService.DeleteRowAccessPolicy` `google.cloud.bigquery.v2.RowAccessPolicyService.UpdateRowAccessPolicy` `google.cloud.bigquery.v2.TableService.DeleteTable` `google.cloud.bigquery.v2.TableService.InsertTable` `google.cloud.bigquery.v2.TableService.PatchTable` `google.cloud.bigquery.v2.TableService.UpdateTable` `google.iam.v1.IAMPolicy.SetIamPolicy` `jobservice.getqueryresults` `jobservice.insert` `jobservice.query` `tabledataservice.list` `tableservice.delete` `tableservice.insert` `tableservice.update` |
| `DATA_READ`     | `google.cloud.bigquery.v2.JobService.GetQueryResults` (enabled by default) `google.cloud.bigquery.v2.TableDataService.List` (enabled by default)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

## API interface audit logs

For information about how and which permissions are evaluated for each method, see the Identity and Access Management documentation for BigQuery.

### `datasetservice`

The following audit logs are associated with methods belonging to `datasetservice` .

#### `delete`

- **Method** : `datasetservice.delete`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.delete - ADMIN_WRITE`
  - `bigquery.models.delete - ADMIN_WRITE`
  - `bigquery.routines.delete - ADMIN_WRITE`
  - `bigquery.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="datasetservice.delete"`  

#### `insert`

- **Method** : `datasetservice.insert`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="datasetservice.insert"`  

#### `update`

- **Method** : `datasetservice.update`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="datasetservice.update"`  

### `google.cloud.bigquery.v2.DatasetService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.v2.DatasetService` .

#### `DeleteDataset`

- **Method** : `google.cloud.bigquery.v2.DatasetService.DeleteDataset`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.DatasetService.DeleteDataset"`  

#### `InsertDataset`

- **Method** : `google.cloud.bigquery.v2.DatasetService.InsertDataset`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.DatasetService.InsertDataset"`  

#### `PatchDataset`

- **Method** : `google.cloud.bigquery.v2.DatasetService.PatchDataset`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.DatasetService.PatchDataset"`  

#### `UndeleteDataset`

- **Method** : `google.cloud.bigquery.v2.DatasetService.UndeleteDataset`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.create - ADMIN_WRITE`
  - `bigquery.datasets.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.DatasetService.UndeleteDataset"`  

#### `UpdateDataset`

- **Method** : `google.cloud.bigquery.v2.DatasetService.UpdateDataset`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.DatasetService.UpdateDataset"`  

### `google.cloud.bigquery.v2.JobService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.v2.JobService` .

#### `CancelJob`

- **Method** : `google.cloud.bigquery.v2.JobService.CancelJob`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
  - `bigquery.jobs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.JobService.CancelJob"`  

#### `DeleteJob`

- **Method** : `google.cloud.bigquery.v2.JobService.DeleteJob`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.JobService.DeleteJob"`  

#### `GetQueryResults`

- **Method** : `google.cloud.bigquery.v2.JobService.GetQueryResults`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.JobService.GetQueryResults"`  

#### `InsertJob`

- **Method** : `google.cloud.bigquery.v2.JobService.InsertJob`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
  - `bigquery.tables.updateData - DATA_WRITE`
- **Method is a long-running or streaming operation** : [**Long-running operation**](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#lro)  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.JobService.InsertJob"`  

#### `Query`

- **Method** : `google.cloud.bigquery.v2.JobService.Query`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : [**Long-running operation**](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#lro)  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.JobService.Query"`  

### `google.cloud.bigquery.v2.ModelService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.v2.ModelService` .

#### `DeleteModel`

- **Method** : `google.cloud.bigquery.v2.ModelService.DeleteModel`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.ModelService.DeleteModel"`  

#### `PatchModel`

- **Method** : `google.cloud.bigquery.v2.ModelService.PatchModel`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.ModelService.PatchModel"`  

### `google.cloud.bigquery.v2.RoutineService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.v2.RoutineService` .

#### `DeleteRoutine`

- **Method** : `google.cloud.bigquery.v2.RoutineService.DeleteRoutine`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.routines.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.RoutineService.DeleteRoutine"`  

#### `InsertRoutine`

- **Method** : `google.cloud.bigquery.v2.RoutineService.InsertRoutine`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.routines.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.RoutineService.InsertRoutine"`  

#### `UpdateRoutine`

- **Method** : `google.cloud.bigquery.v2.RoutineService.UpdateRoutine`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.routines.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.RoutineService.UpdateRoutine"`  

### `google.cloud.bigquery.v2.RowAccessPolicyService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.v2.RowAccessPolicyService` .

#### `BatchDeleteRowAccessPolicies`

- **Method** : `google.cloud.bigquery.v2.RowAccessPolicyService.BatchDeleteRowAccessPolicies`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.rowAccessPolicies.delete - ADMIN_WRITE`
  - `bigquery.rowAccessPolicies.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.RowAccessPolicyService.BatchDeleteRowAccessPolicies"`  

#### `CreateRowAccessPolicy`

- **Method** : `google.cloud.bigquery.v2.RowAccessPolicyService.CreateRowAccessPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.rowAccessPolicies.create - ADMIN_WRITE`
  - `bigquery.rowAccessPolicies.setIamPolicy - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.RowAccessPolicyService.CreateRowAccessPolicy"`  

#### `DeleteRowAccessPolicy`

- **Method** : `google.cloud.bigquery.v2.RowAccessPolicyService.DeleteRowAccessPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.rowAccessPolicies.delete - ADMIN_WRITE`
  - `bigquery.rowAccessPolicies.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.RowAccessPolicyService.DeleteRowAccessPolicy"`  

#### `UpdateRowAccessPolicy`

- **Method** : `google.cloud.bigquery.v2.RowAccessPolicyService.UpdateRowAccessPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.rowAccessPolicies.setIamPolicy - ADMIN_WRITE`
  - `bigquery.rowAccessPolicies.update - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.RowAccessPolicyService.UpdateRowAccessPolicy"`  

### `google.cloud.bigquery.v2.TableDataService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.v2.TableDataService` .

#### `List`

- **Method** : `google.cloud.bigquery.v2.TableDataService.List`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.TableDataService.List"`  

### `google.cloud.bigquery.v2.TableService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.v2.TableService` .

#### `DeleteTable`

- **Method** : `google.cloud.bigquery.v2.TableService.DeleteTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.TableService.DeleteTable"`  

#### `InsertTable`

- **Method** : `google.cloud.bigquery.v2.TableService.InsertTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.TableService.InsertTable"`  

#### `PatchTable`

- **Method** : `google.cloud.bigquery.v2.TableService.PatchTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.TableService.PatchTable"`  

#### `UpdateTable`

- **Method** : `google.cloud.bigquery.v2.TableService.UpdateTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.v2.TableService.UpdateTable"`  

### `google.iam.v1.IAMPolicy`

The following audit logs are associated with methods belonging to `google.iam.v1.IAMPolicy` .

#### `SetIamPolicy`

- **Method** : `google.iam.v1.IAMPolicy.SetIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.datasets.update - ADMIN_WRITE`
  - `bigquery.tables.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.iam.v1.IAMPolicy.SetIamPolicy"`  

### `jobservice`

The following audit logs are associated with methods belonging to `jobservice` .

#### `cancel`

- **Method** : `jobservice.cancel`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="jobservice.cancel"`  

#### `getqueryresults`

- **Method** : `jobservice.getqueryresults`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="jobservice.getqueryresults"`  

#### `insert`

- **Method** : `jobservice.insert`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
  - `bigquery.tables.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
  - `bigquery.tables.update - ADMIN_WRITE`
  - `bigquery.tables.updateData - DATA_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="jobservice.insert"`  

#### `jobcompleted`

- **Method** : `jobservice.jobcompleted`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="jobservice.jobcompleted"`  

#### `query`

- **Method** : `jobservice.query`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="jobservice.query"`  

### `tabledataservice`

The following audit logs are associated with methods belonging to `tabledataservice` .

#### `list`

- **Method** : `tabledataservice.list`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `bigquery.jobs.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="tabledataservice.list"`  

### `tableservice`

The following audit logs are associated with methods belonging to `tableservice` .

#### `delete`

- **Method** : `tableservice.delete`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="tableservice.delete"`  

#### `insert`

- **Method** : `tableservice.insert`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="tableservice.insert"`  

#### `update`

- **Method** : `tableservice.update`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.tables.delete - ADMIN_WRITE`
  - `bigquery.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="tableservice.update"`  

## System events

System Event audit logs are generated by GCP systems, not direct user action. For more information, see [System Event audit logs](https://docs.cloud.google.com/logging/docs/audit#system-event) .

| Method Name          | Filter For This Event                            | Notes |
|----------------------|--------------------------------------------------|-------|
| InternalTableExpired | `protoPayload.methodName="InternalTableExpired"` |       |

## Methods that don't produce audit logs

A method might not produce audit logs for one or more of the following reasons:

- It is a high volume method involving significant log generation and storage costs.
- It has low auditing value.
- Another audit or platform log already provides method coverage.

The following methods don't produce audit logs:

- `google.cloud.bigquery.v2.DatasetService.GetDataset`
- `google.cloud.bigquery.v2.DatasetService.ListDatasets`
- `google.cloud.bigquery.v2.JobService.GetJob`
- `google.cloud.bigquery.v2.JobService.ListJobs`
- `google.cloud.bigquery.v2.ModelService.GetModel`
- `google.cloud.bigquery.v2.ModelService.ListModels`
- `google.cloud.bigquery.v2.ProjectService.GetServiceAccount`
- `google.cloud.bigquery.v2.ProjectService.ListProjects`
- `google.cloud.bigquery.v2.RoutineService.GetRoutine`
- `google.cloud.bigquery.v2.RoutineService.ListRoutines`
- `google.cloud.bigquery.v2.RowAccessPolicyService.GetRowAccessPolicy`
- `google.cloud.bigquery.v2.RowAccessPolicyService.ListRowAccessPolicies`
- `google.cloud.bigquery.v2.TableDataService.InsertAll`
- `google.cloud.bigquery.v2.TableService.GetTable`
- `google.cloud.bigquery.v2.TableService.ListTables`
- `google.iam.v1.IAMPolicy.GetIamPolicy`

## Message formats

BigQuery provides two primary message formats for audit logs:

- **`BigQueryAuditMetadata` (newer format)** : provides fine-grained, structured JSON records of events and resource interactions in the `protoPayload.metadata` field. It reports dataset and table modifications, job lifecycle transitions, table and column data access, and scheduled table expiration. The `resource.type` is set to either `bigquery_project` (for jobs and project-level actions) or `bigquery_dataset` (for dataset and table operations). Google recommends using `BigQueryAuditMetadata` for all new auditing workflows.
- **`AuditData` (older format)** : reports request and response payloads in the `protoPayload.serviceData` field, with `resource.type` set to `bigquery_resource` . The `AuditData` format is retained for backwards compatibility but is not populated for newer BigQuery features.

For a detailed migration guide and side-by-side filter and query comparisons, see [Migrate BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/migration) .

### BigQueryAuditMetadata format

You can find [`BigQueryAuditMetadata`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata) details in the `protoPayload.metadata` submessage of the Cloud Logging [`LogEntry`](https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry) message. In `BigQueryAuditMetadata` messages, `protoPayload.serviceData` isn't populated, and fields are mapped as follows:

- `resource.type` is set to one of the following values:
  - `bigquery_dataset` for operations on datasets, such as `google.cloud.bigquery.v2.DatasetService.*` , with `resource.labels.dataset_id` set to the encapsulating dataset.
  - `bigquery_project` for all other called methods, such as jobs, with `resource.labels.location` set to the location of the job.
- `protoPayload.methodName` is set to one of the following values:
  - `google.cloud.bigquery.v2.TableService.InsertTable`
  - `google.cloud.bigquery.v2.TableService.UpdateTable`
  - `google.cloud.bigquery.v2.TableService.PatchTable`
  - `google.cloud.bigquery.v2.TableService.DeleteTable`
  - `google.cloud.bigquery.v2.DatasetService.InsertDataset`
  - `google.cloud.bigquery.v2.DatasetService.UpdateDataset`
  - `google.cloud.bigquery.v2.DatasetService.PatchDataset`
  - `google.cloud.bigquery.v2.DatasetService.DeleteDataset`
  - `google.cloud.bigquery.v2.TableDataService.List`
  - `google.cloud.bigquery.v2.JobService.InsertJob`
  - `google.cloud.bigquery.v2.JobService.Query`
  - `google.cloud.bigquery.v2.JobService.GetQueryResults`
  - `InternalTableExpired`
- `protoPayload.resourceName` contains the URI for the referenced resource. For example, a table created by using an insert job reports the resource URI of the table rather than the job identifier.
- `protoPayload.authorizationInfo` only includes information relevant to the specific event.

### AuditLog format

[BigQuery Storage API](https://docs.cloud.google.com/bigquery/docs/reference/storage) uses the [`AuditLog`](https://docs.cloud.google.com/logging/docs/reference/audit/auditlog/rest/Shared.Types/AuditLog) format when reporting requests, with `resource.type` set to the following values:

- `bigquery_dataset` for `CreateReadSession`
- `bigquery_table` for `ReadRows` , `SplitReadStream` , and `AppendRows`

Cloud Audit Logs for BigQuery Storage API let you track administrative and data-access operations on your resources to help you monitor access and configuration changes. You can query these logs in the Logs Explorer and check which BigQuery Storage API API methods generate Cloud Audit Logs.

For more information about Cloud Audit Logs, see the following documents:

- [Types of audit logs](https://docs.cloud.google.com/logging/docs/audit#types)
- [Audit log entry structure](https://docs.cloud.google.com/logging/docs/audit#audit_log_entry_structure)
- [Storing and routing audit logs](https://docs.cloud.google.com/logging/docs/audit#storing_and_routing_audit_logs)
- [Cloud Logging pricing summary](https://docs.cloud.google.com/stackdriver/pricing#logs-pricing-summary)
- [Enable Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access)

## Notes

Data Access audit logs for BigQuery Storage API are enabled by default and can't be disabled using IAM `AuditConfig` . They use the service name `bigquery.googleapis.com` ( `protoPayload.serviceName="bigquery.googleapis.com"` ), while Policy Denied audit logs use `bigquerystorage.googleapis.com` . To exclude only BigQuery Storage API Data Access audit logs from Cloud Logging, add an [exclusion filter](https://docs.cloud.google.com/logging/docs/routing/overview#exclusions) to your `_Default` sink matching `LOG_ID("cloudaudit.googleapis.com/data_access") AND protoPayload.serviceName="bigquery.googleapis.com" AND protoPayload.methodName:"google.cloud.bigquery.storage."` .

## Service name

To view the BigQuery Storage API audit logs, do the following:

1.  In the Google Cloud console, go to the Logs Explorer page:

2.  Copy and paste the following query into the **Query** field of the Logs Explorer, and then click **Run query** .

    ```
    protoPayload.serviceName="bigquerystorage.googleapis.com"
    ```

## Methods by permission type

Each IAM permission has a `type` property, whose value is an enum that can be one of four values: `ADMIN_READ` , `ADMIN_WRITE` , `DATA_READ` , or `DATA_WRITE` . When you call a method, BigQuery Storage API generates an audit log whose category is dependent on the `type` property of the permission required to perform the method. Methods that require an IAM permission with the `type` property value of `DATA_READ` , `DATA_WRITE` , or `ADMIN_READ` generate [Data Access](https://docs.cloud.google.com/logging/docs/audit#data-access) audit logs. Methods that require an IAM permission with the `type` property value of `ADMIN_WRITE` generate [Admin Activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity) audit logs.

API methods in the following list that are marked with (LRO) are long-running operations (LROs). These methods usually generate two audit log entries: one when the operation starts and another when it ends. For more information see [Audit logs for long-running operations](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#lro) .

| Permission type | Methods                                                                                                                                                                                                                                                                                                                                 |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ADMIN_WRITE`   | `google.cloud.bigquery.storage.v1.BigQueryRead.CreateReadSession` `google.cloud.bigquery.storage.v1.BigQueryRead.SplitReadStream` `google.cloud.bigquery.storage.v1beta1.BigQueryStorage.CreateReadSession` `google.cloud.bigquery.storage.v1beta2.BigQueryRead.CreateReadSession`                                                      |
| `DATA_READ`     | `google.cloud.bigquery.storage.v1.BigQueryRead.ReadRows`                                                                                                                                                                                                                                                                                |
| `DATA_WRITE`    | `google.cloud.bigquery.storage.v1.BigQueryWrite.AppendRows` `google.cloud.bigquery.storage.v1.BigQueryWrite.BatchCommitWriteStreams` `google.cloud.bigquery.storage.v1.BigQueryWrite.CreateWriteStream` `google.cloud.bigquery.storage.v1.BigQueryWrite.FinalizeWriteStream` `google.cloud.bigquery.storage.v1.BigQueryWrite.FlushRows` |

## API interface audit logs

For information about how and which permissions are evaluated for each method, see the [Identity and Access Management documentation](https://docs.cloud.google.com/bigquery/docs/access-control) for BigQuery Storage API.

### `google.cloud.bigquery.storage.v1.BigQueryRead`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.storage.v1.BigQueryRead` .

#### `CreateReadSession`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryRead.CreateReadSession`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.readsessions.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryRead.CreateReadSession"`  

#### `ReadRows`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryRead.ReadRows`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.readsessions.getData - DATA_READ`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : [**Streaming RPC**](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#streaming)  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryRead.ReadRows"`  

#### `SplitReadStream`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryRead.SplitReadStream`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.readsessions.update - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryRead.SplitReadStream"`  

### `google.cloud.bigquery.storage.v1.BigQueryWrite`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.storage.v1.BigQueryWrite` .

#### `AppendRows`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryWrite.AppendRows`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.tables.updateData - DATA_WRITE`
- **Method is a long-running or streaming operation** : [**Streaming RPC**](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#streaming)  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryWrite.AppendRows"`  

#### `BatchCommitWriteStreams`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryWrite.BatchCommitWriteStreams`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.tables.updateData - DATA_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryWrite.BatchCommitWriteStreams"`  

#### `CreateWriteStream`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryWrite.CreateWriteStream`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.tables.updateData - DATA_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryWrite.CreateWriteStream"`  

#### `FinalizeWriteStream`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryWrite.FinalizeWriteStream`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.tables.updateData - DATA_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryWrite.FinalizeWriteStream"`  

#### `FlushRows`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryWrite.FlushRows`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.tables.updateData - DATA_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryWrite.FlushRows"`  

#### `GetWriteStream`

- **Method** : `google.cloud.bigquery.storage.v1.BigQueryWrite.GetWriteStream`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1.BigQueryWrite.GetWriteStream"`  

### `google.cloud.bigquery.storage.v1beta1.BigQueryStorage`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.storage.v1beta1.BigQueryStorage` .

#### `CreateReadSession`

- **Method** : `google.cloud.bigquery.storage.v1beta1.BigQueryStorage.CreateReadSession`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.readsessions.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1beta1.BigQueryStorage.CreateReadSession"`  

### `google.cloud.bigquery.storage.v1beta2.BigQueryRead`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.storage.v1beta2.BigQueryRead` .

#### `CreateReadSession`

- **Method** : `google.cloud.bigquery.storage.v1beta2.BigQueryRead.CreateReadSession`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.readsessions.create - ADMIN_WRITE`
  - `bigquery.tables.getData - DATA_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.storage.v1beta2.BigQueryRead.CreateReadSession"`  

## Methods that don't produce audit logs

A method might not produce audit logs for one or more of the following reasons:

- It is a high volume method involving significant log generation and storage costs.
- It has low auditing value.
- Another audit or platform log already provides method coverage.

The following methods don't produce audit logs:

- `google.cloud.bigquery.storage.v1beta1.BigQueryStorage.BatchCreateReadSessionStreams`
- `google.cloud.bigquery.storage.v1beta1.BigQueryStorage.FinalizeStream`
- `google.cloud.bigquery.storage.v1beta1.BigQueryStorage.ReadRows`
- `google.cloud.bigquery.storage.v1beta1.BigQueryStorage.SplitReadStream`
- `google.cloud.bigquery.storage.v1beta2.BigQueryRead.ReadRows`
- `google.cloud.bigquery.storage.v1beta2.BigQueryRead.SplitReadStream`
- `google.cloud.bigquery.storage.v1beta2.BigQueryWrite.BatchCommitWriteStreams`
- `google.cloud.bigquery.storage.v1beta2.BigQueryWrite.CreateWriteStream`
- `google.cloud.bigquery.storage.v1beta2.BigQueryWrite.FinalizeWriteStream`
- `google.cloud.bigquery.storage.v1beta2.BigQueryWrite.FlushRows`
- `google.cloud.bigquery.storage.v1beta2.BigQueryWrite.GetWriteStream`

## Mapping audit entries to log streams

Audit logs are organized into the following three streams. For more information about the streams, see the [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit) documentation.

- Data access
- System event
- Admin activity

### Data access (data_access)

The `data_access` stream contains entries about jobs by using the `JobInsertion` and `JobChange` events and about table data modifications by using the `TableDataChange` and `TableDataRead` events. `TableDataChange` and `TableDataRead` events have a `resource.type` value of `bigquery_dataset` .

For example, when a load job appends data to a table, the `data_access` stream adds a `TableDataChange` event. A `TableDataRead` event indicates when a consumer reads a table.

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

### System event (system_event)

You can set an expiration time on tables to remove them at a specified time. The `system_event` stream reports a `TableDeletion` event when the table expires and is removed.

### Admin activity (activity)

The main `activity` stream reports all remaining activities and events such as table and dataset creation.

## Visibility and access control

BigQuery audit logs can include information that users might consider sensitive, such as SQL text, schema definitions, and identifiers for resources such as table and datasets. For information about managing access to this information, see the Cloud Logging [access control documentation](https://docs.cloud.google.com/logging/docs/access-control) .

When a query evaluates the [`SECURE_CONTEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/security_functions#secure_context) function (Preview), Data Access audit logs record the parameter keys and values in the [`secureContextValues`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata#BigQueryAuditMetadata.SecureContextValue) field, even though BigQuery omits `secureContext` from job metadata and [`INFORMATION_SCHEMA.JOBS*`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) views. If you pass sensitive attributes in `secureContext` , restrict access to Data Access audit logs.

## Caller identities and resource names

Audit logging doesn't redact the caller's identity and IP addresses for any access that succeeds or for any write operation.

For read-only operations that fail with a "permission denied" error, Audit logging performs the following tests:

- Is the caller in the same organization as the resource being logged?
- Is the caller a service account?

If the response to any test is true, then Audit logging doesn't redact the caller's identity and IP addresses. If the response to all tests is false, then Audit logging redacts the identity and IP addresses.

For cross-project access, there are additional rules that apply:

- The billing project must be the project that sends the request, and the data project must be the project whose resources are also accessed during the job. For example, a query job in a billing project reads some table data from the data project.

- The billing project resource ID is redacted from the data project log unless the projects have the same domain associated with them or are in the same organization.

- Identities and caller IP addresses are not redacted from the data project log if either one of the preceding conditions apply or the billing project and the data project are in the same organization and the billing project already includes the identity and caller IP address.

## Audit data access

For instructions on routing BigQuery audit logs to BigQuery with Cloud Logging sinks and querying the `protopayload_auditlog.metadataJson` column with GoogleSQL, see [Audit data access](https://docs.cloud.google.com/bigquery/docs/audit-data-access) .

## Troubleshooting

For information about resolving common audit logging issues, such as truncated log entries, missing `serviceData` , or identifying duplicate concurrent queries, see [Troubleshoot BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/troubleshoot-audit-logs) .
