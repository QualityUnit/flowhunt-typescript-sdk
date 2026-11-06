# WebMcpToolSchema

One agent-callable WebMCP tool declared by the page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**description** | **string** |  | [optional] [default to '']
**params** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**mutating** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { WebMcpToolSchema } from 'flowhunt';

const instance: WebMcpToolSchema = {
    name,
    description,
    params,
    mutating,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
