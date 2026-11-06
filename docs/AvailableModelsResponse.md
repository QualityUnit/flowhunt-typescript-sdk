# AvailableModelsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grouped_options** | **{ [key: string]: Array&lt;string&gt;; }** |  | [default to undefined]
**custom_model_labels** | **{ [key: string]: string; }** |  | [default to undefined]
**custom_model_families** | [**{ [key: string]: CustomModelFamily; }**](CustomModelFamily.md) |  | [default to undefined]
**workspace_default_model** | **string** |  | [optional] [default to undefined]
**workspace_model_primary** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**flowhunt_auto_models** | **{ [key: string]: Array&lt;string&gt;; }** |  | [optional] [default to undefined]

## Example

```typescript
import { AvailableModelsResponse } from 'flowhunt';

const instance: AvailableModelsResponse = {
    grouped_options,
    custom_model_labels,
    custom_model_families,
    workspace_default_model,
    workspace_model_primary,
    flowhunt_auto_models,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
