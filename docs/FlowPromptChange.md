# FlowPromptChange

System prompt of one agent before and after a flow version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **string** | Agent node ID | [default to undefined]
**agent_name** | **string** | Agent node name | [default to undefined]
**before** | **string** |  | [optional] [default to undefined]
**after** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowPromptChange } from 'flowhunt';

const instance: FlowPromptChange = {
    agent_id,
    agent_name,
    before,
    after,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
