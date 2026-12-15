---
name: documents/docs.cloud.google.com/bigquery/docs/generate-text-tutorial-gemma
uri: https://docs.cloud.google.com/bigquery/docs/generate-text-tutorial-gemma
title: Generate text by using a Gemma open model and the AI.GENERATE_TEXT function
description: Create a remote model over a Gemma open model and run text generation tasks in BigQuery by using the AI.GENERATE_TEXT function.
data_source: docs.cloud.google.com
---

Self-deployed [Gemma open models](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/models#gemma-models) run in your project, giving you control over hardware and deployment settings for generative AI workloads in BigQuery. In this tutorial, you create a [remote model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open) over Gemma and use the [`AI.GENERATE_TEXT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text) to extract keywords and classify sentiment on public movie reviews.

## Objectives

- Create a BigQuery dataset.
- Deploy a Gemma open model as a BigQuery ML remote model.
- Extract keywords and classify sentiment from movie reviews by using the `AI.GENERATE_TEXT` function.
- Undeploy the open model to stop billing.

## Costs

In this document, you use the following billable components of Google Cloud:

- **BigQuery ML** : You incur costs for the data that you process in BigQuery.
- **Gemini Enterprise Agent Platform** : You incur costs for calls to the Agent Platform model that's represented by the remote model.

To generate a cost estimate based on your projected usage, use the [pricing calculator](https://docs.cloud.google.com/products/calculator) .

New Google Cloud users might be eligible for a [free trial](https://docs.cloud.google.com/free) .

For more information about BigQuery pricing, see [BigQuery pricing](https://cloud.google.com/bigquery/pricing) .

Open models that you deploy to Agent Platform are charged per machine-hour. Billing starts as soon as the endpoint is set up and continues until you undeploy it. For more information, see [Agent Platform prediction pricing](https://cloud.google.com/vertex-ai/pricing#prediction-prices) .

## Before you begin

### Required roles

To get the permissions that you need to complete this tutorial, ask your administrator to grant you the following IAM roles on your project:

- Create and use BigQuery datasets, connections, and models: [BigQuery Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.admin) ( `roles/bigquery.admin` )
- Grant roles to the connection's service account: [Project IAM Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/resourcemanager#resourcemanager.projectIamAdmin) ( `roles/resourcemanager.projectIamAdmin` )
- Deploy and undeploy models in Agent Platform: [Agent Platform Administrator](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.admin) ( `roles/aiplatform.admin` )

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

Use the [`CREATE MODEL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open) to automatically deploy a Gemma open model to Agent Platform and create a remote model over it:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```googlesql
    CREATE OR REPLACE MODEL `bqml_tutorial.gemma_model`
      REMOTE WITH CONNECTION DEFAULT
      OPTIONS (
        MODEL_GARDEN_MODEL_NAME = 'publishers/google/models/gemma3@gemma-3-270m-it',
        MACHINE_TYPE = 'g2-standard-12'
      );
    ```

The query takes up to 20 minutes to complete, after which the `gemma_model` model appears in the `bqml_tutorial` dataset. Because the query uses a `CREATE MODEL` statement, there are no query results.

## Perform keyword extraction

Extract keywords from movie reviews in the `bigquery-public-data.imdb.reviews` public table by using the remote model and the [`AI.GENERATE_TEXT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  To extract keywords from 10 movie reviews, run the following statement in the query editor:

    ```googlesql
    SELECT
      *
    FROM
      AI.GENERATE_TEXT(
        MODEL `bqml_tutorial.gemma_model`,
        (
          SELECT
            'Extract the key words from the movie review below: ' || review
              AS prompt,
            *
          FROM
            `bigquery-public-data.imdb.reviews`
          LIMIT 10
        ),
        STRUCT(
          0.2 AS temperature,
          100 AS max_output_tokens));
    ```

    The output is similar to the following, with non-generated columns omitted for clarity:

    ```
    +----------------------------------------------+-------------------------+-----------------------------+-----+
    | result                                       | status                  | prompt                      | ... |
    +----------------------------------------------+-------------------------+-----------------------------+-----+
    | Here are some key words from the             |                         | Extract the key words from  |     |
    | movie review: * **Romance:**                 |                         | the movie review below:     |     |
    | "romantic tryst," "elope" * **Comedy:**      |                         | Linda Arvidson (as Jennie)  |     |
    | "Contrived Comedy" * **Burglary:**           |                         | and Harry Solter (as Frank) |     |
    | "burglar," "rob," "booty" * **Chase:**       |                         | are enjoying a romantic     |     |
    | "chases," "escape" * **Director:** "D.W.     |                         | tryst, when in walks her... |     |
    | Griffith" * **Actors:** "Linda Arvidson,"... |                         |                             |     |
    +----------------------------------------------+-------------------------+-----------------------------+-----+
    | Here are some key words from the             |                         | Extract the key words from  |     |
    | movie review: * **Elderbush Gilch:** The     |                         | the movie review below:     |     |
    | name of the movie being reviewed. *          |                         | This is the second addition |     |
    | **Disappointment:** The reviewer's           |                         | to Frank Baum's personally  |     |
    | overall feeling about the film. *            |                         | produced trilogy of Oz      |     |
    | **Dim-witted:** Describes the story          |                         | films. It's essentially ... |     |
    | line negatively. * **Moronic, sadistic,...   |                         |                             |     |
    +----------------------------------------------+-------------------------+-----------------------------+-----+
    ```

## Perform sentiment analysis

Classify the sentiment of movie reviews in the `bigquery-public-data.imdb.reviews` public table by using the remote model and the [`AI.GENERATE_TEXT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  To classify the sentiment of 10 movie reviews, run the following statement in the query editor:

    ```googlesql
    SELECT
      *
    FROM
      AI.GENERATE_TEXT(
        MODEL `bqml_tutorial.gemma_model`,
        (
          SELECT
            'Analyze the sentiment of the following movie review and classify it as either POSITIVE or NEGATIVE. \nMovie Review: '
              || review AS prompt,
            *
          FROM
            `bigquery-public-data.imdb.reviews`
          LIMIT 10
        ),
        STRUCT(
          0.2 AS temperature,
          128 AS max_output_tokens));
    ```

    The output is similar to the following, with non-generated columns omitted for clarity:

    ```
    +-----------------------------+-------------------------+-----------------------------+-----+
    | result                      | status                  | prompt                      | ... |
    +-----------------------------+-------------------------+-----------------------------+-----+
    | **NEGATIVE**                |                         | Analyze the sentiment of    |     |
    |                             |                         | movie review and classify   |     |
    |                             |                         | it as either POSITIVE or    |     |
    |                             |                         | NEGATIVE. Movie Review:     |     |
    |                             |                         | Although Charlie Chaplin    |     |
    |                             |                         | made some great short       |     |
    |                             |                         | comedies in the late...     |     |
    +-----------------------------+-------------------------+-----------------------------+-----+
    | **NEGATIVE**                |                         | Analyze the sentiment of    |     |
    |                             |                         | movie review and classify   |     |
    |                             |                         | it as either POSITIVE or    |     |
    |                             |                         | NEGATIVE. Movie Review:     |     |
    |                             |                         | Opulent sets and sumptuous  |     |
    |                             |                         | costumes well photographed  |     |
    |                             |                         | by Theodor Sparkuhl, and... |     |
    +-----------------------------+-------------------------+-----------------------------+-----+
    ```

## Undeploy the model

If you choose not to [delete your project or individual resources](https://docs.cloud.google.com/bigquery/docs/generate-text-tutorial-gemma#clean_up) , you must undeploy the Gemma model in Agent Platform to stop machine-hour billing. BigQuery automatically undeploys the model after a period of idleness (6.5 hours by default). To undeploy the model immediately while keeping the model metadata, run the [`ALTER MODEL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-alter-model) :

```googlesql
ALTER MODEL `bqml_tutorial.gemma_model`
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

If you want to reuse the project, then delete the resources that you created for this tutorial. You must delete the `bqml_tutorial.gemma_model` remote model before you delete the `bqml_tutorial` dataset so that BigQuery also deletes the associated automatically deployed open model in Agent Platform. Otherwise, the Agent Platform resources remain active and you must manually delete them in Agent Platform.

Select one of the following options:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  Delete the `gemma_model` model:

    1.  In the **Explorer** pane, expand your project, and then click **Datasets** .

    2.  In the **Datasets** list, click **`bqml_tutorial`** .

    3.  On the **Overview** tab, click **Models** .

    4.  In the `gemma_model` row, click **Actions** , and then click **Delete** .

    5.  In the **Delete model** dialog, enter `delete` , and then click **Delete** .

3.  Delete the `bqml_tutorial` dataset:

    1.  In the `bqml_tutorial` details pane, click **Delete** .

    2.  In the **Delete dataset** dialog, click **Delete** .

### bq

1.  Delete the `gemma_model` model:

    ```bash
    bq rm --model bqml_tutorial.gemma_model
    ```

2.  Delete the `bqml_tutorial` dataset and all of its contents:

    ```bash
    bq rm --dataset --recursive bqml_tutorial
    ```

## What's next

- Learn more about the [`CREATE MODEL` statement for self-deployed open models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open) .
- Learn more about the [`AI.GENERATE_TEXT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text) .
- Try [generating text by using a Gemini model and the `AI.GENERATE_TEXT` function](https://docs.cloud.google.com/bigquery/docs/generate-text-tutorial-gemini) .
- Learn more about [generative AI in BigQuery](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview) .
