---
name: documents/docs.cloud.google.com/bigquery/docs/materialized-views-manage
uri: https://docs.cloud.google.com/bigquery/docs/materialized-views-manage
title: Manage materialized views
description: Describes how to alter, list, or delete materialized views in BigQuery.
data_source: docs.cloud.google.com
---

# Manage materialized views

This document describes how to manage materialized views in BigQuery.

BigQuery management of materialized views includes the following operations:

- [Alter materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#alter)
- [List materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#list)
- [Get information about materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#get-info)
- [Delete materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#delete)
- [Refresh materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#refresh)

For more information about materialized views, see the following:

- [Introduction to materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [Create materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create)
- [Use materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-use)
- [Monitor materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor)
- [Troubleshoot materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot)

## Before you begin

Grant Identity and Access Management (IAM) roles that give users the necessary permissions to perform each task in this document:

- **Alter a materialized view** : `bigquery.tables.get` and `bigquery.tables.update`
- **List materialized views** : `bigquery.tables.list`
- **Get materialized view metadata** : `bigquery.tables.get` , `bigquery.tables.list` , `bigquery.routines.get` , and `bigquery.routines.list`
- **Delete a materialized view** : `bigquery.tables.delete`
- **Manually refresh a materialized view** : `bigquery.tables.getData` , `bigquery.tables.update` , and `bigquery.tables.updateData`

The predefined IAM roles that include these permissions are listed in the "Required permissions" section of each task.

## Alter materialized views

You can alter a materialized view through the Google Cloud console or the bq command-line tool, by using data definition language (DDL) with `ALTER MATERIALIZED VIEW` and `SET OPTIONS` . For a list of materialized view options, see [`materialized_view_set_options_list`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#materialized_view_set_options_list) .

The following statement shows an example that sets `enable_refresh` to `true` . Adjust as needed for your use case.

### Required permissions

To alter materialized views, you need the `bigquery.tables.get` and `bigquery.tables.update` IAM permissions.

Each of the following predefined IAM roles includes the permissions that you need to alter a materialized view:

- `bigquery.dataEditor`
- `bigquery.dataOwner`
- `bigquery.admin`

For more information about BigQuery IAM, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

### SQL

To alter a materialized view, use the [`ALTER MATERIALIZED VIEW SET OPTIONS` DDL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_materialized_view_set_options_statement) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    ALTER MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
    SET OPTIONS (enable_refresh = true);
    ```

    Replace the following:

    - `PROJECT_ID` : the ID of the project that contains the materialized view
    - `DATASET_ID` : the name of the dataset that contains the materialized view
    - `MATERIALIZED_VIEW_NAME` : the name of the materialized view that you want to alter

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

Run the `bq update` command:

```bash
bq update \
--enable_refresh=true \
--refresh_interval_ms=REFRESH_INTERVAL_MS \
PROJECT_ID:DATASET_ID.MATERIALIZED_VIEW_NAME
```

Replace the following:

- `REFRESH_INTERVAL_MS` : the refresh interval in milliseconds—for example, `3600000` (60 minutes).
- `PROJECT_ID` : the ID of the project that contains the materialized view.
- `DATASET_ID` : the name of the dataset that contains the materialized view.
- `MATERIALIZED_VIEW_NAME` : the name of the materialized view that you want to alter.

### Java

Before trying this sample, follow the Java setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Java API reference documentation](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```java
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.MaterializedViewDefinition;
import com.google.cloud.bigquery.Table;
import com.google.cloud.bigquery.TableId;

// Sample to update materialized view
public class UpdateMaterializedView {

  public static void main(String[] args) {
    // TODO(developer): Replace these variables before running the sample.
    String datasetName = "MY_DATASET_NAME";
    String materializedViewName = "MY_MATERIALIZED_VIEW_NAME";
    updateMaterializedView(datasetName, materializedViewName);
  }

  public static void updateMaterializedView(String datasetName, String materializedViewName) {
    try {
      // Initialize client that will be used to send requests. This client only needs to be created
      // once, and can be reused for multiple requests.
      BigQuery bigquery = BigQueryOptions.getDefaultInstance().getService();

      TableId tableId = TableId.of(datasetName, materializedViewName);

      // Get existing materialized view
      Table table = bigquery.getTable(tableId);
      MaterializedViewDefinition materializedViewDefinition = table.getDefinition();
      // Update materialized view
      materializedViewDefinition
          .toBuilder()
          .setEnableRefresh(true)
          .setRefreshIntervalMs(1000L)
          .build();
      table.toBuilder().setDefinition(materializedViewDefinition).build().update();
      System.out.println("Materialized view updated successfully");
    } catch (BigQueryException e) {
      System.out.println("Materialized view was not updated. \n" + e.toString());
    }
  }
}
```

### Apply the `max_staleness` option

You can apply the `max_staleness` option to existing materialized views by using the `ALTER MATERIALIZED VIEW` statement. For example:

```googlesql
ALTER MATERIALIZED VIEW `PROJECT_ID.DATASET.MATERIALIZED_VIEW_NAME`
SET OPTIONS (enable_refresh = true, refresh_interval_minutes = 120,
  max_staleness = INTERVAL "8:0:0" HOUR TO SECOND);
```

## List materialized views

You can list materialized views through the Google Cloud console, the bq command-line tool, or the BigQuery API.

### Required permissions

To list materialized views in a dataset, you need the `bigquery.tables.list` IAM permission.

Each of the following predefined IAM roles includes the permissions that you need to list materialized views in a dataset:

- `roles/bigquery.user`
- `roles/bigquery.metadataViewer`
- `roles/bigquery.dataViewer`
- `roles/bigquery.dataOwner`
- `roles/bigquery.dataEditor`
- `roles/bigquery.admin`

For more information about IAM roles and permissions in BigQuery, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

The process to list materialized views is identical to the process for listing tables. To list the materialized views in a dataset:

### Console

1.  In the left pane, click **Explorer** :

    ![Highlighted button for the Explorer pane.](https://docs.cloud.google.com/static/bigquery/images/explorer-tab.png)

    If you don't see the left pane, click **Expand left pane** to open the pane.

2.  In the **Explorer** pane, expand your project, click **Datasets** , and then click the dataset.

3.  Click **Overview \> Tables** . Scroll through the list to see the tables in the dataset. Tables, views, and materialized views are identified by different values in the **Type** column. Materialized view replicas have the same value as materialized views.

### bq

Issue the `bq ls` command. Use the `--format` flag to control the output. If you are listing materialized views in a project other than your default project, add the project ID to the dataset in the following format: `PROJECT_ID `` : `` DATASET_ID` .

```bash
bq ls --format=pretty PROJECT_ID:DATASET_ID
```

Replace the following:

- `PROJECT_ID` : your project ID. If you omit `PROJECT_ID` and the colon, the command uses your default project.
- `DATASET_ID` : the name of the dataset.

When you run the command, the `Type` field displays the table type. For example:

```
+-------------------------+--------------------+----------------------+-------------------+
|         tableId         | Type               |        Labels        | Time Partitioning |
+-------------------------+--------------------+----------------------+-------------------+
| mytable                 | TABLE              | department:shipping  |                   |
| mymatview               | MATERIALIZED_VIEW  |                      |                   |
+-------------------------+--------------------+----------------------+-------------------+
```

### API

To list materialized views using the API, call the [`tables.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/list) method.

### Go

Before trying this sample, follow the Go setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Go API reference documentation](https://godoc.org/cloud.google.com/go/bigquery) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```go
import (
    "context"
    "fmt"
    "io"

    "cloud.google.com/go/bigquery"
    "google.golang.org/api/iterator"
)

// listTables demonstrates iterating through the collection of tables in a given dataset.
func listTables(w io.Writer, projectID, datasetID string) error {
    // projectID := "my-project-id"
    // datasetID := "mydataset"
    // tableID := "mytable"
    ctx := context.Background()
    client, err := bigquery.NewClient(ctx, projectID)
    if err != nil {
        return fmt.Errorf("bigquery.NewClient: %v", err)
    }
    defer client.Close()

    ts := client.Dataset(datasetID).Tables(ctx)
    for {
        t, err := ts.Next()
        if err == iterator.Done {
            break
        }
        if err != nil {
            return err
        }
        fmt.Fprintf(w, "Table: %q\n", t.TableID)
    }
    return nil
}
```

### Python

Before trying this sample, follow the Python setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/bigquery/latest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```python
from google.cloud import bigquery

# Construct a BigQuery client object.
client = bigquery.Client()

# TODO(developer): Set dataset_id to the ID of the dataset that contains
#                  the tables you are listing.
# dataset_id = 'your-project.your_dataset'

tables = client.list_tables(dataset_id)  # Make an API request.

print("Tables contained in '{}':".format(dataset_id))
for table in tables:
    print("{}.{}.{}".format(table.project, table.dataset_id, table.table_id))
```

## Get information about materialized views

You can get information about a materialized view by using SQL, the bq command-line tool, or the BigQuery API.

### Required permissions

To query information about a materialized view, you need the following IAM permissions:

- `bigquery.tables.get`
- `bigquery.tables.list`
- `bigquery.routines.get`
- `bigquery.routines.list`

Each of the following predefined IAM roles includes the preceding permissions:

- `roles/bigquery.metadataViewer`
- `roles/bigquery.dataViewer`
- `roles/bigquery.admin`

For more information about BigQuery permissions, see [Access control with IAM](https://docs.cloud.google.com/bigquery/docs/access-control) .

To get information about a materialized view, including any dependent [materialized view replicas](https://docs.cloud.google.com/bigquery/docs/load-data-using-cross-cloud-transfer#materialized_view_replicas) :

### SQL

To get information about materialized views, query the [`INFORMATION_SCHEMA.TABLES` view](https://docs.cloud.google.com/bigquery/docs/information-schema-tables) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    SELECT * FROM PROJECT_ID.DATASET_ID.INFORMATION_SCHEMA.TABLES
    WHERE table_type = 'MATERIALIZED VIEW';
    ```

    Replace the following:

    - `PROJECT_ID` : the ID of the project that contains the materialized views
    - `DATASET_ID` : the name of the dataset that contains the materialized views

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

Use the [`bq show` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_show) :

```bash
bq show \
    --project=PROJECT_ID \
    --format=prettyjson \
    DATASET_ID.MATERIALIZED_VIEW_NAME
```

Replace the following:

- `PROJECT_ID` : the project ID. You only need to include this flag to get information about a materialized view in a different project than the default project.
- `DATASET_ID` : the name of the dataset that contains the materialized view.
- `MATERIALIZED_VIEW_NAME` : the name of the materialized view that you want information about.

### API

To get materialized view information by using the API, call the [`tables.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/get) method.

## Delete materialized views

You can delete a materialized view through the Google Cloud console, the bq command-line tool, or the API.

> **Caution:** Deleting a materialized view can't be undone.

Deleting a materialized view also deletes any permissions associated with this materialized view. When you re-create a deleted materialized view, you must also manually [reconfigure any access permissions](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam) previously associated with it.

### Required permissions

To delete materialized views, you need the `bigquery.tables.delete` IAM permission.

Each of the following predefined IAM roles includes the permissions that you need to delete a materialized view:

- `bigquery.dataEditor`
- `bigquery.dataOwner`
- `bigquery.admin`

For more information about BigQuery IAM, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

### SQL

To delete a materialized view, use the [`DROP MATERIALIZED VIEW` DDL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#drop_materialized_view_statement) :

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    DROP MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME;
    ```

    Replace the following:

    - `PROJECT_ID` : the ID of the project that contains the materialized view
    - `DATASET_ID` : the name of the dataset that contains the materialized view
    - `MATERIALIZED_VIEW_NAME` : the name of the materialized view you want to delete

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

Use the [`bq rm` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_rm) to delete the materialized view:

```bash
bq rm -t -f PROJECT_ID:DATASET_ID.MATERIALIZED_VIEW_NAME
```

Replace the following:

- `PROJECT_ID` : the ID of the project that contains the materialized view.
- `DATASET_ID` : the name of the dataset that contains the materialized view.
- `MATERIALIZED_VIEW_NAME` : the name of the materialized view that you want to delete.

### API

Call the [`tables.delete`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/delete) method and specify values for the `projectId` , `datasetId` , and `tableId` [parameters](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/delete#path-parameters) :

- Assign the `projectId` parameter to your project ID.
- Assign the `datasetId` parameter to your dataset ID.
- Assign the `tableId` parameter to the table ID of the materialized view that you're deleting.

### Java

Before trying this sample, follow the Java setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Java API reference documentation](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/overview) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```java
import com.google.cloud.bigquery.BigQuery;
import com.google.cloud.bigquery.BigQueryException;
import com.google.cloud.bigquery.BigQueryOptions;
import com.google.cloud.bigquery.TableId;

// Sample to delete materialized view
public class DeleteMaterializedView {

  public static void main(String[] args) {
    // TODO(developer): Replace these variables before running the sample.
    String datasetName = "MY_DATASET_NAME";
    String materializedViewName = "MY_MATERIALIZED_VIEW_NAME";
    deleteMaterializedView(datasetName, materializedViewName);
  }

  public static void deleteMaterializedView(String datasetName, String materializedViewName) {
    try {
      // Initialize client that will be used to send requests. This client only needs to be created
      // once, and can be reused for multiple requests.
      BigQuery bigquery = BigQueryOptions.getDefaultInstance().getService();

      TableId tableId = TableId.of(datasetName, materializedViewName);

      boolean success = bigquery.delete(tableId);
      if (success) {
        System.out.println("Materialized view deleted successfully");
      } else {
        System.out.println("Materialized view was not found");
      }
    } catch (BigQueryException e) {
      System.out.println("Materialized view was not found. \n" + e.toString());
    }
  }
}
```

> **Caution:** If you delete a materialized view's base table without first deleting the materialized view, then any refresh or query of the materialized view fails. If you decide to re-create the base table, then you must also re-create the materialized view.

## Refresh materialized views

Refreshing a materialized view updates the view's cached data to reflect the current state of its base tables.

When you query a materialized view, BigQuery returns results from both cached materialized view data and data retrieved from the base table. Where possible, BigQuery reads only the changes since the last time the view was refreshed. While recently streamed data might not be included during a refresh of the materialized view, queries always read streamed data regardless of whether a materialized view is used.

Returning query results directly from the base table incurs higher compute cost than returning results from cached materialized view data. Regularly refreshing materialized view cached data reduces the amount of data returned directly from the base table, which reduces the compute cost.

This section describes how to do the following:

- [Configure automatic refresh](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#automatic-refresh)
- [Manually refresh a materialized view](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#manual-refresh)

> **Note:** If you delete a base table without first deleting the materialized view, refreshes of the materialized view fail. To re-create a base table, you must also re-create the materialized view.

### Automatic refresh

You can enable or disable automatic refresh at any time. The automatic refresh job is performed by the `bigquery-adminbot@system.gserviceaccount.com` service account and appears in the materialized view project's job history.

By default, cached data in a materialized view is automatically refreshed from the base table within 5 to 30 minutes of a change to the base table, for example, row insertions or row deletions.

You can set the [refresh frequency cap](https://docs.cloud.google.com/bigquery/docs/materialized-views-manage#frequency_cap) to manage the frequency of automatic refreshes of cached data, and thus manage the costs and query performance of materialized views.

#### Enable and disable automatic refresh

To turn automatic refresh off when you create a materialized view, set `enable_refresh` to `false` .

```googlesql
CREATE MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
PARTITION BY RANGE_BUCKET(column_name, buckets)
OPTIONS (enable_refresh = false)
AS SELECT ...
```

For an existing materialized view, you can modify the `enable_refresh` value using `ALTER MATERIALIZED VIEW` .

```googlesql
ALTER MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
SET OPTIONS (enable_refresh = true);
```

> **Note:** Enabling automatic refresh immediately triggers an automatic refresh of the materialized view.

#### Set the frequency cap

You can configure a frequency cap on how often automatic refresh is run. By default, materialized views are refreshed no more often than every 30 minutes.

The refresh frequency cap can be changed at any time.

To set a refresh frequency cap when you create a materialized view, set `refresh_interval_minutes` in DDL (or `refresh_interval_ms` in the API and bq command-line tool), to the value you want.

```googlesql
CREATE MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
OPTIONS (enable_refresh = true, refresh_interval_minutes = 60)
AS SELECT ...
```

Similarly, you can set the frequency cap when you modify a materialized view. This example assumes you have already enabled automatic refresh, and only want to change the frequency cap:

```googlesql
ALTER MATERIALIZED VIEW PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME
SET OPTIONS (refresh_interval_minutes = 60);
```

The minimum refresh frequency cap is 1 minute. The maximum refresh frequency cap is 7 days.

You can perform a manual refresh of a materialized view at any time, and its timing isn't subject to the frequency cap.

#### Background scheduling and slot capacity

Automatic refresh runs asynchronously using available background capacity. BigQuery attempts to start a refresh within 5 minutes of a change in the base table (if the previous refresh was done earlier than 30 minutes ago), but it doesn't guarantee that the refresh starts at that time, nor does it guarantee when it completes.

> **Note:** Querying materialized views reflects the latest state of the base tables, but if the view wasn't refreshed recently, the query cost or latency can be higher than expected.

Automatic refresh is treated similarly to a query with [batch](https://docs.cloud.google.com/bigquery/docs/running-queries#batch) priority. If the materialized view's project doesn't have available capacity at that moment, the refresh is delayed. If the project contains many views whose refreshes are expensive, each individual view might lag significantly relative to its base tables. To isolate background refresh workloads in Enterprise or Enterprise Plus, you can assign the project to an `AUTOMATIC_MATERIALIZED_VIEW_REFRESH` reservation assignment. Otherwise, refreshes fall back to your `QUERY` reservation assignment or on-demand capacity. Standard reservations don't support automatic or manual materialized view refreshes. For more details, see [BigQuery editions support and background refresh capacity](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro#editions_support) .

### Manual refresh

You can manually refresh a materialized view at any time.

#### Required permissions

To manually refresh materialized views, you need the `bigquery.tables.getData` , `bigquery.tables.update` , and `bigquery.tables.updateData` IAM permissions.

Each of the following predefined IAM roles includes the permissions that you need to manually refresh a materialized view:

- `bigquery.dataEditor`
- `bigquery.dataOwner`
- `bigquery.admin`

For more information about BigQuery IAM, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

To update the data in the materialized view, call the [`BQ.REFRESH_MATERIALIZED_VIEW`](https://docs.cloud.google.com/bigquery/docs/reference/system-procedures#bqrefresh_materialized_view) system procedure. When this procedure is called, BigQuery identifies the changes that have taken place in the base tables and applies those changes to the materialized view. The query to run `BQ.REFRESH_MATERIALIZED_VIEW` finishes when the refresh is complete.

```googlesql
CALL BQ.REFRESH_MATERIALIZED_VIEW('PROJECT_ID.DATASET_ID.MATERIALIZED_VIEW_NAME');
```

> **Caution:** Don't perform more than one refresh at a time. If you run multiple refreshes concurrently for the same materialized view, then only the first refresh to complete is successful.

## Monitor materialized views

You can monitor materialized view refresh jobs, configure failure alerts, and audit smart tuning query rewrites by querying `INFORMATION_SCHEMA` views, Cloud Logging, and the BigQuery API. For more information, see [Monitor materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor) .

## What's next

- [Introduction to materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [Create materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create)
- [Use materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-use)
- [Monitor materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor)
- [Troubleshoot materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-troubleshoot)
