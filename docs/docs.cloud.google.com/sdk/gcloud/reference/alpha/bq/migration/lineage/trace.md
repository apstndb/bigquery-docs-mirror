---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace
title: gcloud alpha bq migration lineage trace
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha bq migration lineage trace - trace the data lineage of a source data warehouse

SYNOPSIS

`gcloud alpha bq migration lineage trace` [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace#--location) = `LOCATION` ( [`--source-gcs-uris`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace#--source-gcs-uris) =\[ `URI` , …\] [`--source-local-dirs`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace#--source-local-dirs) =\[ `LOCAL_DIR` = `CLOUD_STORAGE_URI` , …\]) \[ [`--async`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace#--async) \] \[ [`--endpoint-mode`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace#--endpoint-mode) = `ENDPOINT_MODE` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/trace#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(ALPHA)` Traces how data flows between the tables and columns of a source data warehouse from its query logs and metadata. Extract metadata and query logs from the source system as ZIP archives (for example, using [`gcloud alpha bq migration metadata extract`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/metadata/extract) and [`gcloud alpha bq migration query-logs extract`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract) ), upload them to a Cloud Storage folder, and pass the folder with `--source-gcs-uris` (or upload a local folder with `--source-local-dirs` ). Supported source systems are Teradata, Redshift, Snowflake, and BigQuery.

The lineage job can take several hours for large inputs. Pass `--async` to return right after the job is created, and check its status later with [`gcloud alpha bq migration lineage describe`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/describe) . When the job finishes, the URL of the web app that visualizes the lineage is in `webappUri` . Opening the web app requires the `bigquerymigration.lineageDbs.query` IAM permission.

EXAMPLES

To trace the lineage of the query logs and metadata in a Cloud Storage folder in location `us-central1` , run:

```bash
gcloud alpha bq migration lineage trace --location=us-central1 --source-gcs-uris=gs://my-bucket/extracted-logs/
```

To upload extracted metadata and query log archives from a local directory and trace their lineage without waiting for the job to finish, run:

```bash
gcloud alpha bq migration lineage trace --location=us-central1 --source-local-dirs=./extracted-logs=gs://my-bucket/extracted-logs/ --async
```

REQUIRED FLAGS

`--location` = `LOCATION`

The location to run the lineage job in.

The extracted metadata and query log archives to trace the lineage of.

At least one of these must be specified:

`--source-gcs-uris` =\[ `URI` ,…\]  
List of Cloud Storage folder URIs containing the extracted metadata and query log ZIP archives. All files under the folders are processed.

`--source-local-dirs` =\[ `LOCAL_DIR` = `CLOUD_STORAGE_URI` ,…\]  
Map of local directories to their corresponding Cloud Storage URIs (e.g., local_dir=gs://bucket/path). The local directories will be uploaded to the specified Cloud Storage URIs before the lineage job starts, and those Cloud Storage URIs will be automatically included in the lineage job.

OPTIONAL FLAGS

`--async`  
Return immediately, without waiting for the operation in progress to complete.

`--endpoint-mode` = `ENDPOINT_MODE`  
Specifies endpoint mode for a given command. Regional endpoints provide enhanced data residency and reliability by ensuring your request is handled entirely within the specified Google Cloud region. This differs from global endpoints, which may process parts of the request outside the target region. Overrides the default `regional/endpoint_mode` property value for this command invocation. `ENDPOINT_MODE` must be one of:

`global`  
(Default) Use global rather than regional endpoints.

`regional`  
Only use regional endpoints. An error will be raised if a regional endpoint is not available for a given command.

`regional-preferred`  
Use regional endpoints when available, otherwise use global endpoints. Recommended for most users.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

REGIONAL ENDPOINTS

This command supports regional endpoints. To use regional endpoints for this command, use the `--endpoint-mode=regional-preferred` flag. To use regional endpoints by default, run `$ `[`gcloud config set`](https://docs.cloud.google.com/sdk/gcloud/reference/config/set)` regional/endpoint_mode regional-preferred` .

NOTES

This command is currently in alpha and might change without notice. If this command fails with API permission errors despite specifying the correct project, you might be trying to access an API with an invitation-only early access allowlist.
