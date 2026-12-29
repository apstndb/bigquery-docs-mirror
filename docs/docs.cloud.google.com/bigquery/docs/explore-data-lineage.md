---
name: documents/docs.cloud.google.com/bigquery/docs/explore-data-lineage
uri: https://docs.cloud.google.com/bigquery/docs/explore-data-lineage
title: Explore and analyze data lineage
description: Learn how to use Gemini Cloud Assist to explore and analyze data lineage.
data_source: docs.cloud.google.com
---

# Explore and analyze data lineage

> **Preview**
>
> This product or feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA products and features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

Data lineage lets you track how data moves and transforms across your systems, including where it originates, how it's processed, and which downstream assets depend on it.

You can use Gemini Cloud Assist in the Google Cloud console to explore and analyze data lineage using natural language prompts. Instead of manually traversing complex lineage graphs, you can ask questions to trace upstream sources, evaluate the downstream impact of schema or table changes, find connected assets such as views or Looker dashboards, and summarize data flows.

## Before you begin

To capture and explore data lineage, you must enable the Data Lineage API ( `datalineage.googleapis.com` ) and have the required IAM permissions. For more information, see [View data lineage for Google Cloud systems](https://docs.cloud.google.com/knowledge-catalog/docs/use-lineage) .

1.  [Enable Gemini](https://docs.cloud.google.com/bigquery/docs/gemini-set-up) and [Set up Gemini Cloud Assist](https://docs.cloud.google.com/cloud-assist/set-up-gemini) to enable the API and give the required roles for it. An administrator typically performs this step.
2.  Ensure that you have the [necessary Identity and Access Management (IAM) permissions](https://docs.cloud.google.com/knowledge-catalog/docs/use-lineage#roles) to view data lineage.
3.  Enable the [Data Lineage API](https://docs.cloud.google.com/knowledge-catalog/docs/use-lineage#enable-apis) in your Google Cloud project.

## Trace data lineage using Gemini Cloud Assist

1.  Go to the **BigQuery** page.

2.  In the Google Cloud toolbar, click spark **Open or close Gemini Cloud Assist chat** to open Gemini Cloud Assist chat.

    ![Gemini Cloud Assist button in the BigQuery toolbar.](https://docs.cloud.google.com/static/bigquery/images/gemini-spark.png)

3.  In the **Enter a prompt** field, enter your prompt.

4.  Click send **Send prompt** .

## Example prompts

You can use Gemini Cloud Assist to explore and analyze data lineage. It can help you understand data dependencies, evaluate the impact of structural changes, and summarize complex data flows. To analyze lineage, you can ask Gemini Cloud Assist questions across the following functional areas:

- **Get lineage statistics** . Ask Gemini Cloud Assist for quantitative data about a lineage graph, such as the total number of assets, datasets, or projects involved. In the **Cloud Assist** panel, enter a prompt similar to the following:

  - `How many upstream assets does Customer_Master have?`
  - `How many BigQuery datasets are involved in the upstream lineage of Customer_Interaction_Summary?`
  - `Provide a count of all unique assets in the upstream graph of Marketing_Interaction.`

- **Analyze immediate dependencies** . Identify the direct parents (sources) or direct children (consumers) of a specific asset by analyzing one-hop relationships. In the **Cloud Assist** panel, enter a prompt similar to the following:

  - `What are the immediate sources of Customer_Master?`
  - `What are the direct consumers of the Card_Master table?`
  - `What are the direct sources of Web_Session_Validated?`

- **Evaluate downstream impact** . Understand the downstream consequences of modifying or dropping an asset. You can scope these prompts by depth (number of hops) or specific project boundaries. In the **Cloud Assist** panel, enter a prompt similar to the following:

  - `Which assets are impacted if I drop Customer_Master?`
  - `Show me the assets downstream from Customer_Master within 2 hops.`
  - `Will changing Customer_Master affect any assets in the ' `` PROJECT_ID `` ' project?`

- **Identify root sources and final destinations** . Find the ultimate origins or terminal destinations of your data, bypassing intermediate transformation steps. In the **Cloud Assist** panel, enter a prompt similar to the following:

  - `What are all of the ultimate sources of data for Customer_Master?`
  - `What are the original data sources for Transaction_Data_Enriched, excluding intermediate tables?`
  - `What are the ultimate destinations of data from Card_Data_Validated?`

- **Trace data flow between assets** . Ask Gemini Cloud Assist to explain the specific connection, path, or data flow between two known assets. In the **Cloud Assist** panel, enter a prompt similar to the following:

  - `How does Customer_Master depend on Customer_Data_Raw?`
  - `How does the data flow from Customer_Data_Raw to Customer_Profile_Snapshot?`
  - `How many hops are there between Customer_Data_Raw and Alert_Fact?`

- **Filter lineage by asset type or name** . Search for specific types of connected assets (such as BigQuery views or Looker dashboards) or assets that match a specific naming pattern. In the **Cloud Assist** panel, enter a prompt similar to the following:

  - `Is Customer_Master used in any BigQuery views?`
  - `Are there any Looker dashboards downstream of Customer_Master?`
  - `What upstream tables of Customer_Master have 'Country' in their name?`

- **Summarize lineage graphs** . Request a natural language overview of an asset's lineage rather than a specific list or count. In the **Cloud Assist** panel, enter a prompt similar to the following:

  - `Give me a summary of assets that depend on Web_Session_Validated.`
  - `Summarize the downstream lineage of this table.`
  - `What is the lineage of bigquery: `` PROJECT_ID `` . `` DATASET_NAME `` . `` TABLE_NAME `` ?`

## What's next

- Learn how to [search for resources using Gemini Cloud Assist or Knowledge Catalog search](https://docs.cloud.google.com/bigquery/docs/search-resources) .
