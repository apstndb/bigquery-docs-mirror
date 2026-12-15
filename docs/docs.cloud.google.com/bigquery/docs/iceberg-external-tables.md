---
name: documents/docs.cloud.google.com/bigquery/docs/iceberg-external-tables
uri: https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables
title: Create Apache Iceberg external tables
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Create Apache Iceberg external tables

Apache Iceberg external tables let you access [Apache Iceberg](https://iceberg.apache.org/docs/latest/) tables in a read-only format with finer-grained access control, including row-level and column-level security and data masking. These tables are no longer recommended for most use cases. Instead, see [Recommended alternatives](https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables#recommended-alternatives) .

## Recommended alternatives

Depending on where your data is stored, we recommend the following alternatives for accessing Iceberg tables whose metadata aren't managed by Google Cloud:

- **Cloud Storage or Amazon Simple Storage Service (Amazon S3) data managed by remote catalogs such as AWS Glue, Databricks Unity Catalog, and Snowflake Horizon Catalog** . Use [Lakehouse runtime catalog with cross-cloud data access](https://docs.cloud.google.com/lakehouse/docs/about-cross-cloud-data-access) . The cross-cloud data access feature of Lakehouse runtime catalog lets you query data in other cloud providers directly from Google Cloud without migrating files or building complex ETL pipelines.
- **Azure Blob Storage or Apache Iceberg tables not managed by a supported remote catalog for Lakehouse runtime catalog with cross-cloud data access** . Continue with [Apache Iceberg external tables using Iceberg JSON metadata files](https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables#create-using-metadata-file) .

## Iceberg format and version support

Iceberg is an open source table format that supports petabyte scale data tables. The Iceberg open specification lets you run multiple query engines on a single copy of data stored in an object store. Iceberg external tables support [Iceberg version 2](https://iceberg.apache.org/spec/#version-2-row-level-deletes) , including merge-on-read. Support for [Iceberg version 3](https://iceberg.apache.org/spec/#version-3-extended-types-and-capabilities) , including binary deletion vectors, is in [Preview](https://cloud.google.com/products/#product-launch-stages) . To provide feedback or ask questions that are related to this Preview feature, contact <biglake-help@google.com> .

## Before you begin

Enable the BigQuery Connection and BigQuery Reservation APIs, if any are not already enabled.

**Roles required to enable APIs**

To enable APIs, you need the `serviceusage.services.enable` permission. If you created the project, then you likely already have this permission through the Owner role ( `roles/owner` ). Otherwise, you can get this permission through the Service Usage Admin role ( `roles/serviceusage.serviceUsageAdmin` ). [Learn how to grant roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

- If you use a stored procedure for Spark in BigQuery to create Iceberg external tables, you must follow these steps:

  1.  [Create a Spark connection](https://docs.cloud.google.com/bigquery/docs/connect-to-spark#create-spark-connection) .
  2.  [Set up access control for that connection](https://docs.cloud.google.com/bigquery/docs/connect-to-spark#grant-access) .

- To store the Iceberg external table metadata and data files in Cloud Storage, [create a Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/creating-buckets) . You need to connect to your Cloud Storage bucket to access metadata files. To do so, follow these steps:

  1.  [Create a Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection#create-cloud-resource-connection) .
  2.  [Set up access for that connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection#access-storage) .

### Required roles

To get the permissions that you need to create an Iceberg external table, ask your administrator to grant you the following IAM roles on the project:

- [BigQuery Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.admin) ( `roles/bigquery.admin` )
- [Storage Object Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/storage#storage.objectAdmin) ( `roles/storage.objectAdmin` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

These predefined roles contain the permissions required to create an Iceberg external table. To see the exact permissions that are required, expand the **Required permissions** section:

#### Required permissions

The following permissions are required to create an Iceberg external table:

- `bigquery.tables.create`
- `bigquery.connections.delegate`
- `bigquery.jobs.create`

You might also be able to get these permissions with [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Create tables with a metadata file

You can create Iceberg external tables with a [JSON metadata file](https://iceberg.apache.org/spec/#table-metadata) . However, you must manually [update the URI of the JSON metadata file](https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables#update-table-metadata) to keep the Iceberg external table up to date. If the URI is not kept up to date, queries in BigQuery can either fail or provide different results from other query engines that directly use an Iceberg catalog.

Iceberg table metadata files are created in the Cloud Storage bucket that you specify when you create an [Iceberg table using Spark](https://docs.cloud.google.com/dataproc-metastore/docs/apache-iceberg#iceberg-table-with-spark) .

Select one of the following options:

### SQL

Use the [`CREATE EXTERNAL TABLE` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_external_table_statement) . The following example creates an Iceberg external table named `myexternal-table` :

```googlesql
  CREATE EXTERNAL TABLE myexternal-table
  WITH CONNECTION `myproject.us.myconnection`
  OPTIONS (
         format = 'ICEBERG',
         uris = ["gs://mybucket/mydata/mytable/metadata/iceberg.metadata.json"]
   )
```

Replace the `uris` value with the latest [JSON metadata file](https://iceberg.apache.org/spec/#table-metadata) for a specific table snapshot.

You can enable the *require partition filter* by setting the `require_partition_filter` flag.

### bq

In a command-line environment, use the [`bq mk --table` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#mk-table) with the `@connection` decorator to specify the connection to use at the end of the `--external_table_definition` parameter. To enable the require partition filter, use `--require_partition_filter` .

```bash
bq mk 

    --table 

    --external_table_definition=TABLE_FORMAT=URI@projects/CONNECTION_PROJECT_ID/locations/CONNECTION_REGION/connections/CONNECTION_ID 

    PROJECT_ID:DATASET.EXTERNAL_TABLE
```

Replace the following:

- `TABLE_FORMAT` : the format of the table that you want to create

  In this case, `ICEBERG` .

- `URI` : the latest [JSON metadata file](https://iceberg.apache.org/spec/#table-metadata) for a specific table snapshot.

  For example, `gs://mybucket/mydata/mytable/metadata/iceberg.metadata.json` .

  The URI can point to an external cloud location as well; such as Amazon S3 or Azure Blob Storage.

  - Example for AWS: `s3://mybucket/iceberg/metadata/1234.metadata.json` .
  - Example for Azure: `azure://mystorageaccount.blob.core.windows.net/mycontainer/iceberg/metadata/1234.metadata.json` .

- `CONNECTION_PROJECT_ID` : the project that contains the [connection](https://docs.cloud.google.com/bigquery/docs/connect-to-spark) to create the Iceberg external table—for example, `myproject`

- `CONNECTION_REGION` : the region that contains the connection to create the Iceberg external table—for example, `us`

- `CONNECTION_ID` : the table connection ID—for example, `myconnection`

  When you [view the connection details](https://docs.cloud.google.com/bigquery/docs/working-with-connections#view-connections) in the Google Cloud console, the connection ID is the value in the last section of the fully qualified connection ID that is shown in **Connection ID** —for example `projects/myproject/locations/connection_location/connections/ `*`myconnection`*

- `DATASET` : the name of the BigQuery dataset that you want to create a table in

  For example, `mydataset` .

- `EXTERNAL_TABLE` : the name of the table that you want to create

  For example, `mytable` .

### Update table metadata

If you use a JSON metadata file to create an Iceberg external table, update the table definition to the latest table metadata. To update the schema or the metadata file, select one of the following options:

### bq

1.  Create a table definition file:

    ```sh
    bq mkdef --source_format=ICEBERG \
    "URI" > TABLE_DEFINITION_FILE
    ```

2.  Use the [`bq update` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_update) with the `--autodetect_schema` flag:

    ```sh
    bq update --autodetect_schema --external_table_definition=TABLE_DEFINITION_FILE
    PROJECT_ID:DATASET.TABLE
    ```

    Replace the following:

    - `URI` : your Cloud Storage URI with the latest [JSON metadata file](https://iceberg.apache.org/spec/#table-metadata)

      For example, `gs://mybucket/us/iceberg/mytable/metadata/1234.metadata.json` .

    - `TABLE_DEFINITION_FILE` : the name of the file containing the table schema

    - `PROJECT_ID` : the project ID containing the table that you want to update

    - `DATASET` : the dataset containing the table that you want to update

    - `TABLE` : the table that you want to update

### API

Use the [`tables.patch` method](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/patch) with the `autodetect_schema` property set to `true` :

```
PATCH https://bigquery.googleapis.com/bigquery/v2/projects/PROJECT_ID/datasets/DATASET/tables/TABLE?autodetect_schema=true
```

Replace the following:

- `PROJECT_ID` : the project ID that contains the table that you want to update
- `DATASET` : the dataset containing the table that you want to update
- `TABLE` : the table that you want to update

In the body of the request, specify the updated values for the following fields:

```sh
{
     "externalDataConfiguration": {
      "sourceFormat": "ICEBERG",
      "sourceUris": [
        "URI"
      ]
    },
    "schema": null
  }'
```

Replace `URI` with the latest Iceberg metadata file. For example, `gs://mybucket/us/iceberg/mytable/metadata/1234.metadata.json` .

## Set up access control policies

You can control access to Iceberg external tables through [column-level security](https://docs.cloud.google.com/bigquery/docs/column-level-security) , [row-level security](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security) , and [data masking](https://docs.cloud.google.com/bigquery/docs/column-data-masking) .

As a BigQuery administrator, you can enforce row- and column-level access control including data masking on tables. Table access policies are also enforced when you use the BigQuery Storage API as a data source for the table in Managed Service for Apache Spark and Serverless Spark.

## Query Iceberg external tables

For more information, see [Query Iceberg data](https://docs.cloud.google.com/bigquery/docs/query-iceberg-data) .

### Query historical data

You can access snapshots of Iceberg external tables that are retained in your Iceberg metadata by using the [`FOR SYSTEM_TIME AS OF` clause](https://docs.cloud.google.com/bigquery/docs/access-historical-data#query_data_at_a_point_in_time) .

[Time travel and fail-safe data retention windows](https://docs.cloud.google.com/bigquery/docs/time-travel) aren't supported for any external tables.

## Data mapping

BigQuery converts Iceberg data types to BigQuery data types as shown in the following table:

| **Iceberg data type**     | **BigQuery data type**                          |
|---------------------------|-------------------------------------------------|
| `boolean`                 | `BOOL`                                          |
| `int`                     | `INT64`                                         |
| `long`                    | `INT64`                                         |
| `float`                   | `FLOAT64`                                       |
| `double`                  | `FLOAT64`                                       |
| `Decimal(P/S)`            | `NUMERIC or BIG_NUMERIC depending on precision` |
| `date`                    | `DATE`                                          |
| `time`                    | `TIME`                                          |
| `timestamp`               | `DATETIME`                                      |
| `timestamptz`             | `TIMESTAMP`                                     |
| `string`                  | `STRING`                                        |
| `uuid`                    | `BYTES`                                         |
| `fixed(L)`                | `BYTES`                                         |
| `binary`                  | `BYTES`                                         |
| `list<Type>`              | `ARRAY<Type>`                                   |
| `struct`                  | `STRUCT`                                        |
| `map<KeyType, ValueType>` | `ARRAY<Struct<key KeyType, value ValueType>>`   |

## Limitations

In addition to [external table limitations](https://docs.cloud.google.com/bigquery/docs/biglake-intro#limitations) , Iceberg external tables have the following limitations:

- Queries that use VPC Service Controls are unsupported and result in an error such as `NO_MATCHING_ACCESS_LEVEL` .

- [Knowledge Catalog](https://docs.cloud.google.com/knowledge-catalog/docs/introduction) collects column-level [lineage](https://docs.cloud.google.com/knowledge-catalog/docs/about-data-lineage) for downstream BigQuery queries that read Iceberg external tables, but it only collects table-level lineage for the upstream connection to the external table files. Static metadata exports from remote catalogs (such as Databricks Unity Catalog) don't connect lineage back to the source catalog. If you need end-to-end lineage across catalogs, use the [Lakehouse runtime catalog with cross-cloud data access](https://docs.cloud.google.com/lakehouse/docs/about-cross-cloud-data-access) .

- Tables using merge-on-read have the following limitations:

  - A query can process up to 100,000 total deletion vector entries across the table. For Iceberg version 3 tables that use binary deletion vectors, each data file associated with a deletion vector counts as one deletion entry toward this limit.
  - Each data file can be associated with up to 10,000 delete files.
  - No more than 100,000 equality deletes can be applied to a data file.
  - You can work around these limitations by compacting delete files and deletion vectors frequently, creating a view on top of the Iceberg table that avoids frequently mutated partitions, or filtering queries on partitioned columns to reduce the number of scanned data files and deletion vectors.

- BigQuery supports manifest pruning using all [Iceberg partition transformation functions](https://iceberg.apache.org/spec/#partition-transforms) . For information about how to prune partitions, see [Query partitioned tables](https://docs.cloud.google.com/bigquery/docs/querying-partitioned-tables) . Queries referencing Iceberg external tables must contain literals in predicates compared to columns that are partitioned.

- Only Apache Parquet data files are supported.

- [Flexible column names](https://docs.cloud.google.com/bigquery/docs/schemas#flexible-column-names) :

  - If an Iceberg external table is partitioned on a column containing non-alphanumeric characters, BigQuery might be unable to extract partition metadata from the manifest, which can result in a full table scan.
  - Iceberg tables containing structural characters (such as dots `.` , dollar signs `$` , brackets `[]` , parentheses `()` , or slashes `/` ) can't be queried directly by BigQuery. If your workflow requires registering such tables in Lakehouse runtime catalog or catalog services for use exclusively with external engines (such as Spark or Trino), contact [Cloud Customer Care](https://docs.cloud.google.com/bigquery/docs/getting-support) to request project-level enablement.

- The following [Iceberg version 3](https://iceberg.apache.org/spec/#version-3-extended-types-and-capabilities) features aren't supported:

  - New data types: nanosecond timestamp(tz), unknown, variant, geometry, geography
  - Initial default values
  - Table encryption keys

## Merge-on-read costs

On-demand billing for merge-on-read data is the sum of scans of the following data:

- All logical bytes read in the data file (including rows that are marked as deleted by position and equality deletes).
- Logical bytes read loading the equality delete, position delete, and deletion vector files to find the deleted rows in a data file.

## Require partition filter

You can require the use of predicate filters by enabling the *require partition filter* option for your Iceberg table. If you enable this option, attempts to query the table without specifying a `WHERE` clause that aligns with each manifest file will produce the following error:

```
Cannot query over table project_id.dataset.table without a
filter that can be used for partition elimination.
```

Each manifest file requires at least one predicate suitable for partition elimination.

You can enable the `require_partition_filter` in the following ways while creating an Iceberg table :

### SQL

Use the [`CREATE EXTERNAL TABLE` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_external_table_statement) .The following example creates an Iceberg external table named `TABLE` with require partition filter enabled:

```googlesql
  CREATE EXTERNAL TABLE TABLE
  WITH CONNECTION `PROJECT_ID.REGION.CONNECTION_ID`
  OPTIONS (
         format = 'ICEBERG',
         uris = [URI],
         require_partition_filter = true
   )
```

Replace the following:

- `TABLE` : the table name that you want to create.

- `PROJECT_ID` : the project ID containing the table that you want to create.

- `REGION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) where you want to create the Iceberg table.

- `CONNECTION_ID` : the [connection ID](https://docs.cloud.google.com/bigquery/docs/working-with-connections#view-connections) . For example, `myconnection` .

- `URI` : the Cloud Storage URI with the latest [JSON metadata file](https://iceberg.apache.org/spec/#table-metadata) .

  For example, `gs://mybucket/us/iceberg/mytable/metadata/1234.metadata.json` .

  The URI can point to an external cloud location as well; such as Amazon S3 or Azure Blob Storage.

  - Example for AWS: `s3://mybucket/iceberg/metadata/1234.metadata.json` .
  - Example for Azure: `azure://mystorageaccount.blob.core.windows.net/mycontainer/iceberg/metadata/1234.metadata.json` .

### bq

Use the [`bq mk --table` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#mk-table) with the `@connection` decorator to specify the connection to use at the end of the `--external_table_definition` parameter. Use `--require_partition_filter` to enable the require partition filter. The following example creates an Iceberg external table named `TABLE` with require partition filter enabled:

```bash
bq mk \
    --table \
    --external_table_definition=ICEBERG=URI@projects/CONNECTION_PROJECT_ID/locations/CONNECTION_REGION/connections/CONNECTION_ID \
    PROJECT_ID:DATASET.EXTERNAL_TABLE \
    --require_partition_filter
```

Replace the following:

- `URI` : the latest [JSON metadata file](https://iceberg.apache.org/spec/#table-metadata) for a specific table snapshot

  For example, `gs://mybucket/mydata/mytable/metadata/iceberg.metadata.json` .

  The URI can point to an external cloud location as well; such as Amazon S3 or Azure Blob Storage.

  - Example for AWS: `s3://mybucket/iceberg/metadata/1234.metadata.json` .
  - Example for Azure: `azure://mystorageaccount.blob.core.windows.net/mycontainer/iceberg/metadata/1234.metadata.json` .

- `CONNECTION_PROJECT_ID` : the project that contains the [connection](https://docs.cloud.google.com/bigquery/docs/connect-to-spark) to create the Iceberg external table—for example, `myproject`

- `CONNECTION_REGION` : the [region](https://docs.cloud.google.com/bigquery/docs/locations) that contains the connection to create the Iceberg external table. For example, `us` .

- `CONNECTION_ID` : the [connection ID](https://docs.cloud.google.com/bigquery/docs/working-with-connections#view-connections) . For example, `myconnection` .

  When you [view the connection details](https://docs.cloud.google.com/bigquery/docs/working-with-connections#view-connections) in the Google Cloud console, the connection ID is the value in the last section of the fully qualified connection ID that is shown in **Connection ID** —for example `projects/myproject/locations/connection_location/connections/ `*`myconnection`*

- `DATASET` : the name of the BigQuery

  dataset that contains the table that you want to update. For example, `mydataset` .

- `EXTERNAL_TABLE` : the name of the table that you want to create

  For example, `mytable` .

You can also update your Iceberg table to enable the require partition filter.

If you don't enable the *require partition filter* option when you create the partitioned table, you can update the table to add the option.

### bq

Use the `bq update` command and supply the `--require_partition_filter` flag.

For example:

To update `mypartitionedtable` in `mydataset` in your default project, enter:

```bash
bq update --require_partition_filter PROJECT_ID:DATASET.TABLE
```

## What's next

- Learn about [stored procedure for Spark](https://docs.cloud.google.com/bigquery/docs/spark-procedures) .
- Learn about [access control policies](https://docs.cloud.google.com/bigquery/docs/access-control) .
- Learn about [running queries in BigQuery](https://docs.cloud.google.com/bigquery/docs/running-queries) .
- Learn about the [supported statements and SQL dialects in BigQuery](https://docs.cloud.google.com/bigquery/docs/introduction-sql) .
