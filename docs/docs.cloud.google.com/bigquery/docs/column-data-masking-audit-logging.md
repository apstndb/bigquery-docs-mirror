---
name: documents/docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging
uri: https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging
title: BigQuery Data Policy audit logging
description: Review Cloud Audit Logs for the BigQuery Data Policy API (bigquerydatapolicy.googleapis.com) to audit data policy management and grantee changes in BigQuery.
data_source: docs.cloud.google.com
---

# BigQuery Data Policy audit logging

Cloud Audit Logs for BigQuery Data Policy let you track administrative and data-access operations on your resources to help you monitor access and configuration changes. You can query these logs in the Logs Explorer and check which BigQuery Data Policy API methods generate Cloud Audit Logs.

For more information about Cloud Audit Logs, see the following documents:

- [Types of audit logs](https://docs.cloud.google.com/logging/docs/audit#types)
- [Audit log entry structure](https://docs.cloud.google.com/logging/docs/audit#audit_log_entry_structure)
- [Storing and routing audit logs](https://docs.cloud.google.com/logging/docs/audit#storing_and_routing_audit_logs)
- [Cloud Logging pricing summary](https://docs.cloud.google.com/stackdriver/pricing#logs-pricing-summary)
- [Enable Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access)

## Service name

To view the BigQuery Data Policy audit logs, do the following:

1.  In the Google Cloud console, go to the Logs Explorer page:

2.  Copy and paste the following query into the **Query** field of the Logs Explorer, and then click **Run query** .

    ```
    protoPayload.serviceName="bigquerydatapolicy.googleapis.com"
    ```

## Methods by permission type

Each IAM permission has a `type` property, whose value is an enum that can be one of four values: `ADMIN_READ` , `ADMIN_WRITE` , `DATA_READ` , or `DATA_WRITE` . When you call a method, BigQuery Data Policy generates an audit log whose category is dependent on the `type` property of the permission required to perform the method. Methods that require an IAM permission with the `type` property value of `DATA_READ` , `DATA_WRITE` , or `ADMIN_READ` generate [Data Access](https://docs.cloud.google.com/logging/docs/audit#data-access) audit logs. Methods that require an IAM permission with the `type` property value of `ADMIN_WRITE` generate [Admin Activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity) audit logs.

API methods in the following list that are marked with (LRO) are long-running operations (LROs). These methods usually generate two audit log entries: one when the operation starts and another when it ends. For more information see [Audit logs for long-running operations](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#lro) .

| Permission type | Methods                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ADMIN_READ`    | `google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.ListDataPolicies` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.ListDataPolicies` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.ListDataPolicies` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetIamPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.ListDataPolicies`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `ADMIN_WRITE`   | `google.cloud.bigquery.datapolicies.v1.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.RenameDataPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v1.DataPolicyService.UpdateDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.UpdateDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.AddGrantees` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.RemoveGrantees` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v2.DataPolicyService.UpdateDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.AddGrantees` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.CreateDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.DeleteDataPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.RemoveGrantees` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.SetIamPolicy` `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.UpdateDataPolicy` |

## API interface audit logs

For information about how and which permissions are evaluated for each method, see the Identity and Access Management documentation for BigQuery Data Policy.

### `google.cloud.bigquery.datapolicies.v1.DataPolicyService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.datapolicies.v1.DataPolicyService` .

#### `CreateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.CreateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.create - ADMIN_WRITE`
  - `datacatalog.taxonomies.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.CreateDataPolicy"`  

#### `DeleteDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.DeleteDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.DeleteDataPolicy"`  

#### `GetDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetDataPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetDataPolicy"`  

#### `GetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetIamPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.getIamPolicy - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.GetIamPolicy"`  

#### `ListDataPolicies`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.ListDataPolicies`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.ListDataPolicies"`  

#### `RenameDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.RenameDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.RenameDataPolicy"`  

#### `SetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.SetIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.SetIamPolicy"`  

#### `UpdateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1.DataPolicyService.UpdateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1.DataPolicyService.UpdateDataPolicy"`  

### `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService` .

#### `CreateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.CreateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.create - ADMIN_WRITE`
  - `datacatalog.taxonomies.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.CreateDataPolicy"`  

#### `DeleteDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.DeleteDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.DeleteDataPolicy"`  

#### `GetDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetDataPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetDataPolicy"`  

#### `GetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetIamPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.getIamPolicy - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.GetIamPolicy"`  

#### `ListDataPolicies`

- **Method** : `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.ListDataPolicies`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.ListDataPolicies"`  

#### `SetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.SetIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.SetIamPolicy"`  

#### `UpdateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.UpdateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.UpdateDataPolicy"`  

### `google.cloud.bigquery.datapolicies.v2.DataPolicyService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.datapolicies.v2.DataPolicyService` .

#### `AddGrantees`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.AddGrantees`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.AddGrantees"`  

#### `CreateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.CreateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.CreateDataPolicy"`  

#### `DeleteDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.DeleteDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.DeleteDataPolicy"`  

#### `GetDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetDataPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetDataPolicy"`  

#### `GetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetIamPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.getIamPolicy - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.GetIamPolicy"`  

#### `ListDataPolicies`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.ListDataPolicies`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.ListDataPolicies"`  

#### `RemoveGrantees`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.RemoveGrantees`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.RemoveGrantees"`  

#### `SetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.SetIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.SetIamPolicy"`  

#### `UpdateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2.DataPolicyService.UpdateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2.DataPolicyService.UpdateDataPolicy"`  

### `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService` .

#### `AddGrantees`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.AddGrantees`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.AddGrantees"`  

#### `CreateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.CreateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.CreateDataPolicy"`  

#### `DeleteDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.DeleteDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.DeleteDataPolicy"`  

#### `GetDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetDataPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetDataPolicy"`  

#### `GetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetIamPolicy`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.getIamPolicy - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.GetIamPolicy"`  

#### `ListDataPolicies`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.ListDataPolicies`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `bigquery.dataPolicies.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.ListDataPolicies"`  

#### `RemoveGrantees`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.RemoveGrantees`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.RemoveGrantees"`  

#### `SetIamPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.SetIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.SetIamPolicy"`  

#### `UpdateDataPolicy`

- **Method** : `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.UpdateDataPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `bigquery.dataPolicies.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.UpdateDataPolicy"`  

## Methods that don't produce audit logs

A method might not produce audit logs for one or more of the following reasons:

- It is a high volume method involving significant log generation and storage costs.
- It has low auditing value.
- Another audit or platform log already provides method coverage.

The following methods don't produce audit logs:

- `google.cloud.bigquery.datapolicies.v1.DataPolicyService.TestIamPermissions`
- `google.cloud.bigquery.datapolicies.v1beta1.DataPolicyService.TestIamPermissions`
- `google.cloud.bigquery.datapolicies.v2.DataPolicyService.TestIamPermissions`
- `google.cloud.bigquery.datapolicies.v2beta1.DataPolicyService.TestIamPermissions`

## What's next

Cloud Audit Logs for the BigQuery Data Policy API ( `bigquerydatapolicy.googleapis.com` ) record data policy management and grantee changes for security and governance auditing.

- For general BigQuery auditing concepts and telemetry mapping, see [Introduction to auditing data compliance](https://docs.cloud.google.com/bigquery/docs/introduction-audit-workloads) .
- For operational visibility into policy tag and data policy assignments, see the [`INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-column-field-paths) and [Introduction to BigQuery monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring) .
