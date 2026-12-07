---
name: documents/docs.cloud.google.com/bigquery/docs/migration-intro
uri: https://docs.cloud.google.com/bigquery/docs/migration-intro
title: Introduction to BigQuery migration
description: A comprehensive solution for migrating your data warehouse to BigQuery
data_source: docs.cloud.google.com
---

# Introduction to BigQuery migration

The BigQuery Migration Service is a comprehensive solution that lets you migrate your data warehouse to BigQuery. It provides tools for each phase of migration—including assessment and planning, SQL translation for [a variety of SQL dialects](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations#supported_sql_dialects) , migration data validation, and data transfer to help you transition your workloads with minimal manual effort.

To access BigQuery Migration Service, in the Google Cloud console, go to the **BigQuery** page, and then select **Migration \> Services** .

## Migration capabilities and tools

With the BigQuery Migration Service, you can do the following:

- **Assess** : plan your data warehouse migration by running a [BigQuery migration assessment](https://docs.cloud.google.com/bigquery/docs/migration-assessment) .
- **Map schemas** ( [Preview](https://cloud.google.com/products#product-launch-stages) ): generate GoogleSQL data definition language (DDL) scripts and reusable per-table schema mapping files from your extracted source metadata before moving data or translating queries. For more information, see [Create a schema mapping with metadata translation](https://docs.cloud.google.com/bigquery/docs/migration/schema-mapping) .
- **Translate SQL** : the translation services automate the conversion of your SQL queries into GoogleSQL, including Gemini-enhanced SQL customization. You can use the [batch SQL translator](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator) , the [interactive SQL translator](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator) , the [SQL translation API](https://docs.cloud.google.com/bigquery/docs/api-sql-translator) , or the [BigQuery Migration Service MCP server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp) to migrate your workloads to BigQuery.
- **Visualize data flow** : use the [migration lineage service](https://docs.cloud.google.com/bigquery/docs/migration/migration-lineage) ( [Preview](https://cloud.google.com/products#product-launch-stages) ) to visualize the data flow in your source database, and to help you understand the data in your source database as you plan for a migration.
- **Transfer data** : set up a data transfer that loads data from your data source to BigQuery. For more information, see [What is the BigQuery Data Transfer Service?](https://docs.cloud.google.com/bigquery/docs/dts-introduction) .
- **Data validation** : after migrating your data to BigQuery, run the [data validation service](https://docs.cloud.google.com/bigquery/docs/migration/migration-validation) ( [Preview](https://cloud.google.com/products#product-launch-stages) ) to validate that your source and destination tables match.
- **Register or migrate open lakehouse** : migrate metadata from external catalogs, such as Apache Hive Metastore and Apache Iceberg REST Catalogs, to Lakehouse REST catalog tables for Apache Iceberg.

You can also use the following open-source tools to help you with your migration process:

- **Data migration tool** : use the [data migration tool](https://github.com/GoogleCloudPlatform/data-migration-tool) to automate your data warehouse migration to BigQuery. The tool uses the BigQuery Data Transfer Service, the BigQuery translation services, and the data validation tool to transfer data, translate and validate DDL, DML, and SQL queries.
- **BigQuery permission mapper** : use the [permission mapper](https://github.com/GoogleCloudPlatform/professional-services-bigquery-permission-mapper) to automate the creation and maintenance of user-modifiable permission maps. You can use the permission mapper to analyze and reconcile duplicate permissions and user groups, while also generating error reports. The tool outputs JSON and Terraform scripts for BigQuery group, user, and binding creation.
- **Managed Service for Apache Airflow templates** : use [Managed Service for Apache Airflow templates](https://github.com/GoogleCloudPlatform/professional-services-composer-templates) to simplify the creation of new Airflow DAGs or the migration of existing orchestrated jobs from on-premises to the cloud.
- **Cloud Foundation Fabric** : view [Terraform examples and modules for Google Cloud](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric) , including an organization-wide landing zone blueprint, reference blueprints for network patterns and product features, and a library of adaptable modules.

## Migration sources

The BigQuery Migration Service supports the migration of the following data warehouses to BigQuery:

- [Amazon Redshift](https://docs.cloud.google.com/bigquery/docs/migration/redshift-overview)
- [Hadoop, Hive, and Apache Spark](https://docs.cloud.google.com/bigquery/docs/migration/hive)
- [Databricks and Apache Spark SQL](https://docs.cloud.google.com/bigquery/docs/migration/databricks-sql)
- [IBM Netezza](https://docs.cloud.google.com/bigquery/docs/migration/netezza)
- [Oracle and Oracle Exadata](https://docs.cloud.google.com/bigquery/docs/migration/oracle-migration)
- [Snowflake](https://docs.cloud.google.com/bigquery/docs/migration/snowflake-migration-intro)
- [Teradata](https://docs.cloud.google.com/bigquery/docs/migration/teradata-migration-intro)

## Quotas

Quotas and limits apply to the number of jobs as well as the size of files. For more information on migration service quotas and limits, see [Quotas and limits](https://docs.cloud.google.com/bigquery/quotas#migration-api-limits) .

## Pricing

There is no charge to use the BigQuery Migration API. However, storage used for input and output files incurs the normal fees. For more information, see [Storage pricing](https://cloud.google.com/bigquery/pricing#storage) .

Additionally, you can use the [cost estimation functionality in Google Cloud Migration Center](https://docs.cloud.google.com/migration-center/docs/migration-center-overview) to generate a cost estimate of running your data warehouse setup that you migrate to BigQuery. For more information, see [Start a cost estimation](https://docs.cloud.google.com/migration-center/docs/estimate/start-estimation) and [Specify data warehousing requirements](https://docs.cloud.google.com/migration-center/docs/estimate/specify-datawarehouse-requirements) .

## What's next

- For more information on using the BigQuery Migration Service MCP server, see [Learn how to use the BigQuery Migration Service MCP server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp) .
- For more information on batch SQL translator, see [Batch SQL translator](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator) .
- For more information on using the interactive SQL translator, see [Interactive SQL translator](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator) .
- For more information on BigQuery migration assessment, see [BigQuery migration assessment](https://docs.cloud.google.com/bigquery/docs/migration-assessment) .
- Learn about the [Data Validation Tool](https://github.com/GoogleCloudPlatform/professional-services-data-validator#data-validation-tool) .
- For information about quotas and limits for the BigQuery Migration Service, see [Quotas and limits](https://docs.cloud.google.com/bigquery/quotas#migration-api-limits) .
