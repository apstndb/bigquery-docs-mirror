---
name: documents/docs.cloud.google.com/bigquery/docs/gemini-set-up
uri: https://docs.cloud.google.com/bigquery/docs/gemini-set-up
title: Enable Gemini
description: Describes how to enable Gemini features in BigQuery.
data_source: docs.cloud.google.com
---

# Enable Gemini

Gemini provides AI assistance to help you do the following:

- **Explore and understand your data with data insights** . Data insights offers an automated, intuitive way to uncover patterns and perform statistical analysis by using insightful queries that are generated from the metadata of your tables. This feature is especially helpful in addressing the cold-start challenges of early data exploration. For more information, see [Generate data insights in BigQuery](https://docs.cloud.google.com/bigquery/docs/data-insights) .
- **Chat with your data using conversational analytics** . Conversational analytics lets you have natural language conversations with your data. You can create data agents configured with custom metadata, instructions, glossary terms, and verified queries to establish business logic. You can also start direct conversations with data sources, including tables, views, graphs, and Lakehouse tables. For more information, see [Conversational analytics overview](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) .
- **Discover, transform, query, and visualize data with BigQuery data canvas** . You can use natural language with Gemini to find, join, and query table assets, visualize results, and seamlessly collaborate with others throughout the entire process. For more information, see [Analyze with data canvas](https://docs.cloud.google.com/bigquery/docs/data-canvas) .
- **Get assisted SQL and Python data analysis** . You can use Gemini to generate or suggest code in either SQL or Python, and to explain an existing SQL query. You can also use natural language queries to begin data analysis. To learn how to generate, complete, and summarize code, see the following documentation:  
  - SQL code assist
    - [Use the SQL generation tool](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#use_the_sql_generation_tool)
    - [Prompt to generate SQL queries](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#chat)
    - [Generate SQL queries with Gemini Cloud Assist](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#chat) ( [Preview](https://cloud.google.com/products#product-launch-stages) )
    - [Convert comments to SQL](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#natural_language) ( [Preview](https://cloud.google.com/products#product-launch-stages) )
    - [Complete a SQL query](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#complete_a_sql_query) ( [Preview](https://cloud.google.com/products#product-launch-stages) )
    - [Explain a SQL query](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#explain_a_sql_query)
  - Python code assist
    - [Generate Python code with the code generation tool](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#generate_python_code)
    - [Generate Python code with Gemini Cloud Assist](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#chat-python) ( [Preview](https://cloud.google.com/products#product-launch-stages) )
    - [Python code completion](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#complete_python_code)
    - [Generate BigQuery DataFrames Python code](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#dataframe) ( [Preview](https://cloud.google.com/products#product-launch-stages) )
- **Prepare data for analysis** . Data preparation in BigQuery gives you context aware, AI-generated transformation recommendations to cleanse data for analysis. For more information, see [Prepare data with Gemini](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions) .
- **Build and modify data pipelines with the Data Engineering Agent** . The Data Engineering Agent helps you build, modify, and troubleshoot data pipelines using natural language prompts. In addition to SQL logic, the agent proactively generates semantic metadata—such as field descriptions, table overviews, and generic aspects like system and type information—ensuring your data assets are discoverable from the moment of creation. For more information, see [Use the Data Engineering Agent to build and modify data pipelines.](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines)
- **Customize your SQL translations with translation rules** . ( [Preview](https://cloud.google.com/products#product-launch-stages) ) Create Gemini-enhanced translation rules to customize your SQL translations when using the [interactive SQL translator](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator) . You can describe changes to the SQL translation output using natural language prompts or specify SQL patterns to find and replace. For more information, see [Create a translation rule](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator#create-apply-rules) .

Before you can use Gemini features, which offer AI-powered assistance for your data analytics, your team must enable required APIs and grant roles.

Gemini doesn't use your prompts or its responses as data to train its models without your express permission. For more information about how Google uses your data, see [How Gemini products in Google Cloud use your data](https://docs.cloud.google.com/gemini/docs/discover/data-governance) .

> As an early-stage technology, Gemini for Google Cloud products can generate output that seems plausible but is factually incorrect. We recommend that you validate all output from Gemini for Google Cloud products before you use it. For more information, see [Gemini for Google Cloud and responsible AI](https://docs.cloud.google.com/gemini/docs/discover/responsible-ai) .

> **Note** : Gemini doesn't support the same compliance and security offerings as BigQuery. You should only set up Gemini for BigQuery projects that don't require [compliance offerings that aren't supported by Gemini](https://docs.cloud.google.com/gemini/docs/discover/certifications) . For information about how to turn off or prevent access to Gemini features in BigQuery, see [Turn off Gemini features in BigQuery](https://docs.cloud.google.com/bigquery/docs/gemini-set-up#turn-off) .

## Enable required APIs and grant roles

To use Gemini features in BigQuery, you must enable required APIs and grant required Identity and Access Management (IAM) roles. A service administrator or project owner with the [`serviceusage.services.enable` IAM permission](https://docs.cloud.google.com/iam/docs/roles-permissions/serviceusage#serviceusage.services.enable) usually performs this step. For a list of APIs and services used by BigQuery, see [Manage BigQuery API dependencies](https://docs.cloud.google.com/bigquery/docs/service-dependencies) .

1.  In the Google Cloud console, with your project selected, go to the **BigQuery Studio** page.

2.  View a Gemini feature in the Google Cloud console. For example, in BigQuery Studio, hover over the pen_spark **Gemini settings** button.

    ![Gemini button in the BigQuery toolbar.](https://docs.cloud.google.com/static/gemini/images/gemini-assistant-link-disabled.png)

    The console prompts you to enable additional Google Cloud APIs.

3.  Click **Continue** to start enabling required Google Cloud APIs. A side panel lists the APIs required to use Gemini features in BigQuery.

4.  For each required API, click **Enable** to enable the API for the current project, and then click **Next** .

5.  To grant principals the IAM roles required to use Gemini, enter the user names of the principals. The following roles grant the permissions required to use Gemini:

    - [BigQuery Studio User](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.studioUser)
    - [BigQuery Studio Admin](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.studioAdmin)

    Gemini requires the following permissions:

    - **cloudaicompanion.entitlements.get**
    - **cloudaicompanion.instances.completeCode**
    - **cloudaicompanion.instances.completeTask**
    - **cloudaicompanion.instances.generateCode**
    - **cloudaicompanion.operations.get**
    - **cloudaicompanion.topics.create**

6.  Click **Next** .

7.  Click **Close** .

## Where to interact with Gemini features in BigQuery

You can use Gemini to do the following in BigQuery Studio:

- To [generate data insights](https://docs.cloud.google.com/bigquery/docs/generate-table-insights#insights-bigquery-table) , go to the **Insights** tab for a table entry, where you can identify patterns, assess quality, and run statistical analysis across your BigQuery data.
- To use [conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) , go to the BigQuery **Agents** page. To create, manage, and chat with [data agents](https://docs.cloud.google.com/bigquery/docs/create-data-agents) , click **Agent catalog** . To view your [conversations](https://docs.cloud.google.com/bigquery/docs/create-conversations) , click **Recent chats** .
- To use data canvas, [create a data canvas or use data canvas](https://docs.cloud.google.com/bigquery/docs/data-canvas#work-with-data-canvas) from a table or query to explore data assets with natural language and share your canvases.
- To use natural language to generate [SQL queries](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#generate_a_sql_query) or [Python code](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#complete_python_code) , use [comments in code](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#generate_sql_from_a_comment) or the [SQL generation tool](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#use_the_sql_generation_tool) . You can also receive [suggestions with autocomplete while typing](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#complete_a_sql_query) .
- To prepare data for analysis, on the **Home** tab under **Create new** \> **Data engineering and analysis** , click **Data preparation** (or in the editor tab bar, click **More options** next to **SQL query** , and then select **Data engineering and analysis** \> **Data preparation** ). For more information, see [Open the data preparation editor in BigQuery](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions#open-data-prep-editor) .

## Turn on Gemini features

If you're a data analyst, data scientist, or developer who wants to use specific Gemini features to write SQL queries and Python code, then you can toggle certain Gemini features in the Google Cloud console. To learn how to toggle features, see [Before you begin](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#before_you_begin) in "Write queries with Gemini assistance."

### Use data insights and automated metadata generation features

BigQuery data insights and automated metadata generation features are available to customers using BigQuery on-demand compute, Enterprise edition, or Enterprise Plus edition. The quota for data insights scans and metadata generation is based on the use of these compute models at the organization level. For information about quotas for these features, see [Quotas and limits](https://docs.cloud.google.com/gemini/docs/quotas) .

### Enable Gemini preview features in BigQuery

Certain Gemini features in BigQuery that are in [Preview](https://cloud.google.com/products#product-launch-stages) are part of the trusted tester program. To request access to these features, an administrator must complete the [Pre-GA Sign-up form](https://goo.gle/gemini-in-bq-preview) . Gemini pre-GA feature access is enabled periodically in batches.

Preview features that require sign-up include the following:

- Automated metadata generation for data insights (Preview)
- Dataset insights with BigQuery knowledge engine (Preview)

## Turn off Gemini features in BigQuery

To prevent a user from using Gemini features, revoke the specific `cloudaicompanion` IAM permissions that grant access to these capabilities, as detailed in [Enable necessary APIs and grant roles](https://docs.cloud.google.com/bigquery/docs/gemini-set-up#enable-api) .

To turn off specific Gemini features:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the toolbar, click pen_spark **Gemini settings** .

3.  Clear the Gemini features that you want to turn off.

To turn off all Gemini products, see [Turn off the Gemini for Google Cloud API](https://docs.cloud.google.com/gemini/docs/turn-off-gemini#companion-api) .

## Security, privacy, and compliance

There are several controls that support the security of Gemini and can help you meet the privacy and regulatory requirements that apply to your business. Gemini features in BigQuery are built on Google Cloud infrastructure. Your data remains in your control. For more information, see [Service Specific Terms](https://cloud.google.com/terms/service-terms) .

The following controls apply to Generally Available (GA) Gemini features in BigQuery:

- **Your data is not used for training models without your permission.** Google does not use your prompts, responses, or schema information to train its models unless you explicitly opt in.
- **Your BigQuery data remains within your chosen location.** Gemini features in BigQuery respect your BigQuery data at rest data residency settings. The core BigQuery engine that runs queries and stores your data continues to honor your location constraints. For more information, see [How Gemini processes BigQuery data](https://docs.cloud.google.com/bigquery/docs/gemini-set-up#how-gemini-processes-data) .
- **Gemini features in BigQuery are covered by Google security and compliance offerings.** Coverage includes certifications like SOC 1/2/3, ISO/IEC 27001, and [HIPAA compliance](https://cloud.google.com/security/compliance/hipaa) . For more information, see [Google security and compliance offerings](https://cloud.google.com/security/compliance/offerings) .

The security, privacy, and compliance for Google Cloud services are a [shared responsibility](https://docs.cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate) . Google secures the infrastructure that Google Cloud services run on, and it provides you with tools such as access controls to let you manage who has access to your services and resources. For more information about how the infrastructure is secured, see [Google infrastructure security design overview](https://docs.cloud.google.com/docs/security/infrastructure/design) .

Because Gemini is an evolving technology, it can generate output that's plausible-sounding but factually incorrect. We recommend that you validate all output from Gemini before you use it. For more information, see [Google Cloud with Gemini and responsible AI](https://docs.cloud.google.com/gemini/docs/discover/responsible-ai) .

### Gemini architecture

The following diagram shows the architecture of Gemini features in BigQuery.

![Chart of Gemini features in BigQuery global and EU and US jurisdictions.](https://docs.cloud.google.com/static/bigquery/images/ginbq-region-jurisdictions.svg)

> **Important:** Most Gemini features in BigQuery process data in the `US` or `EU` jurisdictions where the data resides (with global fallback for other locations), while specific agents offer regional processing. To learn more about where Gemini features in BigQuery process your data, see [Locations](https://docs.cloud.google.com/bigquery/docs/gemini-set-up#locations) .

### How Gemini uses your data

To provide accurate results, Gemini requires access to both your [Customer Data](https://cloud.google.com/terms/data-processing-addendum) and metadata in BigQuery for enhanced features, which include the following:

- SQL generation tool
- Prompt to generate SQL queries
- Convert comments to SQL
- Complete a SQL query
- Explain a SQL query
- Generate python code
- Python code completion
- Conversational analytics
- Data canvas
- Data preparation
- Data insights

Enabling Gemini features in BigQuery grants Gemini permission to access this data, which includes your tables and query history. Gemini doesn't use your data to train or fine-tune its models unless you explicitly opt in.

### How Gemini processes BigQuery data

Gemini respects your BigQuery data at rest data residency settings. The core BigQuery engine that runs queries and stores your data continues to honor your location constraints.

When a user uses Gemini features in BigQuery, a prompt and its relevant context are sent to Google's large language models (LLMs) for processing. Google manages the specific models used to generate Gemini responses.

1.  **Prompt.** A user enters a prompt as a natural language question, such as "Show me the top 5 customers by sales last quarter". Or, a user types a partial SQL or Python snippet in the Google Cloud console in BigQuery Studio with Gemini enabled.
2.  **Contextualization.** Gemini accesses the relevant metadata and schema of your BigQuery tables to add context to the user's prompt. Contextual information can include sampling data from tables and job histories. Gemini only has access to the resources to which the user has access.
3.  **Gemini processing.** The prompt and contextual information are sent to Gemini's LLMs for processing. Gemini doesn't retain or store contextual information. Gemini uses the existing BigQuery context that is stored in Knowledge Catalog and Spanner. This information resides in the same location as your data. Gemini generates a response, such as a SQL query, a data insight, or a Python code snippet.
4.  **Response.** The response is returned to the BigQuery interface. The user can then run the generated code, modify it, or continue to iterate on the response by using Gemini. You can provide feedback for Gemini features in the Google Cloud console. To learn more about providing feedback, see [Provide feedback](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#provide_feedback) .

### Security controls

Gemini uses the security controls of Google Cloud to help protect your data and resources. These controls include the following:

- **Authentication.** Users authenticate by using their Google Cloud credentials, which can be integrated with your existing identity provider.
- **Access controls.** You can use IAM to control who has access to Gemini and what actions they can perform.
- **Network security and VPC-SC.** Gemini traffic is encrypted in transit and at rest. You can also use [VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/vpc-sc) to create a security-enhanced perimeter around your BigQuery resources.

### Data protection and privacy

Gemini is designed to protect the privacy of your data. Google's privacy policies and commitments apply to all data processed by Gemini features in BigQuery.

- **Data encryption.** Your data is encrypted at rest and in transit.
- **Data access.** Google personnel have limited and audited access to your data.
- **Data residency.** Your BigQuery data-at-rest is stored and processed in the Google Cloud region you select.

### Certifications and capabilities

Generally available (GA) Gemini features in BigQuery are covered by [Google security and compliance offerings](https://cloud.google.com/security/compliance/offerings) , including SOC 1/2/3, ISO/IEC 27001, and [HIPAA compliance](https://cloud.google.com/security/compliance/hipaa) , and by [certifications and security for Gemini products in Google Cloud](https://docs.cloud.google.com/gemini/docs/discover/certifications) with the following exceptions:

- Gemini features in BigQuery don't provide data residency for individual locations. Gemini processing can be specified for data with the `US` - and `EU` -supported jurisdictions. Data outside these jurisdictions is processed globally. To learn more, see [Locations](https://docs.cloud.google.com/bigquery/docs/gemini-set-up#locations) .
- Cloud logging audit logs aren't available for Gemini user prompts and responses.
- Gemini features in BigQuery aren't included in supported [Assured Workload packages](https://docs.cloud.google.com/assured-workloads/docs/supported-products) .

### Secure and responsible use

You should adhere to the following best practices to help ensure the secure and responsible use of Gemini:

- Use IAM to give the least privilege necessary. For information about security best practices in BigQuery, see [Introduction to security and access controls in BigQuery](https://docs.cloud.google.com/bigquery/docs/access-control-intro) .
- Be mindful of the data you include in your natural language prompts, such as sensitive or personal information.
- Review and validate the responses generated by Gemini. Always treat AI-generated code and analysis as suggestions that require human review.
- Only enable Gemini for projects that don't require compliance offerings other than those described in [Certifications and capabilities](https://docs.cloud.google.com/bigquery/docs/gemini-set-up#certifications) . For information about how to turn off or prevent access to Gemini features in BigQuery, see [Turn off Gemini features in BigQuery](https://docs.cloud.google.com/bigquery/docs/gemini-set-up#turn-off) .

## Processing locations

Gemini processing occurs in the jurisdictional boundaries of the query location, or where the BigQuery dataset is stored. For example, if your BigQuery query location or dataset is in the `europe-west1` region, Gemini processing occurs in a location within the `EU` jurisdictional boundary. This design minimizes data movement and follows data governance best practices. This behavior applies to the following features:

- [SQL code assist](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini)
- [BigQuery data canvas](https://docs.cloud.google.com/bigquery/docs/data-canvas)
- [BigQuery data insights](https://docs.cloud.google.com/bigquery/docs/data-insights)

Certain features have specific regional processing models:

- [BigQuery Data Engineering Agent](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines#supported-locations) : supports dedicated service endpoints for `us` , `eu` , and `asia-northeast1` (Tokyo).
- [BigQuery Data Science Agent](https://docs.cloud.google.com/bigquery/docs/colab-data-science-agent#supported-locations) : supported in specific Colab Enterprise notebook regions.
- [BigQuery data preparation](https://docs.cloud.google.com/bigquery/docs/data-prep-introduction#supported-locations) : processing location depends upon whether you use standalone data preparation or pipelines.

For most Gemini features, the Gemini processing location can be controlled by an administrator by using the [`default_location` global configuration setting](https://docs.cloud.google.com/bigquery/docs/default-configuration#global-settings) at the project or organization level. BigQuery users can override this global default location in **Query settings** (under **Location** ) in BigQuery Studio. In cases where a query location setting isn't specified in configuration settings by an administrator or explicitly by the user in the query, Gemini uses the location derived from the query being edited. To learn more about how BigQuery determines query location, see [Run a query](https://docs.cloud.google.com/bigquery/docs/running-queries) .

Gemini determines the jurisdiction of `US` or `EU` based upon these controls. If a jurisdiction can't be determined, then the global processing location is used based on the [Gemini serving locations](https://docs.cloud.google.com/gemini/docs/locations) .

### Limitations

The following limitations apply when you identify where Gemini processes data:

- Gemini doesn't provide data residency for individual locations. Data processing can be specified for `US` and `EU` supported jurisdictions. Data outside these jurisdictions is processed globally.
- Gemini jurisdiction processing is only available for Gemini features that are generally available (GA).
- Gemini Cloud Assist only supports global Gemini processing. You can deny access to the GCA chat panel by removing the `geminicloudassist.agents.invoke` Identity and Access Management (IAM) permission for your users. To learn more about how to create custom roles, see [Create and manage custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) .

## Pricing

See [Gemini for Google Cloud pricing](https://cloud.google.com/products/gemini/pricing) .

## What's next

- Learn more about the [types of generative AI assistance available in Gemini](https://docs.cloud.google.com/gemini/docs/overview) .
- Learn [how to access and manage Gemini administrator controls](https://docs.cloud.google.com/gemini/docs/admin) .
