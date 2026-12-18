---
name: documents/docs.cloud.google.com/bigquery/docs/information-schema-search-index-storage-usage-by-folder
uri: https://docs.cloud.google.com/bigquery/docs/information-schema-search-index-storage-usage-by-folder
title: SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER view
description: Describes the INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER view to get metadata about billed search index storage usage for the parent folder of the current project, including its subfolders.
data_source: docs.cloud.google.com
---

# SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER view

> **Preview**
>
> This product or feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA products and features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

The `INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER` view provides daily totals of storage usage for the past 90 days for [BigQuery search indexes](https://docs.cloud.google.com/bigquery/docs/search-intro) .

Search indexes that don't have billable bytes aren't included in the `INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER` view.

When you query the `INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER` view, the query results contain one row per day for each search index in the current project's parent folder, including its subfolders.

The data in this view isn't available in real time. It takes approximately 72 hours for search index data to appear in this view.

Storage usage is returned in MiB seconds. For example, if a project uses 1,000,000 physical bytes for 86,400 seconds (24 hours), the total physical usage is 86,400,000,000 byte seconds, which converts to 82,397 MiB seconds, as shown in the following example:

```
86,400,000,000 / 1,024 / 1,024 = 82,397
```

This is the value returned by the `BILLABLE_TOTAL_PHYSICAL_USAGE` column.

For more information, see [Storage pricing details](https://docs.cloud.google.com/bigquery/pricing#storage-pricing-details) .

## Required permissions

To query the `INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER` view, you need the following Identity and Access Management (IAM) permissions for the parent folder of the project:

- `bigquery.tables.get`
- `bigquery.tables.list`

Each of the following predefined IAM roles includes the preceding permissions:

- `roles/bigquery.dataViewer`
- `roles/bigquery.dataEditor`
- `roles/bigquery.metadataViewer`
- `roles/bigquery.admin`

For more information about BigQuery permissions, see [Access control with IAM](https://docs.cloud.google.com/bigquery/docs/access-control) .

## Schema

The `INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER` view has the following schema:

| Column name                         | Data type          | Value                                                                                                                                                                                                                                                                                                                                                                                                                               |
|-------------------------------------|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `usage_date`                        | `DATE`             | The billing date for the bytes shown, using the `America/Los_Angeles` time zone.                                                                                                                                                                                                                                                                                                                                                    |
| `folder_numbers`                    | `REPEATED INTEGER` | Number IDs of folders that contain the project, starting with the folder that immediately contains the project, followed by the folder that contains the child folder, and so forth. For example, if `FOLDER_NUMBERS` is `[1, 2, 3]` , then folder `1` immediately contains the project, folder `2` contains `1` , and folder `3` contains `2` . This column is only populated in `SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER` . |
| `project_id`                        | `STRING`           | The project ID of the project that contains the dataset.                                                                                                                                                                                                                                                                                                                                                                            |
| `project_number`                    | `INT64`            | The project number of the project that contains the dataset.                                                                                                                                                                                                                                                                                                                                                                        |
| `index_catalog`                     | `STRING`           | The project ID of the project that contains the dataset.                                                                                                                                                                                                                                                                                                                                                                            |
| `index_schema`                      | `STRING`           | The name of the dataset that contains the search index, also referred to as the `datasetId` .                                                                                                                                                                                                                                                                                                                                       |
| `table_name`                        | `STRING`           | The name of the base table that the search index is created on, also referred to as the `tableId` .                                                                                                                                                                                                                                                                                                                                 |
| `index_name`                        | `STRING`           | The name of the search index.                                                                                                                                                                                                                                                                                                                                                                                                       |
| `billable_total_logical_usage`      | `INT64`            | The total logical usage, in MiB seconds. Returns 0 if the dataset uses the physical storage [billing model](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_storage_billing_models) .                                                                                                                                                                                                                            |
| `billable_active_logical_usage`     | `INT64`            | The logical usage that is less than 90 days old, in MiB seconds. Returns 0 if the dataset uses the physical storage [billing model](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_storage_billing_models) .                                                                                                                                                                                                    |
| `billable_long_term_logical_usage`  | `INT64`            | The logical usage that is more than 90 days old, in MiB seconds. Returns 0 if the dataset uses the physical storage [billing model](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_storage_billing_models) .                                                                                                                                                                                                    |
| `billable_total_physical_usage`     | `INT64`            | The total physical usage in MiB seconds. This includes physical bytes used for fail-safe and [time travel](https://docs.cloud.google.com/bigquery/docs/time-travel) storage. Returns 0 if the dataset uses the logical storage [billing model](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_storage_billing_models) .                                                                                         |
| `billable_active_physical_usage`    | `INT64`            | The physical usage that is less than 90 days old, in MiB seconds. This includes physical bytes used for fail-safe and [time travel](https://docs.cloud.google.com/bigquery/docs/time-travel) storage. Returns 0 if the dataset uses the logical storage [billing model](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_storage_billing_models) .                                                                |
| `billable_long_term_physical_usage` | `INT64`            | The physical usage that is more than 90 days old, in MiB seconds. Returns 0 if the dataset uses the logical storage [billing model](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_storage_billing_models) .                                                                                                                                                                                                    |

For stability, we recommend that you explicitly list columns in your information schema queries instead of using a wildcard ( `SELECT *` ). Explicitly listing columns prevents queries from breaking if the underlying schema changes.

## Scope and syntax

Queries against this view must include a [region qualifier](https://docs.cloud.google.com/bigquery/docs/information-schema-intro#syntax) . If you don't specify a regional qualifier, metadata is retrieved from all regions. The following table explains the region scope for this view:

| View name                                                                                                               | Resource scope                             | Region scope |
|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|--------------|
| `[ `` PROJECT_ID ```  .]`region-  ``` REGION ```  `.INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER `` | Folder that contains the specified project | `REGION`     |

Replace the following:

- Optional: `PROJECT_ID` : the ID of your Google Cloud project. If not specified, the default project is used.

- `REGION` : any [dataset region name](https://docs.cloud.google.com/bigquery/docs/locations) . For example, `` `region-us` `` .

  > **Note:** You must use [a region qualifier](https://docs.cloud.google.com/bigquery/docs/information-schema-intro#region_qualifier) to query `INFORMATION_SCHEMA` views. The location of the query execution must match the region of the `INFORMATION_SCHEMA` view.

The following example shows how to return storage information for search indexes in the specified project's parent folder:

```googlesql
SELECT * FROM `PROJECT_ID`.`region-REGION`.INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER;
```

The following example shows how to return storage information by project for search indexes in the default project's parent folder:

```googlesql
SELECT * FROM `region-REGION`.INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER;
```

## Example

The following example shows the storage usage for all search indexes in the folder for the most recent usage date:

```googlesql
SELECT
  usage_date,
  project_id,
  index_schema,
  table_name,
  index_name,
  billable_total_logical_usage,
  billable_total_physical_usage
FROM
  (
    SELECT
      *,
      ROW_NUMBER()
        OVER (
          PARTITION BY project_id, index_schema, table_name, index_name
          ORDER BY usage_date DESC
        ) AS rank
    FROM
      `region-REGION`.INFORMATION_SCHEMA.SEARCH_INDEX_STORAGE_USAGE_TIMELINE_BY_FOLDER
  )
WHERE rank = 1;
```

The result is similar to the following:

```
+------------+------------+--------------+------------+----------------+------------------------------+-------------------------------+
| usage_date | project_id | index_schema | table_name | index_name     | billable_total_logical_usage | billable_total_physical_usage |
+------------+------------+--------------+------------+----------------+------------------------------+-------------------------------+
| 2026-08-29 | project1   | dataset_A    | table_x    | search_idx_x   | 3016443432                   | 0                             |
+------------+------------+--------------+------------+----------------+------------------------------+-------------------------------+
| 2026-08-29 | project1   | dataset_A    | table_z    | search_idx_z   | 7399112993616                | 0                             |
+------------+------------+--------------+------------+----------------+------------------------------+-------------------------------+
| 2026-08-29 | project1   | dataset_B    | table_y    | search_idx_y   | 0                            | 52500873256                   |
+------------+------------+--------------+------------+----------------+------------------------------+-------------------------------+
| 2026-08-29 | project2   | dataset_C    | table_m    | search_idx_m   | 184675104                    | 0                             |
+------------+------------+--------------+------------+----------------+------------------------------+-------------------------------+
```
