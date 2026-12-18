---
name: documents/docs.cloud.google.com/bigquery/docs/iterate-generate-embedding-calls
uri: https://docs.cloud.google.com/bigquery/docs/iterate-generate-embedding-calls
title: Handle quota errors by calling ML.GENERATE_EMBEDDING iteratively
description: Create a remote model and iterate through calls to the ML.GENERATE_EMBEDDING function using a public stored procedure to handle quota errors.
data_source: docs.cloud.google.com
---

The BigQuery `bqutil.procedure.bqml_generate_embeddings` stored procedure iterates through batch calls to the [`ML.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-embedding) to help you embed large datasets within endpoint [quotas and limits](https://docs.cloud.google.com/bigquery/quotas#generative_ai_functions) . Because query jobs finish even when individual rows fail, high request volumes can leave `RESOURCE_EXHAUSTED` retryable errors in your output table. In this tutorial, you create a remote model and run the stored procedure to retry failed rows across a public news dataset.

To review the source code for the stored procedure in GitHub, see [`bqml_generate_embeddings.sqlx`](https://github.com/GoogleCloudPlatform/bigquery-utils/blob/master/stored_procedures/definitions/bqml_generate_embeddings.sqlx) . For more information about the stored procedure parameters and usage, see the [README file](https://github.com/GoogleCloudPlatform/bigquery-utils/blob/master/stored_procedures/README.md#bqml_generate_embeddings-source_table-string-target_table-string-ml_model-string-content_column-string-key_columns-array-options_string-string) .

## Objectives

- Create a BigQuery dataset.
- Create a BigQuery ML remote model over a `gemini-embedding-001` text embedding model.
- Run the `bqutil.procedure.bqml_generate_embeddings` stored procedure to iteratively generate embeddings from the `bigquery-public-data.bbc_news.fulltext` public table.
- Verify the generated embeddings and confirm that no retryable quota errors remain.

## Costs

In this document, you use the following billable components of Google Cloud:

- **BigQuery ML** : You incur costs for the data that you process in BigQuery.
- **Gemini Enterprise Agent Platform** : You incur costs for calls to the Agent Platform model.

To generate a cost estimate based on your projected usage, use the [pricing calculator](https://docs.cloud.google.com/products/calculator) .

New Google Cloud users might be eligible for a [free trial](https://docs.cloud.google.com/free) .

For more information, see [BigQuery pricing](https://cloud.google.com/bigquery/pricing) and [Agent Platform pricing](https://docs.cloud.google.com/vertex-ai/generative-ai/pricing) .

## Before you begin

Enable the BigQuery, BigQuery Connection, and Agent Platform APIs, if any are not already enabled.

**Roles required to enable APIs**

To enable APIs, you need the `serviceusage.services.enable` permission. If you created the project, then you likely already have this permission through the Owner role ( `roles/owner` ). Otherwise, you can get this permission through the Service Usage Admin role ( `roles/serviceusage.serviceUsageAdmin` ). [Learn how to grant roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

### Required roles

To get the permissions that you need to complete this tutorial, ask your administrator to grant you the following IAM roles:

- Create and use BigQuery datasets, connections, and models: [BigQuery Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.admin) ( `roles/bigquery.admin` ) on your project
- Grant roles to the connection's service account: [Project IAM Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/resourcemanager#resourcemanager.projectIamAdmin) ( `roles/resourcemanager.projectIamAdmin` ) on your project

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

These predefined roles contain the permissions required to complete this tutorial. To see the exact permissions that are required, expand the **Required permissions** section:

#### Required permissions

The following permissions are required to complete this tutorial:

- Create a dataset: `bigquery.datasets.create`
- Create, delegate, and use a connection: `bigquery.connections.*`
- Set the default connection: `bigquery.config.*`
- Set service account permissions:
  - `resourcemanager.projects.getIamPolicy`
  - `resourcemanager.projects.setIamPolicy`
- Create a model and run inference:
  - `bigquery.jobs.create`
  - `bigquery.models.create`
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

Use the [`CREATE MODEL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-embedding-maas) to create a remote model that represents a hosted Agent Platform `gemini-embedding-001` text embedding model:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```googlesql
    CREATE OR REPLACE MODEL `bqml_tutorial.embedding_model`
      REMOTE WITH CONNECTION DEFAULT
      OPTIONS (ENDPOINT = 'gemini-embedding-001');
    ```

    The query takes several seconds to complete, after which the `embedding_model` model appears in the `bqml_tutorial` dataset. Because the query uses a `CREATE MODEL` statement to create a model, there are no query results.

## Run the stored procedure

Use the [`CALL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language#call) to run the `bqutil.procedure.bqml_generate_embeddings` stored procedure. This stored procedure iterates through calls to the [`ML.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-embedding) by using the `bqml_tutorial.embedding_model` model and the `bigquery-public-data.bbc_news.fulltext` public table:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```googlesql
    CALL `bqutil.procedure.bqml_generate_embeddings`(
        -- source table
        'bigquery-public-data.bbc_news.fulltext',
        -- destination table
        'PROJECT_ID.bqml_tutorial.news_body_embeddings',
        -- model
        'PROJECT_ID.bqml_tutorial.embedding_model',
        -- content column
        'body',
        -- key columns
        ["filename"],
        -- optional arguments
        '{}'
    );
    ```

    Replace `PROJECT_ID` with your project ID.

    The stored procedure creates the `bqml_tutorial.news_body_embeddings` table to contain the output of the `ML.GENERATE_EMBEDDING` function.

3.  When the query finishes running, confirm that there are no rows in the `bqml_tutorial.news_body_embeddings` table that contain a retryable error. In the query editor, run the following statement:

    ```googlesql
    SELECT *
    FROM `bqml_tutorial.news_body_embeddings`
    WHERE ml_generate_embedding_status LIKE '%A retryable error occurred%';
    ```

    The query returns the message `There is no data to display` .

4.  To inspect a sample of the generated embeddings, run the following statement in the query editor:

    ```googlesql
    SELECT
      filename,
      content,
      ml_generate_embedding_result,
      ml_generate_embedding_statistics,
      ml_generate_embedding_status
    FROM `bqml_tutorial.news_body_embeddings`
    LIMIT 3;
    ```

    The output is similar to the following:

    ```console
    +----------------------+---------------------------------------+-----------------------+----------------------------------------+------------------------------+
    | filename             | content                               | ml_generate_embedding | ml_generate_embedding_statistics       | ml_generate_embedding_status |
    |                      |                                       | _result               |                                        |                              |
    +----------------------+---------------------------------------+-----------------------+----------------------------------------+------------------------------+
    | bbc/tech/209.txt     | A 20-year-old US man is selling...    | -0.001675867941230535 | {"token_count":330,"truncated":false}  |                              |
    |                      |                                       | 0.007642175070941448  |                                        |                              |
    |                      |                                       | ...                   |                                        |                              |
    +----------------------+---------------------------------------+-----------------------+----------------------------------------+------------------------------+
    | bbc/business/375.txt | South Korea's largest credit card...  | -0.016171414405107498 | {"token_count":367,"truncated":false}  |                              |
    |                      |                                       | 0.01946612447500229   |                                        |                              |
    |                      |                                       | ...                   |                                        |                              |
    +----------------------+---------------------------------------+-----------------------+----------------------------------------+------------------------------+
    | bbc/sport/139.txt    | A brave defensive display, led by...  | -0.030678436160087585 | {"token_count":907,"truncated":false}  |                              |
    |                      |                                       | 0.007560951169580221  |                                        |                              |
    |                      |                                       | ...                   |                                        |                              |
    +----------------------+---------------------------------------+-----------------------+----------------------------------------+------------------------------+
    ```

## Clean up

To avoid incurring charges to your Google Cloud account for the resources used in this tutorial, either delete the project that contains the resources, or keep the project and delete the individual resources.

### Delete the project

> **Caution** : Deleting a project has the following effects:
>
> - **Everything in the project is deleted.** If you used an existing project for the tasks in this document, when you delete it, you also delete any other work you've done in the project.
> - **Custom project IDs are lost.** When you created this project, you might have created a custom project ID that you want to use in the future. To preserve the URLs that use the project ID, such as an `appspot.com` URL, delete selected resources inside the project instead of deleting the whole project.
>
> If you plan to explore multiple architectures, tutorials, or quickstarts, reusing projects can help you avoid exceeding project quota limits.

Delete a Google Cloud project:

```
gcloud projects delete PROJECT_ID
```

### Delete individual resources

To keep the project and delete the resources that you created for this tutorial, select one of the following options:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  Delete the `bqml_tutorial` dataset. Deleting the dataset also deletes the remote model and the output table:

    1.  In the **Explorer** pane, expand your project, and then click **Datasets** .

    2.  In the **Datasets** list, click the **`bqml_tutorial`** dataset.

    3.  In the details pane, click **Delete** .

    4.  In the **Delete dataset** dialog, click **Delete** .

### bq

Delete the `bqml_tutorial` dataset, the remote model, and the output table:

```bash
bq rm --dataset --recursive bqml_tutorial
```

## What's next

- Learn more about the [`ML.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-embedding) , the [`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) , and the scalar [`AI.EMBED` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed) .
- Learn how to [use text embeddings for semantic search and retrieval-augmented generation (RAG)](https://docs.cloud.google.com/bigquery/docs/vector-index-text-search-tutorial) .
- Learn more about [generative AI in BigQuery](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview) .
