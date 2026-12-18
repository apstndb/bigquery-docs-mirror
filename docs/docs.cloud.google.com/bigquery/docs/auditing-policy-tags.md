---
name: documents/docs.cloud.google.com/bigquery/docs/auditing-policy-tags
uri: https://docs.cloud.google.com/bigquery/docs/auditing-policy-tags
title: Audit policy tags
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Audit policy tags

You can use Cloud Logging to audit policy tag activities. Audit logs help you identify which policy tag changed and which principals granted, revoked, or received access. For more information, see the [Cloud Logging documentation](https://docs.cloud.google.com/logging/docs) .

For an overview of policy tags and column-level access control, see [Introduction to column-level access control](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro) .

The `datacatalog.googleapis.com` Policy Tag Manager API methods and audit logs remain active for policy tags. To audit data policies used with dynamic data masking, see [BigQuery Data Policy audit logging](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging) .

## Before you begin

To run the `gcloud` CLI commands in this document, configure authentication for the Google Cloud CLI:

In the Google Cloud console, activate Cloud Shell.

At the bottom of the Google Cloud console, a [Cloud Shell](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works) session starts and displays a command-line prompt. Cloud Shell is a shell environment with the Google Cloud CLI already installed and with values already set for your current project. It can take a few seconds for the session to initialize.

### Required roles

To get the permissions that you need to audit policy tag access and inherited permissions, ask your administrator to grant you the following IAM roles:

- View Admin Activity audit logs: [Logs Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/logging#logging.viewer) ( `roles/logging.viewer` ) on the target project, folder, or organization
- Query effective allow policies with Policy Analyzer: [Cloud Asset Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/cloudasset#cloudasset.viewer) ( `roles/cloudasset.viewer` ) on the target organization or folder
- Inspect allow policies on taxonomies and policy tags directly: [Data Catalog Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog#datacatalog.viewer) ( `roles/datacatalog.viewer` ) on the target taxonomy or policy tag

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

For more information about viewing logs, see the [Cloud Logging access control guide](https://docs.cloud.google.com/logging/docs/access-control) .

## Viewing logs for policy tag events

Calls to `PolicyTagManager.SetIamPolicy` generate Admin Activity audit logs, which are enabled by default. For more information, see [Admin Activity audit logs](https://docs.cloud.google.com/logging/docs/audit#admin-activity) .

1.  In the Google Cloud console, go to the **Logs Explorer** page.

2.  Optional: If the query editor is hidden, turn on **Show query** .

3.  In the query editor, enter the following query to filter for `SetIamPolicy` events on policy tags and taxonomies:

    ```
    protoPayload.serviceName="datacatalog.googleapis.com"
    protoPayload.methodName="google.cloud.datacatalog.v1.PolicyTagManager.SetIamPolicy"
    ```

    To include both `v1` and `v1beta1` API calls, use `protoPayload.methodName:"PolicyTagManager.SetIamPolicy"` instead of an exact method match.

4.  Click **Run query** .

5.  In the query results, click a log entry to view details about the `SetIamPolicy` call.

6.  Optional: To narrow the results to a single taxonomy or policy tag, click the `protoPayload.resourceName` value in the expanded entry and select **Show matching entries** .

7.  Expand the following fields to check the call outcome, actor, and resulting allow policy bindings:

    - **`protoPayload.status` .** Check whether the call returned a non-zero `code` error. Admin Activity audit logs also record failed `SetIamPolicy` attempts (such as `PERMISSION_DENIED` or `etag` conflicts) where `protoPayload.request.policy.bindings` is still populated.
    - **`protoPayload.authenticationInfo.principalEmail` .** The email address of the principal that called `PolicyTagManager.SetIamPolicy` .
    - **`protoPayload.response.bindings` .** The resulting Identity and Access Management (IAM) allow policy on successful calls, including principals and roles. `protoPayload.response` is omitted on failed calls, and Data Catalog audit logs don't include a `policyDelta` field, so unchanged bindings still appear and revoked principals are omitted.

8.  Optional: To determine which principals were granted or revoked access, expand the immediately preceding successful `SetIamPolicy` log entry for the same resource. Compare its `protoPayload.response.bindings` field with the more recent entry, or copy the JSON of both entries to compare them.

    If no earlier successful `SetIamPolicy` entry exists within your log retention period, all principals in `bindings` received access either in that call or before the retention window. For more information, see [Logs retention periods](https://docs.cloud.google.com/logging/quotas#logs_retention_periods) .

## Audit inherited Fine-Grained Reader access

To read unmasked data in columns protected by policy tags, a principal must have the **Fine-Grained Reader** ( `roles/datacatalog.categoryFineGrainedReader` ) role or another role that includes the `datacatalog.categories.fineGrainedGet` permission. For more information, see the [Fine-Grained Reader](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog#datacatalog.categoryFineGrainedReader) role.

IAM permissions inherit down the resource hierarchy. Even when audit logs show no direct grant on a policy tag, a principal can inherit `roles/datacatalog.categoryFineGrainedReader` from a parent policy tag, taxonomy, project, folder, or organization.

Where allow policy changes are logged depends on the resource level:

- **Parent policy tags and taxonomies.** Allow policy changes for these resources appear in `datacatalog.googleapis.com` audit logs.
- **Projects, folders, and organizations.** Allow policy changes at these hierarchy levels appear in `cloudresourcemanager.googleapis.com` audit logs rather than `datacatalog.googleapis.com` .

Folder- and organization-level allow policy changes are logged on the folder ( `folders/ `` FOLDER_ID `` /logs/...` ) or organization ( `organizations/ `` ORGANIZATION_ID `` /logs/...` ) resource, so a project-scoped query misses them.

### Query project, folder, and organization audit logs

To view folder-, organization-, or project-level `SetIamPolicy` audit logs, select one of the following options:

### Console

1.  In the Google Cloud console, select the target project, folder, or organization in the resource selector.

2.  Go to the **Logs Explorer** page.

3.  Optional: If the query editor is hidden, turn on **Show query** .

4.  In the query editor, enter the following query to filter for `SetIamPolicy` events at the project, folder, or organization level:

    ```
    protoPayload.serviceName="cloudresourcemanager.googleapis.com"
    protoPayload.methodName:"SetIamPolicy"
    ```

5.  Click **Run query** .

6.  In each Resource Manager `SetIamPolicy` log entry, inspect the `protoPayload.serviceData.policyDelta.bindingDeltas` field to identify added or removed role bindings.

### gcloud

1.  Run the `gcloud logging read` command with `--project` , `--folder` , or `--organization` (or query an aggregated log sink if your organization routes audit logs centrally):

    ```bash
    gcloud logging read \
        'protoPayload.serviceName="cloudresourcemanager.googleapis.com" AND protoPayload.methodName:"SetIamPolicy"' \
        --folder=FOLDER_ID \
        --freshness=30d
    ```

    Replace `FOLDER_ID` with the ID of your folder.

    For organization-level logs, replace `--folder= `` FOLDER_ID` with `--organization= `` ORGANIZATION_ID` . For project-level logs, replace `--folder= `` FOLDER_ID` with `--project= `` PROJECT_ID` . By default, `gcloud logging read` returns entries from the last 24 hours ( `--freshness=1d` ), so adjust `--freshness` or add a `timestamp` filter to inspect older logs. For more information, see the [`gcloud logging read` command](https://docs.cloud.google.com/sdk/gcloud/reference/logging/read) .

2.  In each returned `SetIamPolicy` entry, inspect the `protoPayload.serviceData.policyDelta.bindingDeltas` field to identify added or removed role bindings.

### Check effective allow policies with Policy Analyzer

For `roles/datacatalog.categoryFineGrainedReader` and `datacatalog.categories.fineGrainedGet` , Policy Analyzer covers only project-, folder-, and organization-level grants. Policy Analyzer doesn't inspect IAM bindings on taxonomies or policy tags, which you must check directly in Data Catalog.

To check effective allow policies across projects, folders, and organizations, choose an organization or folder scope in Policy Analyzer and query for `roles/datacatalog.categoryFineGrainedReader` or the `datacatalog.categories.fineGrainedGet` permission. For instructions, see [Determine which principals have certain roles or permissions](https://docs.cloud.google.com/policy-intelligence/docs/analyze-iam-policies#principal-query-all) .

## What's next

- Review [Best practices for using policy tags in BigQuery](https://docs.cloud.google.com/bigquery/docs/best-practices-policy-tags) .
- View [BigQuery Data Policy audit logging](https://docs.cloud.google.com/bigquery/docs/column-data-masking-audit-logging) for auditing data policies used with dynamic data masking.
- Query [Column-level access history](https://docs.cloud.google.com/bigquery/docs/audit-data-access#column-level-access-history) using the `TableDataRead.fields` field to identify which columns were accessed during table reads.
- See [Troubleshoot access control issues](https://docs.cloud.google.com/bigquery/docs/troubleshoot-access-control) to diagnose permission errors.
