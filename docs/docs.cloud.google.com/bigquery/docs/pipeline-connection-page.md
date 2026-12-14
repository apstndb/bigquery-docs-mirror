---
name: documents/docs.cloud.google.com/bigquery/docs/pipeline-connection-page
uri: https://docs.cloud.google.com/bigquery/docs/pipeline-connection-page
title: Create data integration workflows using the Pipelines & Connections page
description: Streamline data integration tasks in the BigQuery BigQuery web UI by using the Pipelines & Connections page.
data_source: docs.cloud.google.com
---

# Create data integration workflows using the Pipelines & Connections page

You can manage and streamline data integration tasks directly within the Google Cloud console by using the BigQuery **Pipelines & Connections** page. This page provides guided, BigQuery-specific configuration workflows for services such as BigQuery Data Transfer Service, Datastream, and Pub/Sub.

You can use the **Pipelines & Connections** page to perform the following tasks:

- **Load data** . Find and load data from supported data sources using a guided experience.
- **Schedule data tasks** . Schedule your data processes to run automatically, including scheduled queries, notebooks, data preparations, and pipelines.
- **Transform data** . Create pipelines and data preparations that perform operations such as cleaning, structuring, and readying your data for analysis and reporting.
- **Create connections to data sources** . Connect to external data sources, compute runtimes, and AI services for data access and remote execution.

The **Pipelines & Connections** page replaces the separate **Data transfers** , **Scheduling** , and **Scheduled queries** pages in the navigation menu. This page offers a centralized location to manage and monitor your data integration assets by displaying their status and providing operational metrics.

> **Note:** There's no change to the **Dataform** page.

## Create a data integration asset

To create assets such as scheduled queries, data transfers, and external connections, do the following:

1.  Go to the **Pipelines & Connections** page.

2.  Click **Create** .

3.  For the asset you want to create, click the option in the card:

    1.  To add data from one of the supported data sources using a guided workflow, in the **Load data** card, click **Add data** .

    2.  To schedule a query, notebook, data preparation, or pipeline, in the **Schedule data tasks** card, click **Schedule** , and then choose the appropriate option.

    3.  To create a transformation pipeline or data preparation, in the **Transform data** card, click **Create** , and then choose the appropriate option.

    4.  To create a connection to an external data source, in the **External connections** card, click **Create connection** .

## Monitor your assets

After you create your assets, you can view and monitor them. Operational metrics available in the **Pipelines & Connections** page include BigQuery Data Transfer Service run histories, throughput and latency for Pub/Sub subscriptions, and data freshness and event counts for Datastream pipelines. You can also find troubleshooting information such as logs for BigQuery Data Transfer Service runs and Datastream object status.

1.  Go to the **Pipelines & Connections** page.

2.  To view details about your connections, click the **Connections** tab.

3.  To monitor your pipelines, click the **Pipelines** tab. You can use this page to view details such as the pipeline's status, type, and run history.

4.  To view a pipeline's details, in the **Display name** column, click the link.

## What's next

- Learn how to [create a Dataform pipeline in BigQuery](https://docs.cloud.google.com/bigquery/docs/create-pipelines) .
- Learn how to [schedule a pipeline](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines) .
- Learn how to [schedule a query](https://docs.cloud.google.com/bigquery/docs/scheduling-queries) .
- Learn about [BigQuery Data Transfer Service transfers](https://docs.cloud.google.com/bigquery/docs/dts-introduction) .
