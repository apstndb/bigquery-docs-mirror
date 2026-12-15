---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/describe
uri: https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/describe
title: gcloud alpha bq migration lineage describe
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud alpha bq migration lineage describe - get the details or status of a lineage job

SYNOPSIS

`gcloud alpha bq migration lineage describe` [`LINEAGE_ID`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/describe#LINEAGE_ID) [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/describe#--location) = `LOCATION` \[ [`--endpoint-mode`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/describe#--endpoint-mode) = `ENDPOINT_MODE` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/bq/migration/lineage/describe#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(ALPHA)` When the job has finished, the URL of the web app that visualizes the lineage is in the lineage task's `taskResult.taskOutputs.LINEAGE.lineageOutput.webappUri` . Opening the web app requires the `bigquerymigration.lineageDbs.query` IAM permission.

EXAMPLES

To get the details of a lineage job with ID `12345678-1234-1234-1234-1234567890ab` in location `us-central1` , run:

```bash
gcloud alpha bq migration lineage describe 12345678-1234-1234-1234-1234567890ab --location=us-central1
```

POSITIONAL ARGUMENTS

`LINEAGE_ID`  
The ID of the lineage job to describe.

REQUIRED FLAGS

`--location` = `LOCATION`  
The location of the lineage job.

OPTIONAL FLAGS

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
