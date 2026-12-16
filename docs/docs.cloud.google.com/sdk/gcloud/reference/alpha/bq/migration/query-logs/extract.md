---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract
title: gcloud alpha bq migration query-logs extract
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha bq migration query-logs extract - extract query logs from a source data warehouse

SYNOPSIS

`gcloud alpha bq migration query-logs extract` [`--connector`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--connector) = `CONNECTOR` [`--output`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--output) = `OUTPUT` \[ [`--endpoint-mode`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--endpoint-mode) = `ENDPOINT_MODE` \] \[ [`--expected-owner`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--expected-owner) = `EXPECTED_OWNER` \] \[ [`--run-mode`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--run-mode) = `RUN_MODE` ; default="local"\] \[ [`--no-address`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--address) [`--gce-instance`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--gce-instance) = `GCE_INSTANCE` [`--gce-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--gce-service-account) = `GCE_SERVICE_ACCOUNT` [`--gce-startup-script-url`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--gce-startup-script-url) = `GCE_STARTUP_SCRIPT_URL` [`--network`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--network) = `NETWORK` [`--service-account-user`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--service-account-user) = `SERVICE_ACCOUNT_USER` [`--subnet`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--subnet) = `SUBNET` [`--zone`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--zone) = `ZONE` [`--password-secret-version`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--password-secret-version) = `PASSWORD_SECRET_VERSION` \| [`--prompt-for-password`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#--prompt-for-password) \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#GCLOUD-WIDE-FLAGS)` …` \] \[-- [`EXTRACTOR_ARGS`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/query-logs/extract#EXTRACTOR_ARGS) …\]

DESCRIPTION

`(ALPHA)` Extract query logs from a source data warehouse.

By default ( `--run-mode=local` ), the extractor runs on this machine and writes its output archive to `--output` , which can be either a local file or directory path or a Cloud Storage URI ( `gs://bucket/path` ). Writing to Cloud Storage in local mode uses Application Default Credentials (for example, from [`gcloud auth application-default login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/application-default/login) ). Local mode requires Java 11 or later on your `PATH` ; the `bqms` component of the gcloud CLI, which contains the extractor, is installed on first use if it is missing. To pass additional options to the Java virtual machine, set the `JAVA_OPTS` environment variable, for example `export JAVA_OPTS=-Xmx8G` (Linux and macOS) or `set JAVA_OPTS=-Xmx8G` (Windows Command Prompt) for large extractions, or `-Djavax.net.ssl.trustStore=…` for a custom trust store.

In local mode ( `--run-mode=local` ), the `bqms` component automatically downloads the required JDBC driver from Maven Central on first use for the `postgresql` , `greenplum` , `snowflake` , `redshift` (username/password authentication), `oracle` , `mysql` , and `sqlserver` connector families (including `-logs` and `-stats` variants), verifies its SHA-256 checksum, and caches it in `~/.cache/google-cloud-bqms/drivers/` (or `$XDG_CACHE_HOME/google-cloud-bqms/drivers/` ).

To override an automatically downloaded driver or run in an offline environment, pass `--driver` after `--` or place the driver JAR in `./drivers/` , `<sdk_root>/platform/bqms/drivers/` , or the directory specified by `BQMS_DRIVER_DIR` (and optionally set `BQMS_AUTO_DOWNLOAD_DRIVERS=false` or `BQMS_MAVEN_MIRROR` ).

For connectors that require user-supplied proprietary JDBC drivers ( `teradata` , `netezza` , and `vertica` ), download the vendor driver JAR and pass its path with `--driver` after `--` .

The `hiveql` connector connects over Thrift without a JDBC driver. `databricks` uses the REST API for Unity Catalog, while `databricks` and `databricks-logs` automatically download `databricks-jdbc` when `--warehouse` or `--cluster` is passed; for offline overrides, place the driver JAR in `./drivers/` , `<sdk_root>/platform/bqms/drivers/` , or `BQMS_DRIVER_DIR` (Databricks connectors do not accept `--driver` ).

With `--run-mode=cloud` , the extractor runs on a Compute Engine instance in your project instead and writes its output archive to the Cloud Storage URI given by `--output` . Non-secret arguments after `--` are passed to the instance through instance metadata. To supply a database password in cloud mode without exposing it in shell history or CLI logs, either pass `--password-secret-version` referencing an existing Secret Manager secret version containing only the password (recommended for automation), or pass `--prompt-for-password` (or a bare `--password` flag after `--` ) to be prompted interactively. Inline credential flags (such as `--password=VALUE` ) and credentials embedded in `--url` are rejected in cloud mode.

When `--output` is a Cloud Storage URI ( `gs://bucket/path` ), the command verifies before running the extractor that the bucket belongs to `--expected-owner` (or the active `core/project` property if `--expected-owner` is not specified) and does not allow public access. This requires `storage.buckets.list` permission (for example, `roles/storage.bucketViewer` ) on the owner project, object write permissions ( `roles/storage.objectUser` or `roles/storage.objectCreator` ) on the bucket, and `storage.buckets.getIamPolicy` permission ( `roles/storage.admin` ) on the bucket if Public Access Prevention is not enforced on the bucket.

Arguments after `--` are forwarded to the extractor unchanged. For the available connectors and their arguments, see <https://cloud.google.com/bigquery/docs/generate-metadata> .

EXAMPLES

To extract the last seven days (the default range) of Snowflake query logs to `gs://my-bucket/snowflake-logs/` using the extractor on this machine (which prompts for the password), run:

```bash
gcloud alpha bq migration query-logs extract --connector=snowflake-logs --output=gs://my-bucket/snowflake-logs/ -- --host=my-account.snowflakecomputing.com --user=my-user --database=MY_DB --warehouse=MY_WH
```

To run the same extraction interactively on a Compute Engine instance in zone `us-central1-a` (prompting for the password), run:

```bash
gcloud alpha bq migration query-logs extract --connector=snowflake-logs --output=gs://my-bucket/snowflake-logs/ --run-mode=cloud --zone=us-central1-a --prompt-for-password -- --host=my-account.snowflakecomputing.com --user=my-user --database=MY_DB --warehouse=MY_WH
```

To run an automated extraction on a Compute Engine instance using a database password stored in Secret Manager, run:

```bash
gcloud alpha bq migration query-logs extract --connector=snowflake-logs --output=gs://my-bucket/snowflake-logs/ --run-mode=cloud --zone=us-central1-a --password-secret-version=projects/my-project/secrets/db-password/versions/latest -- --host=my-account.snowflakecomputing.com --user=my-user --database=MY_DB --warehouse=MY_WH
```

POSITIONAL ARGUMENTS

\[-- `EXTRACTOR_ARGS` …\]  
Arguments forwarded to the extractor.

The '--' argument must be specified between gcloud specific args on the left and EXTRACTOR_ARGS on the right.

REQUIRED FLAGS

`--connector` = `CONNECTOR`  
Query logs connector to use for extraction (for example, `snowflake-logs` , `teradata-logs` , `redshift-raw-logs` , or `redshift-serverless-logs` ). Must be the exact query logs connector name expected by the backend, not a metadata connector.

`--output` = `OUTPUT`  
Target path for the extracted archive: a Cloud Storage URI ( `gs://bucket/path` ) or, with `--run-mode=local` , a local file or directory path.

OPTIONAL FLAGS

`--endpoint-mode` = `ENDPOINT_MODE`

Specifies endpoint mode for a given command. Regional endpoints provide enhanced data residency and reliability by ensuring your request is handled entirely within the specified Google Cloud region. This differs from global endpoints, which may process parts of the request outside the target region. Overrides the default `regional/endpoint_mode` property value for this command invocation. `ENDPOINT_MODE` must be one of:

`global`  
(Default) Use global rather than regional endpoints.

`regional`  
Only use regional endpoints. An error will be raised if a regional endpoint is not available for a given command.

`regional-preferred`  
Use regional endpoints when available, otherwise use global endpoints. Recommended for most users.

`--expected-owner` = `EXPECTED_OWNER`

Expected owner project ID of the `--output` Cloud Storage bucket. Defaults to the active `core/project` property.

`--run-mode` = `RUN_MODE` ; default="local"

Run mode for the extractor. `RUN_MODE` must be one of: `local` , `cloud` .

Cloud run mode options (--run-mode=cloud).

`--no-address`

Do not assign external IP to Compute Engine instance.

`--gce-instance` = `GCE_INSTANCE`

Name of the Compute Engine instance.

`--gce-service-account` = `GCE_SERVICE_ACCOUNT`

Service account for Compute Engine instance.

`--gce-startup-script-url` = `GCE_STARTUP_SCRIPT_URL`

URL to startup script.

`--network` = `NETWORK`

Network for Compute Engine instance.

`--service-account-user` = `SERVICE_ACCOUNT_USER`

User to grant serviceAccountUser role.

`--subnet` = `SUBNET`

Subnet for Compute Engine instance.

`--zone` = `ZONE`

Zone to launch Compute Engine instance.

Database password options for cloud mode.

At most one of these can be specified:

`--password-secret-version` = `PASSWORD_SECRET_VERSION`  
Resource name of an existing Secret Manager secret version ( `projects/PROJECT/secrets/SECRET/versions/VERSION` ) containing only the database password. The secret is read by the Compute Engine instance and is never modified by this command.

`--prompt-for-password`  
Prompt interactively for the database password before launching the Compute Engine instance. The password is stored in a temporary Secret Manager secret with a short TTL and deleted when extraction finishes.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

REGIONAL ENDPOINTS

This command supports regional endpoints. To use regional endpoints for this command, use the `--endpoint-mode=regional-preferred` flag. To use regional endpoints by default, run `$ `[`gcloud config set`](https://docs.cloud.google.com/sdk/gcloud/reference/config/set)` regional/endpoint_mode regional-preferred` .

NOTES

This command is currently in alpha and might change without notice. If this command fails with API permission errors despite specifying the correct project, you might be trying to access an API with an invitation-only early access allowlist.
