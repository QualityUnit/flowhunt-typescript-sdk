# WorkspaceModelUpdateRequest

Partial update payload; only provided fields are changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**config** | [**Array&lt;WorkspaceModelConfigEntry&gt;**](WorkspaceModelConfigEntry.md) |  | [optional] [default to undefined]
**is_default** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { WorkspaceModelUpdateRequest } from 'flowhunt';

const instance: WorkspaceModelUpdateRequest = {
    name,
    config,
    is_default,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
