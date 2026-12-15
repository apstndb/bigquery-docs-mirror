---
name: documents/docs.cloud.google.com/bigquery/docs/authorized-datasets
uri: https://docs.cloud.google.com/bigquery/docs/authorized-datasets
title: Authorized datasets
description: Describes how to authorize all views in a dataset to access data in a second dataset by using the {{dynamic_data.site_values.cloud_name_short}} console, the bq update command, or the datasets.update REST API method.
data_source: docs.cloud.google.com
---

# Authorized datasets

In BigQuery, an *authorized dataset* lets you authorize all views in a specified dataset to have access to the data in a second dataset. With an authorized dataset, you don't need to configure individual [authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views) .

## Overview

A [view](https://docs.cloud.google.com/bigquery/docs/views-intro) in BigQuery is a virtual table defined by a SQL query. For example, a view's query might return only a subset of the columns of a table, excluding columns that contain personal identifiable information (PII). To query a view, a user needs to have access to the resources that are accessed by the view's query.

### Authorized views

If you want to let users query a view, without giving them direct access to the resources referenced by the view, you can use an [*authorized view*](https://docs.cloud.google.com/bigquery/docs/authorized-views) . When you create an authorized view, you can share either a logical view or a materialized view. When you authorize a materialized view, it's referred to as an *authorized materialized view* .

An authorized view lets you, for example, share more limited data in a view with specified groups or users (principals), without giving the principals access to all of the underlying data. Principals can view the data you share and run queries on it, but they can't access the source dataset directly. Instead, the authorized view has access to the source data.

### Authorized datasets

If you want to give a *collection of views* access to a dataset, without having to authorize each individual view, you can group the views together into a dataset, and then give the dataset that contains the views access to the dataset that contains the data. You can then give principals access to the dataset with the group of views, or to individual views in the dataset, as needed.

A dataset that has access to another dataset is called an *authorized dataset* . The dataset that authorizes another dataset to access its data is called the *shared dataset.*

> **Note:** All current and future views in an authorized dataset can read data from the shared dataset. Principals who have permission to create or update views in the authorized dataset and read the shared tables don't need additional dataset-level permissions on the shared dataset. For more information, see [Create or update a view in an authorized dataset](https://docs.cloud.google.com/bigquery/docs/authorized-datasets#create_or_update_view) .

## Required permissions and roles

To authorize a dataset, or to revoke a dataset's authorization, you must have the following [Identity and Access Management (IAM) permissions](https://docs.cloud.google.com/bigquery/docs/access-control#bq-permissions) on the shared dataset:

- `bigquery.datasets.get` : required to read the dataset's existing metadata and access control list, unless you call the `datasets.get` API method with `datasetView=ACL` or run the `bq show --dataset_view=ACL` command.
- `bigquery.datasets.getIamPolicy` : required when you view or update the access control list in the Google Cloud console, when you opt into the `enable_fine_grained_dataset_acls_option` configuration for [dataset-level access controls](https://docs.cloud.google.com/bigquery/docs/dataset-access-control) , or when you read the access control list with `datasetView=ACL` or `--dataset_view=ACL` .
- `bigquery.datasets.update` : required to update the dataset's access control list, unless you opt into the `enable_fine_grained_dataset_acls_option` configuration and update only the access control list by using the `datasets.patch` API method with `updateMode=UPDATE_ACL` or the `bq update --update_mode=UPDATE_ACL` command.
- `bigquery.datasets.setIamPolicy` : required when you authorize a dataset or revoke its authorization in the Google Cloud console or on a dataset managed by Knowledge Catalog, or when you opt into the `enable_fine_grained_dataset_acls_option` configuration for [dataset-level access controls](https://docs.cloud.google.com/bigquery/docs/dataset-access-control) .

Each of the following predefined IAM roles includes the permissions that you need to authorize a dataset or revoke its authorization:

- [BigQuery Data Owner](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.dataOwner) ( `roles/bigquery.dataOwner` )
- [BigQuery Admin](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.admin) ( `roles/bigquery.admin` )

After a dataset is authorized, you can create or update views in the authorized dataset. For more information and required permissions, see [Create or update a view in an authorized dataset](https://docs.cloud.google.com/bigquery/docs/authorized-datasets#create_or_update_view) .

## Quotas and limits

Authorized datasets are subject to dataset limits. For more information, see [Dataset limits](https://docs.cloud.google.com/bigquery/quotas#dataset_limits) .

A dataset's access control list can have up to 2,500 total authorized resources, including [authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views) , [authorized datasets](https://docs.cloud.google.com/bigquery/docs/authorized-datasets) , and [authorized functions](https://docs.cloud.google.com/bigquery/docs/authorized-functions) . If you exceed this limit due to a large number of authorized views, consider grouping the views into authorized datasets. As a best practice, group related views into authorized datasets when you design new BigQuery architectures, especially multi-tenant architectures.

## Authorize a dataset

You can authorize a dataset's current and future views to access another dataset by adding the dataset you want to authorize to the access list of the dataset you want to share, as follows:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In the **Explorer** pane, expand your project, click **Datasets** , and then click a dataset.

4.  In the details pane that appears, click **Share** and select the **Authorize Datasets** option.

    ![Authorize a dataset in the Google Cloud console](https://docs.cloud.google.com/static/bigquery/images/authorize-datasets.png)

5.  In the **Authorized dataset** pane that appears, enter the **Dataset ID** of the dataset that you want to authorize, in the following format:

    `PROJECT `` . `` AUTHORIZED_DATASET`

    For example:

    `myProject.myDataset`

6.  Click **Add Authorization** and then click **Close** .

### bq

1.  Open the Cloud Shell:

2.  Write the existing metadata (including the access control list) for the dataset you want to share into a JSON file by using the [`bq show`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_show) command.

    ```bash
    bq show --format=prettyjson PROJECT:SHARED_DATASET > FILE_PATH
    ```

3.  Use a text editor to add the dataset that you want to authorize into the existing `access` section of the JSON file that was created at ` FILE_PATH ` .

    For example:

    ```json
    "access": [
     ...
     {
       "dataset": {
         "dataset": {
           "project_id": "PROJECT",
           "dataset_id": "AUTHORIZED_DATASET"
         },
         "target_types": "VIEWS"
       }
     }
    ]
    ```

4.  Update the shared dataset by using the [`bq update`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_update) command. For example:

    ```bash
    bq update --source FILE_PATH PROJECT:SHARED_DATASET
    ```

5.  To verify that the authorized dataset has been added, enter the `bq show` command again. For example:

    ```bash
    bq show --format=prettyjson PROJECT:SHARED_DATASET
    ```

### API

1.  Get the current metadata for the dataset you want to share by calling the [`datasets.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/get) method, as follows:

    ```json
    GET https://bigquery.googleapis.com/bigquery/v2/projects/PROJECT/datasets/SHARED_DATASET
    ```

    The response body returns a [`Dataset`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets#Dataset) resource that contains JSON metadata for the dataset.

2.  Add the dataset that you want authorize into the `access` section of the JSON metadata that was returned in the `Dataset` resource as follows:

    ```json
    "access": [
     ...
     {
       "dataset": {
         "dataset": {
           "project_id": "PROJECT",
           "dataset_id": "AUTHORIZED_DATASET"
         },
         "target_types": "VIEWS"
       }
     }
    ]
    ```

3.  Use the [`datasets.update`](https://docs.cloud.google.com/bigquery/docs/reference/v2/datasets/update) method to update the dataset with the added authorization:

    ```json
    PUT https://bigquery.googleapis.com/bigquery/v2/projects/PROJECT/datasets/SHARED_DATASET
    ```

    Include the updated `Dataset` resource in the request body.

4.  You can verify that the authorized dataset has been added by calling the [`datasets.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/get) method again.

## Revoke a dataset's authorization

When you delete a dataset authorized to access another source dataset, it can take up to 24 hours for the change to fully reflect in the source dataset's [access control lists (ACLs)](https://docs.cloud.google.com/storage/docs/access-control/lists) . During this time:

- You won't be able to access the source data through the deleted dataset.
- The deleted dataset might still appear in the source dataset's ACL and count towards any authorized dataset limits. This could prevent you from creating new authorized datasets until the ACL is updated.

To revoke the access granted to the views in an authorized dataset, remove the authorized dataset from the shared dataset's access list, as follows:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

3.  In the **Explorer** pane, expand your project, click **Datasets** , and then click a dataset.

4.  In the details pane that appears, click **Share** and select the **Authorize Datasets** option.

    ![Authorize a dataset in the Google Cloud console](https://docs.cloud.google.com/static/bigquery/images/authorize-datasets.png)

5.  In the **Authorized dataset** pane that appears, find the entry for the authorized dataset in the **Currently authorized datasets** section.

6.  Click the delete icon next to the authorized dataset you want to remove, and then click **Close** .

### bq

1.  Open the Cloud Shell:

2.  Write the existing metadata (including the access control list) for the shared dataset into a JSON file by using the [`bq show`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_show) command.

    ```bash
    bq show --format=prettyjson PROJECT:SHARED_DATASET > FILE_PATH
    ```

3.  Use a text editor to remove the authorized dataset from the `access` section of the JSON file that was created at ` FILE_PATH ` , as follows:

    ```json
    {
        "dataset": {
          "dataset": {
            "project_id": "PROJECT",
            "dataset_id": "AUTHORIZED_DATASET"
          },
          "target_types": "VIEWS"
        }
      }
    ```

4.  Update the shared dataset by using the [`bq update`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_update) command. For example:

    ```bash
    bq update --source FILE_PATH PROJECT:SHARED_DATASET
    ```

5.  To verify that the authorized dataset has been removed, enter the `bq show` command again. For example:

    ```bash
    bq show --format=prettyjson PROJECT:SHARED_DATASET
    ```

### API

1.  Get the current metadata for the shared dataset by calling the [`datasets.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/get) method, as follows:

    ```json
    GET https://bigquery.googleapis.com/bigquery/v2/projects/PROJECT/datasets/SHARED_DATASET
    ```

    The response body returns a [`Dataset`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets#Dataset) resource that contains JSON metadata for the dataset.

2.  Remove the authorized dataset from the `access` section of the JSON that was returned in the `Dataset` resource, for example:

    ```json
    {
       "dataset": {
         "dataset": {
           "project_id": "PROJECT",
           "dataset_id": "AUTHORIZED_DATASET"
         },
         "target_types": "VIEWS"
       }
     }
    ```

3.  Use the [`datasets.update`](https://docs.cloud.google.com/bigquery/docs/reference/v2/datasets/update) method to update the dataset with the removed authorization:

    ```json
    PUT https://bigquery.googleapis.com/bigquery/v2/projects/PROJECT/datasets/SHARED_DATASET
    ```

    Include the updated `Dataset` resource in the request body.

4.  You can verify that the authorized dataset has been removed by calling the [`datasets.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/get) method again.

## Create or update a view in an authorized dataset

To create or update a view in an authorized dataset, you need the same permissions as for [creating a standard view](https://docs.cloud.google.com/bigquery/docs/views#required_permissions) or [updating a standard view](https://docs.cloud.google.com/bigquery/docs/managing-views#update_a_view) . Unlike when you create or update an individual authorized view, you don't need dataset-level update or access-control permissions—such as the `bigquery.datasets.update` permission or the applicable `setIamPolicy` permission—on the authorized dataset, the shared dataset, or other referenced datasets.

The following table summarizes the [IAM permissions](https://docs.cloud.google.com/bigquery/docs/access-control#bq-permissions) required to create or update a view in an authorized dataset:

| **Permission**            | **Resource**                                                                                                                 |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------|
| `bigquery.tables.create`  | The authorized dataset where you create a view, or where you replace a view by using the `CREATE OR REPLACE VIEW` statement. |
| `bigquery.tables.update`  | The view that you update, or the authorized dataset that contains the view.                                                  |
| `bigquery.tables.get`     | The view that you update when you use the Google Cloud console, the `tables.patch` API method, or the `bq update` command.   |
| `bigquery.tables.getData` | Any tables or views that the view's SQL query references.                                                                    |
| `bigquery.routines.get`   | Any user-defined functions (UDFs) or routines that the view's SQL query references.                                          |

In contrast, you need the `bigquery.datasets.update` permission or the applicable `setIamPolicy` permission on the shared dataset when you [authorize a dataset or revoke its authorization](https://docs.cloud.google.com/bigquery/docs/authorized-datasets#permissions_datasets) .

If a view in an authorized dataset is also individually listed as an [authorized view](https://docs.cloud.google.com/bigquery/docs/authorized-views#required_permissions) on the shared dataset, updating its SQL query still requires the `bigquery.datasets.update` permission or the applicable `setIamPolicy` permission on the shared dataset.

If you want to require dataset-level update or access-control permissions on the shared dataset before a principal can change a view's SQL query, use individual [authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views) instead of an authorized dataset.

You don't need any additional permissions to [delete a view](https://docs.cloud.google.com/bigquery/docs/managing-views#delete_views) from an authorized dataset.

> **Note:** View-update operations such as the `CREATE OR REPLACE VIEW` statement use the same syntax for standard views, views in authorized datasets, and individual authorized views. Before you update an existing view's SQL query, you can check the shared dataset's access control list—for example, under **Share \> Authorize Datasets** and **Share \> Authorize Views** in the Google Cloud console—to confirm whether the view is authorized through an authorized dataset or as an individual authorized view.

### Example: Update a view referencing cross-project datasets and UDFs

In this example, you update a view's SQL query in the `authorized_dataset` dataset in Project A by using the `tables.patch` API method. The view query joins tables from the `shared_dataset` dataset in Project B and calls a UDF in the `udf_dataset` dataset in Project C.

To perform this update, you need the following permissions:

- Project A: the `bigquery.tables.get` and `bigquery.tables.update` permissions on the view that you update.
- Project B: the `bigquery.tables.getData` permission on the referenced tables in the `shared_dataset` dataset.
- Project C: the `bigquery.routines.get` permission on the referenced UDF in the `udf_dataset` dataset.

You don't need the `bigquery.datasets.update` or `setIamPolicy` permissions on the datasets in Project A, Project B, or Project C.

## Query a view in an authorized dataset

To query a view in an authorized dataset, a user needs to have access to the view, but access to the shared dataset is not required.

For more information, see [Authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views) .

## Authorized dataset example

The following example describes how to create and use an authorized dataset.

Assume you have two datasets, named `private_dataset` and `public_dataset` . The `private_dataset` dataset contains a table named `private_table` . The `public_dataset` dataset contains a view named `private_table_filtered` . The `private_table_filtered` view is based on a query that returns some, but not all, of the fields in the `private_table` table.

You can give a user access to the data returned by the `private_table_filtered` view, but not all of the data in the `private_table` table, as follows:

1.  Grant the [BigQuery Data Viewer role](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.dataViewer) ( `roles/bigquery.dataViewer` ) to the user for the `public_dataset` dataset. This role includes the `bigquery.tables.getData` permission, which lets the user query the views in the `public_dataset` dataset. For information about how to grant a role to a user for a dataset, see [Work with dataset access controls](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam#work_with_dataset_access_controls) .

    The user now has permission to query views in the `public_dataset` , but they still cannot access the `private_table` table in `private_dataset` . If the user tries to query the `private_table` table directly, or if they try to access the `private_table` table indirectly by querying the `private_table_filtered` view, they get an error message similar to the following:

    `Access Denied: Table `` PROJECT `` :private_dataset.private_table: User does not have permission to query table `` PROJECT `` :private_dataset.private_table.`

2.  In the **BigQuery** page of the Google Cloud console, open the `private_dataset` dataset, click **Share** , and then select **Authorize Datasets** .

3.  In the **Authorized dataset** pane that appears, enter `PROJECT `` .public_dataset` in the **Dataset ID** field, and then click **Add Authorization** .

    The `public_dataset` dataset is added to the access control list of the `private_dataset` dataset, authorizing the views in the `public_dataset` dataset to query the data in the `private_dataset` dataset.

    The user can now query the `private_table_filtered` view in the `public_dataset` dataset, which indirectly accesses the `private_dataset` dataset, without having any permissions to directly access data in the `private_dataset` dataset.

## Limitations

- You can create authorized datasets in different regions, but BigQuery doesn't support cross-region queries. Therefore, we recommend that you create datasets in the same region.
- You can't create an authorized dataset in a secondary replica. For more information, see [Resource behavior in dataset replication](https://docs.cloud.google.com/bigquery/docs/data-replication#resource-behavior) .

## What's next

- For information about authorizing an individual view to access data in a dataset, see [Authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views) .

- For information about authorizing a table function or a user-defined function to access data in a dataset, see [Authorized functions](https://docs.cloud.google.com/bigquery/docs/authorized-routines) .
