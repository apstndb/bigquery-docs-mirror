---
name: documents/docs.cloud.google.com/bigquery/docs/troubleshoot-migrations
uri: https://docs.cloud.google.com/bigquery/docs/troubleshoot-migrations
title: Troubleshoot migration issues
description: Troubleshoot common issues when migrating your data warehouse to BigQuery, including migration assessment, SQL translation, and metadata generation errors.
data_source: docs.cloud.google.com
---

# Troubleshoot migration issues

You can diagnose and resolve common errors when migrating your data warehouse from sources such as Teradata, Amazon Redshift, Oracle, Databricks, Apache Spark, or Apache Hive to BigQuery. These troubleshooting steps cover migration assessment, interactive and batch SQL translation, and metadata generation using the BigQuery migration extractor tool.

To inspect job execution details, error codes, and slot usage for migrated queries and jobs, you can also query the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) .

## Migration assessment

The following sections explain common issues and troubleshooting techniques for migrating your data warehouse to BigQuery.

### Metadata and query log extraction errors

To troubleshoot errors and warnings in the migration extractor tool terminal output from metadata or query log extraction, see [Troubleshooting](https://docs.cloud.google.com/bigquery/docs/generate-metadata#troubleshooting) .

### Change the assessment location or resolve location mismatches

When you start a BigQuery migration assessment in the Google Cloud console, you don't select a separate workflow location. Instead, the Google Cloud console uses the location of the Cloud Storage bucket that contains your input files as the workflow location. This is supported only when the bucket's location is a single region, such as `us-central1` , or the `US` or `EU` multi-region.

If the bucket's location code is a [dual-region](https://docs.cloud.google.com/storage/docs/locations#location-dr) location, such as `NAM4` , or the `ASIA` multi-region, the **Path to input files** field shows an error asking you to select a bucket in a single region, `US` , or `EU` , and you can't create the assessment from that bucket. If the bucket location is supported, but the destination dataset isn't in the workflow location (or in a region within `US` or `EU` when the workflow runs in that multi-region), the workflow is created, and the assessment fails when it starts processing with a location validation error.

To change the assessment location to a supported location or to resolve a location mismatch, you can run the assessment in a different location without downloading or re-uploading your extracted ZIP files from a local machine by doing the following:

1.  [Create a Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/creating-buckets) in a supported target location, such as `us-central1` , `US` , or `EU` .

2.  Copy your existing ZIP archives directly between buckets by using the Google Cloud CLI [`gcloud storage cp`](https://docs.cloud.google.com/sdk/gcloud/reference/storage/cp) command:

    ```bash
    gcloud storage cp \
      gs://SOURCE_BUCKET/SOURCE_FOLDER/*.zip \
      gs://TARGET_BUCKET/TARGET_FOLDER/
    ```

    Replace the following:

    - `SOURCE_BUCKET` : the name of the existing Cloud Storage bucket that contains your extracted ZIP files.
    - `SOURCE_FOLDER` : the folder path in the source bucket where your ZIP files are stored.
    - `TARGET_BUCKET` : the name of the Cloud Storage bucket in your target location.
    - `TARGET_FOLDER` : the destination folder path in the target bucket.

    Copying objects between locations can incur Cloud Storage [data transfer charges](https://docs.cloud.google.com/storage/pricing) , and you pay for storage in both buckets until you delete the source objects.

3.  Start a [migration assessment](https://docs.cloud.google.com/bigquery/docs/migration-assessment#run-migration-assessment) using `gs:// `` TARGET_BUCKET `` / `` TARGET_FOLDER `` /` as the input path. Keep **Automatically create the new BigQuery dataset** selected, or select an empty BigQuery dataset in the target location. If the target location is the `US` or `EU` multi-region, select an empty dataset in that multi-region or in a region within it.

### Hive migration errors

The following sections describe common issues that you might encounter when you plan to migrate your data warehouse from Hive to BigQuery.

The `hadoop-migration-assessment` query logs extraction logging hook writes debug log messages in your `hive-server2` logs. If you encounter any issues, review the logging hook debug logs, which contain the `MigrationAssessmentLoggingHook` string.

#### Handle the `ClassNotFoundException` error

This error occurs when the `hive-server2` process can't locate `com.google.cloud.bigquery.dwhassessment.hooks.MigrationAssessmentLoggingHook` during query compilation.

Ensure that you added the logging hook JAR file to the `auxlib` folder on the Hive cluster, or that you specified the full path to the JAR file in the `hive.aux.jars.path` property—for example, `file:// `` AUXLIB_PATH `` /HiveMigrationAssessmentQueryLogsHooks_deploy.jar` .

If the error persists, do the following:

- **Verify the JAR location on Cloudera (CDP or CDH):** In Cloudera environments, auxiliary JAR properties ( `hive.aux.jars.path` ) might not reliably load into the root query compilation classloader. To resolve this issue, copy the logging hook JAR file directly into the core Hive library directory on all HiveServer2 hosts—for example, `/opt/cloudera/parcels/CDH/lib/hive/lib/` .

- **Verify the configuration scope:** If you use Cloudera Manager, ensure that you place the logging hook configuration properties (for example, `hive.exec.pre.hooks` , `hive.exec.post.hooks` , `hive.exec.failure.hooks` , and `dwhassessment.hook.base-directory` ) in the active execution engine configuration snippet. For example, if your cluster uses Tez execution, add the XML properties to Hive on Tez Advanced Configuration Snippet (Safety Valve) fields for `hive-site.xml` , or on the service-wide Hive safety valve, rather than in the standalone HiveServer2 configuration snippets. After you save the changes, restart the Hive service, including the HiveServer2 and Hive Metastore roles.

#### Subfolders don't appear in the configured folder

This issue might be caused by a misconfiguration or problems during logging hook initialization.

Search your `hive-server2` debug logs for the following logging hook messages:

```
Unable to initialize logger, logging disabled
```

```
Log dir configuration key 'dwhassessment.hook.base-directory' is not set,
logging disabled.
```

```
Error while trying to set permission
```

Review the issue details and see if there is anything that you need to correct to fix the problem.

#### Files don't appear in the folder

This issue might be caused by problems encountered during event processing or while writing to a file.

Search your `hive-server2` debug logs for the following logging hook messages:

```
Failed to close writer for file
```

```
Got exception while processing event
```

```
Error writing record for query
```

Review the issue details and see if there is anything that you need to correct to fix the problem.

#### Some query events are missed

This issue might be caused by a logging hook thread queue overflow.

Search your `hive-server2` debug logs for the following logging hook message:

```
Writer queue is full. Ignoring event
```

If you find this message, consider increasing the `dwhassessment.hook.queue.capacity` parameter.

### Databricks migration errors

The following sections describe common issues that you might encounter when you extract metadata from Databricks for BigQuery migration assessment.

#### Notebook widgets fail to render or workspace imports fail on Databricks on Google Cloud

This issue might occur when running the Discovery Notebook on Databricks on Google Cloud, where HTML widgets or local helper module imports might fail on older cluster runtimes.

Verify that your cluster uses Databricks Runtime 11.3 or later on an active managed cluster.

#### Extraction takes too long, runs out of memory, or misses table storage metrics

This issue can occur where large Databricks environments or wide historical query windows can cause long execution times or driver memory pressure, and unsupported cluster modes prevent table storage extraction.

To troubleshoot this issue, verify the following settings:

- **Cluster access mode:** Ensure that the notebook runs on a managed cluster configured with **Dedicated** access mode. Serverless compute and shared access mode clusters can't extract table storage size metrics.
- **Lookback window:** Reduce the configured lookback window to 30-60 days so that system table queries scan a bounded volume of historical logs.
- **Cluster machine type:** Use a machine type with more memory and CPUs to reduce execution time.

#### Insufficient permissions prevent metadata extraction

Metadata extraction might fail due to insufficient permissions. To resolve this error, do the following:

- Check that all the required roles are granted to either the Service Principal or the user generating the PAT.

- Check that access for the Service Principal is granted to the workspaces required for the extraction.

- Check that UC catalogs are attached to the current workspace and access to them is granted to the user running the notebook.

- Optionally: run the provided `add_permissions` notebook to automate the process of granting permissions.

#### The notebook fails to start with a target directory write error

The notebook probes the provided output path by writing an empty file to it. If it is not able to write the file it fails fast to avoid extraction when saving the results is not possible.

To resolve this error, check that the provided output path is correct and that the service principal has write access to it.

## Interactive SQL translator

The following sections describe commonly encountered errors when using the interactive SQL translator.

### `RelationNotFound` or `AttributeNotFound` translation issues

After translating a query using the [interactive SQL translator](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator#translate_a_query_into_standard_sql) , you might encounter a failed translation with the `RelationNotFound` or `AttributeNotFound` error.

You can find failed translations by going to the **Translation details** page in BigQuery in the Google Cloud console and opening the **Log Messages** tab.

To ensure the most accurate translation, you can enter the data definition language (DDL) statements for any tables used in a query prior to the query itself. For example, if you want to translate the Amazon Redshift query `select table1.field1, table2.field1 from table1, table2 where table1.id = table2.id;` , enter the following SQL statements into the interactive SQL translator:

```sql
create table schema1.table1 (id int, field1 int, field2 varchar(16));
create table schema1.table2 (id int, field1 varchar(30), field2 date);

select table1.field1, table2.field1
from table1, table2
where table1.id = table2.id;
```

#### Fix translation issues with Gemini

> **Preview**
>
> This product or feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA products and features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Note:** To request feedback or support for this feature, contact <bq-edw-migration-support@google.com> .

To fix failed translation jobs with the `RelationNotFound` or `AttributeNotFound` errors, you can also use Gemini to resolve these issues:

1.  In BigQuery in the Google Cloud console, go to the **Translation details** page and open the **Log Messages** tab.
2.  Click the query that has the message `RelationNotFound` or `AttributeNotFound` in the **Category** column.
3.  Click **Suggested fix** .
4.  Click **Apply** .
5.  To retranslate the query, click **Translate** .

## Batch SQL translator

The following sections describe commonly encountered errors when using the batch SQL translator.

### `RelationNotFound` or `AttributeNotFound` translation issues

After translating a query using the [batch SQL translator](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator#submit_a_translation_job) , you might encounter a failed translation with the `RelationNotFound` or `AttributeNotFound` error.

You can find failed translations by going to the **Translation details** page in BigQuery in the Google Cloud console and opening the **Log Messages** tab.

Translation works best with metadata DDLs. When SQL object definitions can't be found, the translation engine raises `RelationNotFound` or `AttributeNotFound` issues. We recommend using the metadata extractor to generate metadata packages to make sure all object definitions are present. Adding metadata is the recommended first step to resolve most translation errors, because this step often fixes many other errors that are indirectly caused by a lack of metadata.

For more information, see [Generate metadata for translation and assessment](https://docs.cloud.google.com/bigquery/docs/generate-metadata) .

#### Fix translation issues with Gemini

> **Preview**
>
> This product or feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA products and features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Note:** To request feedback or support for this feature, contact <bq-edw-migration-support@google.com> .

To fix failed translation jobs with the `RelationNotFound` or `AttributeNotFound` errors, you can also use Gemini to resolve these issues:

1.  Go to the **Translation details** page and open the **Log Messages** tab.

2.  Click the query that has the message `RelationNotFound` or `AttributeNotFound` in the **Category** column.

3.  To go to the file and line containing the error in the code tab, click the

    error message.

4.  In the **Action** column, click **Suggested fix** .

5.  Select one of the following options, **Apply** or **Apply and rerun** :

    - To copy the generated schema file from the output directory to the input directory, click **Apply** .
    - To copy the generated schema file from the output directory to the input directory and open a rerun window, click **Apply and rerun** .

### `SyntaxError` or `LexicalError` translation issues

When translating SQL scripts, you might see multiple `SyntaxError` or `LexicalError` messages in the translation report.

All input files must contain valid SQL in your source dialect. This issue occurs when input files contain any of the following elements:

- Invalid SQL syntax
- Unresolved template variables or templated SQL expressions
- Non-SQL code, such as Python or Scala notebook cells
- Notebook magic commands, such as `%sql` or `%run`
- Databricks notebook widgets or parameters, such as `${param}` or `:param`

To resolve this issue, include only valid SQL statements in your input files and resolve any template variables or parameters before uploading the files for translation. For more information about preparing input files, see [Collect source files](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator#collect_source_files) and [Prepare your Databricks SQL input files](https://docs.cloud.google.com/bigquery/docs/migration/databricks-sql#prepare-input-files) .

### `NoSuchFunction` translation issues for user-defined functions

When translating queries that call custom user-defined functions (UDFs), you might see `NoSuchFunction` messages in the translation report. Because custom UDFs aren't built into your source SQL dialect, the translation service doesn't recognize their input and output data types by default.

To resolve this issue, provide the UDF definitions to the translator by using one of the following methods:

- Include the `CREATE FUNCTION` DDL statements for your UDFs in your translation input files alongside the SQL queries that reference the UDFs.
- Register the UDF signatures in a [configuration YAML file](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#udf_specification) .

## Generate metadata for translation and assessment

The following sections explain some common issues and troubleshooting techniques for the migration extractor tool.

### Out of memory error

The `java.lang.OutOfMemoryError` error in the migration extractor tool terminal output is often related to insufficient memory for processing retrieved data. To address this issue, increase available memory or reduce the number of processing threads.

Cloud mode ( `--run-mode=cloud` ) runs on a temporary Compute Engine VM and ignores `JAVA_OPTS` . To increase maximum memory, run in local mode ( `--run-mode=local` ) and export the `JAVA_OPTS` environment variable:

### Linux

```
export JAVA_OPTS="-Xmx4G"
```

### Windows

```
set JAVA_OPTS="-Xmx4G"
```

You can reduce the number of processing threads (the default is 32, or 4 to 8 for `databricks` ) by including the `--thread-pool-size` flag. On `databricks` , `hiveql` , `redshift` , `redshift-raw-logs` , and `hdfs` , this flag sets the worker thread pool size; on `redshift-serverless-logs` , it sets only the JDBC connection pool size:

```
gcloud alpha bq migration metadata extract \
    --connector=CONNECTOR \
    --output=gs://BUCKET/PATH \
    -- \
    --thread-pool-size=1
```

For query log connectors ( `redshift-raw-logs` and `redshift-serverless-logs` ), use `gcloud alpha bq migration query-logs extract` instead of `metadata extract` .

Replace the following:

- `CONNECTOR` : the connector name for your source system.
- `BUCKET` : the name of your Cloud Storage bucket.
- `PATH` : the path of the output ZIP file in the bucket.

### Handling a `WARN...Task failed` error

You might sometimes see a `WARN [main] o.c.a.d.MetadataDumper [MetadataDumper.java:107] Task failed: ...` error in the migration extractor tool terminal output. The migration extractor tool submits multiple queries to the source system, and the output of each query is written to its own file. Seeing this issue indicates that one of these queries failed. However, the failure of one query doesn't prevent the execution of the other queries. If you see more than a couple of `WARN` errors, review the issue details and see if there's anything that you need to correct for the query to run appropriately. For example, if the database user you specified when running the migration extractor tool lacks permissions to read all metadata, try again with a user with the correct permissions.

In cloud mode ( `--run-mode=cloud` ), all required extraction queries must succeed for the migration extractor tool to upload an output archive.

### Teradata query logs extraction is slow

To improve the performance of joining tables that are specified by the `-Dteradata-logs.query-logs-table` and `-Dteradata-logs.sql-logs-table` flags, you can include an additional column of type `DATE` in the `JOIN` condition. This column must be defined in both tables and must be part of the Partitioned Primary Index. To include this column, use the `-Dteradata-logs.log-date-column` flag.

The following example shows how to use the `-Dteradata-logs.log-date-column` flag:

### Bash

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --user USER \
    --password \
    -Dteradata-logs.query-logs-table=historicdb.ArchivedQryLogV \
    -Dteradata-logs.sql-logs-table=historicdb.ArchivedDBQLSqlTbl \
    -Dteradata-logs.log-date-column=ArchiveLogDate
```

### Windows PowerShell

```
gcloud alpha bq migration query-logs extract `
    --connector=teradata-logs `
    --output=gs://BUCKET/teradata-logs.zip `
    -- `
    --driver PATH\terajdbc4.jar `
    --host HOST `
    --user USER `
    --password `
    "-Dteradata-logs.query-logs-table=historicdb.ArchivedQryLogV" `
    "-Dteradata-logs.sql-logs-table=historicdb.ArchivedDBQLSqlTbl" `
    "-Dteradata-logs.log-date-column=ArchiveLogDate"
```

Replace the following:

- `BUCKET` : the name of your Cloud Storage bucket.
- `PATH` : the absolute or relative path to the driver JAR file for this connection.
- `HOST` : the host address of your Teradata server.
- `USER` : the username for the database connection.

### Teradata row size limit exceeded

Teradata version 15 has a 64 KB row size limit. If the limit is exceeded, the migration extractor tool fails with the following message:

```
[Error 9804] [SQLState HY000] Response Row size or Constant Row size overflow
```

To resolve this error, either extend the row limit to 1 MB or split the rows into multiple rows:

- Install and enable the 1 MB Perm and Response Rows feature and current TTU software. For more information, see [Teradata Database Message 9804](https://docs.teradata.com/r/Teradata-VantageCloud-Lake-Analytics-Database-Messages/Database-Messages/9804) .
- Split the long query text into multiple rows by using the `-Dteradata.metadata.max-text-length` and `-Dteradata-logs.max-sql-length` flags.

The following command shows how to use the `-Dteradata.metadata.max-text-length` flag to split long query text into multiple rows of at most 10,000 characters each:

### Bash

```
gcloud alpha bq migration metadata extract \
    --connector=teradata \
    --output=gs://BUCKET/teradata.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --user USER \
    --password \
    -Dteradata.metadata.max-text-length=10000
```

### Windows PowerShell

```
gcloud alpha bq migration metadata extract `
    --connector=teradata `
    --output=gs://BUCKET/teradata.zip `
    -- `
    --driver PATH\terajdbc4.jar `
    --host HOST `
    --user USER `
    --password `
    "-Dteradata.metadata.max-text-length=10000"
```

The following command shows how to use the `-Dteradata-logs.max-sql-length` flag to split long query text into multiple rows of at most 10,000 characters each:

### Bash

```
gcloud alpha bq migration query-logs extract \
    --connector=teradata-logs \
    --output=gs://BUCKET/teradata-logs.zip \
    -- \
    --driver PATH/terajdbc4.jar \
    --host HOST \
    --user USER \
    --password \
    -Dteradata-logs.max-sql-length=10000
```

### Windows PowerShell

```
gcloud alpha bq migration query-logs extract `
    --connector=teradata-logs `
    --output=gs://BUCKET/teradata-logs.zip `
    -- `
    --driver PATH\terajdbc4.jar `
    --host HOST `
    --user USER `
    --password `
    "-Dteradata-logs.max-sql-length=10000"
```

Replace the following:

- `BUCKET` : the name of your Cloud Storage bucket.
- `PATH` : the absolute or relative path to the driver JAR file for this connection.
- `HOST` : the host address of your Teradata server.
- `USER` : the username for the database connection.

### Oracle connection issue

In common cases such as an invalid password or hostname, the migration extractor tool prints a meaningful error message describing the root issue. However, in some cases, the error message returned by the Oracle server might be generic and difficult to investigate.

One of these issues is `IO Error: Got minus one from a read call` . This error indicates that the connection to the Oracle server was established, but the server didn't accept the client and closed the connection. This issue typically occurs when the server accepts only `TCPS` connections. By default, the migration extractor tool uses the `TCP` protocol. To solve this issue, you must override the Oracle JDBC connection URL.

Instead of providing the `oracle-service` , `host` , and `port` flags, you can resolve this issue by providing the `url` flag in the following format: `jdbc:oracle:thin:@tcps:// `` HOST_NAME `` : `` PORT `` / `` ORACLE_SERVICE` . Typically, the `TCPS` port number used by the Oracle server is `2484` .

The following example shows how to specify the connection URL in the command:

```
gcloud alpha bq migration metadata extract \
    --connector=oracle-stats \
    --output=gs://BUCKET/oracle-stats.zip \
    -- \
    --url "jdbc:oracle:thin:@tcps://HOST_NAME:PORT/ORACLE_SERVICE" \
    --assessment \
    --user "USER" \
    --password
```

Replace the following:

- `BUCKET` : the name of your Cloud Storage bucket.
- `HOST_NAME` : the hostname or IP address of the Oracle server.
- `PORT` : the `TCPS` port number of the Oracle server (typically `2484` ).
- `ORACLE_SERVICE` : the Oracle service name.
- `USER` : the username for the database connection.

In addition to changing the connection protocol to `TCPS` , you might need to provide the trustStore SSL configuration that is required to verify the Oracle server certificate. A missing SSL configuration results in an `Unable to find valid certification path` error message. To resolve this issue in local mode ( `--run-mode=local` ), set the `JAVA_OPTS` environment variable:

### Linux

```
export JAVA_OPTS='-Djavax.net.ssl.trustStore="JKS_FILE_LOCATION" -Djavax.net.ssl.trustStoreType=JKS -Djavax.net.ssl.trustStorePassword="PASSWORD"'
```

### Windows

```
set JAVA_OPTS=-Djavax.net.ssl.trustStore="JKS_FILE_LOCATION" -Djavax.net.ssl.trustStoreType=JKS -Djavax.net.ssl.trustStorePassword="PASSWORD"
```

Depending on your Oracle server configuration, you might also need to provide the keyStore configuration. For more information about configuration options, see [Oracle Database JDBC Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/client-side-security.html) .

### Databricks Unity Catalog extraction returns fewer tables than expected

When extracting metadata from Databricks Unity Catalog, the migration extractor tool returns only the catalogs, schemas, and tables that the authenticating user or service principal has permission to browse.

To resolve this issue, grant the authenticating principal metastore administrator privileges, or grant the `USE CATALOG` , `USE SCHEMA` , and `BROWSE` privileges on each catalog that you want to extract, and then rerun the migration extractor tool. For more information about required permissions, see [Required Databricks permissions](https://docs.cloud.google.com/bigquery/docs/generate-metadata#databricks-permissions) .

### Databricks extraction fails with HTTP 429 rate-limit errors

When extracting metadata from a large Databricks Unity Catalog or legacy Hive metastore, the migration extractor tool might encounter `HTTP 429 Too Many Requests` responses from the Databricks REST API.

By default, the migration extractor tool throttles requests and retries rate-limited calls with exponential backoff. If the extraction still fails with `HTTP 429` errors, rerun the migration extractor tool during a period of lower API activity or use the `--database` flag to filter the extraction to specific catalogs.

## What's next

- Learn more about the [migration overview](https://docs.cloud.google.com/bigquery/docs/migration/migration-overview) .
- Learn how to run a [migration assessment](https://docs.cloud.google.com/bigquery/docs/migration-assessment) .
- Learn how to [translate queries with the interactive SQL translator](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator) .
- Learn how to [migrate code with the batch SQL translator](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator) .
- Learn how to [generate metadata for translation and assessment](https://docs.cloud.google.com/bigquery/docs/generate-metadata) .
