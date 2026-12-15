---
name: documents/docs.cloud.google.com/bigquery/docs/work-with-objectref
uri: https://docs.cloud.google.com/bigquery/docs/work-with-objectref
title: Work with ObjectRef values for Cloud Storage and Google Drive objects
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

# Work with ObjectRef values for Cloud Storage and Google Drive objects

`ObjectRef` is a specialized BigQuery [`STRUCT` type](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types#struct_type) that references unstructured data—such as images, documents, and audio—stored in Cloud Storage or Google Drive ( [Preview](https://cloud.google.com/products#product-launch-stages) ). `ObjectRef` values let you perform [multimodal analysis](https://docs.cloud.google.com/bigquery/docs/analyze-multimodal-data) in BigQuery. By passing these references to [`OBJ` functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions) , [AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview) , or [Python user-defined functions (UDFs)](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python) , you can extract insights, build data pipelines, and transform unstructured content into structured data within your SQL workflows.

## Schema

An `ObjectRef` value has the following fields, depending on the object source:

### Cloud Storage

| Name         | Type     | Mode       | Description                                                                                                                                                                                                                                                                                                                                    | Example                                                                                                                                |
|--------------|----------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `uri`        | `STRING` | `REQUIRED` | The Cloud Storage object's URI.                                                                                                                                                                                                                                                                                                                | `"gs://cloud-samples-data/vision/demo-img.jpg"`                                                                                        |
| `version`    | `STRING` | `NULLABLE` | The object generation.                                                                                                                                                                                                                                                                                                                         | `"1560286006357632"`                                                                                                                   |
| `authorizer` | `STRING` | `NULLABLE` | A BigQuery connection ID for [delegated access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#delegated-access) or `NULL` for [direct access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#direct-access) . The ID can have the following formats: `"region.connection"` or `"project.region.connection"` | `"myproject.us.myconnection"`                                                                                                          |
| `details`    | `JSON`   | `NULLABLE` | The object metadata or errors from processing the object. For Cloud Storage objects, it can include the fields `content_type` , `md5_hash` , `size` , and `updated` for the [object](https://docs.cloud.google.com/storage/docs/json_api/v1/objects) .                                                                                         | `{"gcs_metadata":{"content_type":"image/png","md5_hash":"dfbbb5cf034af026d89f2dc16930be15","size":915052,"updated":1560286006000000}}` |

The `content_type` field in the `gcs_metadata` field from the `details` column is fetched from Cloud Storage. You can set an object's [content type](https://docs.cloud.google.com/storage/docs/metadata#content-type) in Cloud Storage. If you omit it in Cloud Storage, then BigQuery infers the content type from the suffix of the URI.

### Google Drive

| Name         | Type     | Mode       | Description                                                                                                                                                                                                                                    | Example                                                                                                             |
|--------------|----------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `uri`        | `STRING` | `REQUIRED` | The Google Drive object's URI.                                                                                                                                                                                                                 | `"https://drive.google.com/file/d/{file_id}"`                                                                       |
| `version`    | `STRING` | `NULLABLE` | Always `NULL` for Google Drive. Google Drive objects don't support versioning.                                                                                                                                                                 | `NULL`                                                                                                              |
| `authorizer` | `STRING` | `NULLABLE` | Always `NULL` for Google Drive. Google Drive uses direct access only.                                                                                                                                                                          | `NULL`                                                                                                              |
| `details`    | `JSON`   | `NULLABLE` | The object metadata or errors from processing the object. For Google Drive objects, it can include the fields `file_name` , `content_type` , `size` , and `updated` . The `content_type` field is inferred from the Google Drive listing call. | `{"gdrive_metadata":{"file_name":"image.png","content_type":"image/png","size":915052,"updated":1560286006000000}}` |

## Create `ObjectRef` values for Cloud Storage objects

To create `ObjectRef` values for Cloud Storage objects, use one of the following methods:

- [Object tables](https://docs.cloud.google.com/bigquery/docs/object-table-introduction)
- The [`OBJ.MAKE_REF` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objmake_ref)
- The [`OBJ.LIST` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objlist)
- [Cloud Storage Insights datasets](https://docs.cloud.google.com/storage/docs/insights/dataset-tables-and-schemas#object-schema)

### Use object tables

Use an object table if you don't have URIs stored in a table and want to persist a list of all the objects from a Cloud Storage prefix. An object table stores the reference to an object in each row, and has a `ref` column that contains `ObjectRef` values. The following query uses the [`CREATE EXTERNAL TABLE` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_external_table_statement) to create an object table:

```googlesql
CREATE EXTERNAL TABLE mydataset.images
WITH CONNECTION `us.myconnection`
OPTIONS (uris=["gs://mybucket/images/*"], object_metadata="SIMPLE");

SELECT ref AS image_ref FROM mydataset.images;
```

`ObjectRef` values from an object table must have an authorizer for [delegated access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#delegated-access) . The authorizer connection is the same connection that you use to create the object table.

### Use the `OBJ.MAKE_REF` function with Cloud Storage

Use the [`OBJ.MAKE_REF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objmake_ref) function if you already have URIs stored in a table and want to create `ObjectRef` values from those URIs. The following queries show how to create `ObjectRef` values in the `image_ref` column from the `uri` column that contains Cloud Storage URIs:

```googlesql
-- Specify only the URI
SELECT *, OBJ.MAKE_REF(uri) AS image_ref FROM mydataset.images;
-- Specify the URI and the connection
SELECT *, OBJ.MAKE_REF(uri, "us.myconnection") AS image_ref FROM mydataset.images;
```

To modify the authorizers of an existing `ObjectRef` value, you can use the `OBJ.MAKE_REF` function:

```googlesql
-- Remove the authorizer
SELECT *, OBJ.MAKE_REF(ref, authorizer=>NULL) AS image_ref FROM mydataset.images;
-- Change the authorizer
SELECT *, OBJ.MAKE_REF(ref, authorizer=>"us.myconnection2") AS image_ref FROM mydataset.images;
```

The `OBJ.MAKE_REF` function accepts a nullable authorizer to support [direct access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#direct-access) and [delegated access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#delegated-access) .

### Use the `OBJ.LIST` function with Cloud Storage

Use the [`OBJ.LIST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objlist) function for spontaneous discovery. The `OBJ.LIST` function returns a table of metadata and `ObjectRef` values for files stored in Cloud Storage. The data can include documents, images, and audio.

`OBJ.LIST` replaces the need to manually construct `ObjectRef` values in a persistent table. You can quickly add Cloud Storage objects into AI functions to build spontaneous ETL pipelines that handle converting unstructured data to structured data. If you require a persistent, self-updating table that continuously tracks new objects that arrive in a bucket over time, you should create a standard BigQuery object table instead.

You can't mix Cloud Storage and Google Drive URIs in a single `OBJ.LIST` call. To query both, use `UNION ALL` with separate `OBJ.LIST` calls. However, you can pass both Cloud Storage and Google Drive `ObjectRef` values in the same row to `AI.*` functions.

The following example uses the wildcard character (\*) to discover specific file types in Cloud Storage, and it uses the `AI.IF` function to filter unstructured data. This query lists only the PNG files that contain an image of a dog.

```googlesql
SELECT
  uri,
  content_type,
  size
FROM
  OBJ.LIST('gs://mybucket/images/*.png')
WHERE
  AI.IF(('Does this image contain a dog?', ref))
ORDER BY
  uri;
```

### Use Cloud Storage Insights datasets

If you have a [Storage Insights dataset configured](https://docs.cloud.google.com/storage/docs/insights/configure-datasets) , then the dataset already includes a [`ref` column](https://docs.cloud.google.com/storage/docs/insights/dataset-tables-and-schemas#object-schema) that contains `ObjectRef` values. Any `ObjectRef` values created in Storage Insights datasets don't have an authorizer. To query these objects, you must either have [direct access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#direct-access) to the object or add an authorizer to the `ObjectRef` to use [delegated access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#delegated-access) .

## Create `ObjectRef` values for Google Drive objects

> **Preview**
>
> This product or feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA products and features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Note:** To use this feature, you must be added to the allowlist. To request access for your project, send an email to <bq-objectref-feedback@google.com> with your project ID. You can also contact this address for issues, questions, or feature requests.

You can create `ObjectRef` values for Google Drive objects by using the [`OBJ.MAKE_REF` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objmake_ref) or the [`OBJ.LIST` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objlist) .

### Limitations for Google Drive objects

- Google Drive is only supported in preview mode. To use this feature, you must be added to the allowlist. To request access for your project, send an email to <bq-objectref-feedback@google.com> with your project ID.
- Google Drive doesn't support versioning.
- Google Drive doesn't support delegated access.
- Google Drive doesn't support persistent object tables or Storage Insights.
- Google Drive shortcuts aren't resolved to their target files. Shortcuts appear with the `application/vnd.google-apps.shortcut` MIME type, have a size of `-1` , and fail in `AI.*` functions.
- You can't use personal root paths (such as `https://drive.google.com/drive/my-drive` ) or drive search endpoints (such as `search?q=` ) as URIs.
- You can't append a wildcard to a Google Drive folder URI (for example, `.../folders/12345/*.pdf` ) to filter contents. The wildcard suffix is silently ignored, and the `OBJ.LIST` function returns all files in the folder. To filter files, use a `WHERE` clause in your SQL query.
- [Unsupported Workspace types](https://docs.cloud.google.com/bigquery/docs/analyze-multimodal-data#limitations) produce a row-level error because they can't be exported.

#### Supported Google Drive URIs

You can use valid Google Drive web URLs with `OBJ.LIST` , including folder URIs and file URIs:

- **Folder URIs:** `https://drive.google.com/drive/folders/{folder_id}`
- **File URIs:**
  - `https://drive.google.com/file/d/{file_id}`
  - `https://drive.google.com/open?id={file_id}`
  - `https://docs.google.com/document/d/{file_id}`
  - `https://docs.google.com/spreadsheets/d/{file_id}`
  - `https://docs.google.com/presentation/d/{file_id}`

To list the contents of a Google Drive folder, you must use the `https://drive.google.com/drive/folders/{folder_id}` format. If you pass a folder ID using a file URI format such as `open?id={folder_id}` or `file/d/{folder_id}` , `OBJ.LIST` treats it as a single object and returns one row for the folder itself instead of listing its contents.

Folder listing is non-recursive and returns up to 10,000 files per folder.

#### File type and size limits

When passing Google Drive references to AI functions, the file contents are extracted and processed during query execution. No single file can exceed 7 MiB. This limit applies as follows:

- For binary files (such as PDFs or images), the limit applies to the raw file size.

- For Google Drive files, this limit applies to the size of the exported content, not the original source document. BigQuery automatically exports Google Drive documents into text-based formats for AI processing, as follows:

  - Google Docs are exported as Markdown ( `text/markdown` ).
  - Google Slides are exported as plain text ( `text/plain` ).
  - Google Sheets are exported as CSV ( `text/csv` ). Only the first tab is exported.

### Use the `OBJ.MAKE_REF` function with Google Drive

To analyze an individual Google Drive file without listing a folder or storing URIs in a table, pass the document URI directly to the [`OBJ.MAKE_REF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objmake_ref) function.

The following example uses `OBJ.MAKE_REF` with `AI.GENERATE` to extract a summary and action items from a single Google Doc:

```googlesql
SELECT
  result.summary,
  result.action_items
FROM (
  SELECT
    AI.GENERATE(
      (
        'Summarize this document and extract key action items.',
        OBJ.MAKE_REF('https://docs.google.com/document/d/1A2b3C4d5E6f7G8h9I0j')
      ),
      output_schema => 'summary STRING, action_items ARRAY<STRING>'
    ) AS result
);
```

### Use the `OBJ.LIST` function with Google Drive

To spontaneously discover and query files stored in Google Drive, use the [`OBJ.LIST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objlist) function. The function returns a table of metadata and `ObjectRef` values for Google Drive files, which can include documents, images, and audio.

You can't mix Cloud Storage and Google Drive URIs in a single `OBJ.LIST` call. To query both, use `UNION ALL` with separate calls.

The following example shows how to list all files in a Google Drive folder and filter them by MIME type:

```googlesql
SELECT
  uri,
  JSON_VALUE(ref.details, '$.gdrive_metadata.file_name') AS file_name,
  content_type,
  size
FROM
  OBJ.LIST('https://drive.google.com/drive/folders/1A2b3C4d5E6f7G8h9I0j')
WHERE
  content_type = 'application/pdf'
ORDER BY
  file_name;
```

The following example shows how to list all files in a Google Drive folder and filter them by filename:

```googlesql
SELECT
  uri,
  JSON_VALUE(ref.details, '$.gdrive_metadata.file_name') AS file_name,
  content_type,
  size
FROM
  OBJ.LIST('https://drive.google.com/drive/folders/1A2b3C4d5E6f7G8h9I0j')
WHERE
  JSON_VALUE(ref.details, '$.gdrive_metadata.file_name') LIKE '%.pdf'
ORDER BY
  file_name;
```

Because folder listings return sub-folders and shortcuts in Google Drive, you must filter them out before passing the files to an AI function.

The following example lists all files in a folder, filters out sub-folders ( `application/vnd.google-apps.folder` ) and shortcuts ( `application/vnd.google-apps.shortcut` ), and uses the `AI.GENERATE` function to extract structured properties from images:

```googlesql
SELECT
  uri,
  result.animal_type,
  result.item_color
FROM (
  SELECT
    uri,
    AI.GENERATE(
      ("What type of animal is this pet product for, and what is its primary color?", ref),
      output_schema => 'animal_type STRING, item_color STRING'
    ) AS result
  FROM
    OBJ.LIST('https://drive.google.com/drive/folders/1A2b3C4d5E6f7G8h9I0j')
  WHERE
    content_type NOT IN ('application/vnd.google-apps.folder', 'application/vnd.google-apps.shortcut')
);
```

## Authorizer and permissions

When you pass an `ObjectRef` value to `ObjectRef` functions, AI functions, or Python UDFs, those functions need to access the underlying object. You can authorize this access in two ways: direct access and delegated access.

### Direct access

With *direct access* , the user who runs the query accesses the object directly by using their own credentials. Direct access is used when the `ObjectRef` value has no authorizer.

Google Drive objects only support direct access. Passing an `authorizer` string to attempt delegated access causes downstream functions to fail. You must have at least viewer access to the target files, using end-user credentials (EUCs) or a service account. If you use a service account, the Google Drive files must be shared with the service account.

Direct access has the following restrictions:

- The user must have permission to access the objects.
- A query job using the [`AI.GENERATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate) , [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if) , [`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score) , or [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify) functions without a connection requires the user to have [additional permissions](https://docs.cloud.google.com/bigquery/docs/permissions-for-ai-functions#run_generative_ai_queries_with_end-user_credentials) . For Cloud Storage objects, the query can access only buckets and objects from the same project in which the job is executed.

For example, if you call the `AI.GENERATE` function on an `ObjectRef` value that doesn't have an authorizer, then the function reads the object as you. If you don't have permission to read the object, the function writes a `"permission denied"` error to the `status` column in the result.

The following example shows a Cloud Storage query that uses direct access:

```googlesql
SELECT AI.GENERATE(
  ("Summarize this document:",
  OBJ.MAKE_REF("gs://cloud-samples-data/vision/demo-img.jpg")));
```

The following example shows a Google Drive query that uses direct access:

```googlesql
SELECT AI.GENERATE(
  ("Summarize this document:",
  OBJ.MAKE_REF("https://drive.google.com/file/d/1A2b3C4d5E6f7G8h9I0j")));
```

### Delegated access

With *delegated access* , the user who runs the query delegates object access to a [BigQuery Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection) , which is specified in the `authorizer` field of the `ObjectRef` value. Delegated access can enable cross-project data access and is only supported for Cloud Storage objects.

To use delegated access, your data administrator must follow these steps to set up the connection and permissions:

- **One-time setup** . The data administrator must [set up a Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection) to manage the Cloud Storage bucket:
  1.  Create a new BigQuery Cloud resource connection or reuse an existing one in the project.
  2.  Look up the service account in the connection's metadata.
  3.  Grant the service account the [`storage.objects.get`](https://docs.cloud.google.com/storage/docs/access-control/iam-permissions#objects) permission for reads, or the [`storage.objects.create`](https://docs.cloud.google.com/storage/docs/access-control/iam-permissions#objects) permission for writes, in either the project or the Cloud Storage buckets. You can grant these permissions with the [Storage Object Viewer](https://docs.cloud.google.com/storage/docs/access-control/iam-roles#storage.objectViewer) or [Storage Object User](https://docs.cloud.google.com/storage/docs/access-control/iam-roles#storage.objectUser) roles.
- **Per-user setup** . The data administrator must grant users the [`bigquery.objectRefs.read`](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.objectRefs.read) permission for reads, or the [`bigquery.objectRefs.write`](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.objectRefs.write) permission for writes, to the BigQuery connection. You can grant these permissions with the [BigQuery ObjectRef Reader](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.objectRefReader) or [BigQuery ObjectRef Admin](https://docs.cloud.google.com/bigquery/docs/access-control#bigquery.objectRefAdmin) roles.

> **Caution:** The `bigquery.objectRefs.read` and `bigquery.objectRefs.write` permissions apply to the connection, not to individual tables or rows. Because these permissions are designed to grant connection-level access to any Cloud Storage object that the connection's service account can access (for example, through `OBJ.MAKE_REF` , `OBJ.LIST` , and `OBJ.GET_ACCESS_URL` ), don't use them with [row-level access policies](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro) . To generate signed URLs for an [object table](https://docs.cloud.google.com/bigquery/docs/object-table-introduction) with row-level access policies, query the object table with the [`EXTERNAL_OBJECT_TRANSFORM`](https://docs.cloud.google.com/bigquery/docs/object-table-introduction#signed_urls) function instead of using `bigquery.objectRefs.read` on the connection.

For example, if a user passes `ObjectRef` values that have an authorizer to an `AI.GENERATE` function, then the function verifies that the user has the `bigquery.objectRefs.read` permission, and then reads the objects by using the connection's service account. If the user or the service account has insufficient permissions, then the function writes a `"permission denied"` error to the `status` column in the result.

The following example shows a query that uses delegated access. It requires the following:

- The user has the `bigquery.objectRefs.read` permission on `connection1` .
- The service account for `connection1` has the `storage.objects.get` permission on the object.
- The service account for `connection2` has the Agent Platform User role.

```googlesql
SELECT AI.GENERATE(
  ("Describe this image:",
    OBJ.MAKE_REF("gs://cloud-samples-data/vision/demo-img.jpg", "us.connection1")),
  connection_id => "us.connection2");
```

Inside a VPC Service Controls perimeter, BigQuery blocks the [`OBJ.GET_ACCESS_URL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objget_access_url) and [`OBJ.GET_READ_URL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objget_read_url) functions at query planning time, even when the Cloud Storage bucket is in the same project or perimeter, or when you don't specify a connection. There's no SQL workaround to generate signed URLs.

In addition, AI functions can't process `ObjectRef` values that use delegated access inside a perimeter. Delegated access generates a signed HTTPS URL for the object, and signed URLs can't cross perimeter boundaries. When you pass a delegated-access `ObjectRef` value to an AI function, the function writes one of the following errors to the `status` column in the result:

- `INVALID_ARGUMENT: HTTP links are not supported for requests restricted by VPCSC.` This error occurs if your perimeter restricts Agent Platform.
- `Cannot fetch content from the provided URL` This error occurs if your perimeter restricts Cloud Storage.

Because the `ref` column of an [object table](https://docs.cloud.google.com/bigquery/docs/object-table-introduction) always uses the object table's connection as the authorizer, passing `ref` to an AI function inside a perimeter always returns this error. To analyze the object, pass an `ObjectRef` value without a connection (such as `OBJ.MAKE_REF(uri)` ) instead, which uses [direct access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#direct-access) and sends the Cloud Storage URI to the model without generating a signed URL.

### Best practices

Consider the following best practices when you decide whether to use direct or delegated access for Cloud Storage objects:

- Use *direct access* for a small team operating in a single project for both data storage and analysis. The data administrator uses Identity and Access Management to grant users access to BigQuery data and Cloud Storage data. Users can create `ObjectRef` values on demand without an authorizer to analyze objects by using their own credentials.
- Use *delegated access* for a large team operating across multiple projects, especially when data storage and analysis are decoupled. The data administrator can set up connections and create `ObjectRef` values for analysis ahead of time with a connection as their authorizer. This approach works with object tables or by using `OBJ.MAKE_REF` on a list of URIs. Then, the data administrator can share the table storing the `ObjectRef` values with analysts. The analysts don't need to access the original bucket to analyze the objects. Because delegated access grants access to all objects that the connection's service account can reach regardless of [row-level access policies](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro) on object tables or standard tables, scope each connection's Cloud Storage permissions to only the buckets or managed folders that its users are authorized to access.

## Errors

Functions that consume `ObjectRef` values report errors in two ways:

- Query failure: the query might fail with an error message and no result.
- Returned error values: the query succeeds, but the function might write errors as a part of the return value. For information about the format of the return value, see the reference page for the function you are using.

When a function returns an `ObjectRef` value, the `details` field of that value might contain an `errors` field. If it does, the value of that field is an array of errors. Each error has the following schema:

| Name      | Type     | Mode       | Description                                        | Example                                                                                                                                                                                             |
|-----------|----------|------------|----------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `code`    | `INT64`  | `REQUIRED` | Standard HTTP error code.                          | `400`                                                                                                                                                                                               |
| `message` | `STRING` | `REQUIRED` | A descriptive, user-friendly error message.        | `"Connection credential for myproject.us.nonexistent_connection cannot be used. Either the connection does not exist, or the user does not have sufficient permissions (bigquery.objectRefs.read)"` |
| `source`  | `STRING` | `REQUIRED` | The name of the function that triggered the error. | `"OBJ.MAKE_REF"`                                                                                                                                                                                    |

These are two common types of errors:

- Object error: the object URI or version provided doesn't exist.
- Authorizer error: the connection doesn't exist or the user has no permission to use it for [delegated access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#delegated-access) .

The following query shows how to select `ObjectRef` values that contain errors from an [`Objectref` column](https://docs.cloud.google.com/bigquery/docs/objectref-columns) :

```googlesql
SELECT ref
FROM mydataset.images
WHERE ref.details.errors IS NOT NULL;
```

## What's next

- [Specify `ObjectRef` columns in table schemas](https://docs.cloud.google.com/bigquery/docs/objectref-columns) .
- [Analyze multimodal data](https://docs.cloud.google.com/bigquery/docs/analyze-multimodal-data) .
- Learn more about [ObjectRef functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions) .
