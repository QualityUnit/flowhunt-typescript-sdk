# CustomModelResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**custom_model_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**api_base_url** | **string** |  | [default to undefined]
**model_id** | **string** |  | [default to undefined]
**compatibility** | [**CustomModelCompatibility**](CustomModelCompatibility.md) |  | [default to undefined]
**provider** | [**CustomModelProvider**](CustomModelProvider.md) |  | [default to undefined]
**model_family** | [**CustomModelFamily**](CustomModelFamily.md) |  | [optional] [default to undefined]
**reasoning_effort** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { CustomModelResponse } from 'flowhunt';

const instance: CustomModelResponse = {
    custom_model_id,
    name,
    api_base_url,
    model_id,
    compatibility,
    provider,
    model_family,
    reasoning_effort,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
