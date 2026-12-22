---
name: documents/docs.cloud.google.com/bigquery/docs/biglake-audit-logging
uri: https://docs.cloud.google.com/bigquery/docs/biglake-audit-logging
title: Lakehouse audit logging
description: Review Cloud Audit Logs for the Lakehouse API (biglake.googleapis.com) to audit metastore catalogs, tables, and access policies.
data_source: docs.cloud.google.com
---

# Lakehouse audit logging

Cloud Audit Logs for Lakehouse let you track administrative and data-access operations on your resources to help you monitor access and configuration changes. You can query these logs in the Logs Explorer and check which Lakehouse API methods generate Cloud Audit Logs.

For more information about Cloud Audit Logs, see the following documents:

- [Types of audit logs](https://docs.cloud.google.com/logging/docs/audit#types)
- [Audit log entry structure](https://docs.cloud.google.com/logging/docs/audit#audit_log_entry_structure)
- [Storing and routing audit logs](https://docs.cloud.google.com/logging/docs/audit#storing_and_routing_audit_logs)
- [Cloud Logging pricing summary](https://docs.cloud.google.com/stackdriver/pricing#logs-pricing-summary)
- [Enable Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access)

## Service name

To view the Lakehouse audit logs, do the following:

1.  In the Google Cloud console, go to the Logs Explorer page:

2.  Copy and paste the following query into the **Query** field of the Logs Explorer, and then click **Run query** .

    ```
    protoPayload.serviceName="biglake.googleapis.com"
    ```

## Methods by permission type

Each IAM permission has a `type` property, whose value is an enum that can be one of four values: `ADMIN_READ` , `ADMIN_WRITE` , `DATA_READ` , or `DATA_WRITE` . When you call a method, Lakehouse generates an audit log whose category is dependent on the `type` property of the permission required to perform the method. Methods that require an IAM permission with the `type` property value of `DATA_READ` , `DATA_WRITE` , or `ADMIN_READ` generate [Data Access](https://docs.cloud.google.com/logging/docs/audit#data-access) audit logs. Methods that require an IAM permission with the `type` property value of `ADMIN_WRITE` generate [Admin Activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity) audit logs.

API methods in the following list that are marked with (LRO) are long-running operations (LROs). These methods usually generate two audit log entries: one when the operation starts and another when it ends. For more information see [Audit logs for long-running operations](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#lro) .

| Permission type | Methods                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ADMIN_READ`    | `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveTable` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveCatalogs` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveDatabases` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveTables` `google.cloud.biglake.hive.v1.HiveMetastoreService.ListPartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveCatalogs` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveDatabases` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListPartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveCatalogs` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveDatabases` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListPartitions` `google.cloud.biglake.v1.IcebergCatalogService.GetIcebergCatalogConfig` `google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergCatalogConfig` `google.cloud.bigquery.biglake.v1.MetastoreService.GetCatalog` `google.cloud.bigquery.biglake.v1.MetastoreService.GetDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.GetTable` `google.cloud.bigquery.biglake.v1.MetastoreService.ListCatalogs` `google.cloud.bigquery.biglake.v1.MetastoreService.ListDatabases` `google.cloud.bigquery.biglake.v1.MetastoreService.ListTables` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetCatalog` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListCatalogs` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListDatabases` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListLocks` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListTables`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `ADMIN_WRITE`   | `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchCreatePartitions` `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchDeletePartitions` `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchUpdatePartitions` `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveTable` `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveTable` `google.cloud.biglake.hive.v1.HiveMetastoreService.FailoverHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveCatalog` `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveDatabase` `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchCreatePartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchDeletePartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchUpdatePartitions` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.FailoverHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveTable` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveTables` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveCatalog` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveDatabase` `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchCreatePartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchDeletePartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchUpdatePartitions` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveTable` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.FailoverHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveTables` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveCatalog` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveDatabase` `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveTable` `google.cloud.biglake.v1.DataProductSharingService.PublishDataProduct` `google.cloud.biglake.v1.DataProductSharingService.UnpublishDataProduct` `google.cloud.biglake.v1.DeltaSharingService.CreateDeltaSharingCatalog` `google.cloud.biglake.v1.DeltaSharingService.DeleteDeltaSharingCatalog` `google.cloud.biglake.v1.DeltaSharingService.UpdateDeltaSharingCatalog` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergCatalogIamPolicy` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergNamespaceIamPolicy` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergTableIamPolicy` `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergViewIamPolicy` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergCatalog` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergNamespace` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergTable` `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergView` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergCatalog` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergNamespace` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergTable` `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergView` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergCatalog` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergNamespace` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergTable` `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergView` `google.cloud.biglake.v1alpha.DataProductSharingService.PublishDataProduct` `google.cloud.biglake.v1alpha.DataProductSharingService.UnpublishDataProduct` `google.cloud.biglake.v1alpha.DeltaSharingService.CreateDeltaSharingCatalog` `google.cloud.biglake.v1alpha.DeltaSharingService.DeleteDeltaSharingCatalog` `google.cloud.biglake.v1alpha.DeltaSharingService.UpdateDeltaSharingCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergNamespace` `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergTable` `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergNamespace` `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergTable` `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergCatalog` `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergNamespace` `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergCatalog` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergNamespace` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergView` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergCatalog` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergNamespace` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergView` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergCatalog` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergNamespace` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergTable` `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergView` `google.cloud.bigquery.biglake.v1.MetastoreService.CreateCatalog` `google.cloud.bigquery.biglake.v1.MetastoreService.CreateDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.CreateTable` `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteCatalog` `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteTable` `google.cloud.bigquery.biglake.v1.MetastoreService.RenameTable` `google.cloud.bigquery.biglake.v1.MetastoreService.UpdateDatabase` `google.cloud.bigquery.biglake.v1.MetastoreService.UpdateTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CheckLock` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateCatalog` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateLock` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteCatalog` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteLock` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.RenameTable` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateDatabase` `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateTable` |

## API interface audit logs

For information about how and which permissions are evaluated for each method, see the Identity and Access Management documentation for Lakehouse.

### `google.cloud.biglake.hive.v1.HiveMetastoreService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.hive.v1.HiveMetastoreService` .

#### `BatchCreatePartitions`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchCreatePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.createPartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.BatchCreatePartitions"`  

#### `BatchDeletePartitions`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchDeletePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.deletePartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.BatchDeletePartitions"`  

#### `BatchUpdatePartitions`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.BatchUpdatePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.updatePartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.BatchUpdatePartitions"`  

#### `CreateHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveCatalog"`  

#### `CreateHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveDatabase"`  

#### `CreateHiveTable`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.CreateHiveTable"`  

#### `DeleteHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveCatalog"`  

#### `DeleteHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveDatabase"`  

#### `DeleteHiveTable`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.DeleteHiveTable"`  

#### `FailoverHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.FailoverHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.FailoverHiveCatalog"`  

#### `GetHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveCatalog`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveCatalog"`  

#### `GetHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveDatabase`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.namespaces.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveDatabase"`  

#### `GetHiveTable`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveTable`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.GetHiveTable"`  

#### `ListHiveCatalogs`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveCatalogs`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveCatalogs"`  

#### `ListHiveDatabases`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveDatabases`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.namespaces.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveDatabases"`  

#### `ListHiveTables`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveTables`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.ListHiveTables"`  

#### `ListPartitions`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.ListPartitions`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.listPartitions - ADMIN_READ`
- **Method is a long-running or streaming operation** : [**Streaming RPC**](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#streaming)  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.ListPartitions"`  

#### `UpdateHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveCatalog"`  

#### `UpdateHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveDatabase"`  

#### `UpdateHiveTable`

- **Method** : `google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1.HiveMetastoreService.UpdateHiveTable"`  

### `google.cloud.biglake.hive.v1alpha.HiveMetastoreService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.hive.v1alpha.HiveMetastoreService` .

#### `BatchCreatePartitions`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchCreatePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.createPartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchCreatePartitions"`  

#### `BatchDeletePartitions`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchDeletePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.deletePartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchDeletePartitions"`  

#### `BatchUpdatePartitions`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchUpdatePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.updatePartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.BatchUpdatePartitions"`  

#### `CreateHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveCatalog"`  

#### `CreateHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveDatabase"`  

#### `CreateHiveTable`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.CreateHiveTable"`  

#### `DeleteHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveCatalog"`  

#### `DeleteHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveDatabase"`  

#### `DeleteHiveTable`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.DeleteHiveTable"`  

#### `FailoverHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.FailoverHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.FailoverHiveCatalog"`  

#### `GetHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.get - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveCatalog"`  

#### `GetHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveDatabase`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.namespaces.get - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveDatabase"`  

#### `GetHiveTable`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveTable`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.get - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.GetHiveTable"`  

#### `ListHiveCatalogs`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveCatalogs`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveCatalogs"`  

#### `ListHiveDatabases`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveDatabases`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveDatabases"`  

#### `ListHiveTables`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveTables`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.list - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListHiveTables"`  

#### `ListPartitions`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListPartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.listPartitions - ADMIN_READ`
- **Method is a long-running or streaming operation** : [**Streaming RPC**](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#streaming)  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.ListPartitions"`  

#### `UpdateHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveCatalog"`  

#### `UpdateHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveDatabase"`  

#### `UpdateHiveTable`

- **Method** : `google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1alpha.HiveMetastoreService.UpdateHiveTable"`  

### `google.cloud.biglake.hive.v1beta.HiveMetastoreService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.hive.v1beta.HiveMetastoreService` .

#### `BatchCreatePartitions`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchCreatePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.createPartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchCreatePartitions"`  

#### `BatchDeletePartitions`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchDeletePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.deletePartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchDeletePartitions"`  

#### `BatchUpdatePartitions`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchUpdatePartitions`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.updatePartitions - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.BatchUpdatePartitions"`  

#### `CreateHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveCatalog"`  

#### `CreateHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveDatabase"`  

#### `CreateHiveTable`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.CreateHiveTable"`  

#### `DeleteHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveCatalog"`  

#### `DeleteHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveDatabase"`  

#### `DeleteHiveTable`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.DeleteHiveTable"`  

#### `FailoverHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.FailoverHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.FailoverHiveCatalog"`  

#### `GetHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveCatalog`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.get - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveCatalog"`  

#### `GetHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveDatabase`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.namespaces.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveDatabase"`  

#### `GetHiveTable`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveTable`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.GetHiveTable"`  

#### `ListHiveCatalogs`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveCatalogs`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveCatalogs"`  

#### `ListHiveDatabases`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveDatabases`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.namespaces.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveDatabases"`  

#### `ListHiveTables`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveTables`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.list - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListHiveTables"`  

#### `ListPartitions`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListPartitions`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.listPartitions - ADMIN_READ`
- **Method is a long-running or streaming operation** : [**Streaming RPC**](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#streaming)  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.ListPartitions"`  

#### `UpdateHiveCatalog`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveCatalog"`  

#### `UpdateHiveDatabase`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveDatabase"`  

#### `UpdateHiveTable`

- **Method** : `google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.hive.v1beta.HiveMetastoreService.UpdateHiveTable"`  

### `google.cloud.biglake.v1.DataProductSharingService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1.DataProductSharingService` .

#### `PublishDataProduct`

- **Method** : `google.cloud.biglake.v1.DataProductSharingService.PublishDataProduct`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.DataProductSharingService.PublishDataProduct"`  

#### `UnpublishDataProduct`

- **Method** : `google.cloud.biglake.v1.DataProductSharingService.UnpublishDataProduct`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.DataProductSharingService.UnpublishDataProduct"`  

### `google.cloud.biglake.v1.DeltaSharingService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1.DeltaSharingService` .

#### `CreateDeltaSharingCatalog`

- **Method** : `google.cloud.biglake.v1.DeltaSharingService.CreateDeltaSharingCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.DeltaSharingService.CreateDeltaSharingCatalog"`  

#### `DeleteDeltaSharingCatalog`

- **Method** : `google.cloud.biglake.v1.DeltaSharingService.DeleteDeltaSharingCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.DeltaSharingService.DeleteDeltaSharingCatalog"`  

#### `UpdateDeltaSharingCatalog`

- **Method** : `google.cloud.biglake.v1.DeltaSharingService.UpdateDeltaSharingCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.DeltaSharingService.UpdateDeltaSharingCatalog"`  

### `google.cloud.biglake.v1.IcebergCatalogIamService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1.IcebergCatalogIamService` .

#### `SetIcebergCatalogIamPolicy`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergCatalogIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergCatalogIamPolicy"`  

#### `SetIcebergNamespaceIamPolicy`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergNamespaceIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergNamespaceIamPolicy"`  

#### `SetIcebergTableIamPolicy`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergTableIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergTableIamPolicy"`  

#### `SetIcebergViewIamPolicy`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergViewIamPolicy`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.views.setIamPolicy - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogIamService.SetIcebergViewIamPolicy"`  

### `google.cloud.biglake.v1.IcebergCatalogService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1.IcebergCatalogService` .

#### `CreateIcebergCatalog`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergCatalog"`  

#### `CreateIcebergNamespace`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergNamespace"`  

#### `CreateIcebergTable`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergTable"`  

#### `CreateIcebergView`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergView`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.views.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.CreateIcebergView"`  

#### `DeleteIcebergCatalog`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergCatalog"`  

#### `DeleteIcebergNamespace`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergNamespace"`  

#### `DeleteIcebergTable`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergTable"`  

#### `DeleteIcebergView`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergView`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.views.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.DeleteIcebergView"`  

#### `GetIcebergCatalogConfig`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.GetIcebergCatalogConfig`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.GetIcebergCatalogConfig"`  

#### `UpdateIcebergCatalog`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergCatalog"`  

#### `UpdateIcebergNamespace`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergNamespace"`  

#### `UpdateIcebergTable`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergTable"`  

#### `UpdateIcebergView`

- **Method** : `google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergView`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.views.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.UpdateIcebergView"`  

### `google.cloud.biglake.v1alpha.DataProductSharingService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1alpha.DataProductSharingService` .

#### `PublishDataProduct`

- **Method** : `google.cloud.biglake.v1alpha.DataProductSharingService.PublishDataProduct`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.DataProductSharingService.PublishDataProduct"`  

#### `UnpublishDataProduct`

- **Method** : `google.cloud.biglake.v1alpha.DataProductSharingService.UnpublishDataProduct`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.DataProductSharingService.UnpublishDataProduct"`  

### `google.cloud.biglake.v1alpha.DeltaSharingService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1alpha.DeltaSharingService` .

#### `CreateDeltaSharingCatalog`

- **Method** : `google.cloud.biglake.v1alpha.DeltaSharingService.CreateDeltaSharingCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.DeltaSharingService.CreateDeltaSharingCatalog"`  

#### `DeleteDeltaSharingCatalog`

- **Method** : `google.cloud.biglake.v1alpha.DeltaSharingService.DeleteDeltaSharingCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.DeltaSharingService.DeleteDeltaSharingCatalog"`  

#### `UpdateDeltaSharingCatalog`

- **Method** : `google.cloud.biglake.v1alpha.DeltaSharingService.UpdateDeltaSharingCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.DeltaSharingService.UpdateDeltaSharingCatalog"`  

### `google.cloud.biglake.v1alpha.IcebergCatalogService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1alpha.IcebergCatalogService` .

#### `CreateIcebergCatalog`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergCatalog"`  

#### `CreateIcebergNamespace`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergNamespace"`  

#### `CreateIcebergTable`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergTable"`  

#### `DeleteIcebergCatalog`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergCatalog"`  

#### `DeleteIcebergNamespace`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergNamespace"`  

#### `DeleteIcebergTable`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergTable"`  

#### `UpdateIcebergCatalog`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergCatalog"`  

#### `UpdateIcebergNamespace`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergNamespace"`  

#### `UpdateIcebergTable`

- **Method** : `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergTable"`  

### `google.cloud.biglake.v1beta.IcebergCatalogService`

The following audit logs are associated with methods belonging to `google.cloud.biglake.v1beta.IcebergCatalogService` .

#### `CreateIcebergCatalog`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergCatalog"`  

#### `CreateIcebergNamespace`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergNamespace"`  

#### `CreateIcebergTable`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergTable"`  

#### `CreateIcebergView`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergView`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.views.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.CreateIcebergView"`  

#### `DeleteIcebergCatalog`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergCatalog"`  

#### `DeleteIcebergNamespace`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergNamespace"`  

#### `DeleteIcebergTable`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergTable"`  

#### `DeleteIcebergView`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergView`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.views.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.DeleteIcebergView"`  

#### `GetIcebergCatalogConfig`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergCatalogConfig`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergCatalogConfig"`  

#### `UpdateIcebergCatalog`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergCatalog"`  

#### `UpdateIcebergNamespace`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergNamespace`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.namespaces.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergNamespace"`  

#### `UpdateIcebergTable`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergTable"`  

#### `UpdateIcebergView`

- **Method** : `google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergView`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.views.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.biglake.v1beta.IcebergCatalogService.UpdateIcebergView"`  

### `google.cloud.bigquery.biglake.v1.MetastoreService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.biglake.v1.MetastoreService` .

#### `CreateCatalog`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.CreateCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.CreateCatalog"`  

#### `CreateDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.CreateDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.databases.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.CreateDatabase"`  

#### `CreateTable`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.CreateTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.CreateTable"`  

#### `DeleteCatalog`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.DeleteCatalog"`  

#### `DeleteDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.databases.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.DeleteDatabase"`  

#### `DeleteTable`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.DeleteTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.DeleteTable"`  

#### `GetCatalog`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.GetCatalog`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.GetCatalog"`  

#### `GetDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.GetDatabase`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.databases.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.GetDatabase"`  

#### `GetTable`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.GetTable`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.GetTable"`  

#### `ListCatalogs`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.ListCatalogs`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.ListCatalogs"`  

#### `ListDatabases`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.ListDatabases`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.databases.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.ListDatabases"`  

#### `ListTables`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.ListTables`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.ListTables"`  

#### `RenameTable`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.RenameTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.RenameTable"`  

#### `UpdateDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.UpdateDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.databases.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.UpdateDatabase"`  

#### `UpdateTable`

- **Method** : `google.cloud.bigquery.biglake.v1.MetastoreService.UpdateTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1.MetastoreService.UpdateTable"`  

### `google.cloud.bigquery.biglake.v1alpha1.MetastoreService`

The following audit logs are associated with methods belonging to `google.cloud.bigquery.biglake.v1alpha1.MetastoreService` .

#### `CheckLock`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CheckLock`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.locks.check - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CheckLock"`  

#### `CreateCatalog`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateCatalog"`  

#### `CreateDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.databases.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateDatabase"`  

#### `CreateLock`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateLock`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.locks.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateLock"`  

#### `CreateTable`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.create - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.CreateTable"`  

#### `DeleteCatalog`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteCatalog`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.catalogs.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteCatalog"`  

#### `DeleteDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.databases.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteDatabase"`  

#### `DeleteLock`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteLock`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.locks.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteLock"`  

#### `DeleteTable`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.delete - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.DeleteTable"`  

#### `GetCatalog`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetCatalog`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetCatalog"`  

#### `GetDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetDatabase`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.databases.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetDatabase"`  

#### `GetTable`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetTable`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.get - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.GetTable"`  

#### `ListCatalogs`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListCatalogs`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.catalogs.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListCatalogs"`  

#### `ListDatabases`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListDatabases`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.databases.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListDatabases"`  

#### `ListLocks`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListLocks`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.locks.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListLocks"`  

#### `ListTables`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListTables`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access)  
- **Permissions** :
  - `biglake.tables.list - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.ListTables"`  

#### `RenameTable`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.RenameTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.RenameTable"`  

#### `UpdateDatabase`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateDatabase`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.databases.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateDatabase"`  

#### `UpdateTable`

- **Method** : `google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateTable`  
- **Audit log type** : [Admin activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity)  
- **Permissions** :
  - `biglake.tables.update - ADMIN_WRITE`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="google.cloud.bigquery.biglake.v1alpha1.MetastoreService.UpdateTable"`  

## System events

System Event audit logs are generated by GCP systems, not direct user action. For more information, see [System Event audit logs](https://docs.cloud.google.com/logging/docs/audit#system-event) .

| Method Name                                                              | Filter For This Event                                                                                | Notes |
|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-------|
| google.cloud.biglake.v1.DeltaSharingService.BackgroundRefreshCatalog     | `protoPayload.methodName="google.cloud.biglake.v1.DeltaSharingService.BackgroundRefreshCatalog"`     |       |
| google.cloud.biglake.v1.DeltaSharingService.BackgroundRefreshShare       | `protoPayload.methodName="google.cloud.biglake.v1.DeltaSharingService.BackgroundRefreshShare"`       |       |
| google.cloud.biglake.v1.DeltaSharingService.BackgroundRefreshTable       | `protoPayload.methodName="google.cloud.biglake.v1.DeltaSharingService.BackgroundRefreshTable"`       |       |
| google.cloud.biglake.v1.IcebergCatalogService.BackgroundRefreshCatalog   | `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.BackgroundRefreshCatalog"`   |       |
| google.cloud.biglake.v1.IcebergCatalogService.BackgroundRefreshNamespace | `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.BackgroundRefreshNamespace"` |       |
| google.cloud.biglake.v1.IcebergCatalogService.BackgroundRefreshTable     | `protoPayload.methodName="google.cloud.biglake.v1.IcebergCatalogService.BackgroundRefreshTable"`     |       |

## Methods that don't produce audit logs

A method might not produce audit logs for one or more of the following reasons:

- It is a high volume method involving significant log generation and storage costs.
- It has low auditing value.
- Another audit or platform log already provides method coverage.

The following methods don't produce audit logs:

- `google.cloud.biglake.v1.DeltaSharingService.ListDeltaSharingCatalogs`
- `google.cloud.biglake.v1.DeltaSharingService.ListDeltaSharingSchemas`
- `google.cloud.biglake.v1alpha.DeltaSharingService.ListDeltaSharingCatalogs`
- `google.cloud.biglake.v1alpha.DeltaSharingService.ListDeltaSharingSchemas`
- `google.cloud.biglake.v1alpha.DeltaSharingService.ListDeltaSharingShares`
- `google.cloud.biglake.v1alpha.DeltaSharingService.ListDeltaSharingTables`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.CheckIcebergNamespaceExists`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.CheckIcebergTableExists`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.CheckIcebergViewExists`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.CreateIcebergView`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.DeleteIcebergView`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.FailoverIcebergCatalog`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.GetIcebergCatalog`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.GetIcebergCatalogConfig`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.GetIcebergNamespace`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.GetIcebergTable`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.GetIcebergView`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.ListIcebergCatalogs`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.ListIcebergNamespaces`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.ListIcebergTableIdentifiers`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.ListIcebergViewIdentifiers`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.LoadIcebergTableCredentials`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.RegisterIcebergTable`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.ReportIcebergTableMetrics`
- `google.cloud.biglake.v1alpha.IcebergCatalogService.UpdateIcebergView`
- `google.cloud.biglake.v1beta.IcebergCatalogService.CheckIcebergNamespaceExists`
- `google.cloud.biglake.v1beta.IcebergCatalogService.CheckIcebergTableExists`
- `google.cloud.biglake.v1beta.IcebergCatalogService.CheckIcebergViewExists`
- `google.cloud.biglake.v1beta.IcebergCatalogService.FailoverIcebergCatalog`
- `google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergCatalog`
- `google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergNamespace`
- `google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergTable`
- `google.cloud.biglake.v1beta.IcebergCatalogService.GetIcebergView`
- `google.cloud.biglake.v1beta.IcebergCatalogService.ListIcebergCatalogs`
- `google.cloud.biglake.v1beta.IcebergCatalogService.ListIcebergNamespaces`
- `google.cloud.biglake.v1beta.IcebergCatalogService.ListIcebergTableIdentifiers`
- `google.cloud.biglake.v1beta.IcebergCatalogService.ListIcebergViewIdentifiers`
- `google.cloud.biglake.v1beta.IcebergCatalogService.LoadIcebergTableCredentials`
- `google.cloud.biglake.v1beta.IcebergCatalogService.RegisterIcebergTable`
- `google.cloud.biglake.v1beta.IcebergCatalogService.ReportIcebergTableMetrics`

## What's next

Cloud Audit Logs for the Lakehouse API ( `biglake.googleapis.com` ) record metastore catalog, database, table, and access policy operations for security and governance auditing.

- For general BigQuery auditing concepts and telemetry mapping, see [Introduction to auditing data compliance](https://docs.cloud.google.com/bigquery/docs/introduction-audit-workloads) .
- For operational query statistics and performance monitoring, see [Introduction to BigQuery monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring) .
