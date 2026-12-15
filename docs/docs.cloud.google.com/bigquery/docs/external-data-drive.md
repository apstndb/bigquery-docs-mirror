---
name: documents/docs.cloud.google.com/bigquery/docs/external-data-drive
uri: https://docs.cloud.google.com/bigquery/docs/external-data-drive
title: Create Google Drive external tables
description: Describes how to use BigQuery to create and query external tables over data stored in Google Drive.
data_source: docs.cloud.google.com
---

# Create Google Drive external tables

BigQuery lets you create permanent [external tables](https://docs.cloud.google.com/bigquery/docs/external-tables) over data stored in Google Drive. You can then query spreadsheets and files directly in Drive without loading the data into BigQuery storage, or join BigQuery tables with frequently updated data maintained in Drive.

An external table over Drive stores its table metadata and schema in BigQuery storage while the underlying data remains in Drive. BigQuery supports external tables over both personal and shared Drive files, including CSV, newline-delimited JSON, Avro, and Google Sheets formats. For more information about Drive, see [Drive training and help](https://support.google.com/a/users/answer/9282958) .

## Limitations

The following key limitations apply to Drive external tables:

- **Read-only access** : External tables are read-only for BigQuery. You cannot modify external tables by using DML statements or other methods.
- **Query performance and caching** : Query performance for Drive external tables might be slower than querying data in a standard BigQuery table, and query results are not [cached](https://docs.cloud.google.com/bigquery/docs/cached-results) .
- **Single file per table** : Drive external tables do not support URI wildcards or multiple source URIs.

For a complete list of limitations, see [External table limitations](https://docs.cloud.google.com/bigquery/docs/external-tables#limitations) .

## Before you begin

Before you create a Drive external table, ensure that you grant access to the Drive file, have the required BigQuery permissions, retrieve the Drive URI, and enable Drive authentication scopes.

### Grant Drive file access

The user account or service account that accesses BigQuery must have at least [`View` access](https://support.google.com/drive/answer/2494822) to the Drive file linked to the external table. If you use a service account, share the Drive file directly with the service account email address.

### Required roles

To create an external table, you need the `bigquery.tables.create` BigQuery Identity and Access Management (IAM) permission.

Each of the following predefined Identity and Access Management roles includes this permission:

- BigQuery Data Editor ( `roles/bigquery.dataEditor` )
- BigQuery Data Owner ( `roles/bigquery.dataOwner` )
- BigQuery Admin ( `roles/bigquery.admin` )

If you are not a principal in any of these roles, ask your administrator to grant you access or to create the external table for you.

For more information about Identity and Access Management roles and permissions in BigQuery, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

### Retrieve Drive URIs

To create an external table for a Drive data source, you must provide the [Drive URI](https://docs.cloud.google.com/bigquery/docs/external-data-drive#drive-uri) . You can retrieve the Drive URI from the URL of your Drive file in either of the following formats:

- `https://docs.google.com/spreadsheets/d/ `` FILE_ID`
- `https://drive.google.com/open?id= `` FILE_ID`

Replace `FILE_ID` with the alphanumeric ID from your Drive file URL.

> **Note:** Wildcards and multiple source URIs are not supported for Drive URIs.

### Authenticate and enable Drive access

Accessing data hosted in Drive requires an additional OAuth scope so that BigQuery can read the Drive file on your behalf. Select your environment to authenticate to BigQuery and enable Drive access:

### Console

When you create an [external table](https://docs.cloud.google.com/bigquery/docs/external-data-drive#create_external_tables) in the Google Cloud console, follow the web-based authentication prompt. Click **Allow** to grant BigQuery Client Tools access to Drive.

### gcloud

1.  In the Google Cloud console, activate Cloud Shell.

    At the bottom of the Google Cloud console, a [Cloud Shell](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works) session starts and displays a command-line prompt. Cloud Shell is a shell environment with the Google Cloud CLI already installed and with values already set for your current project. It can take a few seconds for the session to initialize.

2.  Ensure that you have the latest version of the Google Cloud CLI:

    ```bash
    gcloud components update
    ```

3.  Authenticate your user account with the Drive access scope for use with the gcloud CLI and the bq command-line tool:

    ```bash
    gcloud auth login --enable-gdrive-access
    ```

> **Note:** If you use Cloud Shell to access your Drive data, you do not need to update the gcloud CLI or run `gcloud auth login` .

### API

Request the [OAuth scope for Drive](https://developers.google.com/identity/protocols/googlescopes#drive) in addition to the scope for BigQuery:

1.  Sign in by running the [`gcloud auth login --enable-gdrive-access` command](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) .
2.  Obtain the OAuth access token with the Drive scope for your API request by running the [`gcloud auth print-access-token` command](https://docs.cloud.google.com/sdk/gcloud/reference/auth/print-access-token) .

### Python

To authenticate with [Application Default Credentials (ADC)](https://docs.cloud.google.com/docs/authentication/application-default-credentials) in a local development environment, request both the Drive and Google Cloud OAuth scopes:

1.  Run the following command to create local ADC credentials with Drive access:

    ```bash
    gcloud auth application-default login \
        --client-id-file=CLIENT_ID_FILE \
        --scopes=https://www.googleapis.com/auth/drive,https://www.googleapis.com/auth/cloud-platform
    ```

    Replace `CLIENT_ID_FILE` with the path to your custom [OAuth client ID](https://support.google.com/cloud/answer/6158849) file, which is required because the default gcloud CLI ADC client ID blocks non-Google Cloud scopes such as Drive (or use `--impersonate-service-account` ). For more information, see [Access blocked scopes](https://docs.cloud.google.com/docs/authentication/troubleshoot-adc#access-blocked-scopes) and [User credentials provided by using the gcloud CLI](https://docs.cloud.google.com/docs/authentication/application-default-credentials#personal) .

2.  If your application uses a service account, ensure that the service account credentials include the `https://www.googleapis.com/auth/drive` or `https://www.googleapis.com/auth/drive.readonly` scope and that the Drive file is shared with the service account email address.

### Java

To authenticate with [Application Default Credentials (ADC)](https://docs.cloud.google.com/docs/authentication/application-default-credentials) in a local development environment, request both the Drive and Google Cloud OAuth scopes:

1.  Run the following command to create local ADC credentials with Drive access:

    ```bash
    gcloud auth application-default login \
        --client-id-file=CLIENT_ID_FILE \
        --scopes=https://www.googleapis.com/auth/drive,https://www.googleapis.com/auth/cloud-platform
    ```

    Replace `CLIENT_ID_FILE` with the path to your custom [OAuth client ID](https://support.google.com/cloud/answer/6158849) file, which is required because the default gcloud CLI ADC client ID blocks non-Google Cloud scopes such as Drive (or use `--impersonate-service-account` ). For more information, see [Access blocked scopes](https://docs.cloud.google.com/docs/authentication/troubleshoot-adc#access-blocked-scopes) and [User credentials provided by using the gcloud CLI](https://docs.cloud.google.com/docs/authentication/application-default-credentials#personal) .

2.  If your application uses a service account, ensure that the service account credentials include the `https://www.googleapis.com/auth/drive` or `https://www.googleapis.com/auth/drive.readonly` scope and that the Drive file is shared with the service account email address.

## Create external tables

When you create a Drive external table, you can define the [table schema](https://docs.cloud.google.com/bigquery/docs/schemas) in the following ways:

- **Schema auto-detection** : Available for CSV, newline-delimited JSON, and Sheets files. For more information, see [Schema auto-detection for external data sources](https://docs.cloud.google.com/bigquery/docs/schema-detect#schema_auto-detection_for_external_data_sources) .
- **Manual schema definition** : Provide the schema inline, in a JSON schema file, or in a [table definition file](https://docs.cloud.google.com/bigquery/docs/external-table-definition) .
- **Self-describing formats** : Avro files store their schema in the file metadata. BigQuery retrieves the schema automatically without requiring schema auto-detection.

You can create a permanent table linked to your Drive data source by using any of the following methods:

- Using the Google Cloud console
- Using the bq command-line tool `mk` command
- Creating an [`ExternalDataConfiguration`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables#externaldataconfiguration) when you call the [`tables.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/insert) API method
- Using the client libraries

To create an external table, select one of the following options:

### Console

1.  In the Google Cloud console, open the BigQuery page.

2.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In the **Explorer** pane, expand your project, click **Datasets** , and then select a dataset.

4.  In the details pane, click **Create table** .

5.  On the **Create table** page, in the **Source** section:

    - For **Create table from** , select **Drive** .
    - In the **Select Drive URI** field, enter the [Drive URI](https://docs.cloud.google.com/bigquery/docs/external-data-drive#drive-uri) . Wildcards are not supported for Drive URIs.
    - For **File format** , select the format of your data:
      - **CSV**
      - **JSONL (Newline delimited JSON)**
      - **Avro**
      - **Google Sheet**

6.  Optional: If you select **Google Sheet** , in the **Sheet range** field, specify the sheet and cell range to query. You can specify a sheet name, or you can specify `SHEET_NAME `` ! `` TOP_LEFT_CELL_ID `` : `` BOTTOM_RIGHT_CELL_ID` for a cell range, such as `Sheet1!A1:B20` . If **Sheet range** is not specified, the first sheet in the file is used.

7.  On the **Create table** page, in the **Destination** section:

    - For **Dataset** , choose the dataset, and in the **Table** field, enter the name of the table that you're creating in BigQuery.

      ![Select dataset](https://docs.cloud.google.com/static/bigquery/images/create-table-select-dataset.png)

    - Verify that **Table type** is set to **External table** .

8.  In the **Schema** section, specify the [schema](https://docs.cloud.google.com/bigquery/docs/schemas) definition:

    - For CSV, JSON, or Sheets files, you can select the **Auto detect** checkbox to enable [schema auto-detection](https://docs.cloud.google.com/bigquery/docs/schema-detect) . **Auto detect** is not needed for Avro files because their schema is retrieved automatically from the self-describing source data.
    - To enter schema information manually:
      - Enable **Edit as text** and enter the table schema as a JSON array. Note: You can view the schema of an existing table in JSON format by running the following command in the bq command-line tool: `bq show --format=prettyjson `` DATASET `` . `` TABLE` .
      - Or click **Add field** to enter each field manually.

9.  Click **Create table** .

10. If prompted, select your account and click **Allow** to give the BigQuery Client Tools access to Drive.

### bq

Use the [`bq mk`](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#mk-table) command with the `--external_table_definition` flag to create a permanent table linked to your Drive data source. You can specify the table configuration using an inline schema definition, a JSON schema file, or a [table definition file](https://docs.cloud.google.com/bigquery/docs/external-table-definition) .

**Method 1: Inline schema definition**

To create a permanent external table using an inline schema definition, run the following command:

```bash
bq mk \
  --external_table_definition=SCHEMA@SOURCE_FORMAT=DRIVE_URI \
  DATASET.TABLE
```

Replace the following:

- `SCHEMA` : the schema definition in the format `FIELD `` : `` DATA_TYPE `` , `` FIELD `` : `` DATA_TYPE`
- `SOURCE_FORMAT` : `CSV` , `NEWLINE_DELIMITED_JSON` , `AVRO` , or `GOOGLE_SHEETS`
- `DRIVE_URI` : your [Drive URI](https://docs.cloud.google.com/bigquery/docs/external-data-drive#drive-uri)
- `DATASET` : the name of the dataset that contains the table
- `TABLE` : the name of the table that you're creating

For example, the following command creates a permanent table named `sales` linked to a Sheets file stored in Drive:

```bash
bq mk \
  --external_table_definition=Region:STRING,Quarter:STRING,Total_sales:INTEGER@GOOGLE_SHEETS=https://docs.google.com/spreadsheets/d/1234_AbCD12abCd \
  mydataset.sales
```

**Method 2: JSON schema file**

To create a permanent external table using a JSON schema file stored on your local machine, run the following command:

```bash
bq mk \
  --external_table_definition=SCHEMA_FILE@SOURCE_FORMAT=DRIVE_URI \
  DATASET.TABLE
```

Replace the following:

- `SCHEMA_FILE` : the path to the JSON schema file on your local machine
- `SOURCE_FORMAT` : `CSV` , `NEWLINE_DELIMITED_JSON` , `AVRO` , or `GOOGLE_SHEETS`
- `DRIVE_URI` : your [Drive URI](https://docs.cloud.google.com/bigquery/docs/external-data-drive#drive-uri)
- `DATASET` : the name of the dataset that contains the table
- `TABLE` : the name of the table that you're creating

For example, the following command creates a table named `sales_csv` linked to a CSV file stored in Drive using the `/tmp/sales_schema.json` schema file:

```bash
bq mk \
  --external_table_definition=/tmp/sales_schema.json@CSV=https://drive.google.com/open?id=1234_AbCD12abCd \
  mydataset.sales_csv
```

**Method 3: Table definition file**

Use a [table definition file](https://docs.cloud.google.com/bigquery/docs/external-table-definition) when you want to enable schema auto-detection or configure [Sheets-specific options](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables#GoogleSheetsOptions) such as skipping leading rows ( `skipLeadingRows` ) or querying a specific cell range ( `range` ).

To create a permanent external table using a table definition file, run the following command:

```bash
bq mk \
  --external_table_definition=DEFINITION_FILE \
  DATASET.TABLE
```

Replace the following:

- `DEFINITION_FILE` : the path to the [table definition file](https://docs.cloud.google.com/bigquery/docs/external-table-definition) on your local machine
- `DATASET` : the name of the dataset that contains the table
- `TABLE` : the name of the table that you're creating

For example, the following commands generate a table definition file with schema auto-detection enabled ( `--autodetect` ) and create a permanent table named `mytable` :

```bash
bq mkdef --autodetect --source_format=CSV \
  "https://drive.google.com/open?id=1234_AbCD12abCd" > /tmp/mytable_def

bq mk --external_table_definition=/tmp/mytable_def mydataset.mytable
```

### API

Create an [`ExternalDataConfiguration`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables#externaldataconfiguration) when you call the [`tables.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/insert) API method. Specify the `schema` property, or set the `autodetect` property to `true` to enable schema auto-detection for CSV, JSON, or Sheets data sources.

### Python

Before running the following examples, make sure that your credentials include the `https://www.googleapis.com/auth/drive` scope as described in [Authenticate and enable Drive access](https://docs.cloud.google.com/bigquery/docs/external-data-drive#enable-google-drive) .

**Create an external table from Sheets**

The following example creates a permanent external table linked to a Sheets file, configuring `skip_leading_rows` and `range` :

```python
from google.cloud import bigquery
import google.auth

credentials, project = google.auth.default(
    scopes=[
        "https://www.googleapis.com/auth/drive",
        "https://www.googleapis.com/auth/cloud-platform",
    ]
)

# Construct a BigQuery client object.
client = bigquery.Client(credentials=credentials, project=project)

# TODO(developer): Set table_id to the ID of the table to create.
# table_id = "your-project.your_dataset.us_states"

schema = [
    bigquery.SchemaField("name", "STRING"),
    bigquery.SchemaField("post_abbr", "STRING"),
]
table = bigquery.Table(table_id, schema=schema)

# Configure the external data source.
external_config = bigquery.ExternalConfig("GOOGLE_SHEETS")
# Use a shareable link or grant viewing access to the email address you
# used to authenticate with BigQuery (this example Sheet is public).
sheet_url = (
    "https://docs.google.com/spreadsheets"
    "/d/1i_QCL-7HcSyUZmIbP9E6lO_T5u3HnpLe7dnpHaijg_E/edit?usp=sharing"
)
external_config.source_uris = [sheet_url]
options = external_config.google_sheets_options
assert options is not None
options.skip_leading_rows = 1  # Optionally skip header row.
options.range = (
    "us-states!A20:B49"  # Optionally set range of the sheet to query from.
)
table.external_data_configuration = external_config

# Create a permanent table linked to the Sheets file.
table = client.create_table(table)  # Make an API request.
print(f"Created external table {table.project}.{table.dataset_id}.{table.table_id}")
```

**Create an external table from CSV or JSON with schema auto-detection**

The following example creates a permanent external table linked to a newline-delimited JSON file in Drive with schema auto-detection enabled:

```python
from google.cloud import bigquery
import google.auth

credentials, project = google.auth.default(
    scopes=[
        "https://www.googleapis.com/auth/drive",
        "https://www.googleapis.com/auth/cloud-platform",
    ]
)

client = bigquery.Client(credentials=credentials, project=project)

# TODO(developer): Set table_id and drive_uri before running the sample.
# table_id = "your-project.your_dataset.my_json_table"
# drive_uri = "https://drive.google.com/open?id=FILE_ID"

table = bigquery.Table(table_id)

# For CSV files, use "CSV" instead of "NEWLINE_DELIMITED_JSON".
external_config = bigquery.ExternalConfig("NEWLINE_DELIMITED_JSON")
external_config.source_uris = [drive_uri]
external_config.autodetect = True
table.external_data_configuration = external_config

table = client.create_table(table)  # Make an API request.
print(f"Created external table {table.project}.{table.dataset_id}.{table.table_id}")
```

### Java

Before running the following example, make sure that your credentials include the `https://www.googleapis.com/auth/drive` scope as described in [Authenticate and enable Drive access](https://docs.cloud.google.com/bigquery/docs/external-data-drive#enable-google-drive) .

```java
import com.google.auth.oauth2.GoogleCredentials;
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.ExternalTableDefinition;
import com.google.cloud.bigquery.Field;
import com.google.cloud.bigquery.GoogleSheetsOptions;
import com.google.cloud.bigquery.Schema;
import com.google.cloud.bigquery.StandardSQLTypeName;
import com.google.cloud.bigquery.TableId;
import com.google.cloud.bigquery.TableInfo;
import java.io.IOException;

// Sample to create a permanent external table over a Google Sheets file
public class CreateExternalSheetsTable {

  public static void main(String[] args) {
    // TODO(developer): Replace these variables before running the sample.
    String datasetName = "MY_DATASET_NAME";
    String tableName = "MY_TABLE_NAME";
    String sourceUri =
        "https://docs.google.com/spreadsheets/d/1i_QCL-7HcSyUZmIbP9E6lO_T5u3HnpLe7dnpHaijg_E/edit?usp=sharing";
    Schema schema =
        Schema.of(
            Field.of("name", StandardSQLTypeName.STRING),
            Field.of("post_abbr", StandardSQLTypeName.STRING));
    createExternalSheetsTable(datasetName, tableName, sourceUri, schema);
  }

  public static void createExternalSheetsTable(
      String datasetName, String tableName, String sourceUri, Schema schema) {
    try {
      GoogleCredentials credentials =
          GoogleCredentials.getApplicationDefault()
              .createScoped(
                  "https://www.googleapis.com/auth/drive",
                  "https://www.googleapis.com/auth/cloud-platform");

      BigQuery bigquery =
          BigQueryOptions.newBuilder().setCredentials(credentials).build().getService();

      GoogleSheetsOptions sheetsOptions =
          GoogleSheetsOptions.newBuilder()
              .setSkipLeadingRows(1) // Optionally skip header row.
              .setRange("us-states!A20:B49") // Optionally set range of the sheet to query from.
              .build();

      TableId tableId = TableId.of(datasetName, tableName);
      ExternalTableDefinition externalTable =
          ExternalTableDefinition.newBuilder(sourceUri, sheetsOptions)
              .setSchema(schema)
              .build();

      bigquery.create(TableInfo.of(tableId, externalTable));
      System.out.println("External permanent table created successfully.");
    } catch (BigQueryException | IOException e) {
      System.out.println("External table was not created. \n" + e.toString());
    }
  }
}
```

## Query external tables

After you create a permanent Drive external table, you can [run a GoogleSQL query](https://docs.cloud.google.com/bigquery/docs/running-queries) against the table just as you would against a standard BigQuery table:

```googlesql
SELECT * FROM DATASET.TABLE LIMIT 10;
```

After your query completes, you can download the results as CSV or JSON, save the results as a table, or save the results to Sheets. For more information, see [Writing query results](https://docs.cloud.google.com/bigquery/docs/writing-results) .

For more information about querying permanent and temporary Drive external tables, see [Query Drive data](https://docs.cloud.google.com/bigquery/docs/query-drive-data) .

## The `_FILE_NAME` pseudocolumn

Tables based on external data sources provide a pseudo column named `_FILE_NAME` . This column contains the fully qualified path to the file to which the row belongs. This column is available only for tables that reference external data stored in **Cloud Storage** and **Google Drive** .

The `_FILE_NAME` column name is reserved, which means that you cannot create a column by that name in any of your tables.
