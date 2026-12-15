---
name: documents/docs.cloud.google.com/bigquery/docs/information-schema-effective-project-options
uri: https://docs.cloud.google.com/bigquery/docs/information-schema-effective-project-options
title: EFFECTIVE_PROJECT_OPTIONS view
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# EFFECTIVE_PROJECT_OPTIONS view

You can query the `INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS` view to retrieve real-time metadata about BigQuery effective project options. This view contains configuration options that are set at the organization or project level. If the same configuration option is set at both the organization and project level, the project configuration value is shown. To view the default values for a configuration option, see [configuration settings](https://docs.cloud.google.com/bigquery/docs/default-configuration#configuration-settings) .

## Required permissions

To get effective project options metadata, you need the `bigquery.config.get` Identity and Access Management (IAM) permission.

The following predefined IAM role includes the permissions that you need in order to get effective project options metadata:

- `roles/bigquery.jobUser`

For more information about granular BigQuery permissions, see [roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

## Schema

When you query the `INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS` view, the query results contain one row for each configuration in a project.

The `INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS` view has the following schema:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="header">
<th>Column name</th>
<th>Data type</th>
<th>Value</th>
</tr>

<tr class="odd">
<td><code>project_id</code></td>
<td><code>STRING</code></td>
<td>The ID of the project.</td>
</tr>
<tr class="even">
<td><code>project_number</code></td>
<td><code>INTEGER</code></td>
<td>Number of the project.</td>
</tr>
<tr class="odd">
<td><a href="https://docs.cloud.google.com/bigquery/docs/information-schema-effective-project-options#options_table"><code>option_name</code></a></td>
<td><code>STRING</code></td>
<td>Option ID for the specified configuration setting.</td>
</tr>
<tr class="even">
<td><code>option_description</code></td>
<td><code>STRING</code></td>
<td>The option description.</td>
</tr>
<tr class="odd">
<td><code>option_type</code></td>
<td><code>STRING</code></td>
<td>The data type of the <code>OPTION_VALUE</code> .</td>
</tr>
<tr class="even">
<td><code>option_set_level</code></td>
<td><code>STRING</code></td>
<td>The level in the hierarchy at which the setting is defined, with possible values of <code>DEFAULT</code> , <code>ORGANIZATION</code> , or <code>PROJECTS</code> .</td>
</tr>
<tr class="odd">
<td><code>option_set_on_id</code></td>
<td><code>STRING</code></td>
<td>Set value based on value of <code>option_set_level</code> :
<ul>
<li>If <code>DEFAULT</code> , set to <code>null</code> .</li>
<li>If <code>ORGANIZATION</code> , set to <code>""</code> .</li>
<li>If <code>PROJECT</code> , set to <code>ID</code> .</li>
</ul></td>
</tr>
<tr class="even">
<td><code>option_value</code></td>
<td><code>STRING</code></td>
<td>The current value of the option.</td>
</tr>
</tbody>
</table>

##### Options table

| `option_name`                                | `option_type` | `option_value`                                                                                 |
|----------------------------------------------|---------------|------------------------------------------------------------------------------------------------|
| `default_time_zone`                          | `STRING`      | The effective default time zone for this project.                                              |
| `default_kms_key_name`                       | `STRING`      | The effective default key name for this project.                                               |
| `default_query_job_timeout_ms`               | `INT64`       | The effective default query timeout in milliseconds for this project.                          |
| `default_interactive_query_queue_timeout_ms` | `STRING`      | The effective default timeout in milliseconds for queued interactive queries for this project. |
| `default_batch_query_queue_timeout_ms`       | `STRING`      | The effective default timeout in milliseconds for queued batch queries for this project.       |
| `enable_reservation_based_fairness`          | `BOOL`        | Use reservation-based fairness as opposed to project-based fairness.                           |
| `reusable_column_aliases_mode`               | `STRING`      | Whether reusable column aliases are enabled in this project.                                   |

For stability, we recommend that you explicitly list columns in your information schema queries instead of using a wildcard ( `SELECT *` ). Explicitly listing columns prevents queries from breaking if the underlying schema changes.

## Data retention

This view contains currently running sessions and the history of sessions completed in the past 180 days.

## Scope and syntax

Queries against this view must have a [region qualifier](https://docs.cloud.google.com/bigquery/docs/information-schema-intro#syntax) .

| View name                                                                      | Resource scope                                      | Region scope |
|--------------------------------------------------------------------------------|-----------------------------------------------------|--------------|
| `` `region-  ``` REGION ```  `.INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS `` | Configuration options within the specified project. | `REGION`     |

Replace the following:

- `REGION` : any [dataset region name](https://docs.cloud.google.com/bigquery/docs/locations) . For example, `region-us` .

## Examples

The following example retrieves the `OPTION_NAME` , `OPTION_TYPE` , `OPTION_VALUE` , `OPTION_SET_LEVEL` , and `OPTION_SET_ON_ID` columns from the `INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS` view.

```googlesql
SELECT
  option_name, option_type, option_value, option_set_level, option_set_on_id
FROM
  `region-REGION`.INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS;
```

> **Note:** `INFORMATION_SCHEMA` view names are case-sensitive.

The result is similar to the following:

```
  +--------------------------------------------+-------------+---------------------+------------------+--------------------+
  | option_name                                | option_type | option_value        | option_set_level | option_set_on_id   |
  +--------------------------------------------+-------------+---------------------+------------------+--------------------+
  | default_time_zone                          | STRING      | America/Los_Angeles | organizations    | my_organization_id |
  +--------------------------------------------+-------------+---------------------+------------------+--------------------+
  | default_kms_key_name                       | STRING      | test/testkey1       | projects         | my_project_id      |
  +--------------------------------------------+-------------+---------------------+------------------+--------------------+
  | default_query_job_timeout_ms               | INT64       | 18000000            | projects         | my_project_id      |
  +--------------------------------------------+-------------+---------------------+------------------+--------------------+
  | default_interactive_query_queue_timeout_ms | INT64       | 600000              | organization     | my_organization_id |
  +--------------------------------------------+-------------+---------------------+------------------+--------------------+
  | default_batch_query_queue_timeout_ms       | INT64       | 1200000             | projects         | my_project_id      |
  +--------------------------------------------+-------------+---------------------+------------------+--------------------+
  
```
