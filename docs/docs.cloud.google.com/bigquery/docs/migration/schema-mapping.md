---
name: documents/docs.cloud.google.com/bigquery/docs/migration/schema-mapping
uri: https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping
title: Create a schema mapping with metadata translation
description: Create reusable per-table schema mapping YAML files and GoogleSQL DDL scripts from a source metadata archive and configuration YAML rules.
data_source: docs.cloud.google.com
---

# Create a schema mapping with metadata translation

> **Preview**
>
> This product or feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA products and features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Note:** To get support or provide feedback for this feature, contact <bq-edw-migration-support@google.com> .

Metadata translation in the BigQuery Migration Service lets you generate GoogleSQL data definition language (DDL) scripts and per-table schema mapping files from a source metadata archive. When you pair your metadata archive with `*.config.yaml` configuration YAML files, you define target BigQuery names, data types, partitioning, and clustering once and reuse that mapping across downstream migration tools.

## Benefits of creating a schema mapping first

When data ingestion, SQL pipeline translation, and post-migration validation configure target schemas separately, dataset names, column renames, and data types can drift across tools. Mismatched join keys, truncated precision on `NUMBER` or `DECIMAL` columns, or unintended `VARIANT` and timestamp mappings often surface only after data moves to BigQuery.

Running metadata translation right after you extract source metadata compiles your source catalog and `*.config.yaml` rules into shared GoogleSQL DDL scripts and per-table YAML mappings before you transfer data. When you update a `*.config.yaml` file and rerun metadata translation, the translator operates on the extracted ZIP archive without reconnecting to your source database. This workflow lets you inspect and refine target names, data types, `PARTITION BY` , and `CLUSTER BY` clauses in minutes while keeping downstream tools aligned.

## Schema mapping workflow across migration tools

After you extract a source metadata ZIP archive, you run a translation job with the `metadata` target type and optional `*.config.yaml` files. The job produces GoogleSQL DDL scripts in `metadata/relations/` and per-table schema mapping files in `metadata/config/` that keep your downstream migration tools aligned on the same BigQuery schema.

The following table summarizes how downstream tools use your configuration rules and generated outputs, with links to each tool's documentation:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Tool or stage</th>
<th>Input consumed</th>
<th>How the mapping is applied</th>
<th>Documentation</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th>Target table and view creation</th>
<td>Generated DDL scripts in <code>metadata/relations/</code></td>
<td>You run the translated <code>CREATE TABLE</code> and <code>CREATE VIEW</code> scripts in BigQuery to provision target schemas.</td>
<td><a href="https://docs.cloud.google.com/bigquery/docs/running-queries">Run a query</a></td>
</tr>
<tr class="even">
<th>SQL query and pipeline translation</th>
<td>The same <code>*.config.yaml</code> files</td>
<td>The SQL translator rewrites table references, column names, and type casts in your queries so that they match your target tables.</td>
<td><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#provide-config-files">Provide configuration files to a translation</a></td>
</tr>
<tr class="odd">
<th>BigQuery Data Transfer Service for Snowflake and Teradata</th>
<td>A <code>metadata/config/ </code><var translate="no"> DATABASE_NAME </var><code> / </code><var translate="no"> SCHEMA_NAME </var><code> /</code> directory</td>
<td>The transfer connector reads target table names, column names, data types, primary keys, partitioning, and clustering from each YAML file.</td>
<td><ul>
<li>Snowflake: <a href="https://docs.cloud.google.com/bigquery/docs/migration/snowflake-transfer-schema#manually_define_schema_using_translation_engine_output">Manually define schema using translation engine output</a></li>
<li>Teradata ( <a href="https://cloud.google.com/products#product-launch-stages">Preview</a> ): <a href="https://docs.cloud.google.com/bigquery/docs/migration/teradata-overview#using_translation_engine_output_for_schema">Using translation engine output for schema</a></li>
</ul></td>
</tr>
<tr class="even">
<th>Migration validation ( <a href="https://cloud.google.com/products#product-launch-stages">Preview</a> )</th>
<td>Per-table schema mapping files in <code>metadata/config/</code> , downloaded locally and passed to the <code>--tables-yaml</code> flag</td>
<td>The validation client maps source tables, renamed columns, and primary keys to their migrated BigQuery counterparts.</td>
<td><ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/migration/migration-validation#generate-table-configs">Generate table validation configurations</a></li>
<li><a href="https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/validation/configure"><code>gcloud alpha bq migration validation configure</code> command</a></li>
</ul></td>
</tr>
</tbody>
</table>

> **Note:** Some CLI flags and tools, such as `--tables-yaml` in the migration validation CLI, refer to the generated schema mapping files collectively as `tables.yaml` . Metadata translation writes one `TABLE_NAME `` .yaml` file per table or view under `metadata/config/` rather than a single combined file.

## Before you begin

Before you create a schema mapping, complete the following prerequisites:

- Enable the BigQuery Migration API. For more information, see [Enable the BigQuery Migration API](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations#enable-api) .
- Grant the [required Identity and Access Management (IAM) roles](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#required-roles) for metadata translation and Cloud Storage.
- Extract a metadata ZIP archive from your source system by using the metadata extractor, and upload it to a Cloud Storage bucket. For more information, see [Generate metadata for translation and assessment](https://docs.cloud.google.com/bigquery/docs/generate-metadata) .

### Required roles

To get the permissions that you need to create and monitor metadata translation jobs, ask your administrator to grant you the following IAM roles:

- Submit metadata translation jobs: [MigrationWorkflow Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquerymigration#bigquerymigration.editor) ( `roles/bigquerymigration.editor` ) on the project
- View and monitor metadata translation jobs: [MigrationWorkflow Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquerymigration#bigquerymigration.viewer) ( `roles/bigquerymigration.viewer` ) on the project
- Read input archives and configuration files, and write translation outputs: [Storage Object Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/storage#storage.objectAdmin) ( `roles/storage.objectAdmin` ) on the source and destination Cloud Storage buckets

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

These predefined roles contain the permissions required to create and monitor metadata translation jobs. To see the exact permissions that are required, expand the **Required permissions** section:

#### Required permissions

The following permissions are required to create and monitor metadata translation jobs:

- Submit and monitor metadata translation jobs:
  - `bigquerymigration.workflows.create` on the project
  - `bigquerymigration.workflows.get` on the project
  - `bigquerymigration.workflows.list` on the project
  - `bigquerymigration.workflows.delete` on the project
  - `bigquerymigration.subtasks.get` on the project
  - `bigquerymigration.subtasks.list` on the project
- Read input archives and configuration files, and write translation outputs:
  - `storage.objects.get` on the source and destination Cloud Storage buckets
  - `storage.objects.list` on the source and destination Cloud Storage buckets
  - `storage.objects.create` on the destination Cloud Storage bucket

You might also be able to get these permissions with [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Create a schema mapping

To generate target DDL scripts and per-table schema mapping files, do the following:

1.  **Create translation configuration files** : create one or more `*.config.yaml` files that define target BigQuery names, data types, partitioning, clustering, or session defaults. You can also run metadata translation with only a metadata ZIP archive. Without `*.config.yaml` rules, metadata translation keeps your source object names and applies default BigQuery type conversions. For more information, see [Configure target schema rules](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#configure-rules) in this document.

2.  **Upload or reference your configuration files** : upload your `*.config.yaml` files to Cloud Storage alongside your metadata ZIP archive, or pass their Cloud Storage URIs when you submit the job. For more information, see [Provide configuration files to a translation](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#provide-config-files) .

3.  **Run a metadata translation job** : submit a metadata translation job on your metadata ZIP archive and optional `*.config.yaml` files. For more information, see [Translate metadata](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator#translate_metadata) or [Create a batch translation](https://docs.cloud.google.com/bigquery/docs/api-sql-translator#create_a_batch_translation) .

    When your metadata archive format differs from your SQL workload dialect, select the source dialect for metadata translation that matches the archive format:

    - For a Databricks metadata archive extracted from Unity Catalog or the Databricks-managed `hive_metastore` catalog, specify the `sparksql` source dialect or `SparkSQL2BigQuery_Translation` task type. For more information, see [Extracted Databricks metadata archive](https://docs.cloud.google.com/bigquery/docs/migration/databricks-sql#schema-mapping-profile) .
    - For a self-managed Apache Hive Metastore archive, specify the `hiveql` source dialect or `HiveQL2BigQuery_Translation` task type for this metadata translation job, even when your downstream SQL queries use Apache Spark SQL, Apache Impala, or Trino and Presto.
    - For an Azure Synapse Analytics archive, specify the `sqlserver` source dialect or `SQLServer2BigQuery_Translation` task type.

4.  **Review the generated files** : to inspect the translation outputs before you create tables or transfer data, do the following:

    - Check `report/translation_report.csv` for translation errors or warnings. For more information, see [Explore the translation output](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator#explore_the_translation_output) .
    - Locate your generated DDL scripts in `metadata/relations/` and schema mapping files in `metadata/config/` . For more information, see [Output directory structure](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#output) in this document.
    - Verify the `targetName` and `targetType` fields, partitioning, and clustering inside the generated `TABLE_NAME `` .yaml` files. For more information, see [Schema mapping file reference](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#reference) in this document.
    - If you update your `*.config.yaml` rules and rerun metadata translation, specify a new empty Cloud Storage output directory to avoid mixing files from previous runs.

5.  **Use the schema mapping in downstream tools** : pass the generated DDL scripts, `*.config.yaml` files, or Cloud Storage `metadata/config/ `` DATABASE_NAME `` / `` SCHEMA_NAME `` /` paths to your table creation, SQL translation, data transfer, or custom automation workflows, or download `metadata/config/` locally for migration validation.

### Configure target schema rules

The translation engine scans input directories only for files ending in `.config.yaml` , such as `name-mapping.config.yaml` . If you include a file with a bare `config.yaml` filename, the translator discards it and logs a `ConfigurationError` in `report/translation_report.csv` . Each configuration file accepts one root YAML document with a single `type` header, because name mappings, table layout or column type overrides, and session settings use separate configuration schemas. To combine `experimental_object_rewriter` , `object_rewriter` , and `environment` rules, pass multiple `*.config.yaml` files in the same job. For more information, see [Applying multiple YAML configurations](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#yaml_multiple) .

In `object_rewriter` files, specify unmapped source names for databases, schemas, tables, and columns in `match` , `partition` , and `clustering` rules, even when another `*.config.yaml` file renames those objects. The engine evaluates `object_rewriter` selectors against the source catalog before output name mapping runs, and then writes the mapped target column names to `metadata/config/` .

The following table lists the `*.config.yaml` rule types that customize generated DDL scripts and schema mapping files, with links to specific examples:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Target schema change</th>
<th>Configuration header</th>
<th>Effect on generated outputs</th>
<th>Examples</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th>Map database, schema, table, and column names or identifier case</th>
<td><code>type: experimental_object_rewriter</code></td>
<td>Metadata translation updates table and column <code>targetName</code> values and target DDL identifiers.</td>
<td><ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#output_name_mapping">Output name mapping</a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#global_output_name_rewrite">Global output name rewrite</a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#change_object-name_case">Change object-name case</a></li>
</ul></td>
</tr>
<tr class="even">
<th>Configure table partitioning and clustering</th>
<td><code>type: object_rewriter</code></td>
<td>Metadata translation updates the <code>targetPartitioningColumns</code> and <code>targetClusteringColumns</code> fields and DDL <code>PARTITION BY</code> and <code>CLUSTER BY</code> clauses.</td>
<td><ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#set_or_change_table_partitioning">Set or change table partitioning</a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#set_or_change_table_clustering">Set or change table clustering</a></li>
</ul></td>
</tr>
<tr class="odd">
<th>Override column or global data types</th>
<td><code>type: object_rewriter</code> or <code>type: experimental_object_rewriter</code></td>
<td>Metadata translation updates column <code>targetType</code> definitions for specific columns with <code>attribute[].type</code> or across all tables with <code>global.typeConvert</code> .</td>
<td><ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#change_type_of_a_column_attribute">Change type of a column attribute</a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#global_type_conversion">Global type conversion</a></li>
</ul></td>
</tr>
<tr class="even">
<th>Preserve numeric or string precision, or disable zero-scale integer conversion</th>
<td><code>type: statement_rewriter</code> or <code>type: optimizer</code></td>
<td>Metadata translation retains source <code>precision</code> and <code>scale</code> bounds or keeps zero-scale <code>NUMERIC</code> columns from converting to <code>INT64</code> .</td>
<td><ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#setting_decimal_precision_strictness">Setting decimal precision strictness</a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#setting_string_precision_strictness">Setting string precision strictness</a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#optimization_examples">Optimization examples</a></li>
</ul></td>
</tr>
<tr class="odd">
<th>Set table descriptions or external storage locations</th>
<td><code>type: object_rewriter</code></td>
<td>Metadata translation updates the table <code>description</code> and <code>targetLocations</code> fields and <code>CREATE EXTERNAL TABLE</code> options in generated DDL.</td>
<td><ul>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#set_or_change_table_description">Set or change table description</a></li>
<li><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#change_external_location_or_format_for_a_table">Change external location or format for a table</a></li>
</ul></td>
</tr>
<tr class="even">
<th>Set a default database for two-part <code>schema.table</code> dialects</th>
<td><code>type: environment</code></td>
<td>Metadata translation replaces <code>default_database</code> paths and <code>__DEFAULT_DATABASE__</code> prefixes for dialects such as Teradata and Apache Hive.</td>
<td><a href="https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#specifying_default_database_and_schema_search_path">Specifying default database and schema search path</a></td>
</tr>
</tbody>
</table>

#### Example `*.config.yaml` files for a target schema

The following two `*.config.yaml` files customize a source `SALES_DB.PUBLIC.ORDERS` table and produce an `orders.yaml` schema mapping file. For more information, see [Example schema mapping file](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#annotated-example) in this document.

The `name-mapping.config.yaml` file converts target identifiers to lowercase, maps `SALES_DB.PUBLIC` to `` `my-project`.sales_dataset `` , and renames `CUST_ID` to `customer_id` :

```yaml
type: experimental_object_rewriter
global:
  outputName:
    all:
      case: LOWERCASE
schema:
- match:
    database: SALES_DB
    schema: PUBLIC
  outputName:
    database: my-project
    schema: sales_dataset
attribute:
- match: "SALES_DB.PUBLIC.ORDERS.CUST_ID"
  outputName:
    attribute: customer_id
```

The `table-layout.config.yaml` file matches the unmapped source table and column names to set a table description, partition by `ORDER_DATE` , cluster by `CUST_ID` , and map `PAYLOAD` from `VARIANT` to `STRING` :

```yaml
type: object_rewriter
relation:
- match: "SALES_DB.PUBLIC.ORDERS"
  description:
    text: "Customer orders table"
  partition:
    simple:
      set: [ORDER_DATE]
  clustering:
    set: [CUST_ID]
attribute:
- match: "SALES_DB.PUBLIC.ORDERS.PAYLOAD"
  type:
    target: VARCHAR
```

## Output directory structure

For an output prefix `gs:// `` BUCKET_NAME `` / `` OUTPUT_PREFIX `` /` , metadata translation writes files in the following layout:

```
gs://BUCKET_NAME/OUTPUT_PREFIX/
├── metadata/
│   ├── config/DATABASE_NAME/SCHEMA_NAME/RELATION_NAME.yaml
│   └── relations/db_DATABASE_NAME/schema_SCHEMA_NAME/RELATION_NAME.sql
└── report/
    └── translation_report.csv
```

Replace the following:

- ` BUCKET_NAME ` : the name of your Cloud Storage output bucket.
- ` OUTPUT_PREFIX ` : the Cloud Storage path prefix for translation outputs.
- ` DATABASE_NAME ` : the sanitized source database name.
- ` SCHEMA_NAME ` : the sanitized source schema name.
- ` RELATION_NAME ` : the sanitized source table or view name.

Metadata translation writes one YAML file and one SQL file per source table or view, indexed by source `database` , `schema` , and `relation` names rather than mapped BigQuery target names. Indexing by source coordinates lets downstream connectors look up a source table's mapping before resolving its renamed BigQuery destination. For example, if you rename `SALES_DB.PUBLIC.ORDERS` to `` `my-project`.sales_dataset.orders `` , metadata translation still writes to `metadata/config/sales_db/public/orders.yaml` .

To produce valid Cloud Storage object paths, the translator converts uppercase ASCII letters to lowercase, replaces characters outside `[a-z0-9._+,@-]` with underscores, and trims and collapses underscores. In a sanitized path, the translator writes `ORDER$ITEMS` to `order_items.yaml` , whereas `sourceName` inside the YAML file preserves `SALES_DB.PUBLIC.ORDER$ITEMS` . Configure custom scripts to identify tables by reading `sourceName` rather than parsing filenames.

For two-part `schema.table` dialects such as Teradata and Hive, the source archive has no catalog level. As a result, `DATABASE_NAME` in the path defaults to `default_database` , and `sourceName` uses `__DEFAULT_DATABASE__` unless you set `session.defaultDatabase` in a `type: environment` configuration YAML file.

## Schema mapping file reference

Each YAML file under `metadata/config/` describes how a single source table or view maps to BigQuery.

### Example schema mapping file

Running metadata translation by using `name-mapping.config.yaml` and `table-layout.config.yaml` from [Example `*.config.yaml` files for a target schema](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping#example-config-files) produces `metadata/config/sales_db/public/orders.yaml` . The following example omits internal staging fields and shows how identifiers, table layout lists, type overrides, and nested column types fit together:

```yaml
sourceName: "SALES_DB.PUBLIC.ORDERS"
targetName: "`my-project`.sales_dataset.orders"
targetPartitioningColumns:
- "order_date"
sourceClusteringColumns:
- "ORDER_DATE"
- "CUST_ID"
targetClusteringColumns:
- "customer_id"
sourcePrimaryKeyColumns:
- "ORDER_ID"
description: "Customer orders table"
ddlPath: "gs://my-bucket/translation_output/metadata/relations/db_sales_db/schema_public/orders.sql"
columns:
- sourceName: "ORDER_ID"
  sourceType:
    name: "NUMBER"
    genericName: "NUMERIC"
    precision: 38
    scale: 0
  targetName: "order_id"
  targetType:
    name: "INT64"
  description: "Primary order identifier"
  notNull: true
- sourceName: "CUST_ID"
  sourceType:
    name: "NUMBER"
    genericName: "NUMERIC"
    precision: 38
    scale: 0
  targetName: "customer_id"
  targetType:
    name: "INT64"
- sourceName: "ORDER_DATE"
  sourceType:
    name: "DATE"
    genericName: "DATE"
  targetName: "order_date"
  targetType:
    name: "DATE"
  notNull: true
- sourceName: "TOTAL_AMOUNT"
  sourceType:
    name: "NUMBER"
    genericName: "NUMERIC"
    precision: 10
    scale: 2
  targetName: "total_amount"
  targetType:
    name: "NUMERIC"
    precision: 31
    scale: 2
- sourceName: "PAYLOAD"
  sourceType:
    name: "VARIANT"
    genericName: "JSON"
  targetName: "payload"
  targetType:
    name: "STRING"
- sourceName: "ORDER_TAGS"
  sourceType:
    name: "MAP(VARCHAR,VARCHAR)"
    genericName: "Map"
  targetName: "order_tags"
  targetType:
    name: "ARRAY"
    elementType:
      name: "STRUCT"
      fields:
      - name: "key"
        type:
          name: "STRING"
      - name: "value"
        type:
          name: "STRING"
```

Notice how the sections of the file relate to each other:

- The `sourceName` value `SALES_DB.PUBLIC.ORDERS` is unquoted and matches the sanitized `db_sales_db/schema_public/orders.sql` path in the `ddlPath` field. In contrast, the `targetName` value encloses the hyphenated project ID `my-project` in backticks.
- The `sourceClusteringColumns` and `sourcePrimaryKeyColumns` lists keep unmapped source column names such as `CUST_ID` and `ORDER_ID` . By comparison, the `targetPartitioningColumns` and `targetClusteringColumns` lists use the mapped target column names `order_date` and `customer_id` from the `columns` list.
- Nullable columns such as `CUST_ID` , `TOTAL_AMOUNT` , `PAYLOAD` , and `ORDER_TAGS` omit the `notNull` field. The `PAYLOAD` column reflects the `VARCHAR` type override from `table-layout.config.yaml` as `STRING` . The `ORDER_TAGS` column converts from a `Map` source type to an `ARRAY` of `STRUCT` values with `key` and `value` fields.

### Table-level fields

The following table describes the top-level fields in each schema mapping file:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Type</th>
<th>Presence</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th><code>sourceName</code></th>
<td><code>string</code></td>
<td>Always present</td>
<td>This string specifies the unquoted three-part source identifier in the format <code>database.schema.relation</code> .</td>
</tr>
<tr class="even">
<th><code>targetName</code></th>
<td><code>string</code></td>
<td>Always present</td>
<td><ul>
<li>This string specifies the mapped BigQuery identifier in <code>project.dataset.relation</code> format, or two-part <code>dataset.relation</code> format when <code>__DEFAULT_DATABASE__</code> is unmapped.</li>
<li>Segments with hyphens, special characters, or GoogleSQL reserved keywords use backticks, such as <code>`my-project`.sales_dataset.orders</code> .</li>
<li>Custom scripts that parse <code>targetName</code> must handle two-part or three-part names and strip backticks around segments.</li>
</ul></td>
</tr>
<tr class="odd">
<th><code>sourcePartitioningColumns</code></th>
<td>List of <code>string</code> values</td>
<td>Present when the source table has column-based partitioning</td>
<td>This list records the partitioning column names from the source metadata archive before renames apply.</td>
</tr>
<tr class="even">
<th><code>targetPartitioningColumns</code></th>
<td>List of <code>string</code> values</td>
<td>Present when the target table is partitioned on a column</td>
<td>This list specifies the mapped BigQuery partitioning column names after translation and <code>partition</code> rules apply. When a source table has multiple partitioning columns, the translator keeps one column in this list and moves the rest to the <code>targetClusteringColumns</code> field.</td>
</tr>
<tr class="odd">
<th><code>sourceClusteringColumns</code></th>
<td>List of <code>string</code> values</td>
<td>Present when the source table is clustered</td>
<td>This list records the deduplicated clustering column names from the source metadata archive before renames apply. Supported sources include Snowflake clustering keys and Amazon Redshift sort keys.</td>
</tr>
<tr class="even">
<th><code>targetClusteringColumns</code></th>
<td>List of <code>string</code> values</td>
<td>Present when the target table is clustered</td>
<td>This list specifies the mapped clustering column names in BigQuery in priority order after translation and <code>clustering</code> rules apply.</td>
</tr>
<tr class="odd">
<th><code>sourcePrimaryKeyColumns</code></th>
<td>List of <code>string</code> values</td>
<td>Present when a primary key is extracted</td>
<td>This list records the unmapped source column names of the primary key in constraint order.</td>
</tr>
<tr class="even">
<th><code>sourceLocations</code></th>
<td>List of <code>string</code> values</td>
<td>Present on external or lakehouse source tables</td>
<td>This list records the storage location URIs extracted from external or lake-backed source tables.</td>
</tr>
<tr class="odd">
<th><code>targetLocations</code></th>
<td>List of <code>string</code> values</td>
<td>Present when storage location URIs exist after translation</td>
<td>This list records the storage location URIs retained after translation or set by an <code>external</code> location rule in a configuration YAML file, including on managed lakehouse tables. To check whether a table is external, inspect the SQL file at the <code>ddlPath</code> URI for a <code>CREATE EXTERNAL TABLE</code> statement.</td>
</tr>
<tr class="even">
<th><code>description</code></th>
<td><code>string</code></td>
<td>Present when a nonempty table or view comment exists</td>
<td>This string contains the comment from the source metadata archive or the text set by a relation <code>description</code> rule in a configuration YAML file.</td>
</tr>
<tr class="odd">
<th><code>ddlPath</code></th>
<td><code>string</code></td>
<td>Present when DDL is generated</td>
<td>This string provides the Cloud Storage <code>gs://</code> URI of the corresponding <code>CREATE TABLE</code> or <code>CREATE VIEW</code> SQL file under <code>metadata/relations/</code> .</td>
</tr>
<tr class="even">
<th><code>columns</code></th>
<td>List of <code>object</code> values</td>
<td>Always present</td>
<td>This list contains the ordered column mapping entries for the table or view.</td>
</tr>
</tbody>
</table>

### Column-level fields

Each entry in the `columns` list contains the following fields:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Type</th>
<th>Presence</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th><code>sourceName</code></th>
<td><code>string</code></td>
<td>Always present</td>
<td>This string specifies the unquoted column name in the source table or view.</td>
</tr>
<tr class="even">
<th><code>sourceType</code></th>
<td><code>object</code></td>
<td>Always present</td>
<td><ul>
<li>The <code>genericName</code> field ( <code>string</code> , always present) specifies the normalized source type in the translation engine, such as <code>BIGINT</code> , <code>NUMERIC</code> , <code>VARCHAR</code> , <code>JSON</code> , <code>STRUCT</code> , <code>Array</code> , or <code>Map</code> .</li>
<li>The <code>name</code> field ( <code>string</code> , optional) records the raw dialect type name on top-level table columns when the metadata archive preserves it. Examples include Teradata <code>I8</code> and Snowflake <code>VARIANT</code> . Metadata translation omits this field on compiled views, nested type definitions, and archives from sources such as Databricks and Hive.</li>
<li>The <code>precision</code> and <code>scale</code> fields ( <code>integer</code> , optional) specify character length, numeric precision and scale, or fractional-seconds precision on scalar types.</li>
<li>The <code>elementType</code> field ( <code>object</code> , present on <code>Array</code> types) contains a nested type object that describes the array element type.</li>
<li>The <code>fields</code> list (list of <code>object</code> values, present on <code>STRUCT</code> types) specifies ordered struct fields by <code>name</code> ( <code>string</code> ) and <code>type</code> (nested type <code>object</code> ).</li>
</ul></td>
</tr>
<tr class="odd">
<th><code>targetName</code></th>
<td><code>string</code></td>
<td>Always present</td>
<td>This string specifies the mapped BigQuery column name after attribute name rules apply. Metadata translation encloses column names that contain reserved keywords or special characters in backticks.</td>
</tr>
<tr class="even">
<th><code>targetType</code></th>
<td><code>object</code></td>
<td>Always present</td>
<td><ul>
<li>The <code>name</code> field ( <code>string</code> , always present) specifies the target BigQuery base data type, such as <code>INT64</code> , <code>STRING</code> , <code>NUMERIC</code> , <code>BIGNUMERIC</code> , <code>ARRAY</code> , or <code>STRUCT</code> . The <code>targetType</code> object doesn't include <code>genericName</code> .</li>
<li>The <code>precision</code> and <code>scale</code> fields ( <code>integer</code> , optional) specify parameterized bounds on target scalar types. Unless you configure <code>decimalPrecision: STRICT</code> , metadata translation widens <code>NUMERIC</code> precision to <code>29 + scale</code> to help prevent arithmetic overflow without increasing the 16-byte storage size. For example, <code>NUMBER(10, 2)</code> becomes <code>NUMERIC(31, 2)</code> .</li>
<li>The <code>elementType</code> field ( <code>object</code> , present on <code>ARRAY</code> types) defines the target array element type.</li>
<li>The <code>fields</code> list (list of <code>object</code> values, present on <code>STRUCT</code> types) specifies target struct fields by <code>name</code> and <code>type</code> . Source <code>Map</code> columns convert to an <code>ARRAY</code> of <code>STRUCT</code> values with <code>key</code> and <code>value</code> fields.</li>
</ul></td>
</tr>
<tr class="odd">
<th><code>description</code></th>
<td><code>string</code></td>
<td>Present when a nonempty column comment exists</td>
<td>This string contains the column comment extracted from the source metadata archive.</td>
</tr>
<tr class="even">
<th><code>notNull</code></th>
<td><code>boolean</code></td>
<td>Present only when <code>true</code></td>
<td>This boolean equals <code>true</code> when the column has a <code>NOT NULL</code> constraint. Nullable columns omit this field.</td>
</tr>
</tbody>
</table>

### Serialization and structural conventions

Schema mapping files follow these conventions:

- Metadata translation omits empty lists, null values, and `false` nullability flags from the YAML output, and files don't start with a `---` document marker.
- Schema mapping files don't include a `tableType` field. Views omit table-only layout, primary key, and location fields and include only the `sourceName` , `targetName` , `ddlPath` , `columns` , and optional `description` fields. To distinguish `CREATE TABLE` from `CREATE VIEW` statements, check the SQL file at the `ddlPath` URI.
- Base table YAML files also include internal CSV-staging fields such as `externalTableName` , `externalTableDdlPath` , `dataViewName` , and `dataViewDdlPath` alongside `metadata/external_tables/` and `metadata/data_view/` directories. Downstream BigQuery Migration Service tools ignore those fields.

## Limitations

Metadata translation and schema mapping files have the following limitations:

- Metadata translation is in [Preview](https://cloud.google.com/products#product-launch-stages) .
- Metadata translation generates `metadata/config/` files only from supported metadata ZIP archives that the metadata extractor produces. Greenplum metadata archives and dialects without a metadata archive, such as IBM Db2 and SQLite, don't produce schema mapping files. Primary key and `NOT NULL` extraction coverage also varies by source platform.
- Metadata translation generates per-table schema mapping files in `metadata/config/` only for objects in the metadata ZIP archive. If you pass standalone DDL SQL files as translation inputs, the translator converts them into BigQuery DDL scripts under `sql/` and applies your `*.config.yaml` rules. However, standalone DDL inputs don't generate YAML schema mapping files.

## What's next

- [Transform SQL translations with YAML](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation) .
- [Migrate code with the batch SQL translator](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator) .
