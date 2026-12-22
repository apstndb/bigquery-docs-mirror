---
name: documents/docs.cloud.google.com/bigquery/docs/authorized-views
uri: https://docs.cloud.google.com/bigquery/docs/authorized-views
title: Authorized views
description: Describes how to create BigQuery authorized views and materialized authorized views using the {{dynamic_data.site_values.cloud_name_short}} console, the bq update command, the tables.patch REST API method, and the Go, Java, and Python client libraries.
data_source: docs.cloud.google.com
---

# Authorized views

In BigQuery, authorized views and authorized materialized views let you share a subset of data from a dataset with specific users and groups (principals). Principals can view the shared data and run queries on it, but they can't access the source dataset directly.

## View types

A logical view is the default view type for BigQuery, and a materialized view is a precomputed view that periodically caches the results of a query for increased performance and efficiency.

An authorized view for a logical view is called an authorized view, but an authorized view for a materialized view is called an *authorized materialized view* .

If a logical view relies on [a large or computationally expensive query](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro#use_cases) , then you can create a materialized view instead. To understand the use cases of a logical and materialized view, see [Overview of logical and materialized views](https://docs.cloud.google.com/bigquery/docs/logical-materialized-view-overview) .

## High-level steps for creating authorized views

To create and share a view, review these high-level steps, which are the same for authorized logical views and authorized materialized views.

> **Note:** You can also [share all views in a dataset](https://docs.cloud.google.com/bigquery/docs/authorized-views#share-all-views) .

- Create a dataset to contain your source data.
- Run a query to load data into a destination table in the source dataset.
- Create a dataset to contain your authorized view.
- Create an authorized view from a SQL query that restricts the columns that your data analysts can see in the query results.
- Grant your data analysts permission to run query jobs.
- Grant your data analysts access to the dataset that contains the authorized view.
- Grant the authorized view access to the source dataset.

## Alternatives

Although authorized views are flexible and scalable, one of the following methods might better apply to your use case:

- Set row-level policies on a table.
- Set column-level policies on a table.
- Store data in a separate table.
- Share all views in a dataset (authorized datasets).

### Use row-level or column-level security, or separate tables

By setting row-level access policies on a table, or by creating a separate table to hold sensitive data, a data administrator can restrict a user's ability to view that data. Storing data in a separate table isolates the data and removes the ability to see how many rows exist in the table.

In addition, by creating and applying policy tags, a data administrator can restrict the user's ability to view columns in a table.

Storing data in a separate table is the most secure but least flexible method. Setting row-level policies is flexible and secure, while sharing authorized views is flexible and provides the best performance.

To compare these methods in detail, see the following resources:

- [Comparison of authorized views, row-level security, and separate tables](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro#comparison_of_authorized_views_row-level_security_and_separate_tables)
- [Introduction to row-level security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro)
- [Example use cases for row-level security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro#example_use_cases)
- [Introduction to column-level access control](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro)

### Share all views in a dataset

If you want to give a collection of views access to a dataset without having to authorize each individual view, you can group the views together into a dataset, and then give the dataset that contains the views access to the dataset that contains the data.

You can then give principals access to the dataset that contains the group of views, or to individual views in the dataset, as needed. A dataset that has access to another dataset is called an *authorized dataset* . The dataset that authorizes another dataset to access its data is called the *shared dataset* .

A dataset's access control list can have up to 2,500 total authorized resources, including [authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views) , [authorized datasets](https://docs.cloud.google.com/bigquery/docs/authorized-datasets) , and [authorized functions](https://docs.cloud.google.com/bigquery/docs/authorized-functions) . If you exceed this limit due to a large number of authorized views, consider grouping the views into authorized datasets. As a best practice, group related views into authorized datasets when you design new BigQuery architectures, especially multi-tenant architectures.

For more information, see [Authorized datasets](https://docs.cloud.google.com/bigquery/docs/authorized-datasets) and [Authorize a dataset](https://docs.cloud.google.com/bigquery/docs/authorized-datasets#authorize_a_dataset) .

## Limitations

- When you make an authorized view or authorized materialized view in another dataset, the source data dataset and authorized view dataset must be in the same regional [location](https://docs.cloud.google.com/bigquery/docs/locations) .
- When you delete an authorized view, it can take up to 24 hours to remove the authorized view from the list of views. During this time, you cannot access the authorized view, but the deleted authorized view can appear in the list of views, and counts against the [authorized view limit](https://docs.cloud.google.com/bigquery/quotas#dataset_limits) . This limit can prevent the creation of additional authorized views if the new authorized view would exceed that limit.
- You can't create an authorized view in a secondary replica. For more information, see [Resource behavior in dataset replication](https://docs.cloud.google.com/bigquery/docs/data-replication#resource-behavior) .

## Before you begin

[Grant Identity and Access Management (IAM) roles](https://docs.cloud.google.com/bigquery/docs/authorized-views#required_permissions) that give users the necessary permissions to query the authorized views or authorized materialized views that you share.

### Authorized views and VPC Service Controls

When using authorized views in a VPC Service Controls perimeter, ingress and egress rules must allow principals access to the project that contains the view and any other projects that contain the source data the view is accessing data from.

For example, in the following diagram, the caller in Project R accesses the authorized view in Project A whose source table exists in Project B. In this case, the VPC Service Controls ingress and egress rules must allow the caller in project R to access both Project A and Project B using the BigQuery service.

![alt](https://docs.cloud.google.com/static/bigquery/images/authorized-views-vpcsc.svg)

#### Required permissions for VPC Service Controls access

The principal doesn't need Identity and Access Management permissions on the source data project, but the ingress rule must permit access to the BigQuery service in the source project that contains the source table, in addition to permitting access to the project that contains the view.

For information about required roles and permissions, see [User permissions on the project and dataset](https://docs.cloud.google.com/bigquery/docs/authorized-views#user_permissions_on_the_project_and_dataset_for_the_view) .

#### Ingress and egress rules

The following examples of VPC Service Controls ingress and egress rules enable the BigQuery API to access both the source and view projects.

- For details on configuring ingress and egress rules, see [Configuring ingress and egress policies](https://docs.cloud.google.com/vpc-service-controls/docs/configuring-ingress-egress-policies) .
- For limitations on how to configure ingress and egress rules for BigQuery, see [VPC Service Controls supported products: BigQuery](https://docs.cloud.google.com/vpc-service-controls/docs/supported-products#table_bigquery) .

For example, if you create a view in `PROJECT_A` (view) that accesses data in `PROJECT_B` (source), you would need the following set of ingress rules for `PROJECT_B` and another set of ingress rules for `PROJECT_A` :

```yaml
- ingressFrom:
    identityType: caller_r
    sources:
    - resource:
      - projects/project_r
  ingressTo:
    operations:
    - serviceName: bigquery.googleapis.com
      methodSelectors:
      - method: *
    resources:
    - projects/project_b
  title: Ingress rules for the source project
```

The following YAML file shows the set of egress rules for `PROJECT_B` (source). You would also need a set of egress rules for `PROJECT_A` (view):

```yaml
- egressTo:
    operations:
    - serviceName: bigquery.googleapis.com
      methodSelectors:
      - method: *
    resources:
    - projects/project_b
  egressFrom:
    identityType: caller_r
    sources:
    - resource:
      - projects/project_r
  title: Egress rules for the source project
```

### Required roles

To create, authorize, or update the SQL query of an authorized view, you need permissions on the dataset that contains the view and on the dataset that contains the source data.

You also need to grant principals roles that give them access to query the authorized view.

#### Permissions on the dataset that contains the view

Views are treated as table resources in BigQuery, so creating a view requires the same permissions as creating a table. You must also have permissions to query any tables that are referenced by the view's SQL query.

- To create a dataset, you need `bigquery.datasets.create` IAM permission on the project.
- To create a view, you need the `bigquery.tables.create` IAM permission on the dataset. The predefined [BigQuery Data Editor role](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.dataEditor) ( `roles/bigquery.dataEditor` ) includes the permissions that you need to create a view.
- To create a view that queries a table you don't have access to, you must be granted the `bigquery.tables.getData` permission on the table queried by the view.

For more information on IAM roles and permissions in BigQuery, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

To update an existing authorized view, you need the following permissions:

- `bigquery.tables.update` on the view.
- `bigquery.tables.get` on the view when you use the Google Cloud console, the `tables.patch` API method, or the `bq update` command.
- `bigquery.tables.create` on the dataset that contains the view when you use the `CREATE OR REPLACE VIEW` statement.

#### Permissions on the dataset that contains the source data

Authorizing a view gives the view read access to the source dataset. When you update an authorized view's SQL query, you must have update permissions on each dataset that the query directly references—such as datasets containing referenced tables, views, routines, or models—and that individually authorizes the view.

The required permissions on each applicable source dataset depend on whether the `enable_fine_grained_dataset_acls_option` configuration for [dataset-level access controls](https://docs.cloud.google.com/bigquery/docs/dataset-access-control) is enabled:

- **Default configuration, with `enable_fine_grained_dataset_acls_option` disabled:**
  - To authorize a view: the `bigquery.datasets.update` and `bigquery.datasets.get` permissions. In the Google Cloud console, you also need the `bigquery.datasets.getIamPolicy` permission. If you retrieve the access list without dataset metadata by calling the `datasets.get` API method with `datasetView=ACL` or running the `bq show --dataset_view=ACL` command, you need the `bigquery.datasets.getIamPolicy` permission instead of `bigquery.datasets.get` .
  - To update an authorized view's SQL query: the `bigquery.datasets.update` permission on each dataset that the query directly references and that individually authorizes the view.
- **Fine-grained access controls, with `enable_fine_grained_dataset_acls_option` enabled:**
  - To authorize a view: the `bigquery.datasets.setIamPolicy` and `bigquery.datasets.update` permissions to update the dataset, plus the `bigquery.datasets.getIamPolicy` and `bigquery.datasets.get` permissions to read it. If you update the access list without dataset metadata by calling the `datasets.patch` API method with `updateMode=UPDATE_ACL` or running the `bq update --update_mode=UPDATE_ACL` command, you don't need the `bigquery.datasets.update` permission. If you retrieve the access list without dataset metadata by using `datasetView=ACL` or `--dataset_view=ACL` , you don't need the `bigquery.datasets.get` permission.
  - To update an authorized view's SQL query: the `bigquery.datasets.setIamPolicy` permission on each dataset that the query directly references and that individually authorizes the view, instead of the `bigquery.datasets.update` permission.

For the following dataset types, different source-dataset permissions apply:

- **Datasets managed by Knowledge Catalog:** even when the `enable_fine_grained_dataset_acls_option` configuration is disabled, authorizing a view also requires the `bigquery.datasets.setIamPolicy` permission, and updating an authorized view's SQL query requires the `bigquery.datasets.setIamPolicy` permission instead of `bigquery.datasets.update` .
- **BigLake namespace datasets:** authorizing a view requires the `biglake.namespaces.getIamPolicy` and `biglake.namespaces.setIamPolicy` permissions, and updating an authorized view's SQL query requires the `biglake.namespaces.setIamPolicy` permission, instead of the `bigquery.datasets.*` permissions.

When you create or update the SQL query of an authorized view, you also need permissions such as `bigquery.tables.getData` and `bigquery.routines.get` on any resources that the query references.

Updating only non-SQL metadata on an authorized view—such as its description or labels—doesn't require the `bigquery.datasets.update` or `setIamPolicy` permissions on the source dataset.

> **Note:** A view authorized solely through an [authorized dataset](https://docs.cloud.google.com/bigquery/docs/authorized-datasets#create_or_update_view) doesn't require the `bigquery.datasets.update` or `setIamPolicy` permissions on the source dataset when you create or update its SQL query. However, if a view in an authorized dataset is also individually listed as an authorized view on the source dataset, updating its SQL query still requires the `bigquery.datasets.update` or applicable `setIamPolicy` permission on that dataset.

For additional permissions needed to update datasets, see [Required permissions](https://docs.cloud.google.com/bigquery/docs/updating-datasets#required_permissions) .

#### User permissions on the project and dataset for the view

To share an authorized view with users or groups, you must grant the users or groups the following IAM roles:

- The [BigQuery Job User role](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.jobUser) ( `roles/bigquery.jobUser` ) or the [BigQuery User role](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.user) ( `roles/bigquery.user` ) on the project where the query job runs (the billing or execution project). These roles include the `bigquery.jobs.create` permission, which is required to run query jobs against the view.

  The BigQuery Job User role ( `roles/bigquery.jobUser` ) is needed only on the project where you want to run the job, regardless of where the view is hosted.

- The [BigQuery Data Viewer role](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.dataViewer) ( `roles/bigquery.dataViewer` ) on the dataset that contains the authorized view. This role includes the `bigquery.tables.getData` permission, which is required to query the view.

  If a user queries the authorized view from a separate project, they don't need the BigQuery Job User role ( `roles/bigquery.jobUser` ) on the project that hosts the view. They need the BigQuery Data Viewer role ( `roles/bigquery.dataViewer` ) on the dataset that contains the view, and they need the BigQuery Job User role ( `roles/bigquery.jobUser` ) on the project where the query runs.

## Work with authorized views

The following sections describe how to work with authorized views and authorized materialized views.

### Create an authorized view

To create an authorized view, choose one of the following options. For complete steps to authorize, share, and delete an authorized view, see the tutorial [Create an authorized view](https://docs.cloud.google.com/bigquery/docs/create-authorized-views) .

### Console

1.  Go to the **BigQuery** page.

2.  In the query editor, type the query that you want to base the authorized view on.

3.  Click **File** \> **Save** \> **Save view** .

4.  In the **Save view** dialog, do the following:

    1.  For **Project** , type the project in which to save the view.

    2.  For **Dataset** , type the dataset in which to save the view. This must be a different dataset than the dataset used in the source query.

    3.  For **Table** , type the name of the view.

    4.  Click **Save** .

5.  Grant [necessary permissions](https://docs.cloud.google.com/bigquery/docs/authorized-views#user_permissions_on_the_project_and_dataset_for_the_view) to users who can use the authorized view.

6.  In the left pane, click **Explorer** .

    If you don't see the left pane, click **Expand left pane** to open the pane.

7.  In the **Explorer** pane, expand your project, and then click **Datasets** .

8.  On the **Datasets** page, click the dataset used in the source query.

9.  In the details pane, click **Share \> Authorize Views** .

10. In the **Authorized views** pane, in the **Authorized View** field, enter the fully qualified name of the view, in the format ` PROJECT_ID ` . ` DATASET_ID ` . ` VIEW_NAME ` .

11. Click **Add authorization** .

### Terraform

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

> **Note:** To create BigQuery objects using Terraform, you must enable the [Cloud Resource Manager API](https://docs.cloud.google.com/resource-manager/reference/rest) .

```terraform
# Creates an authorized view.

# Create a dataset to contain the view.
resource "google_bigquery_dataset" "view_dataset" {
  dataset_id  = "view_dataset"
  description = "Dataset that contains the view"
  location    = "us-west1"
}

# Create the view to authorize.
resource "google_bigquery_table" "movie_view" {
  project     = google_bigquery_dataset.view_dataset.project
  dataset_id  = google_bigquery_dataset.view_dataset.dataset_id
  table_id    = "movie_view"
  description = "View to authorize"

  view {
    query          = "SELECT item_id, avg(rating) FROM `movie_project.movie_dataset.movie_ratings` GROUP BY item_id ORDER BY item_id;"
    use_legacy_sql = false
  }
}


# Authorize the view to access the dataset
# that the query data originates from.
resource "google_bigquery_dataset_access" "view_authorization" {
  project    = "movie_project"
  dataset_id = "movie_dataset"

  view {
    project_id = google_bigquery_table.movie_view.project
    dataset_id = google_bigquery_table.movie_view.dataset_id
    table_id   = google_bigquery_table.movie_view.table_id
  }
}

# Specify the IAM policy for principals that can access
# the authorized view. These users should already
# have the roles/bigqueryUser role at the project level.
data "google_iam_policy" "principals_policy" {
  binding {
    role = "roles/bigquery.dataViewer"
    members = [
      "group:example-group@example.com",
    ]
  }
}

# Set the IAM policy on the authorized  view.
resource "google_bigquery_table_iam_policy" "authorized_view_policy" {
  project     = google_bigquery_table.movie_view.project
  dataset_id  = google_bigquery_table.movie_view.dataset_id
  table_id    = google_bigquery_table.movie_view.table_id
  policy_data = data.google_iam_policy.principals_policy.policy_data
}
```

To apply your Terraform configuration in a Google Cloud project, complete the steps in the following sections.

## Prepare Cloud Shell

1.  Launch [Cloud Shell](https://shell.cloud.google.com/) .

2.  Set the default Google Cloud project where you want to apply your Terraform configurations.

    You only need to run this command once per project, and you can run it in any directory.

    ```
    export GOOGLE_CLOUD_PROJECT=PROJECT_ID
    ```

    Environment variables are overridden if you set explicit values in the Terraform configuration file.

## Prepare the directory

Each Terraform configuration file must have its own directory (also called a *root module* ).

1.  In [Cloud Shell](https://shell.cloud.google.com/) , create a directory and a new file within that directory. The filename must have the `.tf` extension—for example `main.tf` . In this tutorial, the file is referred to as `main.tf` .

    ```
    mkdir DIRECTORY && cd DIRECTORY && touch main.tf
    ```

2.  If you are following a tutorial, you can copy the sample code in each section or step.

    Copy the sample code into the newly created `main.tf` .

    Optionally, copy the code from GitHub. This is recommended when the Terraform snippet is part of an end-to-end solution.

3.  Review and modify the sample parameters to apply to your environment.

4.  Save your changes.

5.  Initialize Terraform. You only need to do this once per directory.

    ```
    terraform init
    ```

    Optionally, to use the latest Google provider version, include the `-upgrade` option:

    ```
    terraform init -upgrade
    ```

## Apply the changes

1.  Review the configuration and verify that the resources that Terraform is going to create or update match your expectations:

    ```
    terraform plan
    ```

    Make corrections to the configuration as necessary.

2.  Apply the Terraform configuration by running the following command and entering `yes` at the prompt:

    ```
    terraform apply
    ```

    Wait until Terraform displays the "Apply complete!" message.

3.  [Open your Google Cloud project](https://console.cloud.google.com/) to view the results. In the Google Cloud console, navigate to your resources in the UI to make sure that Terraform has created or updated them.

> **Note:** Terraform samples typically assume that the required APIs are enabled in your Google Cloud project.

### Update an authorized view

To update an authorized view, use the same methods as for a standard view—such as the `CREATE OR REPLACE VIEW` statement, the Google Cloud console, the `bq update --view` command, or the `tables.patch` API method. BigQuery doesn't use separate SQL syntax or API methods for authorized views. For step-by-step instructions, see [Update a view's SQL query](https://docs.cloud.google.com/bigquery/docs/managing-views#update-sql) .

Updating an authorized view in place preserves its existing authorizations:

- Updating an authorized view's SQL query requires permissions on both the view and each directly referenced source dataset that individually authorizes the view. For details, see [Required roles](https://docs.cloud.google.com/bigquery/docs/authorized-views#required_permissions) .
- If the updated SQL query references resources in a new source dataset that doesn't yet authorize the view or its dataset, authorize the view on that source dataset so principals without direct access to the source data can query the view.
- Updating only non-SQL options—such as the description, expiration time, or labels by using the `ALTER VIEW SET OPTIONS` statement—doesn't require permissions on the source dataset.

### Manage users or groups for authorized views

After authorizing a view, you can maintain access to it by completing the following tasks for a dataset, table, or view:

- View the access policy.
- Grant access.
- Revoke access.
- Deny access.

For more information, see [Control access to resources using IAM](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam) .

### Remove authorization to a view

> **Note:** If you remove authorization for a view across a VPC Service Controls perimeter, queries might start failing with VPC Service Controls errors. For more information, see [Revoked authorization and VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/authorized-views#revoked-authorization-vpcsc) . If you remove a view, wait 24 hours before reusing the view name, or use a unique name. For more information about removing views, see [Quotas and limits](https://docs.cloud.google.com/bigquery/docs/authorized-views#quotas_and_limits) .

To remove authorization to a view, select one of the following options:

### Console

1.  Go to the BigQuery page in the Google Cloud console.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In the **Explorer** pane, expand your project, and then click **Datasets** .

4.  On the **Datasets** page, click the source dataset.

5.  In the details pane, click **Share \> Authorize Views** .

6.  In the **Authorized views** pane, click **Remove authorization** next to the view that you want to remove.

7.  Click **Close** .

### bq

To remove authorization from a view, use the `bq rm` command. Enter the `table_id` for the view you want to remove authorization from.

```bash
bq rm \
    project_id:dataset:table_id
```

### API

Call the [`tables.delete`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/delete) method and use the `projectID` , `datasetID` , and `tableID` properties to remove the authorized view for your dataset. For more information, see [Tables](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables) .

### Revoked authorization and VPC Service Controls

When an authorized view accesses data in a source dataset across a VPC Service Controls perimeter, querying the view bypasses standard VPC Service Controls checks against the underlying base tables.

If you revoke or remove authorization for the view from the source dataset, BigQuery falls back to standard authorization checks and queries the base tables in the source project directly. If those base tables cross a VPC Service Controls perimeter boundary without explicit egress rules that permit direct table access, VPC Service Controls blocks the query and returns ingress or egress violation errors.

When you restore authorization for the view on the source dataset, BigQuery again bypasses the direct base table checks, and this resolves the VPC Service Controls errors.

## Quotas and limits

- Authorized views are subject to dataset limits. For more information, see [Dataset limits](https://docs.cloud.google.com/bigquery/quotas#dataset_limits) .
- If you remove an authorized view, it can take up to 24 hours for all references to the view to be removed from the system. To avoid errors, either wait 24 hours before reusing the name of a removed view, or create a unique name for your view.

## Advanced topics

The following sections describe advanced methods of using authorized views.

### Combine row-level security with authorized views

The data displayed in a logical view or a materialized view is filtered according to the underlying source table's row-level access policies.

For details about how row-level security interacts with materialized views, see [Use row-level security with other BigQuery features](https://docs.cloud.google.com/bigquery/docs/using-row-level-security-with-features#logical_materialized_and_authorized_views) .

### Combine column-level security with authorized views

The impact of column-level security on views is independent of whether or not the view is an authorized view.

For a detailed description of how permissions are applied, see [Query views](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro#views) for column-level security.

### Filter rows dynamically with SECURE_CONTEXT

In multi-tenant architectures where creating a separate authorized view per user or tenant isn't practical, a trusted backend application or middle-tier service (such as an application server that authenticates end users and queries BigQuery using a shared service account) can pass verified per-request attributes in the `secureContext.secureParameterEntries` field of a [`jobs.query`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query) request, or in `configuration.query.secureContext.secureParameterEntries` for a [`jobs.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) request. An authorized logical view can then filter rows dynamically by calling the [`SECURE_CONTEXT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/security_functions#secure_context) ( [Preview](https://cloud.google.com/products#product-launch-stages) ).

Allow only trusted backend applications or middle-tier services to set `secureContext` parameters after authenticating the caller. Don't let untrusted clients or AI agents set `secureContext` directly. Any logical view that a query can access can call `SECURE_CONTEXT` and return parameter values, including views in other projects that the backend service account can read. When your backend runs untrusted or AI-generated SQL, apply the following controls:

- Enforce an allowlist of administrator-authored views deterministically in middleware rather than relying on AI prompt instructions alone. Use query templates or a semantic layer, or inspect `statistics.query.referencedLogicalViews` (and `statistics.query.referencedTables` for base tables) from a [dry run](https://docs.cloud.google.com/bigquery/docs/running-queries#dry-run) or parse the SQL abstract syntax tree (AST) before running the query.
- Use a VPC Service Controls perimeter and IAM [Principal Access Boundary (PAB) policies](https://docs.cloud.google.com/iam/docs/principal-access-boundary-policies) to prevent the backend service account from reading views in untrusted external projects.
- Don't grant `bigquery.tables.create` or `bigquery.tables.update` permissions to untrusted principals on any dataset that your backend service account can read. These permissions shouldn't be granted through custom roles or by using predefined roles such as BigQuery Data Editor ( `roles/bigquery.dataEditor` ).

For parameter limits, job metadata redaction, audit logging, and security best practices, see [`SECURE_CONTEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/security_functions#secure_context) .

### Use BigQuery sharing with authorized views

BigQuery sharing (formerly Analytics Hub) is a data exchange platform with the following capabilities:

- Lets you share data and insights at scale across organizational boundaries.
- Uses a robust security and privacy framework.
- Supports publishing a BigQuery dataset, called a *shared dataset* , and its associated authorized views and authorized datasets, to a set of subscribers.

A *linked dataset* is a read-only BigQuery dataset that serves as a pointer or reference to a shared dataset. Subscribing to a Sharing *listing* creates a linked dataset in your project but not a copy of the dataset, so subscribers can read the data but cannot add or update objects within it.

Materialized views that refer to tables in the linked dataset are [not supported](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction#limitations) .

For more information, see [Introduction to Sharing](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction) .

## What's next

- For a tutorial on creating an authorized view, see [Create an authorized view](https://docs.cloud.google.com/bigquery/docs/create-authorized-views) .
- To create a logical view, see [Create logical views](https://docs.cloud.google.com/bigquery/docs/views) .
- To create a materialized view, which supports other types of access control, see [Create materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#access_control) .
- To get view metadata, see [Getting information about views](https://docs.cloud.google.com/bigquery/docs/view-metadata) .
- To manage views, see [Manage views](https://docs.cloud.google.com/bigquery/docs/managing-views) .
