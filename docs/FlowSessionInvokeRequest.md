# FlowSessionInvokeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** | The message | [default to undefined]
**post_back_url** | **string** |  | [optional] [default to undefined]
**interactive_auth_enabled** | **boolean** | Allow signed-in MCP OAuth for this invocation | [optional] [default to false]
**interactive_auth_return_route** | **string** |  | [optional] [default to undefined]
**operation_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowSessionInvokeRequest } from 'flowhunt';

const instance: FlowSessionInvokeRequest = {
    message,
    post_back_url,
    interactive_auth_enabled,
    interactive_auth_return_route,
    operation_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
