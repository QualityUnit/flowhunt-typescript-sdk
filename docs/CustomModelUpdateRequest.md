# CustomModelUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**api_base_url** | **string** |  | [optional] [default to undefined]
**model_id** | **string** |  | [optional] [default to undefined]
**api_key** | **string** |  | [optional] [default to undefined]
**compatibility** | [**CustomModelCompatibility**](CustomModelCompatibility.md) |  | [optional] [default to undefined]
**provider** | [**CustomModelProvider**](CustomModelProvider.md) |  | [optional] [default to undefined]
**reasoning_effort** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CustomModelUpdateRequest } from 'flowhunt';

const instance: CustomModelUpdateRequest = {
    name,
    api_base_url,
    model_id,
    api_key,
    compatibility,
    provider,
    reasoning_effort,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
