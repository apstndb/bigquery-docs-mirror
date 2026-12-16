---
name: documents/docs.cloud.google.com/bigquery/docs/generate-text-embedding-tutorial-open-models
uri: https://docs.cloud.google.com/bigquery/docs/generate-text-embedding-tutorial-open-models
title: Generate text embeddings by using an open model and the AI.GENERATE_EMBEDDING function
description: Create a remote model over an open text embedding model and generate text embeddings in BigQuery by using the AI.GENERATE_EMBEDDING function.
data_source: docs.cloud.google.com
---

You can run self-deployed open text embedding models in your project to have control over hardware and deployment settings for semantic search and clustering workloads in BigQuery. In this tutorial, you create a [remote model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open) over the Hugging Face [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) model and use the [`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) to generate embeddings for public movie reviews.

## Objectives

- Create a BigQuery dataset.
- Deploy the Qwen3-Embedding-0.6B open model as a BigQuery ML remote model.
- Generate text embeddings for movie reviews by using the `AI.GENERATE_EMBEDDING` function.
- Undeploy the open model to stop billing.

## Costs

In this document, you use the following billable components of Google Cloud:

- **BigQuery ML** : You incur costs for the data that you process in BigQuery.
- **Gemini Enterprise Agent Platform** : Open models that you deploy to Agent Platform are charged per machine-hour. Billing starts as soon as the endpoint is set up and continues until you undeploy the model. For more information, see [Agent Platform prediction pricing](https://cloud.google.com/vertex-ai/pricing#prediction-prices) .

To generate a cost estimate based on your projected usage, use the [pricing calculator](https://docs.cloud.google.com/products/calculator) .

New Google Cloud users might be eligible for a [free trial](https://docs.cloud.google.com/free) .

For more information about BigQuery pricing, see [BigQuery pricing](https://cloud.google.com/bigquery/pricing) .

## Before you begin

### Required roles

To get the permissions that you need to complete this tutorial, ask your administrator to grant you the following IAM roles on your project:

- Create and use BigQuery datasets, connections, and models: [BigQuery Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.admin) ( `roles/bigquery.admin` )
- Grant roles to the connection's service account: [Project IAM Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/resourcemanager#resourcemanager.projectIamAdmin) ( `roles/resourcemanager.projectIamAdmin` )
- Deploy and undeploy models in Agent Platform: [Agent Platform User](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.user) ( `roles/aiplatform.user` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

These predefined roles contain the permissions required to complete this tutorial. To see the exact permissions that are required, expand the **Required permissions** section:

#### Required permissions

The following permissions are required to complete this tutorial:

- Create and delete a dataset:
  - `bigquery.datasets.create`
  - `bigquery.datasets.delete`
- Create, delegate, and use a connection:
  - `bigquery.connections.create`
  - `bigquery.connections.delegate`
  - `bigquery.connections.get`
  - `bigquery.connections.use`
- Set the default connection:
  - `bigquery.config.get`
  - `bigquery.config.update`
- Set service account permissions:
  - `resourcemanager.projects.getIamPolicy`
  - `resourcemanager.projects.setIamPolicy`
- Deploy and undeploy an Agent Platform model:
  - `aiplatform.endpoints.deploy`
  - `aiplatform.endpoints.undeploy`
- Create, use, and delete a model:
  - `bigquery.jobs.create`
  - `bigquery.models.create`
  - `bigquery.models.delete`
  - `bigquery.models.getData`
  - `bigquery.models.updateData`
  - `bigquery.models.updateMetadata`

You might also be able to get these permissions with [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Create a dataset

To create a BigQuery dataset, select one of the following options:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In **Explorer** , expand your project, and then click **Datasets** .

4.  On the **Datasets** page, click **Create dataset** .

5.  In the **Create dataset** pane, do the following:

    - For **Dataset ID** , enter `bqml_tutorial` .

    - For **Data location** , select **US** .

    Leave the remaining default settings as they are.

6.  Click **Create dataset** .

### bq

To create a new dataset, use the [`bq mk --dataset` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#mk-dataset) .

1.  Create a dataset named `bqml_tutorial` with the data location set to `US` :

    ```
    bq mk --dataset \
      --location=US \
      --description "BigQuery ML tutorial dataset." \
      bqml_tutorial
    ```

2.  Confirm that the dataset was created:

    ```bash
    bq ls
    ```

### API

Call the [`datasets.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/insert) method with a defined [dataset resource](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets) :

```json
{
  "datasetReference": {
     "datasetId": "bqml_tutorial"
  }
}
```

## Create the remote model

Use the [`CREATE MODEL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open) to automatically deploy the Qwen3-Embedding-0.6B open model to Agent Platform and create a remote model over it:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```googlesql
    CREATE OR REPLACE MODEL `bqml_tutorial.qwen3_embedding_model`
      REMOTE WITH CONNECTION DEFAULT
      OPTIONS (
        HUGGING_FACE_MODEL_ID = 'Qwen/Qwen3-Embedding-0.6B'
      );
    ```

The query takes up to 20 minutes to complete, after which the `qwen3_embedding_model` model appears in the `bqml_tutorial` dataset. Because the query uses a `CREATE MODEL` statement, there are no query results.

## Generate text embeddings

Generate text embeddings for movie reviews in the `bigquery-public-data.imdb.reviews` public table by using the remote model and the [`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  To generate embeddings for five movie reviews, run the following statement in the query editor:

    ```googlesql
    SELECT
      embedding, status, content
    FROM
      AI.GENERATE_EMBEDDING(
        MODEL `bqml_tutorial.qwen3_embedding_model`,
        (
          SELECT
            review AS content,
            *
          FROM
            `bigquery-public-data.imdb.reviews`
          LIMIT 5
        )
      );
    ```

    The output is similar to the following:

    ```
    +--------------+--------+---------------------------------+
    | embedding    | status | content                         |
    +--------------+--------+---------------------------------+
    | -0.022438051 |        | First of all, I really can't    |
    | -0.018783214 |        | understand how some people      |
    | ...          |        | "enjoyed" this movie. It's...   |
    +--------------+--------+---------------------------------+
    | -0.023986168 |        | This movie should have come     |
    | -0.016042698 |        | with a disclaimer that it was   |
    | ...          |        | akin to the Left Behind...      |
    +--------------+--------+---------------------------------+
    | ...          |        | ...                             |
    +--------------+--------+---------------------------------+
    ```

    For more information about the returned columns, see [`AI.GENERATE_EMBEDDING` output](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding#output) .

## Undeploy the model

If you choose not to [delete your project or individual resources](https://docs.cloud.google.com/bigquery/docs/generate-text-embedding-tutorial-open-models#clean-up) , you must undeploy the Qwen3-Embedding-0.6B model in Agent Platform to stop machine-hour billing. BigQuery automatically undeploys the model after a period of idleness (6.5 hours by default). To manually undeploy the model while keeping the model metadata, run the [`ALTER MODEL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-alter-model) :

```googlesql
ALTER MODEL `bqml_tutorial.qwen3_embedding_model`
SET OPTIONS (deploy_model = false);
```

For more information, see [Automatic or immediate open model undeployment](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#managed-model-undeployment) .

## Clean up

To avoid incurring charges to your Google Cloud account for the resources used in this tutorial, either delete the project that contains the resources, or keep the project and delete the individual resources.

### Delete the project

> **Caution** : Deleting a project has the following effects:
>
> - **Everything in the project is deleted.** If you used an existing project for the tasks in this document, when you delete it, you also delete any other work you've done in the project.
> - **Custom project IDs are lost.** When you created this project, you might have created a custom project ID that you want to use in the future. To preserve the URLs that use the project ID, such as an `appspot.com` URL, delete selected resources inside the project instead of deleting the whole project.
>
> If you plan to explore multiple architectures, tutorials, or quickstarts, reusing projects can help you avoid exceeding project quota limits.

1.  In the Google Cloud console, go to the **Manage resources** page.
2.  In the project list, select the project that you want to delete, and then click **Delete** .
3.  In the dialog, type the project ID, and then click **Shut down** to delete the project.

### Delete individual resources

If you want to reuse the project, then delete the resources that you created for this tutorial. You must delete the `bqml_tutorial.qwen3_embedding_model` remote model before you delete the `bqml_tutorial` dataset so that BigQuery also deletes the associated automatically deployed open model in Agent Platform. Otherwise, the Agent Platform resources remain active and you must manually delete them in Agent Platform.

Select one of the following options:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  Delete the `qwen3_embedding_model` model:

    1.  In the **Explorer** pane, expand your project, and then click **Datasets** .

    2.  In the **Datasets** list, click **`bqml_tutorial`** .

    3.  On the **Overview** tab, click **Models** .

    4.  In the `qwen3_embedding_model` row, click **Actions** , and then click **Delete** .

    5.  In the **Delete model** dialog, enter `delete` , and then click **Delete** .

3.  Delete the `bqml_tutorial` dataset:

    1.  In the `bqml_tutorial` details pane, click **Delete** .

    2.  In the **Delete dataset** dialog, click **Delete** .

### bq

1.  Delete the `qwen3_embedding_model` model:

    ```bash
    bq rm --model bqml_tutorial.qwen3_embedding_model
    ```

2.  Delete the `bqml_tutorial` dataset and all of its contents:

    ```bash
    bq rm --dataset --recursive bqml_tutorial
    ```

## What's next

- Learn how to [use text embeddings for semantic search and retrieval-augmented generation (RAG)](https://docs.cloud.google.com/bigquery/docs/vector-index-text-search-tutorial) .
- Learn more about the [`CREATE MODEL` statement for self-deployed open models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open) .
- Learn more about the [`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) .
- Try [generating text embeddings by using an Agent Platform model](https://docs.cloud.google.com/bigquery/docs/generate-text-embedding) .
- Learn more about [generative AI in BigQuery](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview) .
