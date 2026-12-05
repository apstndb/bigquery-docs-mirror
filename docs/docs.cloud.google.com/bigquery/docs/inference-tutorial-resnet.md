---
name: documents/docs.cloud.google.com/bigquery/docs/inference-tutorial-resnet
uri: https://docs.cloud.google.com/bigquery/docs/inference-tutorial-resnet
title: Analyze images with an imported classification model
description: Learn how to create an object table and run inference with an imported ResNet 50 classification model in BigQuery.
data_source: docs.cloud.google.com
---

You can classify large Cloud Storage image collections directly in your data warehouse to power analytics and downstream workflows. By creating an [object table](https://docs.cloud.google.com/bigquery/docs/object-table-introduction) and importing a pre-trained [TensorFlow model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-tensorflow) into BigQuery ML, you can run SQL batch inference without building dedicated ML infrastructure or exporting data.

In this tutorial, you create an object table based on public image data, import a pre-trained [ResNet 50 model](https://tfhub.dev/tensorflow/resnet_50/classification/1) , and use the [`ML.PREDICT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict) to classify the images. The ResNet 50 model analyzes an image and outputs an array of probabilities that the image belongs to each of the 1001 possible [class labels](https://storage.googleapis.com/download.tensorflow.org/data/ImageNetLabels.txt) , also called *logits* . The classes include common objects and living things, such as `envelope` , `radio` , `jellyfish` , and `daisy` .

## Objectives

- Create a dataset and a Cloud resource connection.
- Create an object table for image files.
- Create a Cloud Storage bucket and upload the model files.
- Load the TensorFlow model into BigQuery ML.
- Inspect the imported model's schema.
- Run inference on the object table by using the `ML.PREDICT` function.

## Costs

In this document, you use the following billable components of Google Cloud:

- **BigQuery** : You incur costs for the object table and reservation you create in BigQuery.
- **BigQuery ML** : You incur costs for the model you create and the inference you perform in BigQuery ML.
- **Cloud Storage** : You incur costs for the objects you store in Cloud Storage.

To generate a cost estimate based on your projected usage, use the [pricing calculator](https://docs.cloud.google.com/products/calculator) .

New Google Cloud users might be eligible for a [free trial](https://docs.cloud.google.com/free) .

For more information, see [BigQuery storage pricing](https://cloud.google.com/bigquery/pricing#storage) , [BigQuery ML pricing](https://cloud.google.com/bigquery/pricing#bqml) , and [Cloud Storage pricing](https://cloud.google.com/storage/pricing) .

## Before you begin

### Console

### gcloud

### Required roles

To get the permissions that you need to complete this tutorial, ask your administrator to grant you the following IAM roles on the project:

- Create datasets, object tables, and models: [BigQuery Data Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.dataEditor) ( `roles/bigquery.dataEditor` )
- Create, delegate, and use connections: [BigQuery Connection Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.connectionAdmin) ( `roles/bigquery.connectionAdmin` )
- Create reservations and reservation assignments: [BigQuery Resource Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.resourceAdmin) ( `roles/bigquery.resourceAdmin` )
- Run BigQuery jobs: [BigQuery Job User](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.jobUser) ( `roles/bigquery.jobUser` )
- Create a Cloud Storage bucket and upload the model files: Storage Admin ( `roles/storage.admin` ), or Storage Object Admin ( `roles/storage.objectAdmin` ) on an existing bucket

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Create a reservation

To run BigQuery ML inference with an imported model on an object table, you must assign a BigQuery reservation (Enterprise or Enterprise Plus edition) to your project for `QUERY` jobs. If your project already has a reservation assigned in the `US` multi-region, you can skip this section.

### Create the slot reservation

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the navigation menu, click **Workload management** .

3.  Click **Create reservation** .

4.  On the **Create reservation** page, configure the reservation:

    1.  In the **Reservation name** field, enter `bqml-tutorial-reservation` .
    2.  For **Location** , select **us (multiple regions in United States)** .
    3.  Leave the remaining default settings as they are, and then click **Save** .

### Assign the reservation to your project

1.  On the **Workload management** page, on the **Slot Reservations** tab, find `bqml-tutorial-reservation` .
2.  Click **Actions \> Create assignment** .
3.  In the **Create assignment rule** pane, leave **Rule type** set to **Job Routing (Assignment)** .
4.  In the **Assignee** step, configure the assignee:
    1.  In the **Select an organization, folder or project** field, click **Browse** and select your project.
    2.  For **Job Type** , leave **QUERY** selected.
5.  Click **Continue** .
6.  In the **Reservation** step, leave **Reservation** set to `bqml-tutorial-reservation` , and then click **Create** .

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

    ```
    bq ls
    ```

### API

Call the [`datasets.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/insert) method with a defined [dataset resource](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets) :

```
{
  "datasetReference": {
     "datasetId": "bqml_tutorial"
  }
}
```

## Create a connection

Create a [Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection) in the `US` multiregion, where you created the dataset.

Select one of the following options:

### Console

1.  Go to the **BigQuery** page.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In the **Explorer** pane, expand your project name, and then click **Connections** .

4.  On the **Connections** page, click **Create connection** .

5.  For **Connection type** , choose **Vertex AI remote models, remote functions, BigLake and Spanner (Cloud Resource)** .

6.  In the **Connection ID** field, enter a name for your connection.

7.  For **Location type** , select a location for your connection. The connection should be colocated with your other resources such as datasets.

8.  Click **Create connection** .

9.  Click **Go to connection** .

10. In the **Connection info** pane, copy the service account ID for use in a later step.

### SQL

Use the [`CREATE CONNECTION` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_connection_statement) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```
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

    ```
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

    ```
    bq show --connection PROJECT_ID.REGION.CONNECTION_ID
    ```

    The output is similar to the following:

    ```console
    name                          properties
    1234.REGION.CONNECTION_ID     {"serviceAccountId": "connection-1234-9u56h9@gcp-sa-bigquery-condel.iam.gserviceaccount.com"}
    ```

### Python

Before trying this sample, follow the Python setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/bigquery/latest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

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

Before trying this sample, follow the Node.js setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Node.js API reference documentation](https://googleapis.dev/nodejs/bigquery/latest/index.html) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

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

Before trying this sample, follow the Java setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Java API reference documentation](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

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

## Create an object table

Create an [object table](https://docs.cloud.google.com/bigquery/docs/object-tables) named `vision_images` based on the image files in the public `gs://cloud-samples-data/vision/automl_classification/flowers/daisy/` bucket folder:

> **Note:** Because this tutorial uses a public Cloud Storage bucket, you don't need to grant the connection's service account access to the bucket. If you create an object table over a private bucket, grant the connection's service account the Storage Object Viewer ( `roles/storage.objectViewer` ) role [at the bucket level](https://docs.cloud.google.com/storage/docs/access-control/using-iam-permissions#bucket-add) .

### SQL

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```
    CREATE EXTERNAL TABLE `bqml_tutorial.vision_images`
    WITH CONNECTION `LOCATION.CONNECTION_ID`
    OPTIONS (
     object_metadata = 'SIMPLE',
     uris = ['gs://cloud-samples-data/vision/automl_classification/flowers/daisy/*.jpg']
    );
    ```

    Replace the following:

    - `LOCATION` : the connection location
    - `CONNECTION_ID` : the connection ID

### bq

In Cloud Shell, run the [`bq mk` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#mk-table) to create the object table:

```
bq mk --table \
  --external_table_definition='gs://cloud-samples-data/vision/automl_classification/flowers/daisy/*@LOCATION.CONNECTION_ID' \
  --object_metadata=SIMPLE \
  bqml_tutorial.vision_images
```

Replace the following:

- `LOCATION` : the connection location
- `CONNECTION_ID` : the connection ID

## Create a Cloud Storage bucket and upload the model

1.  [Create a Cloud Storage bucket](https://docs.cloud.google.com/storage/docs/creating-buckets) in the `US` multiregion to contain the model files.
2.  [Download](https://tfhub.dev/tensorflow/resnet_50/classification/1?tf-hub-format=compressed) the pre-trained ResNet 50 model archive to your local machine and extract it. The extracted files include a `saved_model.pb` file and a `variables` directory.
3.  [Upload](https://docs.cloud.google.com/storage/docs/uploading-objects) the `saved_model.pb` file and the `variables` directory to the Cloud Storage bucket that you created.

## Load the model into BigQuery ML

Use the [`CREATE MODEL` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-tensorflow) to load the imported model into BigQuery ML:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```
    CREATE OR REPLACE MODEL `bqml_tutorial.resnet`
    OPTIONS (
     model_type = 'TENSORFLOW',
     model_path = 'gs://BUCKET_NAME/*'
    );
    ```

    Replace `BUCKET_NAME` with the name of the Cloud Storage bucket containing the model files.

    The query takes several minutes to complete, after which the model `resnet` appears in the `bqml_tutorial` dataset. There are no query results.

## Inspect the model

Inspect the imported model to view its input and output schema:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the **Explorer** pane, expand your project and click the `bqml_tutorial` dataset. In the **Models** tab, click the `resnet` model.

3.  In the **Label Column** section, note the output field name `activation_49` . This field contains the predicted class logits.

4.  In the **Feature Columns** section, note the input field name `input_1` . The model expects an image tensor input named `input_1` of shape `[224, 224, 3]` . You reference this field name in the `SELECT` statement that prepares input data for inference.

## Run inference

Use the [`ML.PREDICT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict) to run inference on the `vision_images` object table using the `resnet` model. The query uses the [`ML.DECODE_IMAGE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-decode-image) and [`ML.RESIZE_IMAGE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-resize-image) functions to transform the raw image bytes into the `[224, 224, 3]` tensor format expected by the model.

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, run the following statement:

    ```
    SELECT *
    FROM ML.PREDICT(
      MODEL `bqml_tutorial.resnet`,
      (
        SELECT
          uri,
          ML.RESIZE_IMAGE(ML.DECODE_IMAGE(data), 224, 224, FALSE) AS input_1
        FROM
          `bqml_tutorial.vision_images`
        LIMIT 5
      )
    );
    ```

    The output is similar to the following:

    ```
    +------------------------+----------------------------------------------------+--------------------+---------------------+
    | activation_49          | uri                                                | input_1.dimensions | input_1.values      |
    +------------------------+----------------------------------------------------+--------------------+---------------------+
    | 7.2967071274021578e-10 | gs://cloud-samples-data/.../daisy/102841525_b...   | 224                | 0.55357986688613892 |
    | 2.0590241547324695e-06 | ...                                                | 224                | 0.5058633685112     |
    | 2.6693300902991268e-09 | ...                                                | 3                  | 0.3575282096862793  |
    | 1.5249789209192954e-09 | ...                                                |                    | 0.61219573020935059 |
    +------------------------+----------------------------------------------------+--------------------+---------------------+
    ```

    The `activation_49` column shows the probabilities that the image belongs to each of the 1001 possible class labels.

    The following query shows the top five predicted class labels for an image:

    ```
    SELECT
      class_index,
      image_prob
    FROM
      ML.PREDICT(
        MODEL `bqml_tutorial.resnet`,
        (
          SELECT
            uri,
            ML.RESIZE_IMAGE(ML.DECODE_IMAGE(data), 224, 224, FALSE) AS input_1
          FROM
            `bqml_tutorial.vision_images`
          WHERE
            uri = 'gs://cloud-samples-data/vision/automl_classification/flowers/daisy/102841525_bd6628ae3c.jpg'
        )
      ),
      UNNEST(activation_49) AS image_prob WITH OFFSET AS class_index
    ORDER BY
      image_prob DESC
    LIMIT 5;
    ```

    The output is similar to the following:

    ```
    +-------------+------------+
    | class_index | image_prob |
    +-------------+------------+
    | 985         | 0.9920699  |
    | 309         | 0.0043396  |
    | 324         | 0.0008611  |
    | 321         | 0.0005134  |
    | 323         | 0.0004428  |
    +-------------+------------+
    ```

    The class with the highest probability has `class_index` 985, which corresponds to the `daisy` label.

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

If you want to reuse the project, then delete the resources that you created for the tutorial:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  Delete the `bqml_tutorial` dataset. Deleting the dataset also deletes the model and the object table:

    1.  In the **Explorer** pane, expand your project and click **Datasets** .

    2.  In the **Datasets** list, click the `bqml_tutorial` dataset.

    3.  In the details pane, click **Delete** .

    4.  In the **Delete dataset** dialog, click **Delete** .

3.  Delete the connection:

    1.  In the **Explorer** pane, expand your project and click **Connections** .

    2.  In the **Connections** list, click the connection that you created.

    3.  In the details pane, click **Delete** .

    4.  In the **Delete connection** dialog, enter `delete` to confirm deletion.

    5.  Click **Delete** .

4.  Delete the Cloud Storage bucket:

    1.  Go to the **Cloud Storage Buckets** page.

    <!-- -->

    1.  Select the checkbox for the bucket that you created, and then click **Delete** .

    2.  In the confirmation dialog, enter `DELETE` and then click **Delete** .

5.  If you created the `bqml-tutorial-reservation` reservation for this tutorial, delete the assignment and reservation to avoid continued slot charges:

    1.  In the Google Cloud console, go to the **BigQuery** page.

    2.  In the navigation menu, click **Workload management** .

    3.  On the **Slot Reservations** tab, expand `bqml-tutorial-reservation` .

    4.  Next to your project assignment, click **Actions \> Delete** .

    5.  Next to `bqml-tutorial-reservation` , click **Actions \> Delete** , and then click **Delete** to confirm.

### gcloud

1.  Delete the `bqml_tutorial` dataset:

    ```
    bq rm --dataset --recursive bqml_tutorial
    ```

2.  Delete the connection:

    ```
    bq rm --connection LOCATION.CONNECTION_ID
    ```

    Replace the following:

    - `<var>LOCATION</var>` : the connection location
    - `<var>CONNECTION_ID</var>` : the connection ID

3.  Delete the Cloud Storage bucket:

    ```
    gcloud storage rm --recursive gs://BUCKET_NAME
    ```

    Replace ` ``BUCKET_NAME`` ` with the name of the bucket that you created.

4.  If you created the `bqml-tutorial-reservation` reservation, remove its project assignment and delete the reservation:

    ```
    bq rm --project_id=PROJECT_ID --location=us \
      --reservation_assignment \
      bqml-tutorial-reservation.ASSIGNMENT_ID
    bq rm --project_id=PROJECT_ID --location=us \
      --reservation bqml-tutorial-reservation
    ```

    Replace the following:

    - `PROJECT_ID` : your project ID
    - `ASSIGNMENT_ID` : the ID of the reservation assignment. To get the assignment ID, see [Find a project's reservation assignment](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#list-assignment) .

## What's next

- Learn more about [running inference on image object tables](https://docs.cloud.google.com/bigquery/docs/object-table-inference) .
- Learn more about [object tables](https://docs.cloud.google.com/bigquery/docs/object-table-introduction) .
- Learn more about the [`ML.PREDICT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict) .
- Learn more about [importing TensorFlow models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-tensorflow) .
- Try the tutorial [Analyze images with an imported feature vector model](https://docs.cloud.google.com/bigquery/docs/inference-tutorial-mobilenet) .
