---
name: documents/docs.cloud.google.com/bigquery/docs/bigquery-agent-analytics
uri: https://docs.cloud.google.com/bigquery/docs/bigquery-agent-analytics
title: Use BigQuery agent analytics
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Use BigQuery agent analytics

BigQuery agent analytics is an open source solution that lets you capture, analyze, and visualize multimodal agent interaction data at scale by streaming raw agent interactions—such as requests, responses, tool calls, and errors—directly into BigQuery. This solution lets you perform AI-powered evaluations, optimize agent prompts, and extract long-term memory to enhance future interactions. BigQuery agent analytics is supported in [Agent Development Kit (ADK)](https://adk.dev/integrations/bigquery-agent-analytics/) and [LangGraph](https://docs.langchain.com/oss/python/integrations/callbacks/google_bigquery) .

## Architecture

BigQuery agent analytics streams agent activity data to BigQuery using the [BigQuery Storage Write API (gRPC)](https://docs.cloud.google.com/bigquery/docs/write-api) , which provides high-throughput, low-latency log streaming without blocking agent execution.

The data flow consists of these stages:

1.  **Capture** . Use a logging plugin in ADK or a callback handler in LangGraph to intercept and capture agent interaction events.
2.  **Stream** . Interaction events are sent to BigQuery through the Storage Write API (gRPC). If a standardized schema doesn't exist, the agent creates one automatically.
3.  **Consume** . Analyze and evaluate logged agent data. You can query raw data with SQL, track metrics on custom dashboards, or use the [BigQuery agent analytics SDK](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK) to reconstruct and evaluate complex multi-turn agent execution traces.

![Diagram showing agent activity data flowing from orchestration frameworks into BigQuery for analysis.](https://docs.cloud.google.com/static/bigquery/images/agent-analytics-architecture.png)

### Agent analytics benefits

- Enable comprehensive logging with a single line of code and automate schema management.
- Log and analyze multimodal data, such as text, images, video, and audio, by using object tables.
- Track operational metrics, such as token consumption and latency, within a robust, predefined schema.
- Identify optimization opportunities by using BigQuery generative AI functions and vector search.
- Secure agent logs with granular access controls, data masking, and encryption.

### Choose a library for each workflow stage

BigQuery agent analytics has two logging integrations and one analysis SDK. The logging integrations and the analysis SDK serve different stages of your workflow:

- **Log agent events** : use the logging integration for your agent framework, either the ADK plugin or the LangGraph and LangChain callback handler. You need only one logging integration, and you don't need the analysis SDK to log events. For other frameworks, or to enable built-in conversation logging for conversational analytics data agents, see [Ways to capture agent log data](https://docs.cloud.google.com/bigquery/docs/bigquery-agent-analytics#capture-agent-logs) .
- **Analyze agent events** : use the [BigQuery agent analytics SDK](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK) to query, reconstruct, and evaluate the logged events. You can also analyze the events with SQL queries and dashboards.

The following diagram shows which library to use at each workflow stage:

![The ADK plugin or the LangGraph and LangChain callback handler streams agent events to a BigQuery events table that you analyze with the BigQuery agent analytics SDK, SQL queries, or dashboards.](https://docs.cloud.google.com/static/bigquery/images/agent-analytics-libraries-by-stage.svg)

The following table describes each logging integration and the analysis SDK:

| Workflow stage       | Integration or SDK                                                                                                                | Package and entry point                                                                                                                                                                                      | When to use it                                                                                                                                                                              |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Log agent events     | [ADK BigQuery agent analytics plugin](https://adk.dev/integrations/bigquery-agent-analytics/)                                     | `google-adk[bigquery-analytics]` Python package `BigQueryAgentAnalyticsPlugin` class For other languages, such as Java, see the [ADK plugin guide](https://adk.dev/integrations/bigquery-agent-analytics/) . | Use in an ADK agent to stream LLM requests, tool calls, and workflow events to BigQuery.                                                                                                    |
| Log agent events     | [LangGraph and LangChain BigQuery callback handler](https://docs.langchain.com/oss/python/integrations/callbacks/google_bigquery) | `langchain-google-community[bigquery]` Python package `BigQueryCallbackHandler` class                                                                                                                        | Use in a LangGraph or LangChain application to stream agent execution events to BigQuery.                                                                                                   |
| Analyze agent events | [BigQuery agent analytics SDK](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK)                               | `bigquery-agent-analytics` Python package `Client` and `GraderPipeline` classes                                                                                                                              | Use in evaluation pipelines, notebooks, or audit services to read the events table that your logging integration writes to, reconstruct multi-turn sessions, and run automated evaluations. |

## Ways to capture agent log data

To capture your agent's interaction telemetry (requests, responses, tool calls, and error logs) natively into BigQuery, you can log event data in several ways:

- **Orchestration framework plugins** : use standard logging plugins provided by your agent orchestration toolkit. For example, the `BigQueryAgentAnalyticsPlugin` in ADK hooks into the agent runner to automatically intercept, serialize, and stream events.
- **Framework callback handlers** : integrate standard callbacks in popular agent environments. For example, you can use the `BigQueryCallbackHandler` from the `langchain-google-community` package in LangGraph and LangChain to intercept and forward traces to BigQuery.
- **Direct API ingestion** : for custom or proprietary frameworks, use the Google Cloud client libraries to stream structured events directly to your events table using the Storage Write API (gRPC).
- **Conversational analytics data agents** : enable built-in conversation logging when you [configure settings for a BigQuery data agent](https://docs.cloud.google.com/bigquery/docs/create-data-agents#configure_settings) in BigQuery Studio or through the Conversational Analytics API to automatically stream [conversation events](https://docs.cloud.google.com/bigquery/docs/conversation-logging-overview) to a destination BigQuery table and [analyze conversation logs](https://docs.cloud.google.com/bigquery/docs/analyze-conversation-logs) .

Regardless of the method, all logging options use the low-latency, high-throughput **[BigQuery Storage Write API (gRPC)](https://docs.cloud.google.com/bigquery/docs/write-api)** . This API provides a robust streaming endpoint that buffers and serializes rows (using the PyArrow engine) asynchronously in memory before committing them, ensuring that observability pipeline tasks don't block your user-facing agent execution turns.

## Ways to analyze agent log data

To understand and optimize your agent's performance, analyze and evaluate interaction logs in the following ways:

- **Direct SQL queries** : run custom queries in BigQuery to compute metrics like token consumption and execution latency. You can also use [`AI.GENERATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate) for automated root-cause analysis of errors, or perform joins with business tables to measure business impact.
- **Interactive dashboards** : connect visualization tools like [Data Studio](https://docs.cloud.google.com/data-studio/welcome) to prebuilt or custom BigQuery views to track agent health, error rates, and usage trends over time. Looker customers can also use a prebuilt [BigQuery Agent Analytics dashboard template](https://marketplace.looker.com/marketplace/detail/agent_analytics) (Looker Block) from the Looker Marketplace.
- **Jupyter notebooks** : [explore and experiment](https://docs.cloud.google.com/bigquery/docs/bigquery-agent-analytics#use-a-notebook) with log data using Python libraries, pandas, or BigFrames in interactive environments.
- **Python SDK** : [programmatically](https://docs.cloud.google.com/bigquery/docs/bigquery-agent-analytics#use-the-sdk) query, reconstruct, and audit agent execution traces directly in your application code or automated evaluation pipelines.

## Examples of working with agent log data

The following are common use cases and examples of working with agent log data in BigQuery.

### Observability and operational metrics

- [Query data](https://adk.dev/integrations/bigquery-agent-analytics/#query-recipes) to break down costs by agent flows and determine if a specific agent, such as a refinement agent, consumes a disproportionate amount of tokens compared to its contribution to final responses.
- Use the [BigQuery conversational analytics agent](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) for AI-powered root cause analysis by running queries with [the `AI.GENERATE` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate) . For example, "Analyze this conversation log and explain the root cause of the failure."

### Agent evaluation and quality analysis

- Rank conversations and measure agent rank over time by using the [`AI.SCORE` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score) .
- Identify conversation clusters where the agent failed to assist users by using a SQL query with [Vector Search](https://docs.cloud.google.com/bigquery/docs/vector-search-intro) , and then compare them to the user's original intent. This helps you identify gaps in the agent's tools or knowledge base.

### Business insights and contextualization

To contextualize agent data, join the `agent_events` table with other business tables. For example, show the average order value (AOV) for customers who interacted with the AI agent versus customers who used the search bar.

For more examples, see the [query recipes](https://adk.dev/integrations/bigquery-agent-analytics/#query-recipes) .

### Use a Jupyter notebook to work with agent logs

Use this [example Colab Jupyter notebook](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK/blob/main/examples/dashboard_v2.ipynb) to interactively query, visualize, and evaluate agent logs.

## Use the BigQuery agent analytics SDK

The [BigQuery agent analytics SDK](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK) is an open-source Python library that provides a consumption and evaluation layer for long-term agent observability. Dashboards and notebooks are excellent for ad hoc exploration, and the SDK provides a way to systematically analyze and audit agent behavior at scale.

### What you can do with the SDK

You can perform the following tasks using the BigQuery agent analytics SDK. For detailed examples of log analysis, see the [GitHub repository for the SDK](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK/blob/main/SDK.md) .

- **Trace reconstruction** : reconstruct polymorphic event logs into causal chains of events to debug sessions across multiple turns, including nested tool and LLM calls.
- **Deterministic and semantic evaluation** : assess agent quality against rule-based criteria, such as latency, turn counts, and error rates, as well as semantic criteria, such as correctness, sentiment, and hallucination.
- **Trajectory matching** : compare actual agent execution paths against expected golden trajectories to verify step efficiency and whether tools were used in the correct order.
- **Behavioral monitoring and drift detection** : perform statistical analyses over non-deterministic agent outputs, monitor user request distributions, and detect production regression or semantic drift.
- **Long-horizon agent memory** : provide agents with cross-session context, user profile semantic retrieval, and token-budget-aware episodic memory stored natively in BigQuery.
- **Context graph materialization** : transform flat `agent_events` logs into a queryable BigQuery Graph property graph to trace agent decisions, options weighed, and outcomes.

### Log and analyze agent activity

The SDK reads and evaluates events that a logging integration writes. A typical workflow involves the following steps:

1.  **Log interactions** : in your agent orchestration framework, attach a logging integration, such as the `BigQueryAgentAnalyticsPlugin` in ADK or the `BigQueryCallbackHandler` in LangGraph. When users interact with your agent, the integration streams the events asynchronously to BigQuery by using the high-throughput Storage Write API (gRPC). This step doesn't require the SDK.

2.  **Initialize the client** : connect to your log dataset from the Python SDK:

    ```python
    from google.cloud import bigquery
    from bigquery_agent_analytics import Client

    client = Client(
        project_id="YOUR_PROJECT_ID",
        dataset_id="YOUR_DATASET_ID",
        table_id="agent_events",
    )
    ```

    The snippet uses the following components:

    - `client` : the parent `Client` instance that programmatically routes queries and manages active database connections.
    - `project_id` : the Google Cloud project ID housing the target dataset.
    - `dataset_id` : the BigQuery dataset name storing logs.
    - `table_id` : the table that stores the logged events ( `agent_events` by default). This value must match the table that your logging integration writes to. For example, `BigQueryCallbackHandler` in `langchain-google-community` version 4.0.0 and earlier writes to `agent_events_v2` by default.

3.  **Reconstruct a session trace** : fetch a specific conversation session to visualize and review the exact sequence of events:

    ```python
    trace = client.get_session_trace(
        session_id="YOUR_SESSION_ID"
    )
    trace.render()
    ```

    The snippet uses the following components:

    - `trace` : the hydrated `Trace` object housing the reconstructed causally linked hierarchical DAG span tree of all user and agent actions.
    - `YOUR_SESSION_ID` : the unique ID of the session you want to inspect.

4.  **Run automated evaluations** : programmatically score session trajectories or check for regression against a golden test suite:

    ```python
    from bigquery_agent_analytics import (
        LLMAsJudge,
        TraceFilter,
    )

    # Run semantic evaluations across target sessions
    evaluator = LLMAsJudge.correctness()
    filters = TraceFilter(session_ids=["session_1", "session_2"])

    report = client.evaluate(evaluator, filters=filters)
    print(f"Evaluation Pass Rate: {report.pass_rate:.2%}")
    ```

    The snippet uses the following components:

    - `evaluator` : the semantic ( `LLMAsJudge` ) evaluator used to score sessions (you can also run rule-based `SystemEvaluator` checks or combine evaluators into a weighted `GraderPipeline` ).
    - `filters` : the `TraceFilter` instance specifying the `session_ids` list (or time window and agent filters) to run batch evaluations against in BigQuery.
    - `report` : the resulting `EvaluationReport` object containing raw session grades, metric summaries, and auto-rater feedback.

### Trace agent decisions with a context graph

Beyond row-level `agent_events` logs, the BigQuery agent analytics SDK can materialize a **context graph** : a queryable [BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) property graph of your agent's decisions. The graph maps the requests that your agent handled, the options it weighed, and the outcomes it chose, so that you can trace *why* a decision happened using [Graph Query Language (GQL)](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-intro) without moving data to an external graph database.

The graph is defined by your BigQuery table DDL and a `CREATE PROPERTY GRAPH` schema. When you run the SDK's `bqaa context-graph` command, it reads the property graph definition from `INFORMATION_SCHEMA.PROPERTY_GRAPHS` and derives the entity and relationship extractions from your live table schemas:

```bash
bqaa context-graph \
    --project-id "YOUR_PROJECT_ID" \
    --dataset-id "YOUR_DATASET_ID" \
    --graph agent_decisions_graph \
    --lookback-hours 24
```

Replace the following:

- `YOUR_PROJECT_ID` : your Google Cloud project ID.
- `YOUR_DATASET_ID` : your BigQuery dataset ID.
- `24` : the number of hours to look back for events. You can change this value to adjust the time window.

## Integrate BigQuery agent analytics into your workflow

To integrate BigQuery agent analytics into your workflow, do the following:

1.  Set up the logging integration for your agent framework:

    - [ADK BigQuery agent analytics plugin guide](https://adk.dev/integrations/bigquery-agent-analytics/)
    - [LangGraph and LangChain BigQuery callback handler guide](https://docs.langchain.com/oss/python/integrations/callbacks/google_bigquery)

2.  Analyze the logged events with the [BigQuery agent analytics SDK](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK) , the [example Colab notebook](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK/blob/main/examples/dashboard_v2.ipynb) , or the [SQL query recipes](https://adk.dev/integrations/bigquery-agent-analytics/#query-recipes) .

## What's next

- [Explore the codelab](https://codelabs.developers.google.com/adk-bigquery-agent-analytics-plugin#0) .
