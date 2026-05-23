# FlowSessionHookRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hook_name** | **string** | The hook name to fire (must match a ChatHook trigger node) | [default to undefined]
**payload** | **{ [key: string]: any; }** | Arbitrary JSON payload for the hook | [optional] [default to undefined]
**flow_variables** | **{ [key: string]: any; }** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowSessionHookRequest } from 'flowhunt';

const instance: FlowSessionHookRequest = {
    hook_name,
    payload,
    flow_variables,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
