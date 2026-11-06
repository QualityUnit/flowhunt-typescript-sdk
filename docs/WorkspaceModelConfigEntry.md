# WorkspaceModelConfigEntry

A single model reference inside a workspace model\'s ``config`` list.  Either a built-in model (identified by ``model_name``) or a workspace custom model (``custom_model`` is true and ``custom_model_id`` points at the ``custom_models`` row). ``custom_model_id`` is required for a custom model and dropped for a built-in one, so the serialised entry omits the field entirely unless it applies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**custom_model** | **boolean** |  | [default to undefined]
**model_name** | **string** |  | [default to undefined]
**custom_model_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { WorkspaceModelConfigEntry } from 'flowhunt';

const instance: WorkspaceModelConfigEntry = {
    custom_model,
    model_name,
    custom_model_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
