---
name: documents/docs.cloud.google.com/bigquery/docs/conversational-analytics
uri: https://docs.cloud.google.com/bigquery/docs/conversational-analytics
title: Conversational analytics overview
description: Learn how conversational analytics in BigQuery lets you build data agents with verified queries and glossaries, chat directly with data sources, and generate BigQuery AI, ML, and chart insights using natural language.
data_source: docs.cloud.google.com
---

# Conversational analytics overview

Conversational analytics in BigQuery lets you chat with data agents or data sources about your data by using natural language in the Google Cloud console. In response to your questions, conversational analytics runs SQL or Graph Query Language (GQL) queries to find the answer and returns natural language summaries and explanations, tabular results, and generated charts. To get answers about your data, you can do the following:

- Create [data agents](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#data-agents) that automatically define data context and query processing instructions for a set of knowledge sources, such as tables, views, graphs, or user-defined functions (UDFs) that you select.
- If needed, you can create context and instructions for an agent in the form of custom table and field metadata, instructions to the agent for interpreting and querying the data, or by creating verified queries (previously known as *golden queries* ) to configure the data agent to effectively answer questions for specific use cases.

Before customizing an agent, it's recommended that you first work with the context and instructions that the agent creates.

Some examples of context and instructions that you provide to the agent are the following:

- **Context** . A data agent for sales analysis can be configured to understand that "top performers" refers to sales representatives with the highest revenue, rather than just the most closed deals.
- **Instructions** . You can instruct a data agent to always filter data to the most recent quarter when asked about "trends," or to group results by "product category" by default.

After creating data agents, you can then have [conversations](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#conversations) with them to ask questions about BigQuery data by using natural language. You can also create [direct conversations](https://docs.cloud.google.com/bigquery/docs/create-conversations) with one or more data sources to answer basic, one-off questions. To interact with data agents and conversations programmatically, see the [Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview) documentation.

Conversational analytics is powered by [Gemini for Google Cloud](https://docs.cloud.google.com/gemini/docs/overview) and supports some BigQuery AI and ML functions. For more information, see [BigQuery AI and ML support](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support) .

Learn [how and when Gemini for Google Cloud uses your data](https://docs.cloud.google.com/gemini/docs/discover/data-governance) .

> As an early-stage technology, Gemini for Google Cloud products can generate output that seems plausible but is factually incorrect. We recommend that you validate all output from Gemini for Google Cloud products before you use it. For more information, see [Gemini for Google Cloud and responsible AI](https://docs.cloud.google.com/gemini/docs/discover/responsible-ai) .

## Data agents

Data agents consist of one or more knowledge sources, and a set of instructions specific to a use case for processing that data. When you create a data agent, you can configure it using the following options:

- Use *knowledge sources* such as tables, views, graphs, and UDFs with a data agent. You can also connect to borderless Lakehouse tables as sources. For more information, see [Query Lakehouse tables with natural language](https://docs.cloud.google.com/lakehouse/docs/conversational-analytics) .
- Provide custom table and field metadata to describe the data in the most appropriate way for the given use case.
- Provide instructions for interpreting and querying the data, such as defining the following:
  - Synonyms and business terms for field names
  - Most important fields and defaults for filtering and grouping
- Create *verified queries* that the data agent can use to shape an agent's response structure and to learn the business logic that your organization uses. Verified queries were previously known as *golden queries* . Verified queries can use [supported BigQuery AI and ML functions](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support) and support [query parameters](https://docs.cloud.google.com/bigquery/docs/create-data-agents#create-param-verified-queries) .
- Create BigQuery custom glossary terms for each agent or import business glossary terms from Knowledge Catalog. These terms help an agent interpret user prompts. For advice on when to use each type, see [Create or review glossary terms](https://docs.cloud.google.com/bigquery/docs/create-data-agents#create-review-glossary-terms) .

### Manage data agents

You can create, manage, and work with the following types of data agents in the **Agent Catalog** tab in the Google Cloud console:

- A predefined sample agent for each Google Cloud project.
- A list of your drafted, created, and published agents.
- A list of agents that other people create and share with you.

For more information, see [Create data agents](https://docs.cloud.google.com/bigquery/docs/create-data-agents) .

Other services in the project that support data agents, such as the [Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview) and [Data Studio](https://docs.cloud.google.com/data-studio/conversational-analytics-overview) , can access data agents that you create in BigQuery. You can also access an agent created in the Google Cloud console by calling it using the Conversational Analytics API.

## Conversations

Conversations are persisted chats with a [data agent](https://docs.cloud.google.com/bigquery/docs/create-data-agents) or with data sources, such as tables, views, datasets, projects, or graphs. You can ask data agents multi-part questions that use common terms like "sales" or "most popular," without having to specify table field names or define conditions to filter the data. An agent can do the following:

- Determine which data sources to query.
- Take advantage of optimizations, such as table partitions or search indexes.
- Use existing embeddings of your column values to match your question to the right data. For example, asking about "Texas" would find rows stored as "TX."
- Take into account all of the context about a data source stored in Knowledge Catalog.

The chat response returned to you provides the following features:

- The answer to your question as text, code, or images (multimodal). The answer can include supported BigQuery AI and ML functions.
- Generated charts where appropriate.
- The agent's reasoning behind the results.
- Metadata about the conversation, such as the agent and data sources used.

When you create a direct conversation with a data source, the [Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview) interprets your question without the context and processing instructions that a data agent offers. Because of this, direct conversation results can be less accurate. Use data agents for cases that require greater accuracy.

You can create and manage conversations in BigQuery by using the Google Cloud console. For more information, see [Analyze data with conversations](https://docs.cloud.google.com/bigquery/docs/create-conversations) .

## BigQuery AI and ML support

Conversational analytics supports the following AI and ML functions in response to chats with data agents and data sources, and in verified SQL queries that you create.

- **Time series analysis**
  - [`AI.FORECAST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast)
  - [`AI.DETECT_ANOMALIES`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies)
  - [`AI.CAUSAL_EFFECT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-causal-effect)
  - [`ML.TREND`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-trend)
  - [`ML.SEASONALITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-seasonality)
  - [`ML.DETECT_CHANGE_POINTS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-detect-change-points)
- **Statistical analysis and data profiling**
  - [`AI.KEY_DRIVERS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-key-drivers)
  - [`ML.CORRELATION`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-correlation)
  - [`ML.DESCRIBE_DATA`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-describe-data)
- **Predictive modeling and evaluation**
  - [`AI.PREDICT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-predict)
  - [`ML.METRICS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-metrics)
- **Semantic search**
  - [`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity)
  - [`AI.SEARCH`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
- **Generative AI**
  - [`AI.GENERATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate)
  - [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if)
  - [`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score)
  - [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)
  - [`AI.AGG`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg)
  - [`AI.TRANSLATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-translate)

You must have [the required permissions](https://docs.cloud.google.com/bigquery/docs/permissions-for-ai-functions#run_generative_ai_queries_with_end-user_credentials) to run generative AI queries. To use `AI.TRANSLATE` , you must enable the [Cloud Translation API](https://docs.cloud.google.com/translate) and have the Cloud Translation API User ( `roles/cloudtranslate.user` ) role.

The agent only uses the `AI.SEARCH` function on tables that have [autonomous embedding generation](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation) enabled. Otherwise, the agent uses the `AI.SIMILARITY` function, which requires real-time embedding generation.

### Use cases

To activate supported functions, use them in the following ways:

- When you create an agent and add a verified query—for example, if you are a data scientist who prepares a recurring report—you can use supported AI functions in a verified query to describe defaults and automate the report.
- When you ask high-level questions about data to an agent, in a conversation, or in a verified query using keywords, the agent generates SQL in response to your questions.

The following table shows examples of one-shot prompts that activate the use of AI or ML functions:

| Use case                | Sample usage                                                                                                                                                  | [Public dataset](https://docs.cloud.google.com/bigquery/public-data)                                                                                                                          |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Forecasting             | "Predict the number of trips for the next month."                                                                                                             | [`bigquery-public-data.san_francisco_bikeshare.bikeshare_trips`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=san_francisco_bikeshare&t=bikeshare_trips&page=table)     |
| Anomaly detection       | "Find outliers in trips per day for 2018 using 2017 as a baseline."                                                                                           | [`bigquery-public-data.san_francisco_bikeshare.bikeshare_trips`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=san_francisco_bikeshare&t=bikeshare_trips&page=table)     |
| Causal effect analysis  | "Quantify the impact of the COVID-19 pandemic declaration on March 11, 2020 on daily taxi trips."                                                             | [`bigquery-public-data.new_york_taxi_trips.tlc_yellow_trips_2020`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=new_york_taxi_trips&t=tlc_yellow_trips_2020&page=table) |
| Trend analysis          | "Analyze the long-term trend of daily trips for 2017."                                                                                                        | [`bigquery-public-data.san_francisco_bikeshare.bikeshare_trips`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=san_francisco_bikeshare&t=bikeshare_trips&page=table)     |
| Seasonality analysis    | "Analyze the seasonality pattern of daily trips for 2017."                                                                                                    | [`bigquery-public-data.san_francisco_bikeshare.bikeshare_trips`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=san_francisco_bikeshare&t=bikeshare_trips&page=table)     |
| Change point detection  | "Detect change points in daily trips."                                                                                                                        | [`bigquery-public-data.san_francisco_bikeshare.bikeshare_trips`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=san_francisco_bikeshare&t=bikeshare_trips&page=table)     |
| Key drivers             | "Identify the key drivers for changes in trip volume between 2017 and 2018."                                                                                  | [`bigquery-public-data.austin_bikeshare.bikeshare_trips`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=austin_bikeshare&t=bikeshare_trips&page=table)                   |
| Correlation analysis    | "How does body mass correlate with flipper length, culmen length, and culmen depth?"                                                                          | [`bigquery-public-data.ml_datasets.penguins`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=ml_datasets&t=penguins&page=table)                                           |
| Data profiling          | "Profile the table to check for any data inconsistencies."                                                                                                    | [`bigquery-public-data.ml_datasets.census_adult_income`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=ml_datasets&t=census_adult_income&page=table)                     |
| Predictive modeling     | "Predict the body mass of penguins."                                                                                                                          | [`bigquery-public-data.ml_datasets.penguins`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=ml_datasets&t=penguins&page=table)                                           |
| Prediction evaluation   | "Classify 50 articles into business, entertainment, politics, sport, or tech, and measure the accuracy, precision, and recall against the actual categories." | [`bigquery-public-data.bbc_news.fulltext`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=bbc_news&t=fulltext&page=table)                                                 |
| Semantic search         | "Find the top 5 reviews that most closely match 'tension-building psychological thriller'."                                                                   | [`bigquery-public-data.imdb.reviews`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=imdb&t=reviews&page=table)                                                           |
| LLM text generation     | "For each article in the 'sports' category, summarize the body column in 1-2 sentences."                                                                      | [`bigquery-public-data.bbc_news.fulltext`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=bbc_news&t=fulltext&page=table)                                                 |
| Semantic filtering      | "For the articles in the tech category, filter to find those discussing breakthroughs in artificial intelligence."                                            | [`bigquery-public-data.bbc_news.fulltext`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=bbc_news&t=fulltext&page=table)                                                 |
| Semantic scoring        | "For the articles in the entertainment category, provide a rating indicating their degree of positive sentiment."                                             | [`bigquery-public-data.bbc_news.fulltext`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=bbc_news&t=fulltext&page=table)                                                 |
| Semantic categorization | "Tag each review with the reviewer's main focus: Acting, Plot, Cinematography, Directing, or Other."                                                          | [`bigquery-public-data.imdb.reviews`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=imdb&t=reviews&page=table)                                                           |
| Semantic aggregation    | "Summarize the reviews for The English Patient."                                                                                                              | [`bigquery-public-data.imdb.reviews`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=imdb&t=reviews&page=table)                                                           |
| Text translation        | "Translate the articles in the tech category into Spanish."                                                                                                   | [`bigquery-public-data.bbc_news.fulltext`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=bbc_news&t=fulltext&page=table)                                                 |

## Analytic task support

Conversational analytics supports [*market basket analysis*](https://en.wikipedia.org/wiki/Association_rule_learning) , also referred to as *association rule learning* , which is a technique used to uncover purchase patterns. This analysis identifies relationships between items frequently purchased together in a single transaction.

For example, you can ask the following question in a conversation that has the `bigquery-public-data.iowa_liquor_sales.sales` table as a data source:

`What are the best product bundling opportunities based on data from 2025?`

Conversational analytics uses built-in SQL templates to help it return an accurate response that includes leverage, support, confidence, and lift metrics.

## Graph support

Conversational analytics supports using a [graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) as a data source. When you ask questions about your graph, the agent constructs queries to answer them. Agents can use [descriptions, synonyms, and extensions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-schema-statements#element_table_property_definition) that you define on your graph labels and properties to improve the quality of the results. Agents can also take advantage of [measures](https://docs.cloud.google.com/bigquery/docs/graph-measures) defined on your graph to perform multi-level aggregation. If the response includes graph paths, then graph visualizations are provided.

Depending on your graph schema and the question that you ask, the agent queries a graph by using either Graph Query Language (GQL) or the [`GRAPH_EXPAND`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-sql-queries#graph_expand) table-valued function in SQL. GQL queries require a [BigQuery Enterprise or Enterprise Plus edition](https://docs.cloud.google.com/bigquery/docs/editions-intro) reservation. In projects with on-demand pricing, GQL queries fail with an error. Queries that contain the `GRAPH_EXPAND` function can run using on-demand pricing, but the function doesn't support all types of graphs. For requirements and limitations, see [`GRAPH_EXPAND`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-sql-queries#graph_expand) .

For example, you can use the `Look Graph` sample agent on the BigQuery [Agents page](https://console.cloud.google.com/bigquery/agents_hub) to ask questions similar to the following about the [`bigquery-public-data.thelook_ecommerce.graph`](https://console.cloud.google.com/bigquery?ws=!1m5!1m4!18m3!1sbigquery-public-data!2sthelook_ecommerce!3sgraph) graph:

- `Which product is most popular among 25-year-olds?`
- `Show me the connection between bow tie orders and distribution centers`

## Security

You can manage access to conversational analytics in BigQuery by using [Conversational Analytics API Identity and Access Management (IAM) roles and permissions](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/access-control) . For information about the roles needed for specific operations, see the [data agent required roles](https://docs.cloud.google.com/bigquery/docs/create-data-agents#required-roles) and the [conversation required roles](https://docs.cloud.google.com/bigquery/docs/create-conversations#required_roles) .

Conversational analytics includes the following security features and safeguards:

- It can only access data and resources that you have permission to access.
- It respects VPC-SC security controls.
- It can't perform write operations and can't run DML queries.
- It can't execute remote functions.
- It can only access the knowledge sources that you explicitly select.
- Your conversation history is only shared with you. You can't share it with other users.
- When you create a data agent, you must have access to query every knowledge source that you add.

### Prompt analytics and how to opt out

To improve the quality, accuracy, and reliability of conversational analytics, Google analyzes anonymized prompt data across customer interactions. This data helps identify common usage patterns, detect gaps in comprehension, and improve overall product performance. This data isn't used to train or fine tune Google's foundational AI models. This data processing is enabled by default.

To opt out from prompt analytics, apply the custom, hierarchical Organization Policy Service constraint `constraints/gcp.disablePromptAnalytics` to block prompt ingestion at the Organization, Folder, or Project level. For more information, see [Create custom constraints](https://docs.cloud.google.com/organization-policy/create-custom-constraints) .

You can re-enable prompt analytics within the Google Cloud console administrator settings. You must remove the custom Organization Policy Service constraint if you previously applied it.

To learn more, see [Service Specific Terms](https://cloud.google.com/terms/service-terms) for BigQuery conversational analytics.

## Locations

Conversational analytics supports the following locations, which determine where agent and conversation resources are stored and where ML processing happens:

- US MREP
- EU MREP
- `asia-northeast1` (Tokyo)
- `northamerica-northeast1` (Montréal)
- `northamerica-northeast2` (Toronto)
- `us-east4` (Northern Virginia)
- Global

The following default behaviors apply when you create agents and conversations:

- If all of your knowledge sources come from the same supported region, such as `us-east4` , then that region is used.
- If all of your knowledge sources come from regions in the US, then the US MREP is used.
- If all of your knowledge sources come from regions in the EU, then the EU MREP is used.
- Otherwise, the global location is used.

When you create an agent, you can optionally select a different location. After you save the agent you can't change its location.

Agents created prior to June 4, 2026 are in the global location.

## Pricing

You are charged at [BigQuery compute pricing](https://docs.cloud.google.com/bigquery/pricing#analysis_pricing_models) for queries that run when you create data agents and have conversations with data agents or data sources. For information about agent pricing, see [How much does the Conversational Analytics API cost?](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/frequently-asked-questions#cost)

## Best practices

Follow these best practices when you work with conversational analytics:

- Perform data cleaning on your tables before adding them as data sources.

- Join related tables in a view and use that view as a data source, rather than relying on the agent to determine the correct way to join your data.

- [Run profile scans](https://docs.cloud.google.com/bigquery/docs/data-profile-scan) on your data.

- Scope your agents. Broadly scoped agents can have instructional conflicts, ambiguous outputs, and inconsistent performance. If your agent requires more than 20 data sources, is used across teams that have different metric definitions, or prioritizes one type of result at the expense of another, consider creating additional agents.

- Provide context to your agent. Prioritize types of context in the following way:

  1.  **Verified queries.** Deterministic SQL that executes when it matches a user prompt.
  2.  **Glossaries.** Definitions of terms that link columns to semantic context.
  3.  **Agent instructions.** Global behavior rules and definitions that are written using natural language, such as fiscal calendar definitions or formatting rules.

- Add table and column descriptions to your tables.

- Don't duplicate glossary definitions in Knowledge Catalog and the BigQuery custom glossary.

- Set project-level, user-level, and query-level spending limits to [manage costs for your agents](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/manage-costs) .

- [Ask effective questions](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/ask-effective-questions) in your conversations.

- Understand how [data retention and deletion](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/retention-deletion) works for data agents and conversations.

## Limitations

The following limitations apply to conversational analytics:

- You can add at most 100 knowledge sources to an agent.

- Data agents and conversations whose knowledge sources are scoped to a list of tables can't call [`ObjectRef` functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions) . If you want to ask questions about `ObjectRef` values, [start a conversation](https://docs.cloud.google.com/bigquery/docs/create-conversations#create_a_direct_conversation_with_a_data_source) with a dataset or one or more projects.

- For more information about limitations on queries, conversations, data, and visualizations, see [Conversational Analytics API known limitations](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/known-limitations) .

## Dynamic shared quota

Dynamic Shared Quota (DSQ) in Gemini Enterprise Agent Platform manages capacity for the Gemini model. Unlike conventional quotas, DSQ lets you access a large shared pool of resources without a fixed per-project limit for model throughput.

Performance, such as latency, can vary depending on the overall system load. During times of high demand across the shared pool, you might occasionally experience temporary `429 Resource Exhausted` errors. These errors indicate that the shared pool capacity is momentarily constrained, but not that you have reached a specific quota limit on your project. To check on the capacity, retry the request after a short delay.

## Identify and analyze agent-generated queries

BigQuery jobs run by a data agent include specific labels. These labels let you identify, filter, and analyze the agent's jobs.

You can use these labels for the following tasks:

- [Filter your billing report by label](https://docs.cloud.google.com/billing/docs/how-to/reports#filter-by-labels) to understand agent costs.
- Audit agent activity.
- Analyze query performance.

### Identify data agent labels

BigQuery applies labels to jobs that are run by conversational analytics. These labels count towards your 64 label limit on the job resource. To get the label for filtering and other analysis, view the label in the Google Cloud console. You can also [apply custom labels](https://docs.cloud.google.com/bigquery/docs/create-data-agents#configure_settings) to your data agent. You can't use custom labels to override the system-generated labels.

To view a data agent's labels, follow these steps:

1.  In the Google Cloud console, [view the job details](https://docs.cloud.google.com/bigquery/docs/managing-jobs#view-job) .

2.  In the **Query job details** pane, locate the **Labels** section, and look for the following labels:

    - `ca-bq-job: true` indicates that your job was run using conversational analytics.
    - `data-agent-id: `` DATA_AGENT_ID` indicates that the job was run by a data agent. The value is the resource ID segment extracted from the data agent resource name.
    - `conversation-id: `` CONVERSATION_ID` indicates that the job is associated with a conversation. The value is the ID segment extracted from the conversation resource name.

### Analyze agent-generated jobs

Use the label to analyze your agent-generated jobs. For example, to check how many jobs were run by a data agent, run the following query against the [`INFORMATION_SCHEMA.JOBS` view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) :

```googlesql
SELECT
  COUNT(*) AS job_count
FROM
  `PROJECT_ID`.`region-REGION`.INFORMATION_SCHEMA.JOBS
WHERE
  EXISTS (
    SELECT 1
    FROM UNNEST(labels) AS label
    WHERE label.key = 'ca-bq-job' AND label.value = 'true'
  );
```

Replace the following:

- `PROJECT_ID` : your Google Cloud project ID.
- `REGION` : the region where your jobs run (for example, `us` or `eu` ).

## What's next

- Learn more about the [Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview) .
- [Create data agents](https://docs.cloud.google.com/bigquery/docs/create-data-agents) .
- [Analyze data with conversations](https://docs.cloud.google.com/bigquery/docs/create-conversations) .
- [Use conversational analytics with Lakehouse](https://docs.cloud.google.com/lakehouse/docs/conversational-analytics) .
- Learn how to [filter resources using labels](https://docs.cloud.google.com/bigquery/docs/filtering-labels) .
