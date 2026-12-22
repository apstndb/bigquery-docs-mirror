---
name: documents/docs.cloud.google.com/bigquery/docs/pipeline-property-graphs
uri: https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs
title: Create pipeline property graphs
description: Define BigQuery Graph property graphs in BigQuery pipelines with Dataform core.
data_source: docs.cloud.google.com
---

# Create pipeline property graphs

Defining [BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) property graphs in [BigQuery pipelines](https://docs.cloud.google.com/bigquery/docs/pipelines-introduction) lets you model relational tables and views as graph nodes and edges to query complex relationships. When you run your pipeline, BigQuery compiles the property graph definition into a [`CREATE OR REPLACE PROPERTY GRAPH`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-schema-statements#gql_create_graph) statement and executes it in dependency order after creating the upstream node and edge tables.

In BigQuery pipelines, you define a property graph task in a `graph.yaml` file inside the `definitions/` directory. A pipeline can contain one `graph.yaml` file.

## Before you begin

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  Select or [create a pipeline](https://docs.cloud.google.com/bigquery/docs/create-pipelines) .

3.  In your `workflow_settings.yaml` file, set `dataformCoreVersion` to `3.1.7` or later:

    ```yaml
    defaultProject: PROJECT_ID
    defaultDataset: DATASET_NAME
    defaultLocation: LOCATION
    dataformCoreVersion: 3.1.7
    ```

4.  Create or declare the tables or views that serve as the underlying node and edge tables for your property graph in the pipeline.

### Required roles

To get the permissions that you need to create and edit pipeline property graphs, ask your administrator to grant you the following IAM roles:

- Edit and run pipelines: [Dataform Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/dataform#dataform.editor) ( `roles/dataform.editor` ) on the project
- Create pipelines in user folders:
  - [Code Creator](https://docs.cloud.google.com/iam/docs/roles-permissions/dataform#dataform.codeCreator) ( `roles/dataform.codeCreator` ) on the project
  - [Code Owner](https://docs.cloud.google.com/iam/docs/roles-permissions/dataform#dataform.codeOwner) ( `roles/dataform.codeOwner` ) on the folder
  - [Code Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/dataform#dataform.codeEditor) ( `roles/dataform.codeEditor` ) on the folder
- Create pipelines in team folders:
  - [Team Folder Contributor](https://docs.cloud.google.com/iam/docs/roles-permissions/dataform#dataform.teamFolderContributor) ( `roles/dataform.teamFolderContributor` ) on the team folder
  - [Team Folder Owner](https://docs.cloud.google.com/iam/docs/roles-permissions/dataform#dataform.teamFolderOwner) ( `roles/dataform.teamFolderOwner` ) on the team folder
- Create datasets and property graphs: [BigQuery Data Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.dataEditor) ( `roles/bigquery.dataEditor` ) on the project or target dataset
- Run pipeline query jobs in BigQuery: [BigQuery Job User](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.jobUser) ( `roles/bigquery.jobUser` ) on the project

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

If your pipeline runs using a service account (such as the default Dataform service agent or a custom service account), ensure that the service account is granted the [BigQuery Data Editor](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.dataEditor) ( `roles/bigquery.dataEditor` ) role on the target dataset and the [BigQuery Job User](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.jobUser) ( `roles/bigquery.jobUser` ) role on the project.

## Add a property graph task to a pipeline

To add a property graph task using the pipeline interface, follow these steps:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  Open your pipeline in the **Pipeline Viewer** .

3.  Click **Add task** , and then under **Analyze and explore** , select **Property graph** .

4.  In the **Create graph** pane, enter a name for the property graph (for example, `customer_graph` ).

5.  Optional: Enter a description for the property graph.

6.  Click **Create** .

    BigQuery creates a `definitions/graph.yaml` file pre-populated with a property graph template containing an empty `entities` list and displays the task on the pipeline DAG canvas. The template doesn't compile until you add at least one entity to `entities` in `definitions/graph.yaml` .

## Define a property graph in `graph.yaml`

In `definitions/graph.yaml` , the following configuration fields define your property graph task and how it connects to upstream tasks in your pipeline:

- **`version`** : Specifies the schema version ( `0.2.0.dev0/google` ) that BigQuery uses to parse `graph.yaml` and compile it into a pipeline task.
- **`semantic_model`** : Contains a single entry that defines the property graph task in your pipeline. Its `name` sets both the task name in the pipeline DAG and the name of the property graph created in BigQuery.
- **`entities`** : Maps tables or views to node tables in the property graph. When an entity references another pipeline task using `source.ref` , BigQuery automatically adds that task as an upstream dependency of the property graph task in the pipeline DAG.
- **`relationships`** : Defines directed edge tables connecting entities in the graph based on foreign-key columns between the underlying entity tables.
- **`metrics`** : Defines reusable aggregate measures ( `MEASURE(...)` ) on entity node tables that are compiled into the property graph task's DDL statement.

Both `snake_case` and `camelCase` property names are supported.

### Top-level configuration fields

The top-level configuration fields define the components and execution settings of the property graph:

| Field                             | Required | Description                                                                                                                                                                          | DDL mapping                                   |
|-----------------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| `version`                         | Yes      | Property graph configuration schema version. Must be set to `"0.2.0.dev0/google"` .                                                                                                  | None. Used only for pipeline compilation.     |
| `semantic_model`                  | Yes      | A single-element list containing the [semantic model definition](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#semantic-model-fields) for the property graph. | `CREATE OR REPLACE PROPERTY GRAPH` statement. |
| `tags`                            | No       | A list of execution tags for selective workflow runs.                                                                                                                                | None. Pipeline execution metadata only.       |
| `disabled`                        | No       | If set to `true` , BigQuery keeps the property graph in the pipeline DAG but skips creating it during execution.                                                                     | None. Pipeline execution metadata only.       |
| `depend_on_dependency_assertions` | No       | If set to `true` , assertions attached to upstream actions referenced with `source.ref` are added as dependencies of the property graph action. Default is `false` .                 | None. Pipeline DAG dependency metadata only.  |
| `job_labels`                      | No       | Key-value pairs of BigQuery job labels applied when executing the property graph DDL.                                                                                                | None. Applied to the BigQuery query job.      |

### `semantic_model` fields

The `semantic_model` fields define the property graph name, metadata, deployment target, and its entities, relationships, and metrics:

| Field               | Required | Description                                                                                                                                                                                                                                                                                                                                 | DDL mapping                                                                                                                                                        |
|---------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`              | Yes      | Name of the property graph created in BigQuery.                                                                                                                                                                                                                                                                                             | `` CREATE OR REPLACE PROPERTY GRAPH `  ``` PROJECT_ID `` . `` DATASET_ID `` . `` NAME ```  ` ``                                                                    |
| `description`       | No       | A human-readable description of the property graph.                                                                                                                                                                                                                                                                                         | None. Populates Dataform action metadata only.                                                                                                                     |
| `ai_context`        | No       | AI context metadata object with `instructions` (string), `synonyms` (list of strings), `examples` (list of strings), and `custom` (mapping), or a string shorthand `ai_context: " `` INSTRUCTIONS `` "` . In Dataform core 3.1.7 or later, you can use `custom` , which can't contain the `instructions` , `synonyms` , or `examples` keys. | None. Populates only Dataform action metadata, concatenating `instructions` and `examples` into `PropertyGraph.description` and omitting `synonyms` and `custom` . |
| `deployments`       | No       | A single-element list of deployment target objects. If omitted, the graph is created in the pipeline's `defaultDataset` . See [Deployments](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#deployments-fields) .                                                                                                      | Overrides `PROJECT_ID `` . `` DATASET_ID` in `` CREATE OR REPLACE PROPERTY GRAPH `  ``` PROJECT_ID `` . `` DATASET_ID `` . `` NAME ```  ` `` .                     |
| `entities`          | Yes      | A non-empty list of node table definitions. `datasets` is also accepted as an alias. Entity names must be unique and are case-insensitive. See [Entities](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#entities-fields) .                                                                                           | `NODE TABLES (...)` clause.                                                                                                                                        |
| `relationships`     | No       | A list of edge table definitions connecting entities. Relationship names must be unique and are case-insensitive. See [Relationships](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#relationships-fields) .                                                                                                          | `EDGE TABLES (...)` clause.                                                                                                                                        |
| `metrics`           | No       | A list of pre-aggregated measures associated with entities. Metric names must be unique and are case-insensitive. See [Metrics](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#metrics-fields) .                                                                                                                      | `MEASURE(...)` entries inside the target entity's `PROPERTIES (...)` clause.                                                                                       |
| `custom_extensions` | No       | List of third-party vendor extension objects. Each object requires `vendor_name` (string) and `data` (string or object). Available in Dataform core 3.1.7 or later. Dataform rejects `vendor_name: "GOOGLE"` , regardless of case.                                                                                                          | None. Accepted for Knowledge Catalog compatibility and omitted from BigQuery DDL.                                                                                  |

### Deployments

By default, the property graph is created in the default dataset configured in `workflow_settings.yaml` . To override the destination project or dataset, specify a deployment target without a leading `//` , where `<var>GRAPH_NAME</var>` must match `semantic_model[].name` :

```yaml
deployments:
  - name: default
    target: bigquery.googleapis.com/projects/PROJECT_ID/datasets/DATASET_NAME/propertyGraphs/GRAPH_NAME
```

### Entities

Each entity models an underlying relational table or view as a node in the property graph:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Required</th>
<th>Description</th>
<th>DDL mapping</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td>Yes</td>
<td>Node label used in graph queries.</td>
<td><code>AS </code><var translate="no"> NAME</var></td>
</tr>
<tr class="even">
<td><code>source</code></td>
<td>Yes</td>
<td>Specifies the underlying table or view:
<ul>
<li><code>ref</code> : An object referencing a pipeline table, view, declaration, or output operation and automatically adding it as an upstream dependency. Can be a shorthand string, such as <code>source: { ref: customers }</code> , or an object, such as <code>source: { ref: { name: customers, schema: my_dataset, database: my_project, include_dependent_assertions: true } }</code> .</li>
<li>Qualified table string: A table identifier in the form <code>"bigquery: </code><var translate="no"> PROJECT_ID </var><code> . </code><var translate="no"> DATASET_ID </var><code> . </code><var translate="no"> TABLE_NAME </var><code> "</code> , <code>" </code><var translate="no"> PROJECT_ID </var><code> . </code><var translate="no"> DATASET_ID </var><code> . </code><var translate="no"> TABLE_NAME </var><code> "</code> , or <code>"bigquery.googleapis.com/projects/ </code><var translate="no"> PROJECT_ID </var><code> /datasets/ </code><var translate="no"> DATASET_ID </var><code> /tables/ </code><var translate="no"> TABLE_NAME </var><code> "</code> without a leading <code>//</code> .</li>
</ul></td>
<td><code>` </code><var translate="no"> PROJECT_ID </var><code> . </code><var translate="no"> DATASET_ID </var><code> . </code><var translate="no"> TABLE_NAME </var><code> `</code></td>
</tr>
<tr class="odd">
<td><code>primary_key</code></td>
<td>Yes</td>
<td>Physical column name or list of physical column names forming the unique key for the node.</td>
<td><code>KEY ( </code><var translate="no"> PRIMARY_KEY </var><code> )</code></td>
</tr>
<tr class="even">
<td><code>description</code></td>
<td>No</td>
<td>Description of the node label.</td>
<td><code>DEFAULT LABEL OPTIONS(description=...)</code></td>
</tr>
<tr class="odd">
<td><code>fields</code></td>
<td>No</td>
<td>List of properties exposed on the node. Accepts a list of column name strings or field objects. See <a href="https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#fields-configuration">Fields</a> .</td>
<td><code>PROPERTIES (...)</code> , or <code>PROPERTIES ALL COLUMNS</code> when <code>fields</code> is omitted and no <code>metrics</code> target the entity.</td>
</tr>
<tr class="even">
<td><code>ai_context</code></td>
<td>No</td>
<td>AI context metadata object with <code>instructions</code> , <code>synonyms</code> , <code>examples</code> , and <code>custom</code> . Available in Dataform core 3.1.7 or later for <code>custom</code> .</td>
<td>In Dataform core 3.1.7 and later, <code>synonyms</code> , <code>instructions</code> , and JSON-serialized <code>examples</code> map to a single <code>DEFAULT LABEL OPTIONS(...)</code> clause with <code>synonyms=[...]</code> and <code>extensions=[("instructions", "..."), ("examples", "[...]")]</code> . The <code>custom</code> field is omitted from BigQuery DDL.</td>
</tr>
<tr class="odd">
<td><code>custom_extensions</code></td>
<td>No</td>
<td>List of third-party vendor extension objects. Each object requires <code>vendor_name</code> (string) and <code>data</code> (string or object). Available in Dataform core 3.1.7 or later. Dataform rejects <code>vendor_name: "GOOGLE"</code> , regardless of case.</td>
<td>None. Accepted for Knowledge Catalog compatibility and omitted from BigQuery DDL.</td>
</tr>
</tbody>
</table>

### Fields

Each entry in `fields` defines a property exposed on the node:

| Field                                              | Required | Description                                                                                                                                                                                                                        | DDL mapping                                                                                                                                                                                                         |
|----------------------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                             | Yes      | Name of the property exposed in graph queries.                                                                                                                                                                                     | `NAME` , or `EXPRESSION `` AS `` NAME` when `expression` is set.                                                                                                                                                    |
| `expression`                                       | No       | Column reference or SQL expression for the property. If omitted, defaults to `name` .                                                                                                                                              | `EXPRESSION `` AS `` NAME`                                                                                                                                                                                          |
| `description` , `label` , `dimension` , `datatype` | No       | Optional property metadata. Setting `dimension: { is_time: true }` marks the property as a time dimension.                                                                                                                         | `OPTIONS(description=...)` on the property, with `"Time dimension."` folded into `description` when `dimension.is_time` is `true` . `datatype` is informational only and not emitted in DDL.                        |
| `ai_context`                                       | No       | AI context metadata object with `instructions` , `synonyms` , `examples` , and `custom` . Available in Dataform core 3.1.7 or later for `custom` .                                                                                 | In Dataform core 3.1.7 and later, `synonyms` , `instructions` , and JSON-serialized `examples` map to `OPTIONS(synonyms=[...], extensions=[...])` on the property. The `custom` field is omitted from BigQuery DDL. |
| `custom_extensions`                                | No       | List of third-party vendor extension objects. Each object requires `vendor_name` (string) and `data` (string or object). Available in Dataform core 3.1.7 or later. Dataform rejects `vendor_name: "GOOGLE"` , regardless of case. | None. Accepted for Knowledge Catalog compatibility and omitted from BigQuery DDL.                                                                                                                                   |

### Relationships

Each entry in `relationships` maps an N:1 foreign-key relationship from `from` to `to` . The relationship is backed by the `from` entity's table and `primary_key` as an edge table in the `EDGE TABLES` clause of `CREATE OR REPLACE PROPERTY GRAPH` :

| Field                        | Required | Description                                                                                                                                                                                                                        | DDL mapping                                                                                                                                                        |
|------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                       | Yes      | Edge label used in graph queries.                                                                                                                                                                                                  | `AS `` NAME`                                                                                                                                                       |
| `from`                       | Yes      | Name of the source node entity defined in `entities` . BigQuery uses this entity's table as the backing edge table and its `primary_key` as the edge key and source key.                                                           | `` `  ``` FROM_TABLE ```  ` AS  ``` NAME `` KEY ( `` FROM_PRIMARY_KEY `` ) SOURCE KEY ( `` FROM_PRIMARY_KEY `` ) REFERENCES `` FROM `` ( `` FROM_PRIMARY_KEY `` )` |
| `to`                         | Yes      | Name of the destination node entity defined in `entities` .                                                                                                                                                                        | `DESTINATION KEY ( `` FROM_COLUMNS `` ) REFERENCES `` TO `` ( `` TO_COLUMNS `` )`                                                                                  |
| `from_columns`               | Yes      | Physical foreign-key column name or list of physical column names on the `from` entity table for the relationship join.                                                                                                            | `DESTINATION KEY ( `` FROM_COLUMNS `` )`                                                                                                                           |
| `to_columns`                 | Yes      | Physical column name or list of physical column names on the `to` entity table for the relationship join. It must match the `to` entity's `primary_key` .                                                                          | `REFERENCES `` TO `` ( `` TO_COLUMNS `` )`                                                                                                                         |
| `description` , `ai_context` | No       | Optional description and AI context metadata for the relationship, using the same options as [entities](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#entities-fields) .                                    | `DEFAULT LABEL OPTIONS(...) NO PROPERTIES` . Edge tables always emit `NO PROPERTIES` .                                                                             |
| `custom_extensions`          | No       | List of third-party vendor extension objects. Each object requires `vendor_name` (string) and `data` (string or object). Available in Dataform core 3.1.7 or later. Dataform rejects `vendor_name: "GOOGLE"` , regardless of case. | None. Accepted for Knowledge Catalog compatibility and omitted from BigQuery DDL.                                                                                  |

> **Tip:** To model a many-to-many (M:N) bridge table, define the bridge table as an intermediate entity in `entities` and connect it to the endpoint entities using two N:1 relationships in `relationships` , as shown in the [financial property graph example](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs#example-pipeline-graph) .

### Metrics

Metrics define aggregate measures on node entities, compiled into `MEASURE(...)` expressions in the node table definition:

| Field                                  | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                      | DDL mapping                                                                                    |
|----------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| `name`                                 | Yes      | Unique identifier for the measure within the semantic model. It must be different from any field name on its target `entity` .                                                                                                                                                                                                                                                                                   | `MEASURE( `` EXPRESSION `` ) AS `` NAME` inside the target entity's `PROPERTIES (...)` clause. |
| `entity`                               | Yes      | Name of the node entity in `entities` on which the metric is defined.                                                                                                                                                                                                                                                                                                                                            | Determines which entity's `NODE TABLES` entry receives the `MEASURE(...)` property.            |
| `expression`                           | Yes      | An aggregate SQL expression over the target entity, such as `SUM(balance)` or `COUNT(id)` , or a [derived measure](https://docs.cloud.google.com/bigquery/docs/graph-measures#derived_measures) defined by using `AGG( `` SIBLING_METRIC `` )` . Dataform rejects `COUNT(*)` and literal-only counts such as `COUNT(1)` at compile time. If an entity has metrics, you must explicitly define its `fields` list. | `MEASURE( `` EXPRESSION `` )`                                                                  |
| `datatype`                             | No       | Data type metadata for the measure.                                                                                                                                                                                                                                                                                                                                                                              | None. Informational only and not emitted in BigQuery DDL.                                      |
| `description` , `label` , `ai_context` | No       | Optional description, label, and AI context metadata for the measure.                                                                                                                                                                                                                                                                                                                                            | `OPTIONS(...)` on the `MEASURE(...)` property.                                                 |
| `custom_extensions`                    | No       | List of third-party vendor extension objects. Each object requires `vendor_name` (string) and `data` (string or object). Available in Dataform core 3.1.7 or later. Dataform rejects `vendor_name: "GOOGLE"` , regardless of case.                                                                                                                                                                               | None. Accepted for Knowledge Catalog compatibility and omitted from BigQuery DDL.              |

## Example property graph in a pipeline

The following example defines the following pipeline property graph elements:

- The `Person` and `Account` upstream tables.
- The `AccountTransferAccount` transfer table modeled as an intermediate `Transfer` entity.
- The `FinGraph` property graph in `definitions/graph.yaml` that connects them using `OwnedByPerson` , `TransferredFrom` , and `TransferredTo` N:1 foreign-key relationships.

```yaml
# filename: definitions/graph.yaml
version: 0.2.0.dev0/google
tags:
  - graph
  - finance

semantic_model:
  - name: FinGraph
    description: Financial graph of people, accounts, and transfers.
    deployments:
      - name: default
        target: bigquery.googleapis.com/projects/my-project/datasets/graph_db/propertyGraphs/FinGraph

    entities:
      - name: Person
        source:
          ref: Person
        primary_key:
          - id
        description: Bank customers
        ai_context:
          synonyms:
            - customer
            - client
          examples:
            - Alice
        fields:
          - name: id
          - name: name
          - name: country
          - name: city

      - name: Account
        source:
          ref: Account
        primary_key:
          - id
        fields:
          - name: id
          - name: owner_id
          - name: balance
            description: Current account balance

      - name: Transfer
        source:
          ref: AccountTransferAccount
        primary_key:
          - id
          - to_id
          - create_time

    relationships:
      - name: OwnedByPerson
        from: Account
        to: Person
        from_columns:
          - owner_id
        to_columns:
          - id
        description: Links an account to its owner

      - name: TransferredFrom
        from: Transfer
        to: Account
        from_columns:
          - id
        to_columns:
          - id
        description: Source account of a transfer

      - name: TransferredTo
        from: Transfer
        to: Account
        from_columns:
          - to_id
        to_columns:
          - id
        description: Destination account of a transfer

    metrics:
      - name: total_balance
        entity: Account
        expression: SUM(balance)
        description: Sum of account balances
```

When BigQuery compiles this pipeline with `defaultDataset` set to `graph_db` in `workflow_settings.yaml` , it automatically resolves `Person` , `Account` , and `AccountTransferAccount` in `graph_db` as upstream dependencies of `FinGraph` and generates the following DDL statement:

```googlesql
CREATE OR REPLACE PROPERTY GRAPH `my-project.graph_db.FinGraph`
NODE TABLES (
  `my-project.graph_db.Person` AS Person KEY (id) DEFAULT LABEL OPTIONS(description="Bank customers", synonyms=["customer", "client"], extensions=[("examples", "[\"Alice\"]")]) PROPERTIES (id, name, country, city),
  `my-project.graph_db.Account` AS Account KEY (id) PROPERTIES (id, owner_id, balance OPTIONS(description="Current account balance"), MEASURE(SUM(balance)) AS total_balance OPTIONS(description="Sum of account balances")),
  `my-project.graph_db.AccountTransferAccount` AS Transfer KEY (id, to_id, create_time) PROPERTIES ALL COLUMNS
)
EDGE TABLES (
  `my-project.graph_db.Account` AS OwnedByPerson KEY (id) SOURCE KEY (id) REFERENCES Account (id) DESTINATION KEY (owner_id) REFERENCES Person (id) DEFAULT LABEL OPTIONS(description="Links an account to its owner") NO PROPERTIES,
  `my-project.graph_db.AccountTransferAccount` AS TransferredFrom KEY (id, to_id, create_time) SOURCE KEY (id, to_id, create_time) REFERENCES Transfer (id, to_id, create_time) DESTINATION KEY (id) REFERENCES Account (id) DEFAULT LABEL OPTIONS(description="Source account of a transfer") NO PROPERTIES,
  `my-project.graph_db.AccountTransferAccount` AS TransferredTo KEY (id, to_id, create_time) SOURCE KEY (id, to_id, create_time) REFERENCES Transfer (id, to_id, create_time) DESTINATION KEY (to_id) REFERENCES Account (id) DEFAULT LABEL OPTIONS(description="Destination account of a transfer") NO PROPERTIES
)
```

## View and run the property graph task

To view and run your property graph task in a pipeline, follow these steps:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the left pane, click **Files** to open the file browser.

    If you don't see the left pane, click **Expand left pane** to open the pane.

3.  In the **Files** pane, select your pipeline to open it in the **Pipeline Viewer** .

4.  In the **Pipeline Viewer** , inspect the compiled DAG canvas. The property graph task displays with dependencies pointing from the upstream node and edge tables to the property graph task.

5.  To view task details in the bottom panel, including the compiled `CREATE OR REPLACE PROPERTY GRAPH` DDL query, click the property graph task node.

6.  To execute the pipeline in dependency order, click **Run** .

7.  After execution completes, click the property graph task node, select the **Result** tab in the bottom panel, and click **Open in BigQuery Explorer** to open the created property graph. You can also view the run in the **Executions** tab to inspect execution timing and the BigQuery job ID.

## Troubleshooting

The following sections describe how to diagnose and resolve common issues when creating and running property graph tasks in BigQuery pipelines.

### Single-file graph assets fail to compile

This issue occurs when your pipeline uses a Dataform core version earlier than `3.1.4` . Versions `3.1.0` to `3.1.3` use a different `graph.yaml` schema, and versions earlier than `3.1.0` don't support `definitions/graph.yaml` . To use `custom_extensions` or `ai_context.custom` , set `dataformCoreVersion` to `3.1.7` or later.

#### Resolution

In your pipeline's `workflow_settings.yaml` file, set `dataformCoreVersion` to `3.1.7` or later:

```yaml
dataformCoreVersion: 3.1.7
```

### Property graph DDL fails with a table not found error

This error occurs when the `CREATE OR REPLACE PROPERTY GRAPH` DDL statement runs before one or more upstream node or edge tables exist in BigQuery.

**Error message**

```
Not found: Table PROJECT_ID:DATASET_NAME.TABLE_NAME was not found
```

#### Resolution

To resolve this error, do the following:

- Reference pipeline tables and views in `entities` using `source.ref` so that BigQuery runs upstream table and view tasks before the property graph task.
- Run the pipeline to materialize the upstream node and edge tables in BigQuery before running the property graph task on its own.

### `403 Forbidden` error when running BigQuery jobs

BigQuery returns an HTTP `403 Forbidden` ( `PERMISSION_DENIED` ) error when the account executing the pipeline lacks the required IAM roles to run query jobs or create property graphs in the target dataset.

#### Resolution

Grant both your user account and the pipeline executing service account the following roles:

- [BigQuery Job User](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.jobUser) ( `roles/bigquery.jobUser` ) on the project
- [BigQuery Data Editor](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.dataEditor) ( `roles/bigquery.dataEditor` ) on the target dataset

### **Open in BigQuery Explorer** is unavailable

This issue occurs when you inspect the **Result** tab of the property graph task in the bottom panel before the property graph has been created in BigQuery.

#### Resolution

Click **Run** to execute the pipeline and materialize the property graph in BigQuery before clicking **Open in BigQuery Explorer** on the **Result** tab of the bottom panel.

## What's next

- To learn more about BigQuery Graph and Graph Query Language (GQL), see [Introduction to BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) and [Create and query a graph](https://docs.cloud.google.com/bigquery/docs/graph-create) .
- To learn more about managing pipelines, see [Manage pipelines](https://docs.cloud.google.com/bigquery/docs/manage-pipelines) .
- To learn how to schedule pipeline runs, see [Schedule pipelines](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines) .
