# MCPConnectorTestTool

One tool advertised by the connector\'s MCP server during a test connection. Trimmed to fields the UI actually displays.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**description** | **string** |  | [optional] [default to '']
**input_schema** | **{ [key: string]: any; }** |  | [optional] [default to undefined]

## Example

```typescript
import { MCPConnectorTestTool } from 'flowhunt';

const instance: MCPConnectorTestTool = {
    name,
    description,
    input_schema,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
