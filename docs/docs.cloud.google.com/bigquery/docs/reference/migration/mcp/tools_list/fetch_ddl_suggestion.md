---
name: documents/docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/fetch_ddl_suggestion
uri: https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/fetch_ddl_suggestion
title: 'MCP Tools Reference: bigquerymigration.googleapis.com'
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

## Tool: `fetch_ddl_suggestion`

Fetches the DDL suggestion for a given suggestion ID. If the state is not yet `SUCCEEDED` or `FAILED` , the suggestion is still in progress. Wait at least 5 seconds before rechecking the state, and don't call `generate_ddl_suggestion` again. This tool doesn't send completion notifications. Don't stop or wait for a callback. Keep polling. Pause before each check with a sleep command or a timer tool instead of checking immediately. The DDL is in `suggestion.suggestion_content` . For instructions on using it, see `generate_ddl_suggestion` .

The following code sample shows how to use `curl` to call the `fetch_ddl_suggestion` MCP tool.

**Curl Request**

```bash
curl --location 'https://bigquerymigration.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "fetch_ddl_suggestion",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

Request message for `FetchDdlSuggestion` .

### FetchDdlSuggestionRequest

**JSON representation**

```
{
  "projectNumber": string,
  "location": string,
  "suggestion": string
}
```

| Fields          |                                                     |
|-----------------|-----------------------------------------------------|
| `projectNumber` | `string` Required. The Google Cloud project number. |
| `location`      | `string` Required. The location.                    |
| `suggestion`    | `string` Required. The suggestion ID.               |

## Output Schema

Response message for `FetchDdlSuggestion` .

### FetchDdlSuggestionResponse

**JSON representation**

```
{
  "suggestion": {
    object (Suggestion)
  },
  "logs": [
    {
      object (Log)
    }
  ],
  "errorInfo": {
    object (ErrorInfo)
  }
}
```

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `suggestion` | `object ( `[`Suggestion`](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/fetch_ddl_suggestion#Output.Schema.Suggestion)` )` The DDL suggestion, in the source dialect. Note: When no metadata .ZIP file is available and the translation logs report `RelationNotFound` or `AttributeNotFound` , prepend the suggested DDL to the input query and re-translate. Then, remove the prepended DDL statements such as `CREATE TABLE` or `CREATE VIEW` from the final query keeping `SELECT *` if the inferred DDL expanded `*` into partial or placeholder columns. Report the `RelationNotFound` or `AttributeNotFound` warning and the suggested DDL to the user for review. If no DDL suggestion is generated, the suggestion field is empty, and the logs will contain an informational message. |
| `logs[]`     | `object ( `[`Log`](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/translate_query#Output.Schema.Log)` )` A list of logs generated during the DDL suggestion process.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `errorInfo`  | `object ( `[`ErrorInfo`](https://docs.cloud.google.com/bigquery/docs/reference/migration/mcp/tools_list/translate_query#Output.Schema.ErrorInfo)` )` The error information.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

### Suggestion

**JSON representation**

```
{
  "suggestion": string,
  "suggestionContent": string,
  "state": string
}
```

| Fields              |                                                                                      |
|---------------------|--------------------------------------------------------------------------------------|
| `suggestion`        | `string` The ID of the suggestion.                                                   |
| `suggestionContent` | `string` The suggestion.                                                             |
| `state`             | `string` The current state of the suggestion, for example, `SUCCEEDED` or `FAILED` . |

### Log

**JSON representation**

```
{
  "severity": string,
  "category": string,
  "message": string,
  "action": string,
  "effect": string,
  "impactedObject": string
}
```

| Fields           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `severity`       | `string` Severity of the translation record, for example, `INFO` , `WARNING` , or `ERROR` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `category`       | `string` Category of the error or warning, for example, `SyntaxError` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `message`        | `string` Detailed message of the record.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `action`         | `string` Recommended action to address the log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `effect`         | `string` The effect or impact of the issue noted in the log. Effect can be one of the following values: `CORRECTNESS` : Errors with this effect indicate that the translation service couldn't meaningfully process the translation. This is caused by issues in the user's input such as incorrect language or formatting, or using an unsupported file type. `COMPLETENESS` : Errors with this effect indicate that the translation service doesn't have sufficient information to complete the translation. This can be caused by missing information in the user's input such as missing metadata for name resolution. `COMPATIBILITY` : Errors with this effect indicate that the translation service encountered compatibility issues when it processed the translation. This can happen when the target platform doesn't support a feature used in the input script, and the translation service tries to make a semantic approximation for the target platform. `NONE` : Errors with this effect are purely informational messages that have no effect on the output. Effects are ordered by their stage in the translation process. For example, `CORRECTNESS` issues are identified before `COMPLETENESS` issues. |
| `impactedObject` | `string` Name of the object that is impacted by the log message.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

### ErrorInfo

**JSON representation**

```
{
  "reason": string,
  "domain": string,
  "metadata": {
    string: string,
    ...
  }
}
```

| Fields     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `reason`   | `string` The reason for the error. This is a constant value that identifies the proximate cause of the error. Error reasons are unique within a particular domain of errors. This should be at most 63 characters and match a regular expression of `[A-Z][A-Z0-9_]+[A-Z0-9]` , which represents UPPER_SNAKE_CASE.                                                                                                                                                                                                                                                                                                                                                                                               |
| `domain`   | `string` The logical grouping to which the "reason" belongs. The error domain is typically the registered service name of the tool or product that generates the error. Example: "pubsub.googleapis.com". If the error is generated by some common infrastructure, the error domain must be a globally unique value that identifies the infrastructure. For Google API infrastructure, the error domain is "googleapis.com".                                                                                                                                                                                                                                                                                     |
| `metadata` | `map (key: string, value: string)` Additional structured details about this error. Keys must match a regular expression of `[a-z][a-zA-Z0-9-_]+` but should ideally be lowerCamelCase. Also, they must be limited to 64 characters in length. When identifying the current value of an exceeded limit, the units should be contained in the key, not the value. For example, rather than `{"instanceLimit": "100/request"}` , should be returned as, `{"instanceLimitPerRequest": "100"}` , if the client exceeds the number of instances that can be created in a single (batch) request. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### MetadataEntry

**JSON representation**

```
{
  "key": string,
  "value": string
}
```

| Fields  |          |
|---------|----------|
| `key`   | `string` |
| `value` | `string` |

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ❌ \| Idempotent Hint: ✅ \| Read Only Hint: ✅ \| Open World Hint: ❌
