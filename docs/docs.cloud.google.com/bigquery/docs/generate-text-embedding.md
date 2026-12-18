---
name: documents/docs.cloud.google.com/bigquery/docs/generate-text-embedding
uri: https://docs.cloud.google.com/bigquery/docs/generate-text-embedding
title: Generate text embeddings by using the AI.GENERATE_EMBEDDING function
description: Create a remote model and generate text embeddings in BigQuery by using the AI.GENERATE_EMBEDDING function.
data_source: docs.cloud.google.com
---

The [`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) lets you convert text in BigQuery tables into numerical vectors (embeddings) that capture semantic meaning. You can use these embeddings to power semantic search, recommendations, classification, and clustering workflows directly in SQL without exporting your data.

In this tutorial, you create a BigQuery ML [remote model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model) over a hosted Gemini Enterprise Agent Platform text embedding model, embed public news articles, and rank sample movie reviews by semantic similarity. To embed individual values in a query without creating a remote model, use the scalar [`AI.EMBED` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed) instead. To generate embeddings with a self-deployed open-source model, see [Generate text embeddings by using an open model](https://docs.cloud.google.com/bigquery/docs/generate-text-embedding-tutorial-open-models) .

## Objectives

- Create a BigQuery dataset and a Cloud resource connection.
- Grant permissions to the connection's service account.
- Create a BigQuery ML remote model over a `gemini-embedding-001` embedding model.
- Generate document embeddings from a public dataset by using the `AI.GENERATE_EMBEDDING` function.
- Rank text by semantic similarity by using the `VECTOR_SEARCH` function.

## Costs

In this document, you use the following billable components of Google Cloud:

- **BigQuery ML** : You incur costs for the data that you process in BigQuery.
- **Agent Platform** : You incur costs for calls to the Agent Platform model that's represented by the remote model.

To generate a cost estimate based on your projected usage, use the [pricing calculator](https://docs.cloud.google.com/products/calculator) .

New Google Cloud users might be eligible for a [free trial](https://docs.cloud.google.com/free) .

For more information, see [BigQuery pricing](https://cloud.google.com/bigquery/pricing) and [Agent Platform pricing](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing) .

## Before you begin

### Required roles

To get the permissions that you need to complete this tutorial, ask your administrator to grant you the following IAM roles:

- Create and use BigQuery datasets, tables, and models: [BigQuery Data Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.dataEditor) ( `roles/bigquery.dataEditor` ) on your project
- Create, delegate, and use BigQuery connections: [BigQuery Connection Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.connectionAdmin) ( `roles/bigquery.connectionAdmin` ) on your project
- Grant permissions to the connection's service account: [Project IAM Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/resourcemanager#resourcemanager.projectIamAdmin) ( `roles/resourcemanager.projectIamAdmin` ) on your project
- Create BigQuery jobs: [BigQuery Job User](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.jobUser) ( `roles/bigquery.jobUser` ) on your project

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

These predefined roles contain the permissions required to complete this tutorial. To see the exact permissions that are required, expand the **Required permissions** section:

#### Required permissions

The following permissions are required to complete this tutorial:

- Create a dataset: `bigquery.datasets.create`
- Create, delegate, and use a connection: `bigquery.connections.*`
- Set service account permissions:
  - `resourcemanager.projects.getIamPolicy`
  - `resourcemanager.projects.setIamPolicy`
- Create a model and run inference:
  - `bigquery.jobs.create`
  - `bigquery.models.create`
  - `bigquery.models.getData`
  - `bigquery.models.updateData`
  - `bigquery.models.updateMetadata`
- Query table data: `bigquery.tables.getData`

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

## Create a connection

Create a [Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection) in the `US` multi-region, where you created the dataset, and then get the connection's service account. If you already have a [default connection](https://docs.cloud.google.com/bigquery/docs/default-connections) configured, or if you have the BigQuery Admin ( `roles/bigquery.admin` ) role, then you can skip creating a connection and specify `DEFAULT` in the `CREATE MODEL` statement.

Select one of the following options:

### Console

1.  Go to the **BigQuery** page.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In the **Explorer** pane, expand your project name, and then click **Connections** .

4.  On the **Connections** page, click **Create connection** .

5.  For **Connection type** , choose **Agent Platform remote models, remote functions, Lakehouse and Spanner (Cloud Resource)** .

6.  In the **Connection ID** field, enter a name for your connection.

7.  For **Location type** , select a location for your connection. The connection should be colocated with your other resources such as datasets.

8.  Click **Create connection** .

9.  Click **Go to connection** .

10. In the **Connection info** pane, copy the service account ID for use in a later step.

### SQL

Use the [`CREATE CONNECTION` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_connection_statement) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    CREATE CONNECTION [IF NOT EXISTS] `CONNECTION_NAME`
    OPTIONS (
      connection_type = "CLOUD_RESOURCE",
      friendly_name = "FRIENDLY_NAME",
      description = "DESCRIPTION"
      );
    ```

    Replace the following:

    - `CONNECTION_NAME` : the name of the connection in either the `PROJECT_ID `` . `` LOCATION `` . `` CONNECTION_ID` , `LOCATION `` . `` CONNECTION_ID` , or `CONNECTION_ID` format. If the project or location are omitted, then they are inferred from the project and location where the statement is run.
    - `FRIENDLY_NAME` (optional): a descriptive name for the connection.
    - `DESCRIPTION` (optional): a description of the connection.

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

1.  In a command-line environment, create a connection:

    ```bash
    bq mk --connection --location=REGION --project_id=PROJECT_ID \
        --connection_type=CLOUD_RESOURCE CONNECTION_ID
    ```

    The `--project_id` parameter overrides the default project.

    Replace the following:

    - `REGION` : your [connection region](https://docs.cloud.google.com/bigquery/docs/locations#supported_locations)
    - `PROJECT_ID` : your Google Cloud project ID
    - `CONNECTION_ID` : an ID for your connection

    When you create a connection resource, BigQuery creates a unique system service account and associates it with the connection.

    **Troubleshooting** : If you get the following connection error, [update the Google Cloud SDK](https://docs.cloud.google.com/sdk/docs/quickstart) :

    ```console
    Flags parsing error: flag --connection_type=CLOUD_RESOURCE: value should be one of...
    ```

2.  Retrieve and copy the service account ID for use in a later step:

    ```bash
    bq show --connection PROJECT_ID.REGION.CONNECTION_ID
    ```

    The output is similar to the following:

    ```console
    name                          properties
    1234.REGION.CONNECTION_ID     {"serviceAccountId": "connection-1234-9u56h9@gcp-sa-bigquery-condel.iam.gserviceaccount.com"}
    ```

### Python

Before trying this sample, follow the Python setup instructions in the [Vertex AI quickstart using client libraries](https://docs.cloud.google.com/vertex-ai/docs/start/client-libraries) . For more information, see the [Vertex AI Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/aiplatform/latest) .

To authenticate to Vertex AI, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```python
import google.api_core.exceptions
from google.cloud import bigquery_connection_v1

client = bigquery_connection_v1.ConnectionServiceClient()


def create_connection(
    project_id: str,
    location: str,
    connection_id: str,
):
    """Creates a BigQuery connection to a Cloud Resource.

    Cloud Resource connection creates a service account which can then be
    granted access to other Google Cloud resources for federated queries.

    Args:
        project_id: The Google Cloud project ID.
        location: The location of the connection (for example, "us-central1").
        connection_id: The ID of the connection to create.
    """

    parent = client.common_location_path(project_id, location)

    connection = bigquery_connection_v1.Connection(
        friendly_name="Example Connection",
        description="A sample connection for a Cloud Resource.",
        cloud_resource=bigquery_connection_v1.CloudResourceProperties(),
    )

    try:
        created_connection = client.create_connection(
            parent=parent, connection_id=connection_id, connection=connection
        )
        print(f"Successfully created connection: {created_connection.name}")
        print(f"Friendly name: {created_connection.friendly_name}")
        print(
            f"Service Account: {created_connection.cloud_resource.service_account_id}"
        )

    except google.api_core.exceptions.AlreadyExists:
        print(f"Connection with ID '{connection_id}' already exists.")
        print("Please use a different connection ID.")
    except Exception as e:
        print(f"An unexpected error occurred while creating the connection: {e}")
```

### Node.js

Before trying this sample, follow the Node.js setup instructions in the [Vertex AI quickstart using client libraries](https://docs.cloud.google.com/vertex-ai/docs/start/client-libraries) . For more information, see the [Vertex AI Node.js API reference documentation](https://docs.cloud.google.com/nodejs/docs/reference/aiplatform/latest) .

To authenticate to Vertex AI, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```javascript
const {ConnectionServiceClient} =
  require('@google-cloud/bigquery-connection').v1;
const {status} = require('@grpc/grpc-js');

const client = new ConnectionServiceClient();

/**
 * Creates a new BigQuery connection to a Cloud Resource.
 *
 * A Cloud Resource connection creates a service account that can be granted access
 * to other Google Cloud resources.
 *
 * @param {string} projectId The Google Cloud project ID. for example, 'example-project-id'
 * @param {string} location The location of the project to create the connection in. for example, 'us-central1'
 * @param {string} connectionId The ID of the connection to create. for example, 'example-connection-id'
 */
async function createConnection(projectId, location, connectionId) {
  const parent = client.locationPath(projectId, location);

  const connection = {
    friendlyName: 'Example Connection',
    description: 'A sample connection for a Cloud Resource',
    // The service account for this cloudResource will be created by the API.
    // Its ID will be available in the response.
    cloudResource: {},
  };

  const request = {
    parent,
    connectionId,
    connection,
  };

  try {
    const [response] = await client.createConnection(request);

    console.log(`Successfully created connection: ${response.name}`);
    console.log(`Friendly name: ${response.friendlyName}`);

    console.log(`Service Account: ${response.cloudResource.serviceAccountId}`);
  } catch (err) {
    if (err.code === status.ALREADY_EXISTS) {
      console.log(`Connection '${connectionId}' already exists.`);
    } else {
      console.error(`Error creating connection: ${err.message}`);
    }
  }
}
```

### Java

Before trying this sample, follow the Java setup instructions in the [Vertex AI quickstart using client libraries](https://docs.cloud.google.com/vertex-ai/docs/start/client-libraries) . For more information, see the [Vertex AI Java API reference documentation](https://docs.cloud.google.com/java/docs/reference/google-cloud-aiplatform/latest/com.google.cloud.aiplatform.v1) .

To authenticate to Vertex AI, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```java
import com.google.api.gax.rpc.AlreadyExistsException;
import com.google.api.gax.rpc.ApiException;
import com.google.cloud.bigquery.connection.v1.CloudResourceProperties;
import com.google.cloud.bigquery.connection.v1.Connection;
import com.google.cloud.bigquery.connection.v1.CreateConnectionRequest;
import com.google.cloud.bigquery.connection.v1.LocationName;
import com.google.cloud.bigqueryconnection.v1.ConnectionServiceClient;
import java.io.IOException;

public class CreateConnection {

  /**
   * Creates a BigQuery connection to a Cloud Resource. A Cloud Resource connection provisions a
   * service account that can be granted access to other Google Cloud resources for federated
   * queries.
   *
   * @param projectId The Google Cloud project ID (for example, "example-project-id").
   * @param location The geographic location of the connection (for example, "us-central1").
   * @param connectionId The ID of the connection to create (for example, "example-connection-id").
   */
  public static void createConnection(String projectId, String location, String connectionId) {
    LocationName parent = LocationName.of(projectId, location);

    // CloudResourceProperties provisions a managed Google Cloud service account on creation.
    CloudResourceProperties cloudResourceProperties = CloudResourceProperties.newBuilder().build();
    Connection connection =
        Connection.newBuilder()
            .setFriendlyName("Example Connection")
            .setDescription("Cloud Resource connection for federated queries.")
            .setCloudResource(cloudResourceProperties)
            .build();

    CreateConnectionRequest request =
        CreateConnectionRequest.newBuilder()
            .setParent(parent.toString())
            .setConnectionId(connectionId)
            .setConnection(connection)
            .build();

    try (ConnectionServiceClient client = ConnectionServiceClient.create()) {
      Connection response = client.createConnection(request);

      System.out.printf("Successfully created connection: %s%n", response.getName());
      System.out.printf("Friendly name: %s%n", response.getFriendlyName());
      System.out.printf(
          "Service Account: %s%n", response.getCloudResource().getServiceAccountId());
    } catch (AlreadyExistsException err) {
      System.err.printf(
          "error: connection '%s' already exists in location '%s' for project '%s': %s%n",
          connectionId, location, projectId, err.getMessage());
    } catch (ApiException | IOException err) {
      System.err.printf(
          "error: failed to create connection '%s' in location '%s' for project '%s': %s%n",
          connectionId, location, projectId, err.getMessage());
    }
  }
```

### Terraform

Use the [`google_bigquery_connection`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_connection) resource.

> **Note:** To create BigQuery objects using Terraform, you must enable the [Cloud Resource Manager API](https://docs.cloud.google.com/resource-manager/reference/rest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

The following example creates a Cloud resource connection named `my_cloud_resource_connection` in the `US` region:

```terraform
# This queries the provider for project information.
data "google_project" "default" {}

# This creates a cloud resource connection in the US region named my_cloud_resource_connection.
# Note: The cloud resource nested object has only one output field - serviceAccountId.
resource "google_bigquery_connection" "default" {
  connection_id = "my_cloud_resource_connection"
  project       = data.google_project.default.project_id
  location      = "US"
  cloud_resource {}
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

## Grant permissions to the connection's service account

Grant the connection's service account the Agent Platform User ( `roles/aiplatform.user` ) role. You must grant this role in the same project you created or selected in the [Before you begin](https://docs.cloud.google.com/bigquery/docs/generate-text-embedding#before_you_begin) section. Granting the role in a different project results in the error `bqcx-1234567890-xxxx@gcp-sa-bigquery-condel.iam.gserviceaccount.com does not have the permission to access resource` .

To grant the role, follow these steps:

1.  Go to the **IAM & Admin** page.

2.  Click **Grant access** .

3.  In the **New principals** field, enter the service account ID that you copied earlier.

4.  In the **Select a role** field, search for the **Agent Platform User role** .

5.  Click **Save** .

## Create the remote model

Use the [`CREATE MODEL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model) to create a remote model that represents the hosted Agent Platform `gemini-embedding-001` text embedding model:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```googlesql
    CREATE OR REPLACE MODEL `bqml_tutorial.embedding_model`
      REMOTE WITH CONNECTION `LOCATION.CONNECTION_ID`
      OPTIONS (ENDPOINT = 'gemini-embedding-001');
    ```

    Replace the following:

    - `<var>LOCATION</var>` : the connection location, such as `us` if you created the connection in the `US` multi-region.
    - `<var>CONNECTION_ID</var>` : the ID of your BigQuery connection. When you [view the connection details](https://docs.cloud.google.com/bigquery/docs/working-with-connections#view-connections) in the Google Cloud console, this value appears in the last segment of the fully qualified ID shown in **Connection ID** , such as `myconnection` in `projects/myproject/locations/us/connections/myconnection` . If you use a [default connection](https://docs.cloud.google.com/bigquery/docs/default-connections) , replace `` `<var>LOCATION</var>.<var>CONNECTION_ID</var>` `` with `DEFAULT` .

    The query takes several seconds to finish, after which the `embedding_model` model appears in the `bqml_tutorial` dataset. Because the query uses a `CREATE MODEL` statement, there are no query results.

## Generate embeddings

Use the [`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) to embed news articles from the `bigquery-public-data.bbc_news.fulltext` public table. The input query must provide the text to embed in a `STRING` column named `content` . When you generate embeddings for search documents, set `task_type` to `'RETRIEVAL_DOCUMENT'` and include a `title` column to help the model produce higher-quality document embeddings. For information about other task types and optional parameters such as `output_dimensionality` , see the [`AI.GENERATE_EMBEDDING` syntax](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding#syntax) and [Choose an embeddings task type](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/embeddings/task-types) .

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement to generate embeddings for five news articles:

    ```googlesql
    SELECT
      title,
      content,
      embedding,
      statistics,
      status
    FROM
      AI.GENERATE_EMBEDDING(
        MODEL `bqml_tutorial.embedding_model`,
        (
          SELECT
            title,
            body AS content
          FROM
            `bigquery-public-data.bbc_news.fulltext`
          LIMIT 5
        ),
        STRUCT('RETRIEVAL_DOCUMENT' AS task_type)
      );
    ```

    The output is similar to the following:

    ```console
    +-------------------------------+------------------------------------+-----------------------+----------------------------------------+--------+
    | title                         | content                            | embedding             | statistics                             | status |
    +-------------------------------+------------------------------------+-----------------------+----------------------------------------+--------+
    | DVD copy protection...        | DVDs will be harder to copy thanks | -0.015901241451501846 | {"token_count":385,"truncated":false}  |        |
    |                               | to new anti-piracy measures...     | -0.001598291913978755 |                                        |        |
    |                               |                                    | ...                   |                                        |        |
    +-------------------------------+------------------------------------+-----------------------+----------------------------------------+--------+
    | Mobile games come of age...   | The BBC News website takes a look  | -0.00565318763256073  | {"token_count":1051,"truncated":false} |        |
    | fall                          | at how games on mobile phones...   | -0.02261657640337944  |                                        |        |
    |                               |                                    | ...                   |                                        |        |
    +-------------------------------+------------------------------------+-----------------------+----------------------------------------+--------+
    | ...                           | ...                                | ...                   | ...                                    | ...    |
    +-------------------------------+------------------------------------+-----------------------+----------------------------------------+--------+
    ```

    The output includes your input columns along with the following columns:

    - `embedding` : an `ARRAY<FLOAT64>` value that contains the generated embedding vector ( `3072` dimensions by default for `gemini-embedding-001` ).
    - `statistics` : a `JSON` value that reports the input `token_count` and whether the input text was `truncated` .
    - `status` : a `STRING` value that is empty when the request succeeds, or contains error details if the request fails for that row.

## Rank text by semantic similarity

After you generate embeddings, you can compare them with the [`VECTOR_SEARCH` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/search_functions#vector_search) to find items that are semantically similar. Smaller cosine distance values indicate greater semantic similarity. For more information about vector search and vector indexes, see [Introduction to vector search](https://docs.cloud.google.com/bigquery/docs/vector-search-intro) .

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following multi-statement query to store embeddings for four sample movie reviews in a temporary table, and then order them by cosine distance to the query `"This movie was average"` :

    ```googlesql
    CREATE TEMPORARY TABLE movie_review_embeddings AS (
      SELECT *
      FROM
        AI.GENERATE_EMBEDDING(
          MODEL `bqml_tutorial.embedding_model`,
          (
            SELECT 'This movie was fantastic' AS content
            UNION ALL
            SELECT "This was the best movie I've ever seen!!" AS content
            UNION ALL
            SELECT 'This movie was just okay...' AS content
            UNION ALL
            SELECT 'This movie was terrible.' AS content
          )
        )
    );

    WITH
      average_review_embedding AS (
        SELECT embedding
        FROM
          AI.GENERATE_EMBEDDING(
            MODEL `bqml_tutorial.embedding_model`,
            (SELECT 'This movie was average' AS content)
          )
      )
    SELECT
      base.content AS content,
      distance AS distance_to_average_review
    FROM
      VECTOR_SEARCH(
        TABLE movie_review_embeddings,
        'embedding',
        (SELECT embedding FROM average_review_embedding),
        distance_type => 'COSINE'
      )
    ORDER BY distance_to_average_review;
    ```

    The output is similar to the following:

    ```console
    +------------------------------------------+----------------------------+
    | content                                  | distance_to_average_review |
    +------------------------------------------+----------------------------+
    | This movie was just okay...              | 0.062789813467745592       |
    | This movie was fantastic                 | 0.18579561313064263        |
    | This movie was terrible.                 | 0.35707466240930985        |
    | This was the best movie I've ever seen!! | 0.41844932504542975        |
    +------------------------------------------+----------------------------+
    ```

    The output shows that the review `"This movie was just okay..."` is the semantically closest to the query `"This movie was average"` , while `"This was the best movie I've ever seen!!"` is the semantically farthest.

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

If you want to reuse the project, then delete the resources that you created for this tutorial:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  Delete the `bqml_tutorial` dataset, which also deletes the remote model:

    1.  In the **Explorer** pane, expand your project, and then click **Datasets** .

    2.  In the **Datasets** list, click `bqml_tutorial` .

    3.  In the details pane, click **Delete** .

    4.  In the **Delete dataset** dialog, click **Delete** .

3.  If you created a connection for this tutorial, then delete the connection:

    1.  In the **Explorer** pane, expand your project, and then click **Connections** .

    2.  In the **Connections** list, click the connection that you created.

    3.  In the details pane, click **Delete** .

    4.  In the **Delete connection** dialog, enter `delete` , and then click **Delete** .

### gcloud

1.  Delete the `bqml_tutorial` dataset and the remote model:

    ```bash
    bq rm --dataset --recursive bqml_tutorial
    ```

2.  If you created a connection for this tutorial, then delete the connection:

    ```bash
    bq rm --connection \
    PROJECT_ID.LOCATION.CONNECTION_ID
    ```

    Replace the following:

    - `<var>PROJECT_ID</var>` : your Google Cloud project ID.
    - `<var>LOCATION</var>` : the connection location.
    - `<var>CONNECTION_ID</var>` : the connection ID.

## What's next

- Learn more about the [`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding) and the scalar [`AI.EMBED` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed) .
- Learn how to [use text embeddings for semantic search and retrieval-augmented generation (RAG)](https://docs.cloud.google.com/bigquery/docs/vector-index-text-search-tutorial) .
- Learn how to [use text and image embeddings for text-to-image semantic search](https://docs.cloud.google.com/bigquery/docs/generate-multimodal-embeddings) .
- Learn more about [embeddings and vector search](https://docs.cloud.google.com/bigquery/docs/vector-search-intro) and [generative AI in BigQuery](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview) .
