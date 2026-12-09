---
name: documents/docs.cloud.google.com/bigquery/docs/logical-materialized-view-overview
uri: https://docs.cloud.google.com/bigquery/docs/logical-materialized-view-overview
title: Overview of logical and materialized views
description: Describes and compares the characteristics, benefits, and limitations of BigQuery logical and materialized views.
data_source: docs.cloud.google.com
---

# Overview of logical and materialized views

BigQuery supports two types of views, logical (standard) views and materialized views, that share a common query interface but differ in their underlying mechanics, performance, and cost. This document compares the characteristics, benefits, and limitations of each type to help you choose the right view for your workload.

## Logical views

A logical (standard) view is a virtual table defined by a SQL query. It doesn't store any physical data. Instead, it stores the query logic required to retrieve data from the underlying base tables. When you query a logical view, the BigQuery query engine expands the view into its underlying query. This process means BigQuery re-executes the view every time it's called.

The benefits of logical views include the following:

- **No storage overhead.** You pay only for the storage of the base tables because no additional data is stored.
- **Real-time accuracy.** Because the query runs at execution time, results always reflect the most current state of the base tables.
- **Logical abstraction.** Views act as a virtual layer, simplifying complex joins and applying row-level security without duplicating data.
- **SQL flexibility.** Because logical views evaluate at query time, they support the full range of BigQuery SQL, including complex window functions, user-defined functions (UDFs), and all join types.

## Materialized views

Materialized views are precomputed views that periodically store the results of a SQL query. Unlike logical views, they physically store the computed data, which lets BigQuery serve results faster without repeatedly processing the raw base data. Storing precomputed results reduces query latency for large datasets by preprocessing queries and reduces compute costs for frequently used queries.

BigQuery materialized views combine the speed of precomputed data with the accuracy of a live view. They achieve this through the following:

- **Automatic refresh.** A background process updates the materialized views when base tables change.
- **Data freshness.** If a query occurs while a background refresh is pending, BigQuery automatically compensates for the unprocessed base table changes to provide up-to-date results.
- **Smart tuning.** The query optimizer can automatically reroute queries from base tables to the materialized view if it determines that the materialized view can provide the answer more efficiently.

## Comparison of logical and materialized views

Although logical views are the default view abstraction, if you frequently query a large or computationally expensive view, consider creating a materialized view. Logical views are virtual and provide a reusable reference to a set of data, but don't physically store any data. Materialized views are defined using SQL, like a logical view, but physically store the data that BigQuery uses to improve performance.

For a broader comparison that also includes scheduled queries and partitioned tables, see [Choose the right optimization pattern](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro#choose_pattern) .

The following table summarizes the similarities and differences between BigQuery logical views and materialized views:

| Dimension                     | Logical view                                               | Materialized view                                                                                  |
|-------------------------------|------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Optimized for                 | Security and logical abstraction                           | Speed and query cost reduction                                                                     |
| Data persistence              | None (virtual)                                             | Physical (stored on disk)                                                                          |
| Execution                     | Every time the view is queried                             | Precomputed with background refresh                                                                |
| Data staleness                | Never                                                      | Optional <sup>1</sup> (bounded by `max_staleness` )                                                |
| Performance                   | Variable (depends on base table size and query complexity) | Consistent and fast                                                                                |
| SQL complexity                | Unlimited                                                  | [Limited](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#query_limitations) |
| Maintenance and storage costs | No additional cost                                         | Storage and refresh compute charges apply                                                          |

<sup>1</sup> The [`max_staleness` option](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#max_staleness) improves query performance with controlled costs when processing large, frequently changing datasets.

### When to use logical views

- **Semantic layering** . Rename complex column names into business-friendly terms for non-technical users.
- **Rapid development** . Use when logic is in flux and you don't want to manage the overhead of physical storage.
- **Consolidated data sources** . Provide a data source for visualization tools such as [Data Studio](https://docs.cloud.google.com/looker/docs) or [BigQuery sharing (formerly Analytics Hub)](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction) .

### When to use materialized views

- **Pre-process data** . Improve query performance by preparing aggregates, filters, joins, and clusters.
- **Dashboard acceleration** . Empower BI tools like Looker that frequently query the same aggregate metrics—for example, daily active users.
- **Real-time analytics on large streams** . Can provide faster responses on tables that receive high-velocity streaming data.
- **Cost management** . Reduce the cost of repetitive, expensive queries over large datasets.

## Authorized views

You can also create an [*authorized view*](https://docs.cloud.google.com/bigquery/docs/authorized-views) to share a subset of data from a source dataset to a view in a secondary dataset. You can then share this view with specific users and groups (principals) who can view the data that you share and run queries on it, but who can't access the source dataset directly.

You can create an authorized view for either a logical or materialized view. An authorized view for a materialized view is called an *authorized materialized view* .

## Best practices

For a well-architected BigQuery environment, *logical views* are a useful tool for consolidating the data you need. Reserve *materialized views* as a performance optimization tool for specific, high-traffic query patterns that involve heavy aggregation.

To learn how to monitor smart tuning rewrites, refresh jobs, and storage usage for materialized views, see [Monitor materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor) .

## What's next

- [Introduction to logical views](https://docs.cloud.google.com/bigquery/docs/views-intro)
- [Create logical views](https://docs.cloud.google.com/bigquery/docs/views)
- [Introduction to materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [Create materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create)
- [Monitor materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-monitor)
