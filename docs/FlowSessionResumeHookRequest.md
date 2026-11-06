# FlowSessionResumeHookRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hook_id** | **string** | The hook ID to resume | [default to undefined]
**message** | **string** | The user input message | [default to undefined]
**form_data** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**interactive_auth_enabled** | **boolean** | Allow signed-in MCP OAuth for a run a Back Keyword starts | [optional] [default to false]
**interactive_auth_return_route** | **string** |  | [optional] [default to undefined]
**operation_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowSessionResumeHookRequest } from 'flowhunt';

const instance: FlowSessionResumeHookRequest = {
    hook_id,
    message,
    form_data,
    interactive_auth_enabled,
    interactive_auth_return_route,
    operation_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
