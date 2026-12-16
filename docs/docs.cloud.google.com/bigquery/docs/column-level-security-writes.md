---
name: documents/docs.cloud.google.com/bigquery/docs/column-level-security-writes
uri: https://docs.cloud.google.com/bigquery/docs/column-level-security-writes
title: Impact on writes from column-level access control
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Impact on writes from column-level access control

This document explains how BigQuery column-level access control affects write operations (such as `INSERT` , `UPDATE` , `DELETE` , and `MERGE` ). For general information, see [Introduction to BigQuery column-level access control](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro) .

Because column-level security relies on Fine-Grained Reader permissions, permission requirements for writes depend on whether the operation needs to read existing column data before writing. Consider the following:

- **Inserts.** These operations generally don't require read permissions on target columns, though writers can't query the newly written data without proper read access.
- **Updates, deletes, and merges.** These operations require read permissions on scanned or evaluated columns because these operations inspect existing data as part of their execution.

The following sections provide details about different types of write operations. The examples in this topic use `customers` tables with the following schema:

| Field name     | Type    | Mode     | Policy tag     |
|----------------|---------|----------|----------------|
| `user_id`      | STRING  | REQUIRED | `policy-tag-1` |
| `credit_score` | INTEGER | NULLABLE | `policy-tag-2` |
| `ssn`          | STRING  | NULLABLE | `policy-tag-3` |

## Using BigQuery data manipulation language (DML)

### Inserting data

For an `INSERT` statement, BigQuery does not check Fine-Grained Reader permission on the policy tags on either the scanned columns or the updated columns. This is because an `INSERT` does not require reading any of the column data. But, even if you successfully insert values into columns where you don't have read permission, once inserted, the values are protected as expected.

### Deleting, updating, and merging data

For `DELETE` , `UPDATE` , and `MERGE` statements, BigQuery checks for the Fine-Grained Reader permission on the scanned columns. Columns aren't scanned by these statements unless you include a [`WHERE` clause](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#where_clause) , or some other clause or subquery that requires the query to read data.

### Loading data

When loading data (for example, from Cloud Storage or local files) to a table, BigQuery does not check the Fine-Grained Reader permission on the columns of the destination table. This is because loading data does not require reading content from the destination table.

However, if a load job specifies policy tags in the schema, you need additional Identity and Access Management (IAM) permissions. For example, you need these permissions when a load job uses the `WRITE_TRUNCATE` write disposition and includes existing policy tags to preserve them. For more information, see [Loading from a local file or Cloud Storage](https://docs.cloud.google.com/bigquery/docs/column-level-security-writes#loading) .

Streaming into BigQuery is similar to `LOAD` and `INSERT` . BigQuery lets you stream data into a destination table column, even if you don't have the Fine-Grained Reader permission.

### Copying data

For a copy operation, BigQuery checks whether the user has the Fine-Grained Reader permission on the source table. BigQuery does not check whether the user has the Fine-Grained Reader permission to the columns in the destination table. Like `LOAD` , `INSERT` , and streaming, once the copy is complete, you won't be able to read the data that was just written, unless you have the Fine-Grained Reader permission to the destination table's columns.

## DML examples

### `INSERT`

**Example:**

```googlesql
INSERT INTO customers VALUES('alice', 85, '123-456-7890');
```

|                                              | Source columns | Update columns                 |
|----------------------------------------------|----------------|--------------------------------|
| Policy tags checked for Fine-Grained Reader? | N/A            | No                             |
| Columns checked                              | N/A            | `user_id` `credit_score` `ssn` |

### `UPDATE`

**Example:**

```googlesql
UPDATE customers SET credit_score = 0
  WHERE user_id LIKE 'alice%' AND credit_score < 30
```

|                                              | Source columns           | Update columns |
|----------------------------------------------|--------------------------|----------------|
| Policy tags checked for Fine-Grained Reader? | Yes                      | No             |
| Columns checked                              | `user_id` `credit_score` | `credit_score` |

### `DELETE`

**Example:**

```googlesql
DELETE customers WHERE credit_score = 0
```

|                                              | Source columns | Update columns                 |
|----------------------------------------------|----------------|--------------------------------|
| Policy tags checked for Fine-Grained Reader? | Yes            | No                             |
| Columns checked                              | `credit_score` | `user_id` `credit_score` `ssn` |

## Load examples

### Loading from a local file or Cloud Storage

**Example:**

```bash
load --source_format=CSV samples.customers \
  ./customers_data.csv \
  ./customers_schema.json
```

|                                              | Source columns | Update columns                 |
|----------------------------------------------|----------------|--------------------------------|
| Policy tags checked for Fine-Grained Reader? | N/A            | No                             |
| Columns checked                              | N/A            | `user_id` `credit_score` `ssn` |

BigQuery doesn't check the `datacatalog.categories.fineGrainedGet` permission on destination columns, so you don't need the [Fine-Grained Reader role](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog#datacatalog.categoryFineGrainedReader) ( `roles/datacatalog.categoryFineGrainedReader` ) to load data. However, if a load job explicitly includes policy tags in the `policyTags` field of the destination schema, you need the following IAM permissions:

- The `datacatalog.taxonomies.get` permission on each referenced parent taxonomy resource
- The `bigquery.tables.setCategory` permission on the destination table

For example, this requirement applies even when a load job uses the [`WRITE_TRUNCATE` write disposition](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#JobConfigurationLoad.FIELDS.write_disposition) and includes existing policy tags to preserve them. The [Data Catalog Viewer role](https://docs.cloud.google.com/iam/docs/roles-permissions/datacatalog#datacatalog.viewer) ( `roles/datacatalog.viewer` ) includes the `datacatalog.taxonomies.get` permission, and the [BigQuery Data Owner role](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.dataOwner) ( `roles/bigquery.dataOwner` ) includes the `bigquery.tables.setCategory` permission. Without the `datacatalog.taxonomies.get` permission, the load job fails with an `Access Denied` error that contains `User does not have permission to get taxonomy` .

Load jobs that use the `WRITE_APPEND` write disposition preserve existing policy tags on the destination table. If you omit the `policyTags` field or omit the load schema, these load jobs don't require either permission.

### Streaming

No policy tags are checked when streaming with the BigQuery Storage Write API (REST) or the Storage Write API (gRPC). For [BigQuery change data capture ingestion](https://docs.cloud.google.com/bigquery/docs/change-data-capture) , the policy tags are checked on the primary key columns.

## Copy examples

### Appending data to an existing table

**Example:**

```bash
cp -a samples.customers samples.customers_dest
```

|                                              | Source columns                                               | Update columns                                                              |
|----------------------------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------|
| Policy tags checked for Fine-Grained Reader? | Yes                                                          | No                                                                          |
| Columns checked                              | `customers.user_id` `customers.credit_score` `customers.ssn` | `customers_dest.user_id` `customers_dest.credit_score` `customers_dest.ssn` |

### Saving query results to a destination table

**Example:**

```bash
query --use_legacy_sql=false \
--max_rows=0 \
--destination_table samples.customers_dest \
--append_table "SELECT * FROM samples.customers LIMIT 10;"
```

|                                              | Source columns                                               | Update columns                                                              |
|----------------------------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------|
| Policy tags checked for Fine-Grained Reader? | Yes                                                          | No                                                                          |
| Columns checked                              | `customers.user_id` `customers.credit_score` `customers.ssn` | `customers_dest.user_id` `customers_dest.credit_score` `customers_dest.ssn` |
