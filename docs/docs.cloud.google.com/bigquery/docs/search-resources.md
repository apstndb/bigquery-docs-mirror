---
name: documents/docs.cloud.google.com/bigquery/docs/search-resources
uri: https://docs.cloud.google.com/bigquery/docs/search-resources
title: Search for resources
description: Use full catalog search in BigQuery to search for {{dynamic_data.site_values.cloud_name_short}} resources, such as BigQuery datasets and tables
data_source: docs.cloud.google.com
---

# Search for resources

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

You can use Gemini Cloud Assist or Knowledge Catalog search in BigQuery to find Google Cloud resources, such as datasets and tables, using natural language queries. Searching with everyday language against metadata that you create lets you discover the data assets you need without relying on exact keyword matches.

For more information about how to search for table data in BigQuery, see [Introduction to search in BigQuery](https://docs.cloud.google.com/bigquery/docs/search-intro) .

## Search for resources using Gemini Cloud Assist

To search for resources using Gemini Cloud Assist, do the following:

1.  Go to the **BigQuery** page.

2.  In the Google Cloud toolbar, click spark **Open or close Gemini Cloud Assist chat** to open Gemini Cloud Assist chat.

    ![Gemini Cloud Assist button in the BigQuery toolbar.](https://docs.cloud.google.com/static/bigquery/images/gemini-spark.png)

3.  In the **Enter a prompt** field, enter your prompt.

4.  Click send **Send prompt** .

The following sections provide examples of tasks that you can perform with Gemini Cloud Assist, along with sample prompts.

### Discover resources

Search for and learn about datasets and table resources in a single project or across multiple projects. Gemini Cloud Assist uses Knowledge Catalog to search your BigQuery resources. Searches are performed using your permissions. For example, if you don't have permission to view the metadata of a resource, then it won't show up in the results. Supported use cases include the following:

- **Search for a resource by name** . In the **Cloud Assist** panel, enter a prompt similar to the following:

  `Do I have any datasets named ecommerce?`

- **Ask about a table's metadata** . You can ask about a table by name, or let Gemini Cloud Assist infer which table you mean based on your chat history or which table is referenced in your active query tab. If you specify a table by name, then you must use the fully qualified name. You can ask about a table's schema or other metadata, such as partitioning and clustering. In the **Cloud Assist** panel, enter a prompt similar to the following:

  `What's the schema for `` PROJECT_NAME `` . `` DATASET_NAME `` . `` TABLE_NAME `` ?`

- **Ask where to find specific information** . In the **Cloud Assist** panel, enter a prompt similar to the following:

  `Where can I find demographics, such as age and location, for new users from the last year?`

## Search for resources using Knowledge Catalog

To search for resources using Knowledge Catalog, you must be a member of the BigQuery Knowledge Catalog search allowlist.

### Sign up for Preview

To sign up for Preview, your Google account representative must submit a request by filling out the [sign-up form](https://docs.google.com/forms/d/e/1FAIpQLSfeucdQXFDYl88JsxPCylt-iU0KxuQMN6VZRalS1vM4ZD0U0Q/viewform) . After you submit the form, the BigQuery team will contact you with next steps.

### Before you begin

Before you use natural language search in BigQuery to search for Google Cloud resources, complete the tasks in this section.

#### Required roles

To search for resources, you need at least one of the following [Knowledge Catalog IAM roles](https://docs.cloud.google.com/knowledge-catalog/docs/iam-roles#predefined-roles) on the project that is used for search: Dataplex Catalog Admin, Dataplex Catalog Editor, or Dataplex Catalog Viewer. Permissions on search results are checked independently of the selected project.

The search results in BigQuery are scoped according to your IAM permissions over the underlying resources. To search for a resource in BigQuery, you must have permissions to access the corresponding resource. For more information, see the [Search scope](https://docs.cloud.google.com/bigquery/docs/search-resources#search-scope) section of this document.

For example, to search for BigQuery datasets, tables, views, and models, you need respective permissions to access those resources. For more information, see [BigQuery permissions](https://docs.cloud.google.com/bigquery/docs/access-control#bq-permissions) . The following list describes the minimum permissions required:

- To search for a table, you need `bigquery.tables.get` permission for that table.
- To search for a dataset, you need `bigquery.datasets.get` permission for that dataset.

The [BigQuery Metadata Viewer role](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.metadataViewer) ( `roles/bigquery.metadataViewer` ) includes both the permissions `bigquery.tables.get` and `bigquery.datasets.get` , and it lets you search for any BigQuery resource.

For more information about granting roles, see [Manage access](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

#### Enable the API

To use search, ensure that you have enabled the Dataplex API. The Dataplex API is [enabled by default](https://docs.cloud.google.com/bigquery/docs/service-dependencies) for all new Google Cloud projects with BigQuery. If the Dataplex API isn't enabled in your project, see [Enable Knowledge Catalog](https://docs.cloud.google.com/knowledge-catalog/docs/enable-api) .

### Search for resources

1.  In the Google Cloud console, go to the BigQuery **Search** page.

2.  In the search field, enter your query in natural language and then press <span class="kbd"> Enter </span> . The following are some sample queries:

    - `Show me the datasets that contain taxi information`
    - `Find data on vaccine distribution across different countries`
    - `Get tables with historical temperature data for major world cities`
    - `Search for hurricane tracking and storm activity datasets`
    - `Population data by country`

3.  To filter your search, click **Filters** . The following filters are available:

    - **Scope** : search across the organization (default), the current project, or only for starred resources. For more information, see the [Search scope](https://docs.cloud.google.com/bigquery/docs/search-resources#search-scope) section of this document.
    - **Systems** : the Google Cloud service that the resource belongs to, such as BigQuery. The Knowledge Catalog system contains [entry groups](https://docs.cloud.google.com/knowledge-catalog/docs/ingest-custom-sources#entry-groups) .
    - **Projects** : the projects to search in.
    - **Type** : the resource type, such as BigQuery connection, Cloud Storage bucket, or database. Depending on the resource type, you can also filter by subtype, such as the connection type or SQL dialect.
    - **Select locations** : the locations to search in.
    - **Select datasets** : this limits search results to BigQuery resources that belong to the selected BigQuery datasets. In the **Type to filter** field, enter the name of the dataset.
    - **Annotations** : the Knowledge Catalog [aspect types](https://docs.cloud.google.com/knowledge-catalog/docs/about-aspects#aspect-types) that are associated with the resource that you're searching for. To filter by aspect values, click **Filter on annotation values** , and then select the values.

    To remove a filter, click **Clear** next to the specific filter that you want to remove. Or, to remove all filters, click **Clear Filters** .

    For more information about how filters are evaluated, see the [Filters](https://docs.cloud.google.com/bigquery/docs/search-resources#filters) section of this document.

4.  Optional: To view more information about a resource, in the search results, click the resource name.

    This opens a resource summary in a split pane. Do any of the following:

    - To open the resource in the service that the resource belongs to, click **Open in ` PRODUCT_NAME `** for the resource. For example, to open a BigQuery dataset in BigQuery Studio, click **Open in Studio** . The options that are available depend on the resource.
    - To view the Knowledge Catalog metadata that's associated with a resource, click **Open in Knowledge Catalog** for the resource.
    - If you have important search results that you want to bookmark, you can star them. Click **Star** for the resource. You can view starred resources in BigQuery Studio.
    - To close the resource summary in the split pane, click **Close** .

### Filters

Filters let you narrow down the search results.

When you provide filters in multiple sections, the filters are evaluated using the `AND` logical operator. The search results contain resources that match at least one condition from every selected section. For example, if you select the BigQuery system and the `dataset` resource type, the search results include BigQuery datasets but not Gemini Enterprise Agent Platform datasets.

If you select multiple filters within a single section, the filters are evaluated using the `OR` logical operator. For example, if you select the `dataset` resource type and the `table` resource type, the search results include both datasets and tables.

### Search scope

For projects that belong to a Google Cloud organization, search operates within the scope of that organization.

The search results respect permissions that you have over the resources. For example, if you have BigQuery metadata read access to a resource, that resource appears in your search results. If you have access to a BigQuery table but not to the dataset containing that table, the table still shows up as expected in the search results.

> **Note:** Permissions propagation to search might be delayed if the change affects a large number of resources or principals.

The search results include only those resources that belong to the same VPC Service Controls perimeter as the project under which search is performed. When using the Google Cloud console, this is the project that is selected in the console.

## What's next

- Learn how to [analyze data in BigQuery Studio](https://docs.cloud.google.com/bigquery/docs/query-overview#bigquery-studio) .
- Learn how to [use keyword search in Knowledge Catalog](https://docs.cloud.google.com/knowledge-catalog/docs/search-assets) .
