# ModelResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **string** |  | [default to undefined]
**display_name** | **string** |  | [default to undefined]
**description** | **string** |  | [default to undefined]
**category** | **string** |  | [default to undefined]
**model_type** | **string** |  | [default to undefined]
**icon_hint** | **string** |  | [default to undefined]
**available_in_flow_v3** | **boolean** |  | [default to undefined]
**capabilities** | [**ModelCapabilitiesResponse**](ModelCapabilitiesResponse.md) |  | [default to undefined]
**limits** | [**ModelLimitsResponse**](ModelLimitsResponse.md) |  | [default to undefined]

## Example

```typescript
import { ModelResponse } from 'flowhunt';

const instance: ModelResponse = {
    slug,
    display_name,
    description,
    category,
    model_type,
    icon_hint,
    available_in_flow_v3,
    capabilities,
    limits,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
