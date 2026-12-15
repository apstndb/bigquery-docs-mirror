---
name: documents/docs.cloud.google.com/bigquery/docs/migration/snowflake-transfer-schema
uri: https://docs.cloud.google.com/bigquery/docs/migration/snowflake-transfer-schema
title: Schema detection and mapping for Snowflake
description: Define your schema and data type mappings when transferring data from Snowflake into BigQuery by using the BigQuery Data Transfer Service.
data_source: docs.cloud.google.com
---

# Schema detection and mapping for Snowflake

This guide shows you how to define your schema when transferring data from Snowflake to BigQuery. You can use the BigQuery Data Transfer Service to automatically detect schema and data type mapping, or you can use the translation engine to define your schema and data types manually.

## Enable automatic default schema detection

The Snowflake connector can automatically detect your Snowflake table schema. To use automatic schema detection when you [set up a Snowflake transfer](https://docs.cloud.google.com/bigquery/docs/migration/snowflake-transfer#set-up-transfer) , leave the **Use Bigquery Translation Engine Output** checkbox cleared in the Google Cloud console, or omit the `translation_output_gcs_path` parameter in the API and the bq command-line tool.

The following list shows how the Snowflake connector maps your Snowflake data types into BigQuery:

- The following data types are mapped as `STRING` in BigQuery:
  - `TIMESTAMP_TZ`
  - `TIMESTAMP_LTZ`
  - `OBJECT`
  - `VARIANT`
  - `ARRAY`
- The following data types are mapped as `TIMESTAMP` in BigQuery:
  - `TIMESTAMP_NTZ`

All other Snowflake data types are mapped directly to their equivalent types in BigQuery.

## Manually define schema using translation engine output

The BigQuery Data Transfer Service for Snowflake connector uses the BigQuery migration service translation engine for schema mapping when migrating Snowflake tables into BigQuery.

To define your schema manually (for example, to override certain schema attributes), you can generate your metadata, then run the translation engine.

### Limitations

- Data is extracted from Snowflake in the Parquet data format before it is loaded into BigQuery:

  - The following Parquet data types are unsupported:
    - `TIMESTAMP_TZ` , `TIMESTAMP_LTZ`
    - For more information, see [Assess Snowflake data](https://docs.cloud.google.com/bigquery/docs/migration/snowflake-transfer#limitations) .

  - The following Parquet data types are unsupported, but can be converted:

    - `TIMESTAMP_NTZ`
    - `OBJECT` , `VARIANT` , `ARRAY`

    Use the [global type conversion configuration YAML](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#global_type_conversion) to override the default behavior of these data types when you run translation engine.

    The configuration YAML might look similar to the following example:

    ```yaml
    type: experimental_object_rewriter
    global:
      typeConvert:
        datetime: TIMESTAMP
        json: VARCHAR
    ```

### Required service account permissions

In a Snowflake transfer, a service account is used to read data from the translation engine output in the specified Cloud Storage path. You must grant the service account the `storage.objects.get` and the `storage.objects.list` permissions.

We recommend that the service account belongs to the same Google Cloud project where the transfer configuration and destination dataset is created. If the service account is in a Google Cloud project that is different from the project that created the BigQuery data transfer, then you must [enable cross-project service account authorization](https://docs.cloud.google.com/bigquery/docs/enable-transfer-service#cross-project_service_account_authorization) .

For more information, see [BigQuery IAM roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

### Manually define schema mapping

To define your schema mapping by using translation engine output, do the following:

1.  Extract a metadata ZIP archive for Snowflake and upload it to a Cloud Storage bucket. For more information, see [Generate metadata for translation and assessment](https://docs.cloud.google.com/bigquery/docs/generate-metadata#snowflake) .

2.  Run metadata translation ( [Preview](https://cloud.google.com/products#product-launch-stages) ) on your metadata archive to generate per-table schema mapping files. To customize target schemas instead of using source object names and default type conversions, include optional `*.config.yaml` files. For more information, see [Translate metadata](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator#translate_metadata) and [Create a schema mapping](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#create) .

3.  In your Snowflake transfer configuration, specify the translation output folder by doing one of the following:

    - In the Google Cloud console, select the **Use Bigquery Translation Engine Output** checkbox, and then in the **Translation output gcs path** field, enter `BUCKET_NAME `` / `` OUTPUT_PREFIX `` /metadata/config/ `` DATABASE_NAME `` / `` SCHEMA_NAME `` /` without the `gs://` prefix. Alternatively, you can click **Select bucket** to browse to the folder.
    - In the API or the bq tool, set the `translation_output_gcs_path` parameter to `gs:// `` BUCKET_NAME `` / `` OUTPUT_PREFIX `` /metadata/config/ `` DATABASE_NAME `` / `` SCHEMA_NAME `` /` . Optionally, set the `specify_translation_output` parameter to `true` so that the path appears in the Google Cloud console.

    Replace the following:

    - `BUCKET_NAME` : the name of your Cloud Storage output bucket
    - `OUTPUT_PREFIX` : the Cloud Storage path prefix for translation outputs
    - `DATABASE_NAME` : the sanitized Snowflake database name
    - `SCHEMA_NAME` : the sanitized Snowflake schema name

    The transfer uses the mapped table and column definitions from those files to write tables to your configured destination dataset. For more information, see [Set up a Snowflake transfer](https://docs.cloud.google.com/bigquery/docs/migration/snowflake-transfer#set-up-transfer) and [Output directory structure](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#output) .

## Custom schema file

We recommend specifying custom schema if you need to capture important information about a table, like the primary key, that would otherwise be lost in the migration. For example, when making an [incremental transfer](https://docs.cloud.google.com/bigquery/docs/migration/snowflake-incremental) , we recommend specifying a custom schema file so that data from subsequent transfers can be properly partitioned when loaded into BigQuery. Without a schema file, all information about primary keys and change tracking can be lost as the BigQuery Data Transfer Service automatically applies a table schema by using the source data being transferred.

Custom schema can also be helpful when you have to change column names or data types during the data transfer.

A custom schema file is a JSON file that describes database objects. The schema contains a set of databases, each containing a set of tables, each of which contains a set of columns. Each object has an `originalName` field that indicates the object name in Snowflake, and a `name` field that indicates the target name for the object in BigQuery.

Columns have the following fields:

- `originalType` : indicates the column data type in Snowflake

- `type` : indicates the target data type for the column in BigQuery.

- `usageType` : information about the way the column is used by the system. The following usage types are supported:

  - `DEFAULT` : You can annotate multiple columns in one target table with this usage type. The `DEFAULT` usage type indicates that the column has no special use in the source system. This is the default value.
  - `PRIMARY_KEY` : You can annotate columns in each target table with this usage type. Use the `PRIMARY_KEY` usage type to identify one column as the primary key, or for a composite key, use the same usage type on multiple columns to identify the unique entities of a table. These columns work together with Snowflake change tracking ( `CHANGE_TRACKING = TRUE` on the table) to extract rows created or updated since the last transfer run. Without a `PRIMARY_KEY` column, the BigQuery Data Transfer Service runs incremental transfers in append-only mode, and updates and deletes aren't applied.

The following example shows a custom schema file to transfer a Snowflake table called `orders` in the `my_db` database, to rename the `O_ORDERKEY` column to `order_id` , and to identify `O_ORDERKEY` as the primary key:

```json
{
      "databases": [
        {
          "name": "my_db",
          "originalName": "my_db",
          "tables": [
            {
              "name": "orders",
              "originalName": "orders",
              "columns": [
                {
                  "name": "order_id",
                  "originalName": "O_ORDERKEY",
                  "type": "INT64",
                  "originalType": "NUMBER",
                  "usageType": [
                    "PRIMARY_KEY"
                  ],
                  "isRequired": true
                },
                {
                  "name": "order_date",
                  "originalName": "O_ORDERDATE",
                  "type": "DATE",
                  "originalType": "DATE",
                  "usageType": [
                    "DEFAULT"
                  ]
                },
                {
                  "name": "order_status",
                  "originalName": "O_ORDERSTATUS",
                  "type": "STRING",
                  "originalType": "VARCHAR",
                  "usageType": [
                    "DEFAULT"
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
```
