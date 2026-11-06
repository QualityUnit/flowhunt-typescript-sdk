# FlowSessionBackRequest

Optional body of a Back request; AI Studio sends it through its BFF.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interactive_auth_enabled** | **boolean** | Allow signed-in MCP OAuth for a run Back starts | [optional] [default to false]
**interactive_auth_return_route** | **string** |  | [optional] [default to undefined]
**operation_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowSessionBackRequest } from 'flowhunt';

const instance: FlowSessionBackRequest = {
    interactive_auth_enabled,
    interactive_auth_return_route,
    operation_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
