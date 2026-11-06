# WorkspaceModelResponse

A workspace model as returned by the API.  ``config`` is the ordered list of model references; each entry omits ``custom_model_id`` unless it is a custom model (routes serialise with ``response_model_exclude_none=True``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_model_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**config** | [**Array&lt;WorkspaceModelConfigEntry&gt;**](WorkspaceModelConfigEntry.md) |  | [optional] [default to undefined]
**is_default** | **boolean** |  | [optional] [default to false]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { WorkspaceModelResponse } from 'flowhunt';

const instance: WorkspaceModelResponse = {
    workspace_model_id,
    name,
    config,
    is_default,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
