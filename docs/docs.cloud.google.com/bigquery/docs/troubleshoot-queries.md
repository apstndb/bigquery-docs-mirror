---
name: documents/docs.cloud.google.com/bigquery/docs/troubleshoot-queries
uri: https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries
title: Troubleshoot query issues
description: Troubleshoot common query issues.
data_source: docs.cloud.google.com
---

# Troubleshoot query issues

When you run queries in BigQuery, you might encounter slow execution times, resource quota errors, or failed query jobs. You can diagnose and resolve these common query issues by inspecting query execution details, using automated diagnostic tools, and applying targeted fixes.

## Troubleshoot slow queries

To troubleshoot slow query performance, do the following:

- Check the [Google Cloud Service Health](https://status.cloud.google.com/) page for known BigQuery service outages that might impact query performance.

- Review the job timeline for your query in the [jobs explorer](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer) to see how long each stage of the query took to run.

  - If most of the elapsed time was due to long creation times, [contact Cloud Customer Care](https://docs.cloud.google.com/support) for assistance.

  - If most of the elapsed time was due to long execution times, then review your [query performance insights](https://docs.cloud.google.com/bigquery/docs/query-insights) . Query performance insights can inform you if your query ran longer than the average execution time, and suggest possible causes. Possible causes might include query slot contention or an insufficient shuffle quota. For more information about each query performance issue and possible resolutions, see [Interpret query performance insights](https://docs.cloud.google.com/bigquery/docs/query-insights#interpret_query_performance_insights) .

- Review the `finalExecutionDurationMs` field in the [`JobStatistics`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#JobStatistics) object type for your query job. The query might have been retried. The `finalExecutionDurationMs` field contains the duration in milliseconds of the execution of the final attempt of this job.

- Review the bytes processed in the [query job details page](https://docs.cloud.google.com/bigquery/docs/managing-jobs#view-job) to see if it is higher than expected. You can do this by comparing the number of bytes processed by the current query with another query job that completed in an acceptable amount of time. If there is a large discrepancy of bytes processed between the two queries, then perhaps the query was slow due to a large data volume. For information on optimizing your queries to handle large data volumes, see [Optimize query computation](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute) .

  You can also identify queries in your project that process a large amount of data by searching for the most expensive queries using the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs#most_expensive_queries_by_project) .

- Review your reservation usage and check for slot contention. For more information, see [Workload statistics analysis](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#workload-statistics-analysis) .

- Check previous and recent executions for the same query hash to see if new [query performance insights](https://docs.cloud.google.com/bigquery/docs/query-insights) are available for the slower jobs, such as a change in data input scale. You can filter by query hash in the [administrative jobs explorer](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#filter-jobs) .

### Compare a slow and fast execution of the same query

If a query that previously ran quickly is now running slowly, examine the [Job API object](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job) output to identify changes in its execution.

#### Cache hits

Confirm whether the fast execution of the job was a cache hit by looking at the [`cacheHit`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics2) value. If the value is `true` for the fast execution of the query, then the query used [cached results](https://docs.cloud.google.com/bigquery/docs/cached-results) instead of executing the query.

If you expect the slow job to use cached results, investigate why the query is [no longer using cached results](https://docs.cloud.google.com/bigquery/docs/cached-results#cache-exceptions) . If you don't expect the query to retrieve data from the cache, look for a fast query execution example that didn't hit the cache for the investigation.

#### Quota delays

To determine whether the slowdown was caused by any quota deferments, check the [`quotaDeferments` field](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics) for both jobs. Compare the values to determine whether the slower query's start time was delayed by any quota deferments that didn't affect the faster job.

#### Execution duration

To understand the difference between the execution duration of the last attempt of both jobs, compare their values for the [`finalExecutionDurationMs` field](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics2) .

If the values for `finalExecutionDurationMs` are quite similar, but the difference in the wall execution time between the two queries, calculated as [`startTime - endTime`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics) , is much larger, this means that there could have been an internal query execution retry for the slow job due to a possible transient issue. If you see this difference pattern repeatedly, [contact Cloud Customer Care](https://docs.cloud.google.com/support) for assistance

#### Bytes processed

Review the bytes processed in the [query job details page](https://docs.cloud.google.com/bigquery/docs/managing-jobs#view-job) or look at the `totalBytesProcessed` from [JobStatistics](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics) to see if it is higher than expected. If there is a large discrepancy of bytes processed between the two queries, then the query might be slow due to a change in the volume of data processed. For information on optimizing queries to handle large data volumes, see [Optimize query computation](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute) . The following reasons can cause an increase in the number of bytes processed by a query:

- The size of the tables referenced by the query has increased.
- The query is now reading a larger partition of the table.
- The query references a view whose definition has changed.

#### Referenced tables

Check whether the queries read the same tables by analyzing the output of the `referencedTables` field in [`JobStatistics2`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics2) . Differences in the referenced tables can be explained by the following:

- The SQL query was modified to read different tables. Compare the query text to confirm this.
- The view definition has changed between executions of the query. Check the definitions of the views referenced in this query and [update them](https://docs.cloud.google.com/bigquery/docs/managing-views) if necessary.

Differences in referenced tables could explain changes in [`totalBytesProcessed`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics) .

#### Materialized view usage

If the query references any [materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro) , differences in performance can be caused by materialized views being chosen or rejected during query execution. Inspect [`MaterializedViewStatistics`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#materializedviewstatistics) to understand whether any materialized views used in the fast query were rejected in the slow query. Look at the `chosen` and `rejectedReason` fields in the [`MaterializedView` object](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#materializedview) .

#### Metadata caching statistics

For queries that involve Amazon S3 BigLake tables or Cloud Storage BigLake tables with metadata caching enabled, compare the output of the [`MetadataCacheStatistics`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#metadatacachestatistics) to check whether there is a difference in metadata cache usage between the slow and fast query and corresponding reasons. For example, the metadata cache might be outside the `maxStaleness` time interval configured for the table.

#### Comparing BigQuery BI Engine statistics

If the query uses BigQuery BI Engine, analyze the output of [`BiEngineStatistics`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#bienginestatistics) to determine whether the same acceleration modes were applied to both the slow and fast query. Look at the [`BiEngineReason`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#bienginereason) field to understand the high-level reason for partial acceleration or no acceleration at all, such as not enough memory, missing a reservation, or input being too large.

#### Reviewing differences in query performance insights

Compare the [query performance insights](https://docs.cloud.google.com/bigquery/docs/query-insights) for each of the queries by looking at the [**Execution Graph**](https://docs.cloud.google.com/bigquery/docs/query-insights#view_query_performance_insights) in the Google Cloud console or the [`StagePerformanceStandaloneInsight`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#stageperformancestandaloneinsight) object to understand the following possible issues:

- Slot contention ( [`slotContention`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#stageperformancestandaloneinsight) )
- High cardinality joins ( [`highCardinalityJoins`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#highcardinalityjoin) )
- Insufficient shuffle quota ( [`insufficientShuffleQuota`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#stageperformancestandaloneinsight) )
- Data skew ( [`partitionSkew`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#PartitionSkew) )

Pay attention to both the insights provided for the slow job as well as differences between insights produced for the fast job to identify stage changes affecting performance.

#### Reservation assignment

Check if there are differences in the reservation assigned to the two jobs. A change in reservation or a move from on-demand to a reservation can impact performance. For more information, see [Workload management models and reservation size](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#workload-management-models-and-reservation-size) .

A more thorough job execution metadata analysis requires going through the single stages of query execution by comparing the [`ExplainQueryStage`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#explainquerystage) objects for the two jobs.

To get started, look at the `Wait ms` and `Shuffle output bytes` metrics described in the [interpret query stage information](https://docs.cloud.google.com/bigquery/docs/query-insights#interpret_query_stage_information) section.

#### Resource warnings from the `INFORMATION_SCHEMA.JOBS` view

Query the `query_info.resource_warning` field of the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) to see if there is a difference in the warnings analyzed by BigQuery with respect to resources used.

### Workload statistics analysis

Available slot resources and slot contention can affect query execution time. The following sections help you understand the slot usage and availability for a particular run of a query.

#### Average slots per second

To compute the average number of slots used per millisecond by the query, divide the slot-milliseconds value for the job, `totalSlotMs` from [`JobStatistics2`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics2) , by the duration in milliseconds of the execution of the final attempt of this job, `finalExecutionDurationMs` from [`JobStatistics`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobstatistics) .

You can also compute the [average number of slots per millisecond used by a job](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs#average_number_of_slots_per_millisecond_used_by_a_job) by querying the `INFORMATION_SCHEMA.JOBS` view

A job performing a similar amount of work with a larger amount of average slots per second completes faster. A lower average slot usage per second can be caused by the following:

- There were no additional resources available due to a resource contention between different jobs—the reservation was maxed out.
- The job didn't request more slots during a large part of the execution. For example, this can happen when there is data skew.

#### Workload management models and reservation size

If you use the on-demand billing model, the number of slots that you can use per project is limited. Your project might also occasionally have fewer slots available if there is a high amount of contention for on-demand capacity in a specific location.

The capacity-based model is more predictable and lets you specify a confirmed number of baseline slots.

Take these differences into account when comparing a query execution run using on-demand to a query execution that uses a reservation.

[Using a reservation](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management) is recommended to have stable predictable query execution performance. For more information about the differences between on-demand and capacity-based workloads, see [Introduction to workload management](https://docs.cloud.google.com/bigquery/docs/reservations-intro) .

#### Job concurrency

Job concurrency represents the competition among jobs for slot resources during query execution. Higher job concurrency generally causes slower job execution because the job has access to fewer slots.

You can query the `INFORMATION_SCHEMA.JOBS` view to [find the average number of concurrent jobs](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs#view_average_concurrent_jobs_running_alongside_a_particular_job_in_the_same_project) that are running at the same time as a particular query within a project.

If there is more than one project assigned to a reservation, modify the query to use `JOBS_BY_ORGANIZATION` instead of `JOBS_BY_PROJECT` to get accurate reservation-level data.

A higher average concurrency during the slow job execution compared to the fast job is a contributing factor to the overall slowness.

Consider reducing the concurrency within the project or reservation by spreading out resource intensive queries, either over time within a reservation or project or over different reservations or projects.

Another solution is to purchase a reservation or increase an existing reservation's size. Consider allowing the reservation to [use idle slots](https://docs.cloud.google.com/bigquery/docs/reservations-tasks#configure_whether_queries_use_idle_slots) .

To understand how many slots to add, read about [estimating slot capacity requirements](https://docs.cloud.google.com/bigquery/docs/slot-estimator) .

Jobs running in reservations with more than one project assigned can experience different slot assignment outcomes with the same average job concurrency depending on which project is running them. Read about [fair scheduling](https://docs.cloud.google.com/bigquery/docs/slots#fair_scheduling_in_bigquery) to learn more.

#### Reservation utilization

[Admin resource charts](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts) and [BigQuery Cloud Monitoring](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard) can be used to monitor reservation utilization. For more information, see [Monitor BigQuery reservations](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring) .

To understand whether a job requested any additional slots, look at the estimated runnable units metric, which is [`estimatedRunnableUnits`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#querytimelinesample) from the Job API response, or `period_estimated_runnable_units` in the [`INFORMATION_SCHEMA.JOBS_TIMELINE` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline) . If the value for this metric is more than 0, then the job could have benefited from additional slots at that time. To estimate the percentage of the job execution time where the job would have benefited from additional slots, run the following query against the [`INFORMATION_SCHEMA.JOBS_TIMELINE` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline) :

```googlesql
SELECT
  ROUND(COUNTIF(period_estimated_runnable_units > 0) / COUNT(*) * 100, 1) AS execution_duration_percentage
FROM `myproject`.`region-us`.INFORMATION_SCHEMA.JOBS_TIMELINE
WHERE job_id = 'my_job_id'
GROUP BY job_id;
```

The result is similar to the following:

```
+---------------------------------+
|   execution_duration_percentage |
+---------------------------------+
|                            96.7 |
+---------------------------------+
```

A low percentage means the slot resource availability is not a major contributor to the query slowness in this scenario.

If the percentage is high and the reservation wasn't fully utilized during this time, [contact Cloud Customer Care](https://docs.cloud.google.com/support) to investigate.

If the reservation was fully utilized during the slow job execution and the percentage is high, the job was constrained on resources. Consider reducing concurrency, increasing the reservation size, allowing the reservation to use idle slots, or purchasing a reservation if the job was run on-demand.

### Job metadata and workload analysis findings inconclusive

If you still can't find the reason to explain slower than expected query performance, [contact Cloud Customer Care](https://docs.cloud.google.com/support) for assistance.

## Troubleshoot queries using Gemini Cloud Assist

To use Gemini Cloud Assist to help you [troubleshoot a query failure or performance issue](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#troubleshoot-with-ai) , do the following:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  On the Google Cloud toolbar, click spark **Open or close Gemini Cloud Assist chat** .

3.  In the **Cloud Assist** panel, enter a prompt that includes the job ID to investigate its execution, performance metrics, or failure reasons. For example:

    - `Why did `` JOB_ID `` fail?`
    - `Why is this job taking so long? `` JOB_ID`
    - `Summarize my job performance for the last 24 hours.`

## Troubleshoot query failure using `gcpdiag`

[`gcpdiag`](https://gcpdiag.dev) is an open source tool. It is not an officially supported Google Cloud product. You can use the `gcpdiag` tool to help you identify and fix Google Cloud project issues. For more information, see the [gcpdiag project on GitHub](https://github.com/GoogleCloudPlatform/gcpdiag/#gcpdiag---diagnostics-for-google-cloud-platform) .

> **Note:** You can also troubleshoot Google Cloud issues directly in the Google Cloud console by using [Gemini Cloud Assist investigations](https://docs.cloud.google.com/cloud-assist/investigations) , which provide AI-assisted root-cause analysis. Creating investigations requires a [Premium Support](https://cloud.google.com/support/premium) contract. The `gcpdiag` instructions in this document continue to work.

The [`gcpdiag`](https://gcpdiag.dev/) tool helps you analyze failed BigQuery queries to understand if there is a known root cause and mitigation for the specific failure.

### Run the `gcpdiag` command

You can run the `gcpdiag` command from Google Cloud CLI:

## Google Cloud console

1.  Complete and then copy the following command.

```
gcpdiag runbook bigquery/failed-query \
   --parameter project_id=PROJECT_ID \
   --parameter bigquery_job_region=JOB_REGION \
   --parameter bigquery_job_id=JOB_ID \
   --parameter bigquery_skip_permission_check=SKIP_PERMISSION_CHECK
```

1.  Open the Google Cloud console and activate Cloud Shell.
2.  Paste the copied command.
3.  Run the `gcpdiag` command, which downloads the `gcpdiag` docker image, and then performs diagnostic checks. If applicable, follow the output instructions to fix failed checks.

## Docker

You can [run `gcpdiag` using a wrapper](https://github.com/GoogleCloudPlatform/gcpdiag?tab=readme-ov-file#installation) that starts `gcpdiag` in a [Docker](https://www.docker.com/) container. Docker or [Podman](https://podman.io/) must be installed.

1.  Copy and run the following command on your local workstation.

    ```console
    curl https://gcpdiag.dev/gcpdiag.sh >gcpdiag && chmod +x gcpdiag
    ```

2.  Execute the `gcpdiag` command.

    ```
    ./gcpdiag runbook bigquery/failed-query \
       --parameter project_id=PROJECT_ID \
       --parameter bigquery_job_region=JOB_REGION \
       --parameter bigquery_job_id=JOB_ID \
       --parameter bigquery_skip_permission_check=SKIP_PERMISSION_CHECK
    ```

View [available parameters](https://gcpdiag.dev/runbook/diagnostic-trees/bigquery/failed-query/#parameters) for this runbook.

Replace the following:

- ` PROJECT_ID ` : The ID of the project containing the resource.
- ` JOB_REGION ` : The region where the BigQuery job was executed.
- ` JOB_ID ` : The job identifier of the BigQuery job.
- ` SKIP_PERMISSION_CHECK ` : (Optional) set this to `True` if you want to skip the relevant permissions check and speed up the runbook execution (default value is `False` ).

Useful flags:

- `--universe-domain` : If applicable, the [Trusted Partner Sovereign Cloud](https://cloud.google.com/blog/products/identity-security/new-sovereign-controls-for-gcp-via-assured-workloads) domain hosting the resource
- `--parameter` or `-p` : Runbook parameters

For a list and description of all `gcpdiag` tool flags, see the [`gcpdiag` usage instructions](https://github.com/GoogleCloudPlatform/gcpdiag?tab=readme-ov-file#usage) .

## Avro schema resolution

Error string: `Cannot skip stream`

This error can occur when loading multiple Avro files with different schemas, resulting in a schema resolution issue and causing the import job to fail at a random file.

To address this error, ensure that the last alphabetical file in the load job contains the superset (union) of the differing schemas. This is a requirement based on [how Avro handles schema resolution](https://avro.apache.org/docs/1.8.1/spec.html#Schema+Resolution) .

## Concurrent `WRITE_TRUNCATE` metadata contention

Error string: `Too many concurrent WRITE_TRUNCATE jobs causing contention along the resource path (e.g., project, dataset, or table). Please lower the rate of concurrent jobs and retry. Table reference: `` TABLE_REFERENCE`

This HTTP `400 Bad Request` error ( `reason: invalidQuery` ) occurs when too many concurrent `WRITE_TRUNCATE` jobs cause metadata contention along the project, dataset, or table resource path. This error can affect query, load, and copy jobs with the `writeDisposition` property set to `WRITE_TRUNCATE` , as well as data definition language (DDL) statements that replace tables. Contention can occur even when each concurrent job targets a different table in the same dataset.

Although BigQuery reports this failure with `reason: invalidQuery` , the error indicates metadata contention rather than a SQL syntax error. The `jobs.query` and `jobs.getQueryResults` methods surface this error with an HTTP `400 Bad Request` status code. When you poll a job by using the `jobs.get` method, BigQuery returns an HTTP `200 OK` status code with `reason: invalidQuery` in the `status.errorResult` field.

Depending on the language and job type, BigQuery client libraries surface this failure with or without an HTTP `400` status code. For example, query calls and the Python client library surface an HTTP `400` status code. For load and copy jobs, the Go, Java, and Node.js client libraries surface errors from the `status.errorResult` field without an HTTP `400` status code. Retry logic that checks only for `5xx` status codes, or that doesn't retry HTTP `400` `invalidQuery` responses or `status.errorResult` errors, skips these failures.

To resolve this error, do the following:

- **Lower concurrency and retry with a new `jobId` .** Update your retry logic to catch this `WRITE_TRUNCATE` contention error on HTTP `400` ( `invalidQuery` ) responses. When you poll jobs by using the `jobs.get` method or a client library, also check the `status.errorResult` field or job error for this `invalidQuery` failure. Lower the rate of concurrent `WRITE_TRUNCATE` jobs and retry failed jobs with a new `jobId` by using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#exponential-retry) . For query jobs, calling the `jobs.getQueryResults` method again on the failed `jobId` returns the same error. Retrying without lowering concurrency can cause ongoing contention if your workload keeps exceeding metadata update throughput for the dataset or table.
- **Stagger or limit concurrent `WRITE_TRUNCATE` jobs.** Configure concurrency limits, rate limiting, or staggered schedules in your workflow orchestrator. Limiting concurrent writes reduces the number of `WRITE_TRUNCATE` jobs committing metadata updates to the same dataset or table at the same time.
- **Use partitioned tables instead of sharded tables.** Consolidate separate sharded tables in the same dataset into a partitioned table, such as a time-partitioned table. Partitioned tables reduce per-table metadata overhead and help prevent dataset-level metadata contention during concurrent `WRITE_TRUNCATE` operations. For more information, see [Partitioning versus sharding](https://docs.cloud.google.com/bigquery/docs/partitioned-tables#dt_partition_shard) and [Convert date-sharded tables into ingestion-time partitioned tables](https://docs.cloud.google.com/bigquery/docs/creating-partitioned-tables#convert-date-sharded-tables) .

## Conflicting concurrent queries

Error strings:

- `Resources exceeded during query execution: Another job `` JOB_ID `` is currently running in the session `` SESSION_ID `` . Concurrent jobs in the same session are not allowed.`
- `Session `` SESSION_ID `` has expired and is no longer available.`

This error occurs when multiple queries run concurrently in the same [session](https://docs.cloud.google.com/bigquery/docs/sessions-intro) , which isn't supported, or when a session has been automatically terminated after 24 hours of inactivity or 7 days after creation. See session [limitations](https://docs.cloud.google.com/bigquery/docs/sessions-intro#limitations) and [auto-terminate a session](https://docs.cloud.google.com/bigquery/docs/sessions#auto-terminate_a_session) .

To resolve this issue, do one of the following:

- Space out queries that share a `session_id` and start the next query only after the earlier job ( `JOB_ID` ) finishes, or run concurrent queries in separate sessions.
- If the session has expired or was terminated, create a new session (and update `--session_id` in `.bigqueryrc` or `connectionProperties` if configured). See [Create a session](https://docs.cloud.google.com/bigquery/docs/sessions#create-session) .

## Conflicting DML statements

Error string: `Could not serialize access to table due to concurrent update`

This error occurs when concurrent mutating data manipulation language (DML) statements ( `UPDATE` , `DELETE` , or `MERGE` ) attempt to modify data in the same table partition simultaneously, or when the table is truncated while a DML statement is running.

BigQuery lets concurrent mutating DML statements run on the same table as long as they modify different partitions. However, if two jobs attempt to modify the same partition, the first job to commit succeeds, and subsequent jobs fail with this error.

To address this error, try the following:

- **Retry the failed job** : if the conflict was caused by a temporary overlap with another job, retry the query after the conflicting job completes.
- **Identify and coordinate conflicting jobs** : run the diagnostic query in the following section to identify the competing job, and then coordinate schedules so mutating DML operations on the same partition don't run at the same time.
- **Partition your tables** : if concurrent DML jobs update different segments of data, partition your table by date or integer range. Concurrent mutating DML statements succeed without conflict if they modify different partitions.
- **Batch DML operations** : combine multiple individual `UPDATE` or `DELETE` operations into a single `MERGE` statement or batch job to reduce concurrency and commit overhead. For more information, see [Best practices](https://docs.cloud.google.com/bigquery/docs/data-manipulation-language#best_practices) .

### Identify the conflicting job

To identify which job was concurrently updating the table when the error occurred, run a query against the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) :

```googlesql
SELECT
  job_id,
  query,
  start_time,
  end_time
FROM
  `region-REGION`.INFORMATION_SCHEMA.JOBS
WHERE
  creation_time BETWEEN
    TIMESTAMP_SUB(TIMESTAMP 'FAILED_JOB_START_TIME', INTERVAL 1 DAY)
    AND TIMESTAMP 'FAILED_JOB_END_TIME'
  AND destination_table.table_id = 'TABLE_NAME'
  AND destination_table.dataset_id = 'DATASET_NAME'
  AND statement_type IN ('UPDATE', 'DELETE', 'MERGE')
  AND start_time <= 'FAILED_JOB_END_TIME'
  AND (end_time >= 'FAILED_JOB_START_TIME' OR end_time IS NULL)
ORDER BY
  start_time;
```

Replace the following:

- `REGION` : the [region name](https://docs.cloud.google.com/bigquery/docs/locations) where your dataset is located—for example, `us` .
- `FAILED_JOB_START_TIME` : the timestamp when the failed job started—for example, `2026-09-01 09:55:00 UTC` .
- `FAILED_JOB_END_TIME` : the timestamp when the failed job ended—for example, `2026-09-01 10:00:00 UTC` .
- `TABLE_NAME` : the name of the table that the failed DML statement attempted to update.
- `DATASET_NAME` : the name of the dataset that contains the table.

If the query returns no conflicting user-initiated jobs, the conflict might have been caused by another background operation, such as partition expiration.

### Other causes of concurrent update conflicts

- **Partition expiration** : background system tasks that expire partitions can conflict with a DML statement, if they modify the same partition during job execution. If you use [partition expiration](https://docs.cloud.google.com/bigquery/docs/managing-partitioned-tables#partition-expiration) , schedule DML jobs outside of the times when partitions expire.
- **Multi-statement transactions** : when a [multi-statement transaction](https://docs.cloud.google.com/bigquery/docs/transactions) mutates a table, it blocks all other concurrent DML statements on that table until the transaction completes.
- **DML statements affecting zero rows** : an `UPDATE` , `DELETE` , or `MERGE` statement acquires locks on targeted partitions and can cause serialization conflicts even if no rows match the filter conditions.

For more information, see [DML statement conflicts](https://docs.cloud.google.com/bigquery/docs/data-manipulation-language#dml_statement_conflicts) .

## Correlated subqueries

Error string: `Correlated subqueries that reference other tables are not supported unless they can be de-correlated`

This error can occur when your query contains a subquery that references a column from outside that subquery, called a *correlation* column. The correlated subquery is evaluated using an inefficient, nested execution strategy, in which the subquery is evaluated for every row from the outer query that produces the correlation columns. Sometimes, BigQuery can internally rewrite queries with correlated subqueries so that they execute more efficiently. The correlated subqueries error occurs when BigQuery can't sufficiently optimize the query.

To address this error, try the following:

- Remove any `ORDER BY` , `LIMIT` , `EXISTS` , `NOT EXISTS` , or `IN` clauses from your subquery.
- Use a [multi-statement query](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language) to create a temporary table to reference in your subquery.
- Rewrite your query to use a `CROSS JOIN` instead.

## Insufficient column-level access control permissions

Error strings:

- `Access denied: Requires fineGrainedGet permission on the read columns to execute the DML statements`
- \`Access denied: User does not have permission to access policy tag projects/ ` PROJECT_ID ` /locations/ ` LOCATION ` /taxonomies/ ` TAXONOMY_ID ` /policyTags/ ` POLICY_TAG_ID ` on column ` PROJECT_ID ` . ` DATASET ` . ` TABLE ` . ` COLUMN ` .'

These errors occur when you attempt to run a SQL query or a DML `DELETE` , `UPDATE` , or `MERGE` statement without being granted the [Fine-Grained Reader](https://docs.cloud.google.com/bigquery/docs/column-level-security#fine_grained_reader) role on the columns that use column-level access control. This role is assigned to principals as part of configuring a policy tag. For more information, see [Impact on writes from column-level access control](https://docs.cloud.google.com/bigquery/docs/column-level-security-writes) .

To work around this issue, modify the query to exclude columns with policy tags, or grant the [Fine-Grained Reader](https://docs.cloud.google.com/bigquery/docs/column-level-security#fine_grained_reader) role to the user. This role is assigned to principals as part of configuring a policy tag. For more information, see [Update permissions on policy tags](https://docs.cloud.google.com/bigquery/docs/column-level-security#update_permission_policy_tags) .

## Troubleshoot scheduled queries

The following issues may arise during scheduled query configuration or execution.

### Scheduled query triggers duplicate runs

A scheduled query might be triggered more than once at the scheduled time. This behavior is more likely to occur for queries scheduled exactly on the hour (such as 09:00). This can lead to unexpected outcomes, such as duplicate data if the query performs `INSERT` operations.

To minimize the risk of duplicate runs, schedule your queries at an off-the-hour time, such as a few minutes before or after the hour (for example, 08:58 or 09:03). For more information, see [Scheduling queries](https://docs.cloud.google.com/bigquery/docs/scheduling-queries) .

### Invalid credentials for scheduled queries

Error strings:

- `Error code: INVALID_USERID`
- `Error code 5: Authentication failure: User Id not found`
- `PERMISSION_DENIED: BigQuery: Permission denied while getting Drive credentials`

This error can occur when a scheduled query fails due to having outdated credentials, especially when querying Google Drive data.

To address this error, follow these steps:

- Ensure that you've enabled the [BigQuery Data Transfer Service](https://docs.cloud.google.com/bigquery/docs/enable-transfer-service#enable-dts) , which is a [prerequisite](https://docs.cloud.google.com/bigquery/docs/scheduling-queries#before_you_begin) for using scheduled queries.
- Update the [scheduled query credentials](https://docs.cloud.google.com/bigquery/docs/scheduling-queries#update_scheduled_query_credentials) .

### Invalid service account credentials

Error string: `HttpError 403 when requesting returned: The caller does not have permission`

This error might appear when you attempt to set up a scheduled query with a service account. To resolve this error, see the troubleshooting steps in [Authorization and permission issues](https://docs.cloud.google.com/bigquery/docs/transfer-troubleshooting#authorization_and_permission_issues) .

## Destination table deleted or expired

Error string: `Destination deleted/expired during operation: `` DETAILS`

This HTTP `400 Bad Request` error ( `reason: invalid` ) occurs when a query, load, or copy job attempts to write to a destination table that is removed before the job finishes executing.

### Diagnosis

This error typically occurs for one of two reasons:

1.  **Table or dataset expiration (TTL) reached.** The destination table (or the dataset's default table expiration) has an expiration timestamp configured. If a long-running job continues executing past the table's expiration timestamp, BigQuery deletes the expired table while the job is still running.
2.  **Concurrent explicit deletion.** Another user, service account, or automated workflow (such as an orchestrator DAG or cleanup script) executes a `DROP TABLE` statement or `tables.delete` API call on the destination table while your job is in flight.

To determine why the destination table was deleted, query the [`INFORMATION_SCHEMA.TABLE_STORAGE`](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage) view:

```sql
SELECT
  table_name,
  deleted,
  table_deletion_time,
  table_deletion_reason
FROM
  `PROJECT_ID`.`region-REGION`.INFORMATION_SCHEMA.TABLE_STORAGE
WHERE
  table_schema = "DATASET_ID"
  AND table_name = "TABLE_ID"
```

Replace the following:

- `PROJECT_ID` : your project ID.
- `REGION` : the region of the dataset that contained the table.
- `DATASET_ID` : the ID of the dataset that contained the table.
- `TABLE_ID` : the ID of the destination table.

The `table_deletion_reason` column contains `TABLE_EXPIRATION` if the table expired, `USER_DELETED` if a user deleted the table, or `DATASET_DELETION` if a user deleted the dataset that contained the table. For more information, see [Identify the cause of table deletion](https://docs.cloud.google.com/bigquery/docs/restore-deleted-tables#identify-cause) .

If the cause is `USER_DELETED` , query Cloud Audit Logs in Logs Explorer to find who deleted the table. Filter for entries around the time the job failed:

```
resource.type=("bigquery_resource" OR "bigquery_dataset")
protoPayload.methodName=("tableservice.delete" OR "google.cloud.bigquery.v2.TableService.DeleteTable")
protoPayload.resourceName:"YOUR_TABLE_NAME"
```

Replace `YOUR_TABLE_NAME` with the ID of the destination table.

Inspect the `protoPayload.authenticationInfo.principalEmail` field in the matching log entries to identify the user or service account that deleted the table.

If the cause is `DATASET_DELETION` , use the dataset filter in [Identify when a table was deleted](https://docs.cloud.google.com/bigquery/docs/restore-deleted-tables#identify_when_a_table_was_deleted) .

### Resolution

To resolve this error, do the following:

- **Increase table and dataset expiration times.** Inspect the destination table's expiration time and the dataset's default table expiration setting. Ensure that any configured TTL is long enough to outlive the maximum expected runtime (including queue time and retries) of jobs writing to that table. For instructions, see [Update a table's expiration time](https://docs.cloud.google.com/bigquery/docs/managing-tables#updating_a_tables_expiration_time) .
- **Serialize pipeline tasks.** If an automated ETL pipeline (such as Managed Service for Apache Airflow, Apache Airflow, or Dataform) recreates or cleans up staging tables, configure strict task dependencies so that `DROP TABLE` or cleanup tasks never run concurrently with active write jobs targeting the same table.
- **Use unique staging table names.** When running parallel pipeline instances, write intermediate results to uniquely named temporary or staging tables (for example, by using `CREATE TEMP TABLE` in a multi-statement query or appending a unique run ID) rather than sharing a single mutable staging table across concurrent runs.

## DML statements on tables with a streaming buffer

Error string: `UPDATE or DELETE statement over table `` PROJECT_ID `` . `` DATASET_ID `` . `` TABLE_NAME `` would affect rows in the streaming buffer, which is not supported`

This HTTP `400 Bad Request` error ( `reason: invalidQuery` ) occurs when a mutating DML statement ( `UPDATE` , `DELETE` , or `MERGE` ) attempts to modify or delete rows that were recently ingested by using the legacy [`tabledata.insertAll`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tabledata/insertAll) streaming API and are still in the streaming buffer. Rows can remain in the streaming buffer for a few minutes, or up to 90 minutes in rare cases. For more information, see [Streaming data availability](https://docs.cloud.google.com/bigquery/docs/write-api-rest#dataavailability) and [DML limitations](https://docs.cloud.google.com/bigquery/docs/data-manipulation-language#dml-limitations) .

To resolve this error, do one of the following:

- **Migrate to the BigQuery Storage Write API (gRPC).** Stream data by using the [BigQuery Storage Write API (gRPC)](https://docs.cloud.google.com/bigquery/docs/write-api-grpc#use_data_manipulation_language_dml_with_recently_streamed_data) , which makes recently written rows immediately available for mutating DML statements ( `UPDATE` , `DELETE` , and `MERGE` ) without streaming buffer restrictions.
- **Wait for the streaming buffer to flush, or filter out recent rows.** Check the [`tables.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables/get) response for the [`streamingBuffer`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tables#Streamingbuffer) section. If `streamingBuffer` is absent, all rows are available for DML. You can also inspect `streamingBuffer.oldestEntryTime` and add a `WHERE` filter to your DML statement so that it only targets rows older than the streaming buffer window.

## Invalid query errors

When BigQuery returns an HTTP `400 Bad Request` error with the `invalidQuery` error reason, a query or job failed validation, execution, or concurrency checks. Use the specific error message returned by BigQuery to diagnose the issue across the following four categories:

### Syntax and grammar errors

Error strings:

- `Syntax error: Expected `` TOKEN `` but got `` INPUT `` at [ `` LINE `` : `` COLUMN `` ]`
- `Syntax error: Unexpected keyword `` KEYWORD `` at [ `` LINE `` : `` COLUMN `` ]`
- `Unrecognized name: `` IDENTIFIER `` at [ `` LINE `` : `` COLUMN `` ]` or `Function not found: `` FUNCTION_NAME `` at [ `` LINE `` : `` COLUMN `` ]`

To resolve syntax and identifier errors, do the following:

- **Inspect the `[ `` LINE `` : `` COLUMN `` ]` location.** Check the line and column in the error message (and the token immediately preceding it) for unclosed parentheses, missing commas, trailing commas, unescaped quotes, or missing `END` keywords in `CASE` expressions.
- **Verify SQL clause ordering and dialect.** Confirm that SQL clauses follow the required [GoogleSQL query syntax](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax) order ( `SELECT` → `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `QUALIFY` → `ORDER BY` → `LIMIT` ), and verify that your request uses GoogleSQL ( `useLegacySql=false` ). For legacy SQL errors, see [Legacy SQL errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#legacy-sql-errors) .
- **Verify column, alias, and function scope.** If the error reports `Unrecognized name` or `Function not found` , check the following cases:
  - **Misspelled or case-mismatched identifier.** Verify the column or table spelling and case against the table schema.
  - **`SELECT` alias referenced in `WHERE` .** Don't reference aliases defined in the `SELECT` list within the same `WHERE` clause. Repeat the expression, use a subquery or CTE, or filter in `QUALIFY` (for window functions).
  - **Unqualified persistent user-defined function (UDF).** Qualify persistent UDFs with `PROJECT_ID `` . `` DATASET_ID `` . `` FUNCTION_NAME` .
  - **Special characters or reserved keywords.** Enclose table or column names that contain special characters or reserved keywords in backticks ( `` ` `` ). You can also use the query validator in [BigQuery Studio](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui) to catch syntax issues before running the query.

### Data type compatibility errors

Error strings:

- `No matching signature for operator `` OPERATOR `` for argument types: `` TYPE_A `` , `` TYPE_B`
- `No matching signature for function `` FUNCTION_NAME `` for argument types: `` ARG_TYPES`
- `Query column `` COLUMN_NUMBER `` has type `` SOURCE_TYPE `` which cannot be inserted into column `` TARGET_COLUMN `` , which has type `` TARGET_TYPE`
- `Unsupported type `` TYPE`

To resolve data type mismatches, do the following:

- **Align types in comparisons, joins, and functions.** Query `INFORMATION_SCHEMA.COLUMNS` or inspect the table schema in the Google Cloud console to verify that all inputs use compatible [GoogleSQL data types](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types) in the following locations:
  - `WHERE` filters and `JOIN ... ON` keys
  - `COALESCE` and `IFNULL` arguments
  - `UNION` and `INSERT ... SELECT` column positions
  - UDF arguments and return types (including JavaScript UDF `RETURNS` types)
  - BigQuery ML functions ( `ML.EVALUATE` , `ML.PREDICT` )
- **Apply explicit type conversions.** Use [`CAST()` or `SAFE_CAST()`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/conversion_functions) or date and time parsing functions (such as `PARSE_DATE` , `PARSE_TIMESTAMP` , and `TIMESTAMP_SECONDS` ) to convert values explicitly rather than relying on implicit coercion.
- **Handle unsupported export or federated types.** When running `EXPORT DATA` or federated queries over unsupported complex or geographic types (such as `GEOGRAPHY` , `INTERVAL` , or `BIGNUMERIC` ), choose one of the following options:
  - Cast the column to `STRING` in your `SELECT` list.
  - Switch the `EXPORT DATA` format to `AVRO` or `PARQUET` to preserve type fidelity.

### Feature and architectural restrictions

Error strings:

- `Invalid table-valued function `` FUNCTION_NAME` or `Missing required option `` OPTION_NAME`
- `Unsupported aggregate function in materialized view`
- `Cannot query over table ' `` TABLE_NAME `` ' without a filter over column(s) ' `` COLUMN_NAME `` ' that can be used for partition elimination`
- `UPDATE/MERGE must match at most one source row for each target row`
- `Invalid snapshot time`
- `Too many nested views/persistent user-defined functions...`
- `Too many partitions produced by query, allowed `` LIMIT `` , query produces at least `` COUNT `` partitions`
- `Resource exhausted. The model might be too large.`

To resolve feature, DDL, and query restriction errors, do the following:

- **Verify required `OPTIONS(...)` in DDL statements.** When creating external tables, remote functions, or models, verify that all required options (such as `format` and `uris` for external tables) are specified with valid types in the `OPTIONS` clause. See [Data definition language (DDL) statements](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language) .
- **Check materialized view SQL limitations.** Materialized views support a restricted subset of SQL aggregations and cannot reference non-deterministic functions such as `CURRENT_DATE()` , `RAND()` , or `SESSION_USER()` . See [Supported materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#supported-mvs) .
- **Include required partition filters.** If the target table enforces `require_partition_filter = true` , include a `WHERE` predicate on the partitioning column that can prune partitions. See [Query partitioned tables](https://docs.cloud.google.com/bigquery/docs/querying-partitioned-tables) .
- **Deduplicate `UPDATE` or `MERGE` source rows.** If an `UPDATE` or `MERGE` statement fails because multiple source rows match a single target row, aggregate or deduplicate the `FROM` or `USING` source (for example, by using `GROUP BY` or `QUALIFY ROW_NUMBER() OVER (...) = 1` ). See [DML limitations](https://docs.cloud.google.com/bigquery/docs/data-manipulation-language#dml-limitations) .
- **Stay within partition and BigQuery ML model limits.** If a query fails with the `Too many partitions produced by query, allowed `` LIMIT `` , query produces at least `` COUNT `` partitions` error, split the query into smaller batches that modify no more than 4,000 partitions per job. You can also use coarser partitioning, such as monthly instead of daily, with [clustering](https://docs.cloud.google.com/bigquery/docs/clustered-tables) so that each job modifies fewer partitions and the table stays within the [10,000-partition limit](https://docs.cloud.google.com/bigquery/quotas#partitioned_tables) . If a `CREATE MODEL` statement fails with the `Resource exhausted. The model might be too large` error, reduce input features, group or filter out high-cardinality categorical values, or simplify the model architecture when [creating a BigQuery ML model](https://docs.cloud.google.com/bigquery/docs/create-machine-learning-model) . For example, reduce tree depth or the number of trees or hidden units.
- **Check time travel, view nesting, and subquery limits.** Depending on the error message, see one of the following sections:
  - **`FOR SYSTEM_TIME AS OF` outside the retention window.** See [Invalid snapshot time](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#invalid_snapshot_time) .
  - **Views or routines exceeding the 16-level nesting depth limit.** See [Too many nested views or persistent user-defined functions](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-nested-views-udfs) .
  - **Unsupported correlated subqueries.** See [Correlated subqueries](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#correlated-subqueries) .

### Execution state and concurrency constraints

Error strings:

- `Concurrent conflicting update to DML transaction conflict` or `Could not serialize access to table `` TABLE_NAME `` due to concurrent update`
- `Transaction is aborted due to concurrent update against table `` TABLE_NAME`
- `Too many concurrent WRITE_TRUNCATE jobs causing contention along the resource path (e.g., project, dataset, or table). Please lower the rate of concurrent jobs and retry. Table reference: `` TABLE_REFERENCE`
- `UPDATE or DELETE statement over table `` TABLE_NAME `` would affect rows in the streaming buffer, which is not supported`

To resolve execution state and concurrency errors, see the dedicated section for your error message:

- **Concurrent DML or transaction conflicts.** See [Conflicting DML statements](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#could_not_serialize) and [Transaction aborted due to concurrent update](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#transaction_aborted_due_to_concurrent_update) .
- **Too many concurrent `WRITE_TRUNCATE` jobs.** See [Concurrent `WRITE_TRUNCATE` metadata contention](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-concurrent-write-truncate) .
- **DML on tables with active streaming buffers.** See [DML statements on tables with a streaming buffer](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#streaming-dml) .

## Invalid snapshot time

Error string: `Invalid snapshot time`

This error can occur when trying to query historical data that is outside of the [time travel window](https://docs.cloud.google.com/bigquery/docs/time-travel) for the dataset. To address this error, change the query to access historical data within the dataset's time travel window.

This error can also appear if one of the tables used in the query is dropped and re-created after the query starts. Check to see if there is a scheduled query or application that performs this operation that ran at the same time as the failed query. If there is, try moving the process that performs the drop and re-create operation to run at a time that doesn't conflict with queries that read that table.

## Job already exists

Error string: `Already Exists: Job <job name>`

This error can occur for query jobs that must evaluate large arrays, such that it takes longer than average to create a query job. For example, a query with a `WHERE` clause like `WHERE column IN (<2000+ elements array>)` .

To address this error, follow these steps:

- Allow BigQuery to generate a random [`jobId` value](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/JobReference) instead of specifying one.
- Use a [parameterized query](https://docs.cloud.google.com/bigquery/docs/parameterized-queries#use_arrays_in_parameterized_queries) to load the array.

This error can also occur when you manually set a job ID but the job doesn't return success within a timeout period. In this case, you can add an exception handler to check if the job exists. If it does, then you can pull the query results from the job.

## Job not found

Error string: `Job not found`

This error can occur in response to a [`getQueryResults` call](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/getQueryResults) , where no value is specified for the `location` field. If that is the case, try the call again and provide a `location` value.

For more information, see [Avoid multiple evaluations of the same Common Table Expressions (CTEs)](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute#avoid_multiple_evaluations_of_the_same_ctes) .

## Location not found

Error string: `Dataset [project_id]:[dataset_id] was not found in location [region]`

This error returns when you refer to a dataset resource that doesn't exist, or when the location in the request does not match the location of the dataset.

To address this issue, specify the location of the dataset in the query or confirm that the dataset is available in the same location.

## Query exceeds execution time limit

Error strings:

- `Query fails due to reaching the execution time limit`
- `Operation timed out after 6.0 hours. Consider reducing the amount of work performed by your operation so that it can complete within this limit.`
- `Dry run query timed out.`
- `Request timed out. Please try again. at [ `` LINE `` : `` COLUMN `` ]`
- `BigQuery external table schema detection timed out.`

This HTTP `400 Bad Request` error ( `reason: timeout` ) occurs when an operation exceeds its execution time limit. If a job exceeds a custom `configuration.jobTimeoutMs` value that you configured, BigQuery cancels the job and returns `reason: stopped` instead (see [Job execution was canceled](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-stopped-job) ).

Use the error message to identify the subtype and resolution:

- **Query or dry run execution time limit ( `Operation timed out after 6.0 hours` or `Dry run query timed out.` ):** Reduce the amount of work performed by your operation so that it completes within the [6-hour query execution time limit](https://docs.cloud.google.com/bigquery/quotas#query_jobs) —for example, by filtering on partitioned or clustered columns, simplifying complex joins, or splitting large queries into smaller stages. You can also compare the execution time of previous runs by querying the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) :

  ```googlesql
  SELECT TIMESTAMP_DIFF(end_time, start_time, SECOND) AS runtime_in_seconds
  FROM `region-us`.INFORMATION_SCHEMA.JOBS
  WHERE statement_type = 'QUERY'
  AND query = "my query string";
  ```

  If previous runs took significantly less time, use [query performance insights](https://docs.cloud.google.com/bigquery/docs/query-insights) to diagnose the regression.

- **Multi-statement query child job timeout ( `Request timed out. Please try again. at [ `` LINE `` : `` COLUMN `` ]` ):** A statement inside a multi-statement query reached the 6-hour execution time limit or timed out. Inspect the reported line and column, or [enumerate the child jobs](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries#enumerate_child_jobs_of_a_multi-statement_query) , to identify and optimize the statement that timed out.

- **External table schema auto-detection timeout ( `BigQuery external table schema detection timed out.` ):** Schema auto-detection timed out while creating or updating an external table. Specify an explicit schema instead of relying on auto-detection, narrow the source URIs so that they match fewer files, or create the table using a `CREATE EXTERNAL TABLE` DDL statement.

## Query exceeds maximum bytes billed limit

Error string: `Query exceeded limit for bytes billed: `` LIMIT_BYTES `` . `` REQUIRED_BYTES `` or higher required.`

This HTTP `400 Bad Request` error ( `reason: bytesBilledLimitExceeded` ) occurs when the pre-execution estimate of bytes to be billed for a query ( `REQUIRED_BYTES` ) exceeds the byte limit configured in [`maximumBytesBilled`](https://docs.cloud.google.com/bigquery/docs/best-practices-costs#restrict-bytes-billed) ( `LIMIT_BYTES` ). BigQuery fails the job before execution and doesn't charge for the query.

Because [on-demand pricing](https://cloud.google.com/bigquery/pricing#on_demand_pricing) enforces a 10 MB ( `10,485,760` bytes) minimum per referenced table and pre-execution estimation for clustered tables calculates an upper bound across all matching partitions before cluster pruning occurs, `REQUIRED_BYTES` can be higher than the actual bytes scanned when the query runs.

To resolve this issue, do one of the following:

- **Preview estimated bytes with a dry run.** Run a [dry run](https://docs.cloud.google.com/bigquery/docs/running-queries#dry-run) ( `bq query --dry_run` in the bq CLI or `configuration.dryRun = true` in the API) or check the query validator in the Google Cloud console to inspect `totalBytesProcessed` before running the query.
- **Optimize the query to scan fewer bytes.** Select only the columns that your query needs instead of running `SELECT *` , and filter on partitioned columns so BigQuery can prune partitions during pre-execution estimation. Filtering on clustered columns reduces the actual bytes billed when the query runs, but doesn't reduce the pre-execution upper-bound estimate checked against `maximumBytesBilled` . For more information, see [Reduce data processed](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute#reduce-data-processed) .
- **Increase the `maximumBytesBilled` limit.** Set the [`maximumBytesBilled`](https://docs.cloud.google.com/bigquery/docs/best-practices-costs#restrict-bytes-billed) byte limit to a value at or above the `REQUIRED_BYTES` value reported in the error message by using **Maximum bytes billed** (under **Query settings \> Advanced options** ) in the Google Cloud console, the `--maximum_bytes_billed` flag in the bq CLI, or the `configuration.query.maximumBytesBilled` job configuration property in the API.

## Query response is too large

Error string: `responseTooLarge`

This error occurs when your query's results are larger than the [maximum response size](https://docs.cloud.google.com/bigquery/quotas#query_jobs) , or when a single row exceeds the REST API row-size limit.

Some queries execute in multiple stages, and this error occurs when any stage returns a response size that's too large, even if the final result is smaller than the maximum. This error commonly occurs when queries use an `ORDER BY` clause. Removing the `ORDER BY` clause or adding a `LIMIT` clause can sometimes help. To ensure that large results can return, specify a destination table in your job configuration. For legacy SQL queries, you must also set the `configuration.query.allowLargeResults` property to `true` . For more information, see [Writing large query results](https://docs.cloud.google.com/bigquery/docs/writing-results#large-results) .

### Single-row response size limit exceeded

Error strings:

- `Response too large to return. Message before conversion exceeds max row limit, limit: `` LIMIT `` actual: `` ACTUAL`
- `Response too large to return. single row too big to return due to byte limit, actual: `` ACTUAL `` limit: `` LIMIT`

This HTTP `403 Forbidden` error ( `reason: responseTooLarge` ) occurs when you read query results or table rows by using the [`jobs.getQueryResults`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/getQueryResults) or [`tabledata.list`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/tabledata/list) REST API methods (including displaying results in the Google Cloud console or bq command-line tool), and a single unnested, serialized row exceeds the maximum row size supported by the REST pagination endpoint ( [20 MB for `jobs.getQueryResults`](https://docs.cloud.google.com/bigquery/quotas#jobs.getQueryResults_max_row_size) , or [100 MB for `tabledata.list`](https://docs.cloud.google.com/bigquery/quotas#tabledata.list_max_row_size) ). This commonly happens on tables with wide schemas, deeply nested repeated `ARRAY` or `STRUCT` fields, or large `STRING` or `BYTES` values.

To read rows that exceed REST API row-size limits, do one of the following:

- **Use the BigQuery Storage Read API.** Read the table or temporary query destination table by using the [Storage Read API](https://docs.cloud.google.com/bigquery/docs/reference/storage) , which streams data in binary Apache Arrow or Avro format and supports high-throughput reads of large and complex row structures.
- **Export the table to Cloud Storage.** Export the table or query results to Cloud Storage by using an [`EXPORT DATA` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements#export_data_statement) or an [extract job](https://docs.cloud.google.com/bigquery/docs/exporting-data) (for example, in Avro, Parquet, or JSON format) and read the exported files from Cloud Storage.
- **Project or aggregate fewer columns.** Instead of running `SELECT *` , select only the specific columns or subfields required by your application, or unnest repeated arrays in your query so that individual output rows stay under the size limit.

## Required parameter is missing

Error string: `Required parameter is missing: `` PARAMETER_NAME`

This HTTP `400 Bad Request` error ( `reason: required` ) is a pre-execution API validation error that occurs when a required field in an API request payload or URL isn't provided, or when a required property on a client library configuration object is `null` or `None` .

To resolve this error, do the following:

- **Check the REST API reference.** Inspect the `PARAMETER_NAME` in the error message, and review the required request body and query parameters for the method in the [BigQuery REST API reference](https://docs.cloud.google.com/bigquery/docs/reference/rest) to ensure your code populates all required fields.
- **Verify client library parameters.** If you use a BigQuery client library (such as the Java or Python client library), check the [client library documentation](https://docs.cloud.google.com/bigquery/docs/reference/libraries) for the required parameters of the method you are calling.
- **Inspect the configuration object before calling the API.** Use a debugger or log statement to inspect the job or request configuration object immediately before the API call executes, and check for `None` or `null` values assigned to required properties such as `destinationTable` .

## Reservation not found or is missing slots

Error string: `Cannot run query: project does not have the reservation in the data region or no slots are configured`

This error occurs when the reservation assigned to the project in the query's region has zero slots assigned. You can either add slots to the reservation, allow the reservation to use idle slots, use a different reservation, or remove the assignment and run the query on-demand.

## Table not found

Error string: `Not found: Table [project_id]:[dataset].[table_name] was not found in location [region]`

This error occurs when a table in your query can't be found in the dataset or region that you specified. To address this error, do the following:

- Check that your query contains the correct project, dataset, and table name, and verify that the identifier uses the exact case (see [Case sensitivity](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/lexical#case_sensitivity) ). If your query omits the project ID, BigQuery defaults to the billing project executing the job. Specify the fully qualified `PROJECT_ID `` . `` DATASET_ID `` . `` TABLE_NAME` when querying tables in another project.
- Check that the table exists in the location where the query runs. By default, every dataset that a query reads from or writes to must be in the same location as the query job. If you set the job location yourself (for example, with the `--location` flag or the `location` property in the job reference), make sure that it matches the location of your datasets. A single region, such as `us-central1` , doesn't match a multi-region, such as `US` . For more information, see [Specify locations](https://docs.cloud.google.com/bigquery/docs/locations#specify_locations) .
- To query tables in different locations in a single query, use [global queries](https://docs.cloud.google.com/bigquery/docs/global-queries) [(Preview)](https://docs.cloud.google.com/products#product-launch-stages) . Global queries must be enabled for the project that runs the query and for the project that contains the data, and they aren't supported in sandbox mode.
- Check whether the table or dataset expired or was deleted by querying [`INFORMATION_SCHEMA.TABLE_STORAGE`](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage) or inspecting Cloud Audit Logs for `DeleteTable` or `InternalTableExpired` events. If the table was deleted within the [time travel window](https://docs.cloud.google.com/bigquery/docs/time-travel) (up to 7 days), you can [restore the deleted table](https://docs.cloud.google.com/bigquery/docs/restore-deleted-tables) . If the parent dataset was also deleted, recreate an empty dataset with the exact same name and location before copying the historical snapshot.
- If you are querying an anonymous cached result table in a hidden dataset starting with an underscore ( `_` ), note that cached result tables expire after approximately 24 hours. Rerun the original query or write the output to a persistent destination table.
- If you are querying an external table backed by Cloud Storage or Google Drive, verify that the underlying source files still exist at the configured URI path ( `Not found: URI` , `Not found: Uris` , or `Not found: Files` ).
- Make sure that the table wasn't dropped and recreated during the execution of the job. Otherwise, incomplete metadata propagation can cause this error.

## Too many DML statements

Error string: `Too many DML statements outstanding against <table-name>, limit is 20`

This error occurs when you exceed the [limit of 20 mutating DML statements](https://docs.cloud.google.com/bigquery/quotas#data-manipulation-language-statements) in `PENDING` status in a queue for a single table. This error usually occurs when you submit DML jobs against a single table faster than what BigQuery can process.

To check the jobs in `PENDING` status that fill the queue alongside the `RUNNING` jobs that might be blocking them from dequeuing, query the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) :

```googlesql
SELECT
  project_id,
  job_id,
  creation_time,
  user_email,
  statement_type,
  state
FROM
  `region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  statement_type IN ('UPDATE', 'DELETE', 'MERGE', 'TRUNCATE_TABLE')
  AND state IN ('RUNNING', 'PENDING')
ORDER BY
  creation_time DESC;
```

> **Note:** The `limit is 20` queue length applies specifically to mutating DML ( `UPDATE` , `DELETE` , and `MERGE` ) and to `TRUNCATE TABLE` statements. `INSERT` statements maintain a separate queue with a limit of 100.

One possible solution is to group multiple smaller DML operations into larger but fewer jobs—for example, by batching updates and inserts. When you group smaller jobs into larger ones, the cost to run the larger jobs is amortized and the execution is faster. Consolidating DML statements that affect the same data generally improves the efficiency of DML jobs, and is less likely to exceed the queue size quota limit. For more information about optimizing your DML operations, see [Avoid DML statements that update or insert single rows](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute#avoid-dml-update-single-rows) .

Other solutions to improve your DML efficiency could be to partition or cluster your tables. For more information, see [Best practices](https://docs.cloud.google.com/bigquery/docs/data-manipulation-language#best_practices) .

## Error 403 Quota Exceeded

Error string: `403 Quota exceeded: Your table exceeded quota for total number of DML jobs writing to a table, pending + running.`

This error occurs when the total number of DML jobs ( `INSERT` , `UPDATE` , `DELETE` , and `MERGE` ) writing to a single table—in both `PENDING` and `RUNNING` states—exceeds the table's concurrency quota.

While the `limit is 20` error specifically restricts the `PENDING` queue for mutating DML statements ( `UPDATE` , `DELETE` , and `MERGE` ), this `403 Quota exceeded` error applies to the combined total of all DML jobs ( `INSERT` plus mutating DML) writing to a table simultaneously. Because mutating DML is already capped by its 20-job queue limit, this 403 quota error most commonly occurs when you submit too many concurrent `INSERT` queries against a single table. To address this error, do the following:

- *Increase Reservation Slots* : Increase the number of slots in your reservation to help jobs complete faster and reduce job concurrency. This reduces the number of pending jobs in the queue and helps avoid reaching the limit.
- *Optimize Workflow Orchestration* : Limit the number of concurrent DML tasks in your orchestration tool to avoid exceeding table-level concurrency limits (including high-frequency `INSERT` queries targeting the same table).
- *Batch DML Operations* : Combine multiple smaller DML statements into fewer, larger statements to reduce the total number of jobs queued against the table.

## Too many nested views or persistent user-defined functions

Error string: `Too many nested views/persistent user-defined functions or possible circular reference of views/persistent user-defined functions referenced in query. Only 16 levels of nested views/persistent user-defined functions are allowed.`

This HTTP `400 Bad Request` error ( `reason: invalidQuery` ) occurs when a query or a view creation references a chain of views or persistent user-defined functions (UDFs) that exceeds the maximum supported nesting depth of 16 levels, or when a query references views or UDFs that reference each other in a circular dependency loop (for example, `view_a` queries `view_b` , which queries `view_a` ). For details on view and routine limits, see [View limits](https://docs.cloud.google.com/bigquery/quotas#view_limits) and [UDF limits](https://docs.cloud.google.com/bigquery/quotas#udf_limits) . For errors caused by exceeding the 15-level nesting limit on `STRUCT` ( `RECORD` ) columns, load files, or nested routine argument and return types, see [Troubleshoot schema, file, and routine nesting limit errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-schemas#ts-schema-nested-too-deeply) .

You can create views nested up to 16 levels, but queries can only reference views nested up to 15 levels.

This limit cannot be increased. To resolve this error, do the following:

- **Check for circular references.** Inspect the definitions of the views and persistent UDFs in your query chain to verify that no view or function directly or indirectly references itself.
- **Consolidate nested views.** Refactor chains of nested views by combining intermediate logic into common table expressions ( `WITH` clauses) within a single view or query.
- **Materialize intermediate layers.** Replace intermediate layers in a deep view hierarchy with scheduled queries that write to physical tables, or use [materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro) where supported.

## Transaction aborted due to concurrent update

Error string: `Transaction is aborted due to concurrent update against table [table_name]`

This error can occur when two different mutating DML statements attempt to concurrently update the same table. For example, suppose you start a [transaction](https://docs.cloud.google.com/bigquery/docs/transactions) in a session that contains a mutating DML statement followed by an error. If there is no exception handler, then BigQuery automatically rolls back the transaction when the session ends, which takes up to 24 hours. During this time, other attempts to run a mutating DML statement on the table fail.

To address this error, [list your active sessions](https://docs.cloud.google.com/bigquery/docs/sessions#list-sessions) and check whether any of them contains a query job with status `ERROR` that ran a mutating DML statement on the table. Roll back the uncommitted transaction by running `ROLLBACK TRANSACTION;` in that session, or [terminate that session](https://docs.cloud.google.com/bigquery/docs/sessions#terminate-session) by running `CALL BQ.ABORT_SESSION( `` SESSION_ID `` );` . To prevent failed multi-statement transactions from holding table locks until the session expires, include an `EXCEPTION WHEN ERROR THEN ROLLBACK TRANSACTION;` handler in your [multi-statement transactions](https://docs.cloud.google.com/bigquery/docs/transactions#transaction_scope) .

## Error 412: The job references a table that belongs to a failover dataset

Error string: `Error 412: The job references a table that belongs to a failover dataset in the ... region (PROJECT_ID:DATASET_ID). However, only jobs that run on a reservation with the "ENTERPRISE_PLUS" edition can modify or write to failover datasets. Please also make sure that the job that is writing to the failover dataset is running in the current primary location.`

This means that either the job wasn't run under a BigQuery Enterprise Plus edition, or the job ran in a region other than the primary location of the failover dataset. See [managed disaster recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery) for more details.

## Error loading view when using cached results

Error string: `BigQuery data export: There was an error loading this view. IAM setPolicy failed for Dataset <PROJECT_ID>. One or more users named in the policy do not belong to a permitted customer.`

This error indicates that your Google Workspace customer ID(s) haven't been granted access in your organization policy constraint. For information on using the `iam.allowedPolicyMemberDomains` constraint, see [Use the `iam.allowedPolicyMemberDomains` constraint to implement domain restricted sharing](https://docs.cloud.google.com/organization-policy/restrict-domains#predefined-constraint) .

## Legacy SQL errors

The following errors can arise when using legacy SQL.

### `Cannot be queried with legacy SQL`

Error string: `cannot be queried with legacy SQL. Please consider switching to standard SQL`

This error can occur in one of two scenarios:

- The query was written in standard SQL, but the option to explicitly use legacy SQL was provisioned. Make sure to run your query using standard SQL by following the [public documentation](https://docs.cloud.google.com/bigquery/docs/introduction-sql#bigquery-sql-dialects) , for example, by supplying `--use_legacy_sql=false` using the bq command-line tool.

- You are attempting to query a table with collation using legacy SQL, which is [not supported](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/collation-concepts) .

### Tables with renamed columns cannot be queried with legacy SQL

Error string: `Table project:dataset.table with renamed columns cannot be queried with legacy SQL. Please consider switching to standard SQL or dropping column my_column`

This error occurs if you query a table with a renamed column using legacy SQL. Use [standard SQL](https://docs.cloud.google.com/bigquery/docs/introduction-sql#bigquery-sql-dialects) instead.

## User does not have permission

Error strings:

- `Access Denied: Project [project_id]: User does not have bigquery.jobs.create permission in project [project_id].`
- `User does not have permission to query table project-id:dataset.table.`
- `Access Denied: User does not have permission to query table or perhaps it does not exist.`

These errors can occur when you run a query without the `bigquery.jobs.create` permission on the project from which you are running the query, regardless of your permissions on the project that contains the data.

You may also receive these errors if your service account, user, or group doesn't have the `bigquery.tables.getData` permission on all tables and views that your query references. For more information about the permissions required for running a query, see [Required roles](https://docs.cloud.google.com/bigquery/docs/running-queries#required_permissions) .

These errors can also occur if the table does not exist in the queried region, such as `asia-south1` . You can verify the region by examining the [dataset location](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_location) .

When addressing these errors, consider the following:

- *Service accounts* : Service accounts must have the `bigquery.jobs.create` permission on the project from which they run, and they must have `bigquery.tables.getData` permission on all tables and views that are referenced by the query.

- *Custom roles* : Custom IAM roles must have the `bigquery.jobs.create` permission explicitly included in the relevant role, and they must have `bigquery.tables.getData` permission on all tables and views that are referenced by the query.

- *Shared datasets* : When working with shared datasets in a separate project, you might still need the `bigquery.jobs.create` permission in the project to run queries or jobs in that dataset.

To give permission to access a table or view, see [Grant access to a table or view](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam#grant_access_to_a_table_or_view) .

> **Note:** If the user account or service account is impacted by a deny policy, you may receive an `Access denied` error even if the account has the correct permissions. For more information, see [Deny policies](https://docs.cloud.google.com/iam/docs/deny-overview) .

### Permission `bigquery.reservations.use` denied on reservation

Error string:

- `Access Denied: Reservation projects/project/locations/region/reservations/reservation_name: Permission bigquery.reservations.use denied on reservation projects/project/locations/region/reservations/reservation_name (or it may not exist)`

This error occurs when a query is assigned to run in a specific reservation using the `SET @@reservation` statement and the user or service account is missing the `bigquery.reservations.use` permission. You can inspect the failure in Cloud Logging or the BigQuery jobs page to identify which principal tried to perform this operation.

If you use [VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/vpc-sc) and overriding a reservation fails with a service perimeter violation, verify that the administration project is in the same perimeter as the query and data projects. Otherwise, for ingress and egress rules that target the administration project, allow all methods ( `method: '*'` ) on the `bigquery.googleapis.com` service in `operations` -based rules, or use [IAM roles in ingress and egress rules](https://docs.cloud.google.com/vpc-service-controls/docs/configure-iam-roles) ( `roles:` ) with a role that includes the `bigquery.reservations.use` permission (subject to the documented [limitations](https://docs.cloud.google.com/vpc-service-controls/docs/configure-iam-roles#limitations) ). Because `roles:` allows all supported permissions in the specified role across all services (not only `bigquery.googleapis.com` ) and no minimal predefined role exists for `bigquery.reservations.use` , use an organization-level custom role containing only `bigquery.reservations.use` when least privilege is required. Egress rules on the administration project's perimeter that target query or data projects can restrict query and data permissions without allowing all methods. For more information, see [VPC Service Controls considerations](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#reservation-override-vpc-sc) .

### Other `Access Denied` errors

Error strings:

- `Access Denied: Dataset project_id:dataset_id: Permission bigquery.datasets.get denied on dataset project_id:dataset_id (or it may not exist).`
- `Access Denied: Dataset project_id:dataset_id: Permission bigquery.datasets.update denied on dataset project_id:dataset_id (or it may not exist).`
- `Access Denied: BigQuery BigQuery: User does not have permission to access data protected by policy tag`

To troubleshoot general `Access Denied` errors in BigQuery, use [Policy Analyzer](https://docs.cloud.google.com/policy-intelligence/docs/analyze-iam-policies) to [determine what access a principal has on a resource](https://docs.cloud.google.com/policy-intelligence/docs/analyze-iam-policies#access-query) .

In Policy Analyzer, provide the BigQuery resource that you're trying to access (for example, `//bigquery.googleapis.com/projects/YOUR_PROJECT/datasets/YOUR_DATASET/tables/YOUR_TABLE` ) and the email of the user or service account that's getting the `Access Denied` error as the principal. The analysis shows the principal permissions on the resource, which you can compare with the missing permissions in the error message.

## Destination encryption not supported for scripts

Error string: `configuration.query.destinationEncryptionConfiguration cannot be set for scripts`

This error occurs when attempting to set the destination encryption configuration for a BigQuery script job, which is [not supported](https://docs.cloud.google.com/bigquery/docs/customer-managed-encryption#script-limitations) .

## Access denied by organization policy

Error string: `IAM setPolicy failed for Dataset `` DATASET `` : Operation denied by org policy on resource.`

This error occurs when an organizational policy prevents the principal from querying a BigQuery resource. The [Organization Policy Service](https://docs.cloud.google.com/resource-manager/docs/organization-policy/overview) lets you enforce constraints on [supported resources](https://docs.cloud.google.com/resource-manager/docs/organization-policy/org-policy-constraints) across your organization hierarchy.

If the principal should have access to the resource, you'll need to use the available [VPC troubleshooting tools](https://docs.cloud.google.com/vpc/docs/troubleshooting-policy-and-access-problems#troubleshooting_tools) to diagnose the issue with your organization policy.

## Resources exceeded issues

The following issues result when BigQuery has insufficient resources to complete your query.

### Query exceeds CPU resources

Error string: `Query exceeded resource limits. This query used `` CPU_SECONDS_USED `` CPU seconds but would charge only `` ANALYSIS_MEGABYTES_BILLED `` M Analysis bytes. This exceeds the ratio supported by the on-demand pricing model. Please consider moving this workload to a capacity-based pricing model, which does not have this limit. `` CPU_SECONDS_USED `` CPU seconds were used, and this query must use less than `` CPU_SECONDS_LIMIT `` CPU seconds.`

This error ( `billingTierLimitExceeded` ) occurs when a query using on-demand pricing exceeds the [maximum CPU usage per scanned data limit](https://docs.cloud.google.com/bigquery/quotas#max_cpu_usage_on-demand) of approximately 256 CPU seconds per MiB of scanned data. This happens when an on-demand query performs CPU-intensive operations—such as unconstrained `CROSS JOIN` operations, inexact join conditions, complex regular expressions, unpartitioned analytic window functions, or computationally heavy JavaScript UDFs—over a relatively small amount of scanned data.

To resolve this error, do one of the following:

- **Optimize the query.** Refactor your SQL to reduce compute overhead relative to scanned data, such as by removing unintended Cartesian products ( `CROSS JOIN` operations without filtering), replacing inexact join predicates, simplifying complex regular expressions, adding `PARTITION BY` clauses to window functions over large unpartitioned windows, or optimizing JavaScript UDFs. For more information, see [Avoid anti-SQL patterns](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute#avoid-anti-sql-patterns) , [Introduction to optimizing query performance](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-overview) , and [Troubleshoot resources exceeded issues](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-resources-exceeded) .
- **Switch to capacity-based pricing.** Run the workload using [capacity-based (slots) pricing](https://docs.cloud.google.com/bigquery/docs/reservations-intro) . In capacity-based pricing, queries aren't subject to the on-demand CPU-to-byte ratio limit.

### Query exceeds memory resources

Error string: `Resources exceeded during query execution: The query could not be executed in the allotted memory`

For [`SELECT` statements](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#select_list) , this error occurs when the query uses too many resources. To address this error, see [Troubleshoot resources exceeded issues](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-resources-exceeded) .

### Out of stack space

Error string: `Out of stack space due to deeply nested query expression during query resolution.`

This error can occur when a query contains too many nested function calls. Sometimes, parts of a query are translated to function calls during parsing. For example, an expression with repeated [concatenation operators](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/operators#concatenation_operator) , such as `A || B || C || ...` , becomes `CONCAT(A, CONCAT(B, CONCAT(C, ...)))` .

To address this error, rewrite your query to reduce the amount of nesting.

### Resources exceeded during query execution

Error string: `Resources exceeded during query execution: The query could not be executed in the allotted memory. Peak usage: [percentage]% of limit. Top memory consumer(s): ORDER BY operations.`

This can happen with `ORDER BY ... LIMIT ... OFFSET ...` queries. Due to implementation details, the sorting might occur on a single compute unit, which can run out of memory if it needs to process too many rows before the `LIMIT` and `OFFSET` are applied, particularly with a large `OFFSET` .

To address this error, avoid large `OFFSET` values in `ORDER BY` ... `LIMIT` queries. Alternatively, use the scalable `ROW_NUMBER()` window function to assign ranks based on the chosen order, and then filter these ranks in a `WHERE` clause. For example:

```sql
SELECT ...
FROM (
  SELECT ROW_NUMBER() OVER (ORDER BY ...) AS rn
  FROM ...
)
WHERE rn > @start_index AND rn <= @page_size + @start_index  -- note that row_number() starts with 1
```

### TensorFlow worker out of memory

Error string: `Resources exceeded during query execution: TENSORFLOW worker out of memory` .

Models that exceed the memory limit (typically 250 MB), particularly when using resource-intensive functions like `ML.EXPLAIN_PREDICT` , can trigger this error.

To address this error, do the following:

1.  *Use Gemini Enterprise Agent Platform remote models* : For models that exceed memory limits, deploy your model to Agent Platform using the Vertex AI SDK for Python steps to [deploy a model](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/predictions/deploy-model-api) , and then access it using [remote models](https://docs.cloud.google.com/bigquery/docs/bigquery-ml-remote-model-tutorial) . This offloads the memory requirements to dedicated Agent Platform infrastructure.

2.  *Optimize the model* : Reduce the model's RAM footprint by using architecture simplification, quantization, or pruning.

3.  *Use less intensive functions* : If the error occurs during an `ML.EXPLAIN_PREDICT` call, try running the job with `ML.PREDICT` to determine if the model can execute without the extra overhead of explainability features.

4.  *Analyze input data size* : Large individual rows can contribute to memory exhaustion. Check the size of your largest rows using:

    ```sql
    SELECT BYTE_LENGTH(TO_JSON_STRING(t)) AS row_size
    FROM your_table AS t
    ORDER BY row_size DESC
    LIMIT 10
    ```

### Query exceeds shuffle resources

Error string: `Resources exceeded during query execution: Your project or organization exceeded the maximum disk and memory limit available for shuffle operations`

This error occurs when a query can't access sufficient shuffle resources.

To address this error, provision more slots or reduce the amount of data processed by the query. For more information about ways to do this, see [Insufficient shuffle quota](https://docs.cloud.google.com/bigquery/docs/query-insights#insufficient_shuffle_quota) .

If you are using the [on-demand](https://cloud.google.com/bigquery/pricing#on_demand_pricing) pricing model, you are limited to a [maximum of 2,000 slots](https://docs.cloud.google.com/bigquery/quotas#query_jobs) . To increase the number of slots, you must change to a [capacity-based](https://cloud.google.com/bigquery/pricing#capacity_compute_analysis_pricing) pricing model.

For additional information on how to resolve these issues, see [Troubleshoot resources exceeded issues](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-resources-exceeded) .

### Query is too complex

Error strings:

- `Resources exceeded during query execution: Not enough resources for query planning - too many subqueries or query is too complex.`
- `Resources exceeded during query execution: Not enough resources for query planning - too many fields accessed or query is too complex.`
- `Resources exceeded during query execution: Not enough resources for query planning - query is too complex.`
- `Resources exceeded during query execution: The query is too complex.`

This error occurs when a query is too complex after views, `WITH` clauses, and SQL user-defined functions (UDFs) are expanded during query planning. The primary causes of complexity are:

- `WITH` clauses that are deeply nested or used repeatedly.
- Views that are deeply nested or used repeatedly.
- Repeated use of the [`UNION ALL` operator](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#union_example) .
- Complex [SQL UDFs](https://docs.cloud.google.com/bigquery/docs/user-defined-functions#sql-udf-structure) or wide referenced tables where many columns have been added.

To address this error, try the following options:

- Split the query into multiple queries, then use [procedural language](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language) to run those queries in a sequence with shared state.
- Use temporary tables instead of `WITH` clauses or deeply nested views. See [Avoid multiple evaluations of the same CTEs](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute#avoid_multiple_evaluations_of_the_same_ctes) .
- Rewrite your query to reduce the number of referenced objects, columns, and comparisons.

You can proactively monitor queries that are approaching the complexity limit by using the `query_info.resource_warning` field in the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) . The following example returns queries with high resource usage for the last three days:

```googlesql
SELECT
  ANY_VALUE(query) AS query,
  MAX(query_info.resource_warning) AS resource_warning
FROM
  <your_project_id>.`region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 3 DAY)
  AND query_info.resource_warning IS NOT NULL
GROUP BY
  query_info.query_hashes.normalized_literals
LIMIT
  1000
```

For additional information on how to resolve these issues, see [Troubleshoot resources exceeded issues](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-resources-exceeded) .

### Troubleshoot resources exceeded issues

**For query jobs** :

To optimize your queries, try the following steps:

- Try removing an `ORDER BY` clause (especially inside subqueries or `WITH` clauses), add a `LIMIT` clause, or paginate with `ROW_NUMBER() OVER (ORDER BY ...)` instead of a large `OFFSET` when `Top memory consumer(s): ORDER BY operations` is reported. See [Query exceeds memory resources](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#query_not_executed) .
- If your query fails with `Top memory consumer(s): sort operations used for analytic OVER() clauses` or `analytic OVER() clauses` , rewrite the query to reduce the amount of data in each window partition (add or refine the `PARTITION BY` key), or replace `RANGE BETWEEN` with a bounded `ROWS BETWEEN` window frame when applicable.
- If your query uses `JOIN` (or fails with `Top memory consumer(s): JOIN operations` ), ensure that the larger table is on the left side of the clause and that your data does not contain duplicate join keys. If a `CROSS JOIN` followed by `GROUP BY` exceeds memory, save the intermediate result of the `CROSS JOIN` to a temporary table before running `GROUP BY` .
- If a mutating DML statement fails with `Top memory consumer(s): sort operation used for table update (UPDATE/DELETE/MERGE)` , split the `UPDATE` or `MERGE` statement to update fewer rows or columns at a time (or replace a `MERGE` that uses `ON FALSE` with an `INSERT` and `DELETE` inside a [multi-statement transaction](https://docs.cloud.google.com/bigquery/docs/transactions) ).
- If your query fails with `Top memory consumer(s): query parsing and optimization` , store large hardcoded literal lists in a temporary table instead of inline in the query text, or split the query into smaller queries.
- If your query fails with `UDF out of memory` or `Top memory consumer(s): non-SQL user-defined functions` , avoid accumulating excessive local state in JavaScript UDFs, process input data in smaller chunks, or rewrite the UDF using [SQL UDFs](https://docs.cloud.google.com/bigquery/docs/user-defined-functions#sql-udf-structure) or built-in GoogleSQL functions. See [Best practices for JavaScript UDFs](https://docs.cloud.google.com/bigquery/docs/user-defined-functions#best-practices-for-javascript-udfs) .
- If your query uses `FLATTEN` , determine if it's necessary for your use case. For more information, see [nested and repeated data](https://docs.cloud.google.com/bigquery/docs/data#nested) .
- If your query uses `EXACT_COUNT_DISTINCT` , consider using [`COUNT(DISTINCT)`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#count) instead.
- If your query uses `COUNT(DISTINCT <value>, <n>)` with a large `<n>` value, consider using `GROUP BY` instead. For more information, see [`COUNT(DISTINCT)`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#count) .
- If your query uses `UNIQUE` , consider using `GROUP BY` instead, or a [window function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/window-function-calls) inside of a subselect.
- If your query materializes many rows using a `LIMIT` clause, consider filtering on another column, for example `ROW_NUMBER()` , or removing the `LIMIT` clause altogether to allow write parallelization.
- If your query used deeply nested views and a `WITH` clause, this can cause an exponential growth in complexity, thereby reaching the limits.
- Use temporary tables instead of `WITH` clauses. A `WITH` clause might have to be recalculated several times, which can make the query complex and therefore slow. Persisting intermediate results in temporary tables instead reduces complexity.
- Avoid using `UNION ALL` queries.
- If your query uses `MATCH_RECOGNIZE` , modify the [`PARTITION BY` clause](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#match_recognize_partition_by) to reduce the size of the partitions, or add a `PARTITION BY` clause if one doesn't exist.
- If your job fails with the `Table `` TABLE_NAME `` will have `` N `` partitions when the job finishes, exceeding limit 10000` error, then completing the job exceeds the destination table's [10,000-partition limit](https://docs.cloud.google.com/bigquery/quotas#partitioned_tables) . If a copy job with multiple source tables fails with the `COUNT `` partitions will be copied to the table `` TABLE_NAME `` , which exceeds the limit 10000 for number of partitions in the table` error, then the source tables contain more than 10,000 distinct partitions. Check the table's partition count in [`INFORMATION_SCHEMA.PARTITIONS`](https://docs.cloud.google.com/bigquery/docs/information-schema-partitions) , configure a [partition expiration](https://docs.cloud.google.com/bigquery/docs/managing-partitioned-tables#partition-expiration) , explicitly delete unnecessary partitions, or use coarser partitioning, such as monthly instead of daily, with [clustering](https://docs.cloud.google.com/bigquery/docs/clustered-tables) . Recently expired partitions can take time to be reflected in the partition count unless you explicitly delete them. If your query fails with the `Too many partitions produced by query, allowed `` LIMIT `` , query produces at least `` COUNT `` partitions` error, see [Feature and architectural restrictions](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-invalid-query-restrictions) .
- If your job fails with the `Too many output columns` error, select only required columns instead of using `SELECT *` , or reduce the number of output columns and nested fields in the result. Wide or deeply nested results can exceed the memory budget for writing the output even under the [10,000-column limit](https://docs.cloud.google.com/bigquery/quotas#max_columns_per_table) .
- If your job fails with the `Cloud KMS Error: Project ' `` PROJECT_NUMBER `` ' exceeded limit for metric `` METRIC_NAME` error, such as for `cloudkms.googleapis.com/hsm_symmetric_requests` , when accessing tables protected by [customer-managed encryption keys (CMEK)](https://docs.cloud.google.com/bigquery/docs/customer-managed-encryption) , then the job exceeded a Cloud Key Management Service (Cloud KMS) rate limit. Stagger or reduce concurrent queries against CMEK-encrypted tables, or request a [Cloud KMS quota increase](https://docs.cloud.google.com/kms/quotas#error) for the metric named in the error message.
- If your job fails with the `Streaming read system resources exceeded, table: `` TABLE_NAME` error, retry the query using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#exponential-retry) .
- If a [global query](https://docs.cloud.google.com/bigquery/docs/global-queries) fails with the `Global query response is too large. Query returned more than `` BYTES `` bytes. Consider editing your query to return smaller results.` error, then a remote cross-region subquery exceeded the cross-region data transfer limit. Add `WHERE` filters and select only required columns on the remote tables to reduce the subquery result size transferred across regions. You can also create a view in the remote region to encapsulate complex expressions or return needed `STRUCT` fields as individual columns without `STRUCT` types so filters can push down. Alternatively, split the query into smaller queries over narrower filter ranges.
- If your job fails with `Too many DML statements outstanding against table `` TABLE_NAME `` , limit is 20` , group multiple smaller `UPDATE` , `DELETE` , or `MERGE` statements into fewer, larger jobs, or partition and cluster the target table. See [Too many DML statements](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#too_many_DML) and [Too many DML statements outstanding against table](https://docs.cloud.google.com/bigquery/docs/troubleshoot-quotas#ts-too-many-dml-statements-against-table-quota) .
- If your job fails with `All our servers are busy processing data transferred between regions. Please try again shortly.` , retry the query or reduce the concurrent rate of cross-cloud ( `BigQuery Omni` ) join, `CREATE TABLE AS SELECT` , `INSERT INTO SELECT` , or `LOAD DATA` queries (or [contact Support](https://docs.cloud.google.com/bigquery/docs/getting-support) to request a higher cross-region transfer query rate limit). See [BigQuery Omni join limitations](https://docs.cloud.google.com/bigquery/docs/biglake-intro#cross-cloud_join_limitations) and [Load data using a cross-cloud transfer](https://docs.cloud.google.com/bigquery/docs/load-data-using-cross-cloud-transfer) .
- If your job fails with `Google Sheets service overloaded for spreadsheet id: `` SPREADSHEET_ID` , retry transient Google Sheets overload, or copy the spreadsheet data into a permanent [BigQuery table](https://docs.cloud.google.com/bigquery/docs/writing-results#permanent-table) (and restructure views or stagger [scheduled queries](https://docs.cloud.google.com/bigquery/docs/scheduling-queries) to reduce concurrent reads to the same spreadsheet).
- If a BigQuery Omni query fails with `Response too large. Query returned `` ACTUAL_MB `` MB, and limit is `` LIMIT_MB `` MB.` , the query output exceeded the [BigQuery Omni maximum query result size](https://docs.cloud.google.com/bigquery/quotas#max_result_size_query_omni) or [cross-cloud transfer limit](https://docs.cloud.google.com/bigquery/docs/load-data-using-cross-cloud-transfer#filter-data) . Filter or aggregate your query to return smaller results, or use the [`EXPORT DATA` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements) to export large results directly to external storage instead of a destination table.

For more information, see the following resources:

- [Optimize query computation](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute) .
- [Get more details about the resource warning](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs#get_details_about_a_resource_warning)
- [Monitor health, resource utilization, and jobs](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts)

**For load jobs** :

If you are loading Avro or Parquet files, reduce the row size in the files. Check for specific size restrictions for the file format that you are loading:

- [Avro input file requirements](https://docs.cloud.google.com/bigquery/docs/loading-data-cloud-storage-avro#input_file_requirements)
- [Parquet input file requirements](https://docs.cloud.google.com/bigquery/docs/loading-data-cloud-storage-parquet#input_file_requirements)

If you get this error when loading ORC files, [contact Support](https://docs.cloud.google.com/support) .

**For Storage API:**

Error string: `Stream memory usage exceeded`

During a Storage Read API `ReadRows` call, some streams with high memory usage might get a `RESOURCE_EXHAUSTED` error with this message. This can happen when reading from wide tables or tables with a complex schema. As a resolution, reduce the result row size by selecting fewer columns to read (using the [`selected_fields` parameter](https://docs.cloud.google.com/bigquery/docs/reference/storage/rpc/google.cloud.bigquery.storage.v1#tablereadoptions) ), or by simplifying the table schema.

## Troubleshoot connectivity problems

The following sections describe how to troubleshoot connectivity issues when trying to interact with BigQuery:

### Allowlist Google DNS

Use the [Google IP Dig tool](https://toolbox.googleapps.com/apps/dig/#A/) to resolve the BigQuery DNS endpoint `bigquery.googleapis.com` to a single 'A' record IP. Make sure this IP is not blocked in your firewall settings.

In general we recommend allowlisting Google DNS names. The IP ranges shared in the <https://www.gstatic.com/ipranges/goog.json> and <https://www.gstatic.com/ipranges/cloud.json> files change often; therefore, we recommend allowlisting Google DNS names instead. Here is a list of common DNS names we recommend to add to the allowlist:

- `*.1e100.net`
- `*.google.com`
- `*.gstatic.com`
- `*.googleapis.com`
- `*.googleusercontent.com`
- `*.appspot.com`
- `*.gvt1.com`

### Identify the proxy or firewall dropping packets

To identify all packet hops between the client and the Google Front End (GFE) run a [`traceroute`](https://en.wikipedia.org/wiki/Traceroute) command on your client machine that could highlight the server that is dropping packets directed towards the GFE. Here is a sample `traceroute` command:

```
traceroute -T -p 443 bigquery.googleapis.com
```

It is also possible to identify packet hops for specific GFE IP addresses if the problem is related to a particular IP address:

```
traceroute -T -p 443 142.250.178.138
```

If there's a Google-side timeout issue, you'll see the request make it all the way to the GFE.

If you see that the packets never reach the GFE, reach out to your network administrator to resolve this problem.

### Generate a PCAP file and analyze your firewall or proxy

Generate a packet capture file (PCAP) and analyze the file to make sure the firewall or proxy is not filtering out packets to Google IPs and is allowing packets to reach the GFE.

Here is a sample command that can be run with the [`tcpdump`](https://www.tcpdump.org/) tool:

```
tcpdump -s 0 -w debug.pcap -K -n host bigquery.googleapis.com
```

### Set up retries for intermittent connectivity problems

There are situations in which GFE load balancers might drop connections from a client IP - for example, if it detects DDoS traffic patterns, or if the load balancer instance is being scaled down which may result in the endpoint IP being recycled. If the GFE load balancers drop the connection, the client needs to catch the timed-out request and retry the request to the DNS endpoint. Ensure that you don't use the same IP address until the request eventually succeeds, because the IP address may have changed.

If you've identified an issue with consistent Google-side timeouts where retries don't help, [contact Cloud Customer Care](https://docs.cloud.google.com/support) and make sure to include a fresh PCAP file generated by running a packet capturing tool like [tcpdump](https://www.tcpdump.org/) .

## Troubleshoot API and query job errors

The following sections provide troubleshooting instructions for API and query job errors returned by BigQuery.

### Troubleshoot `backendError` errors

The `backendError` error (HTTP `500` , `502` , `503` , or `504` ) indicates that the service is temporarily unavailable due to a service demand surge (load shedding), intermittent network connectivity issues, internal resource exhaustion, or a transient backend component issue.

To resolve this error:

- **Retry `jobs.get` and `jobs.insert` calls:** Retry the request using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) :
  - **`jobs.get` calls:** If you receive a `503` error when polling `jobs.get` , wait a few seconds and poll again. If `jobs.get` returns a completed job resource whose error object contains `backendError` , the job failed and you can retry the job with a **new `jobId`** without affecting data consistency (calling `jobs.getQueryResults` again on the failed `jobId` returns the same error).
  - **`jobs.insert` calls:** If you receive this error when calling `jobs.insert` , it's unclear whether the job succeeded. Inspect existing jobs before resubmitting, or retry the job using a unique `jobId` .
- **Calculate error rate and escalate to Cloud Customer Care:** If intermittent errors persist across requests, calculate the overall rate of failing requests and percentage of uptime over the last 30 days using [Cloud Logging](https://docs.cloud.google.com/logging/docs/view/logging-query-language) or [Cloud Monitoring](https://docs.cloud.google.com/apis/docs/monitoring) and compare them to the [BigQuery SLA](https://cloud.google.com/bigquery/sla) . If your 30-day uptime is below the SLA, [contact Cloud Customer Care](https://cloud.google.com/support) with your observed error rate and uptime calculations. If a specific request or job persistently fails with a `5xx` error across exponential backoff retries on multiple workflow restart attempts, [contact Cloud Customer Care](https://cloud.google.com/support) with the affected job IDs regardless of your overall error rate, and communicate the [business impact](https://docs.cloud.google.com/support/docs/customer-care-procedures#support_case_priority) .

### Troubleshoot `internalError` errors

The `internalError` error (HTTP `500` ) returns when an internal error occurs within BigQuery.

To resolve this error:

1.  Wait according to the backoff requirements described in the [BigQuery Service Level Agreement (SLA)](https://cloud.google.com/bigquery/sla) , and then retry the operation using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) .
2.  Reduce the frequency of transient internal errors by using [Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro) for dedicated slot capacity.
3.  If the error persists after retrying, [contact Cloud Customer Care](https://cloud.google.com/support) or [file a bug](https://issuetracker.google.com/issues/new?component=187149&template=0) using the BigQuery issue tracker.

### Troubleshoot `jobBackendError` and `jobInternalError` errors

Error strings:

- `The job encountered an error during execution. Retrying the job may solve the problem.` ( `reason: jobBackendError` )
- `The job encountered an internal error during execution and was unable to complete.` ( `reason: jobInternalError` )

These HTTP `400 Bad Request` errors occur when a job is created, and then fails during execution with a `backendError` or `internalError` . When you call `jobs.query` or `jobs.getQueryResults` to retrieve results from that failed job, BigQuery returns HTTP `400` with `jobBackendError` or `jobInternalError` (whereas polling `jobs.get` returns the job resource with `status.errorResult.reason` set to `backendError` or `internalError` ).

To resolve these errors:

- Retry the job with a **new `jobId`** using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) . Calling `jobs.getQueryResults` again on the failed `jobId` returns the same error.
- Ensure your client retry policy handles HTTP `400` responses with `jobBackendError` or `jobInternalError` , because retry logic that checks only for `5xx` status codes doesn't retry them.
- If the error persists across retries, [contact Cloud Customer Care](https://cloud.google.com/support) with the affected job IDs.

### Troubleshoot invalid input and schema errors

The `invalid` error (HTTP `400` ) returns when there is invalid input other than an invalid query, such as missing required fields, an incompatible table schema, or a deleted destination table (invalid queries return an `invalidQuery` error). Match your error message to the corresponding troubleshooting section:

- **Missing required parameters ( `Required parameter is missing` )** : See [Required parameter is missing](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-required-parameter-missing) .
- **Schema mismatch ( `Provided Schema does not match Table` )** : See [Troubleshoot schema mismatch errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-schemas#ts-schema-mismatch) .
- **Nesting limit exceeded ( `Schema nested too deeply` )** : See [Troubleshoot schema, file, and routine nesting limit errors](https://docs.cloud.google.com/bigquery/docs/troubleshoot-schemas#ts-schema-nested-too-deeply) .
- **Destination table deleted or expired ( `Destination deleted/expired during operation` )** : See [Destination table deleted or expired](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#ts-destination-deleted) .

### Job execution was canceled

Error string: `Job execution was cancelled: `` DETAILS`

The `stopped` error occurs when a job is canceled, either because a caller explicitly canceled the job or because the job exceeded a configured execution or queue timeout. When you poll a canceled job using `jobs.get` , BigQuery returns HTTP `200 OK` with `reason: stopped` in `status.errorResult` . When a synchronous request is canceled, BigQuery returns HTTP `499` ( `CANCELLED` ).

Use the error message to identify the subtype:

- **Execution timeout ( `Job timed out after `` DURATION` ):** The job exceeded its configured execution timeout. Increase `configuration.jobTimeoutMs` in the job configuration or `default_query_job_timeout_ms` in your [default configuration](https://docs.cloud.google.com/bigquery/docs/default-configuration) , or optimize the query to finish faster. For multi-statement queries, this limit applies to the cumulative runtime across all statements.
- **Queue timeout ( `Job timed out in the queue after `` DURATION` ):** The job waited in the query queue longer than the configured queue timeout. Increase `default_interactive_query_queue_timeout_ms` or `default_batch_query_queue_timeout_ms` using `ALTER PROJECT` or `ALTER ORGANIZATION SET OPTIONS` (see [Control queue timeout](https://docs.cloud.google.com/bigquery/docs/query-queues#control_queue_timeout) ), increase `configuration.jobTimeoutMs` , or reduce query concurrency.
- **Explicit cancellation ( `User requested cancellation` ):** A user, service account, or orchestrator canceled the job. Inspect [BigQuery audit logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs) in Cloud Logging ( `protoPayload.methodName="jobservice.cancel"` or `"google.cloud.bigquery.v2.JobService.CancelJob"` ) to identify the caller that invoked `jobs.cancel` . For general job management, see [Manage jobs](https://docs.cloud.google.com/bigquery/docs/managing-jobs) .

### Request precondition failed

The `preconditionFailed` error (HTTP `400` or `412` ) occurs when a request precondition isn't met. Use the error message to identify the subtype:

- **ETag mismatch during metadata update ( `Resource `` RESOURCE `` did not meet condition `` CONDITION` ):** Retrieve the current resource metadata (for example, using `tables.get` or `datasets.get` ) to obtain the current `etag` value before retrying with the `If-Match` header.
- **CMEK required by organization policy ( `Your administrator requires that you specify an encryption key for queries in project `` PROJECT_ID` ):** Specify a Cloud Key Management Service key for the query job ( `configuration.query.destinationEncryptionConfiguration.kmsKeyName` or `bq query --destination_kms_key` ) or configure a default Cloud KMS key on the dataset or project, and verify that the BigQuery service account has the `roles/cloudkms.cryptoKeyEncrypterDecrypter` role. See [Require CMEKs for all resources](https://docs.cloud.google.com/bigquery/docs/customer-managed-encryption#services_constraint) .
- **Edition restriction ( `disallowed in STANDARD edition` or `cannot be used with STANDARD Edition` ):** Run the job in a project assigned to an Enterprise or Enterprise Plus reservation, or use on-demand pricing. See [Introduction to BigQuery editions](https://docs.cloud.google.com/bigquery/docs/editions-intro) .
- **Failover dataset write ( `The job references a table that belongs to a failover dataset` ):** Run jobs that write to a failover dataset on an Enterprise Plus reservation in the dataset's primary location. Load and extract jobs require a `PIPELINE` reservation assignment. See [Error 412: The job references a table that belongs to a failover dataset](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#failover_dataset_write_error) .
- **Materialized view over a CDC base table with pending upserts ( `MV `` has a base table `` TABLE `` with upsert data that wait to be applied. Please wait a few minutes and try again.` ):** Wait a few minutes for background change data capture (CDC) upsert updates to apply on the base table, and then retry the query.

### Resource is still in use

Error string: `RESOURCE_TYPE `` `` RESOURCE_ID `` is still in use`

This HTTP `400 Bad Request` error ( `reason: resourceInUse` ) occurs when you try to delete a dataset that still contains resources or a job that is still pending or running:

- **Deleting a non-empty dataset ( `Dataset `` DATASET_ID `` is still in use` ):** Empty the dataset before deleting it, or delete the dataset and all of its contents by running `DROP SCHEMA IF EXISTS `` DATASET_NAME `` CASCADE` in GoogleSQL, running `bq rm -r -f -d `` PROJECT_ID `` : `` DATASET_ID` in the bq command-line tool, or setting `deleteContents=true` in the `datasets.delete` API call. See [Delete datasets](https://docs.cloud.google.com/bigquery/docs/managing-datasets#delete-datasets) .
- **Deleting an active job ( `Job `` JOB_ID `` is still in use` ):** Wait for the job to finish (or cancel it first using `jobs.cancel` or `bq cancel` ) before calling `jobs.delete` or running `bq rm -j` . See [Delete job metadata](https://docs.cloud.google.com/bigquery/docs/managing-jobs#delete_job_metadata) .

### Resource already exists

Error string: `Already Exists: `` RESOURCE_TYPE `` `` RESOURCE_ID`

This HTTP `409 Conflict` error ( `reason: duplicate` ) occurs when you try to create a resource that already exists, or when a job sets `writeDisposition` to `WRITE_EMPTY` and the destination table already exists:

- **Table ( `Already Exists: Table `` TABLE` ):** Specify a different destination table name, use `CREATE TABLE IF NOT EXISTS` or `CREATE OR REPLACE TABLE` in DDL queries, or change the job's `writeDisposition` property from `WRITE_EMPTY` to `WRITE_APPEND` or `WRITE_TRUNCATE` .
- **Dataset ( `Already Exists: Dataset `` DATASET` ):** Choose a different dataset name, use `CREATE SCHEMA IF NOT EXISTS` in DDL queries, or check whether the dataset already exists before calling `datasets.insert` .
- **Job ( `Already Exists: Job `` JOB` ):** Let BigQuery generate a random `jobId` , generate a new `jobId` when retrying a failed job, check whether the prior job succeeded before retrying, or use query parameters for large arrays in `IN` clauses. See [Job already exists](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#job_already_exists) .
- **Constraint, index, or routine ( `Already Exists: `` RESOURCE_TYPE `` `` RESOURCE_ID` ):** Specify a different resource name, use `IF NOT EXISTS` or `CREATE OR REPLACE` in your DDL statement (for example, `ADD CONSTRAINT IF NOT EXISTS` or `CREATE OR REPLACE VECTOR INDEX` ), or drop the existing constraint before adding a replacement.

### Operation was aborted

This HTTP `409 Conflict` error ( `reason: abortd` ) occurs when an operation stops because of a concurrent modification or transaction conflict. Note that the API spells this error reason `abortd` . Multi-statement transaction and concurrent DML conflicts ( `Transaction is aborted due to concurrent update` and `Could not serialize access to table` ) return HTTP `400` with `invalidQuery` instead.

To resolve this error:

- Retry the operation after the conflicting operation finishes, or retry using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) .
- If a multi-statement transaction was stopped due to a concurrent update, run `ROLLBACK TRANSACTION` (or end the session with `CALL BQ.ABORT_SESSION( `` SESSION_ID `` )` ) before retrying. See [Transaction aborted due to concurrent update](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#transaction_aborted_due_to_concurrent_update) and [Conflicting DML statements](https://docs.cloud.google.com/bigquery/docs/troubleshoot-queries#could_not_serialize) .

### Table storage is unusable

Error string: `Storage of `` RESOURCE_ID `` is unusable because `` REASON `` .`

This HTTP `400 Bad Request` error ( `reason: storageUnusable` ) occurs when the internal BigQuery storage holding the table's data is unavailable. This error indicates a service-side storage issue rather than a configuration problem.

Retry the job using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) . If the error persists across retries, [contact Cloud Customer Care](https://cloud.google.com/support) .

### Streaming data is temporarily unavailable

Error strings:

- `Job failed because streaming data from `` TABLE_SOURCE `` is temporarily unavailable. Retrying the job may solve the problem.` ( `reason: streamingDataUnavailable` )
- `Job failed because vortex streaming data from `` TABLE_SOURCE `` is temporarily unavailable. Retrying the job may solve the problem.` ( `reason: vortexDataUnavailable` )

These HTTP `400 Bad Request` errors occur when data that was recently streamed into a table read by the job is temporarily unavailable. Recently streamed data resides temporarily in write-optimized storage, which has different availability characteristics than managed storage.

To resolve these errors:

- Retry the query job with a **new `jobId`** using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) . Calling `jobs.getQueryResults` again on the failed `jobId` returns the same error.
- Update your client retry policy to retry HTTP `400` responses with `streamingDataUnavailable` or `vortexDataUnavailable` , because retry logic that checks only for `5xx` status codes skips them.
- For more information, see [Troubleshoot streaming inserts](https://docs.cloud.google.com/bigquery/docs/write-api-rest#troubleshooting) , [BigQuery Storage Write API (gRPC) overview](https://docs.cloud.google.com/bigquery/docs/write-api-grpc) , and [BigQuery Storage Write API (gRPC) best practices](https://docs.cloud.google.com/bigquery/docs/write-api-best-practices) .

### External or backing table is unavailable

This HTTP `400 Bad Request` error ( `reason: tableUnavailable` ) occurs when BigQuery can't read a table whose data it doesn't manage. Use the error message to identify the subtype:

- **Schema fetch timeout on Apache Iceberg or Delta Lake tables ( `Timed out while fetching schema of the requested resource. Contact the table owner for assistance.` ):** Retry the query using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) . If the error persists, [contact Cloud Customer Care](https://cloud.google.com/support) .
- **Missing Hive partition key ( `No partition key detected on this table. Hive partitioned table must have at least one partition key` ):** Verify that your Cloud Storage URI paths follow the `key=value` [Hive partitioning layout](https://docs.cloud.google.com/bigquery/docs/hive-partitioned-queries#supported_data_layouts) , and then recreate the external table with at least one partition key.
- **Tables backed by data managed by other Google product teams ( `Something went wrong with the table you queried. Contact the table owner for assistance.` ):** Retry the request using [truncated exponential backoff](https://docs.cloud.google.com/monitoring/api/troubleshooting#retry) , or [contact Cloud Customer Care](https://cloud.google.com/support) if the error persists.

### User-owned external resource error

Error string: `Error when accessing a user-owned external `` RESOURCE_TYPE `` resource `` RESOURCE_NAME `` . The resource provided error: `` EXTERNAL_ERROR`

This HTTP `400 Bad Request` error ( `reason: userOwnedResourceError` ) occurs when BigQuery reads or calls an external resource that you own (such as a Cloud Storage bucket, Cloud Key Management Service key, or external connection) and the external resource returns an error.

Inspect `<var>RESOURCE_TYPE</var>` and `<var>RESOURCE_NAME</var>` in the error message to identify the external resource, and then resolve the underlying error reported in `<var>EXTERNAL_ERROR</var>` .

### Feature or operation isn't implemented

Error string: `Not Implemented: `` DETAILS`

This HTTP `501 Not Implemented` error ( `reason: notImplemented` ) occurs when you attempt a feature or operation that isn't implemented for the target resource:

- **Unsupported table copy ( `Not Implemented: Tables with this storage type cannot be copied` ):** A table copy job ( `jobs.insert` with a copy configuration) isn't supported for the source table's storage type (such as an `INFORMATION_SCHEMA` view or unsupported non-managed storage). Materialize queryable results into a standard BigQuery table instead by running `CREATE TABLE `` DESTINATION_TABLE `` AS SELECT * FROM `` SOURCE_TABLE` . See [Copy a table](https://docs.cloud.google.com/bigquery/docs/managing-tables#copy-table) .
- **Unsupported search index modification ( `Not Implemented: ALTER SEARCH INDEX does not support` ):** Drop the existing search index using `DROP SEARCH INDEX` and recreate it with the updated options using `CREATE SEARCH INDEX` . See [Manage search indexes](https://docs.cloud.google.com/bigquery/docs/search-index) .
- **Other occurrences:** [Contact Cloud Customer Care](https://cloud.google.com/support) with the full error message and job ID.

## What's next

- [Get query performance insights](https://docs.cloud.google.com/bigquery/docs/query-insights) .
- Learn more about [optimizing queries for performance](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-overview) .
- Review [quotas and limits](https://docs.cloud.google.com/bigquery/quotas#query_jobs) for queries.
- View [HTTP status and error codes for BigQuery API](https://docs.cloud.google.com/bigquery/docs/errors) .
- Learn more about other [BigQuery error messages](https://docs.cloud.google.com/bigquery/docs/error-messages) .
