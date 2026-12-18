---
name: documents/docs.cloud.google.com/bigquery/docs/procedures
uri: https://docs.cloud.google.com/bigquery/docs/procedures
title: Work with SQL stored procedures
description: Learn about BigQuery stored procedures. Stored procedures are collection of statements that can be called from other queries or other stored procedures.
data_source: docs.cloud.google.com
---

# Work with SQL stored procedures

You can use SQL stored procedures in BigQuery to encapsulate and reuse collections of statements across multiple queries. Building these routines in your datasets lets you accept input arguments, return values, and modify data across multiple datasets and users. Stored procedures can also contain a [multi-statement query](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries) . You can create your own procedures using [procedural language](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language) to define variables and implement control flow, or use BigQuery built-in [system procedures](https://docs.cloud.google.com/bigquery/docs/reference/system-procedures) .

## Create a stored procedure

Choose one of the following options to create a stored procedure:

### SQL

To create a procedure, use the [`CREATE PROCEDURE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_procedure) statement.

In the following conceptual example, `procedure_name` represents the procedure and the body of the procedure appears between [`BEGIN`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language#begin) and `END` statements:

```googlesql
CREATE PROCEDURE dataset_name.procedure_name()
BEGIN
-- statements here
END
```

The following example shows a procedure that contains a multi-statement query. The multi-statement query sets a variable, runs an `INSERT` statement, and displays the result as a formatted text string.

```googlesql
CREATE OR REPLACE PROCEDURE mydataset.create_customer()
BEGIN
  DECLARE id STRING;
  SET id = GENERATE_UUID();
  INSERT INTO mydataset.customers (customer_id)
    VALUES(id);
  SELECT FORMAT("Created customer %s", id);
END
```

In the preceding example, the name of the procedure is `mydataset.create_customer` , and the body of procedure appears between [`BEGIN`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language#begin) and `END` statements.

To call the procedure, use the [`CALL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language#call) statement:

```googlesql
CALL mydataset.create_customer();
```

### Terraform

Use the [`google_bigquery_routine` resource](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_routine) .

> **Note:** To create BigQuery objects using Terraform, you must enable the Cloud Resource Manager API.

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

The following example creates a stored procedure named `my_stored_procedure` :

```terraform
# Creates a SQL stored procedure.

# Create a dataset to contain the stored procedure.
resource "google_bigquery_dataset" "my_dataset" {
  dataset_id = "my_dataset"
}

# Create a stored procedure.
resource "google_bigquery_routine" "my_stored_procedure" {
  dataset_id      = google_bigquery_dataset.my_dataset.dataset_id
  routine_id      = "my_stored_procedure"
  routine_type    = "PROCEDURE"
  language        = "SQL"
  definition_body = "SELECT * FROM `bigquery-public-data.ml_datasets.penguins`;"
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

### Python

Before trying this sample, follow the Python setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/bigquery/latest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```python
from google.cloud import bigquery


def create_procedure(
    project_id: str,
    dataset_id: str,
) -> None:
    """Creates a GoogleSQL stored procedure in a BigQuery dataset.

    Args:
        project_id: Google Cloud project ID (for example, 'example-project').
        dataset_id: BigQuery dataset ID where the procedure is created
            (for example, 'example_dataset').
    """
    client = bigquery.Client(project=project_id)
    # Use a fixed procedure identifier inside the caller-supplied dataset.
    # The procedure body queries the public Shakespeare dataset in bigquery-public-data
    # (https://cloud.google.com/bigquery/public-data).
    procedure_id = "example_procedure"
    routine_ref = f"{project_id}.{dataset_id}.{procedure_id}"
    sql = f"""
        CREATE OR REPLACE PROCEDURE `{routine_ref}`(
          target_corpus STRING,
          OUT total_words INT64
        )
        BEGIN
          SET total_words = (
            SELECT COALESCE(SUM(word_count), 0)
            FROM `bigquery-public-data.samples.shakespeare`
            WHERE corpus = target_corpus
          );
        END;
    """

    print(f"Creating stored procedure: {routine_ref}")
    query_job = client.query(sql)
    query_job.result()

    print(f"Resource ID: {routine_ref}")
    print(f"Job ID: {query_job.job_id}")
    print(f"Procedure ID: {procedure_id}")
    print(f"Statement Type: {query_job.statement_type}")
```

### Pass a value in with an input parameter

A procedure can have input parameters. An input parameter allows input for a procedure, but does not allow output.

```googlesql
CREATE OR REPLACE PROCEDURE mydataset.create_customer(name STRING)
BEGIN
  DECLARE id STRING;
  SET id = GENERATE_UUID();
  INSERT INTO mydataset.customers (customer_id, name)
    VALUES(id, name);
  SELECT FORMAT("Created customer %s (%s)", id, name);
END
```

### Pass a value out with an output parameter

A procedure can have output parameters. An output parameter returns a value from the procedure, but does not allow input for the procedure. To create an output parameter, use the `OUT` keyword before the name of the parameter.

For example, this version of the procedure returns the new customer ID through the `id` parameter:

```googlesql
CREATE OR REPLACE PROCEDURE mydataset.create_customer(name STRING, OUT id STRING)
BEGIN
  SET id = GENERATE_UUID();
  INSERT INTO mydataset.customers (customer_id, name)
    VALUES(id, name);
  SELECT FORMAT("Created customer %s (%s)", id, name);
END
```

To call this procedure, you must use a variable to receive the output value:

```googlesql
--- Create a new customer record.
DECLARE id STRING;
CALL mydataset.create_customer("alice",id);

--- Display the record.
SELECT * FROM mydataset.customers
WHERE customer_id = id;
```

### Pass a value in and out with an input/output parameter

A procedure can also have input/output parameters. An input/output parameter returns a value from the procedure and also accepts input for the procedure. To create an input/output parameter, use the `INOUT` keyword before the name of the parameter. For more information, see [Argument mode](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#argument_mode) .

## Authorize routines

You can authorize stored procedures as *routines* . Authorized routines let you share query results with specific users or groups without granting direct access to the underlying tables. For example, a routine can compute aggregations or look up a table value and use that value in a computation.

Authorized routines can [create](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_table_statement) , [drop](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#drop_table_statement) , and [manipulate tables](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax) , as well as [invoke other stored procedures](https://docs.cloud.google.com/bigquery/docs/procedures#call_a_stored_procedure) on the underlying table.

For more information, see [Authorized routines](https://docs.cloud.google.com/bigquery/docs/authorized-routines) .

## Call a stored procedure

Choose one of the following options to call a stored procedure:

### SQL

To call a stored procedure, use the [`CALL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language#call) statement. For example, the following statement calls the stored procedure `create_customer` :

```googlesql
CALL mydataset.create_customer();
```

### Python

Before trying this sample, follow the Python setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/bigquery/latest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```python
from google.cloud import bigquery


def call_procedure(
    project_id: str,
    dataset_id: str,
    procedure_id: str,
) -> None:
    """Calls a GoogleSQL stored procedure with input and output parameters.

    Args:
        project_id: Google Cloud project ID (for example, 'example-project').
        dataset_id: BigQuery dataset ID containing the stored procedure
            (for example, 'example_dataset').
        procedure_id: Stored procedure ID to invoke
            (for example, 'example_procedure').
    """
    client = bigquery.Client(project=project_id)
    routine_ref = f"{project_id}.{dataset_id}.{procedure_id}"
    # Bind the input filter value via a query parameter to prevent SQL injection.
    target_corpus = "hamlet"
    job_config = bigquery.QueryJobConfig(
        query_parameters=[
            bigquery.ScalarQueryParameter("target_corpus", "STRING", target_corpus),
        ]
    )
    sql = f"""
        DECLARE out_total INT64;
        CALL `{routine_ref}`(@target_corpus, out_total);
        SELECT out_total AS total_words;
    """

    print(f"Calling stored procedure: {routine_ref}")
    query_job = client.query(sql, job_config=job_config)
    rows = list(query_job.result())

    total_words = rows[0].total_words if rows else 0
    print(f"Resource ID: {routine_ref}")
    print(f"Corpus: {target_corpus}")
    print(f"Job ID: {query_job.job_id}")
    print(f"Total Words: {total_words}")
```

> **Note:** Calling a stored procedure rather than including the procedure's SQL statements directly in your query introduces a small performance overhead.

> **Note:** BigQuery runs each statement in the procedure body as a separate [child job](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries#enumerate_child_jobs_of_a_multi-statement_query) . Data access audit log entries are recorded against those child jobs, not against the job that runs the `CALL` statement. For more information, see [BigQuery audit logs reference](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs#data_access) .

## Call a system procedure

Choose one of the following options to call a system procedure:

### SQL

To call a built-in system procedure, use the [`CALL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language#call) statement. For example, the following statement calls the system procedure `BQ.REFRESH_MATERIALIZED_VIEW` :

```googlesql
CALL BQ.REFRESH_MATERIALIZED_VIEW;
```

### Python

Before trying this sample, follow the Python setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/bigquery/latest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```python
from google.cloud import bigquery


def call_system_procedure(
    project_id: str,
    dataset_id: str,
    materialized_view_id: str,
) -> None:
    """Calls the BQ.REFRESH_MATERIALIZED_VIEW system procedure with a query parameter.

    Args:
        project_id: Google Cloud project ID (for example, 'example-project').
        dataset_id: BigQuery dataset ID containing the materialized view
            (for example, 'example_dataset').
        materialized_view_id: Materialized view ID to refresh
            (for example, 'example_mv').
    """
    client = bigquery.Client(project=project_id)
    mv_ref = f"{project_id}.{dataset_id}.{materialized_view_id}"
    # Pass the target materialized view identifier via a query parameter to BQ.REFRESH_MATERIALIZED_VIEW.
    job_config = bigquery.QueryJobConfig(
        query_parameters=[
            bigquery.ScalarQueryParameter("view_name", "STRING", mv_ref),
        ]
    )
    sql = "CALL BQ.REFRESH_MATERIALIZED_VIEW(@view_name);"

    print(f"Refreshing materialized view via system procedure: {mv_ref}")
    query_job = client.query(sql, job_config=job_config)
    query_job.result()

    print(f"Resource ID: {mv_ref}")
    print(f"Job ID: {query_job.job_id}")
    print(f"Statement Type: {query_job.statement_type}")
    print("System Procedure: BQ.REFRESH_MATERIALIZED_VIEW")
```

## Drop a procedure

Choose one of the following options to drop a stored procedure:

### SQL

To drop a stored procedure, use the [`DROP PROCEDURE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#drop_procedure_statement) statement:

```googlesql
DROP PROCEDURE IF EXISTS mydataset.create_customer;
```

### Python

Before trying this sample, follow the Python setup instructions in the [BigQuery quickstart using client libraries](https://docs.cloud.google.com/bigquery/docs/quickstarts/quickstart-client-libraries) . For more information, see the [BigQuery Python API reference documentation](https://docs.cloud.google.com/python/docs/reference/bigquery/latest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

```python
from google.cloud import bigquery


def drop_procedure(
    project_id: str,
    dataset_id: str,
    procedure_id: str,
) -> None:
    """Drops a GoogleSQL stored procedure from a BigQuery dataset.

    Args:
        project_id: Google Cloud project ID (for example, 'example-project').
        dataset_id: BigQuery dataset ID containing the stored procedure
            (for example, 'example_dataset').
        procedure_id: Stored procedure ID to drop
            (for example, 'example_procedure').
    """
    client = bigquery.Client(project=project_id)
    routine_ref = f"{project_id}.{dataset_id}.{procedure_id}"
    # Use IF EXISTS so dropping an already-removed routine succeeds idempotently.
    sql = f"DROP PROCEDURE IF EXISTS `{routine_ref}`;"

    print(f"Dropping stored procedure: {routine_ref}")
    query_job = client.query(sql)
    query_job.result()

    print(f"Resource ID: {routine_ref}")
    print(f"Job ID: {query_job.job_id}")
    print(f"Statement Type: {query_job.statement_type}")
```
