# ModelLimitsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_outputs** | **number** |  | [optional] [default to 1]
**step_options** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**guidance_options** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**duration_options** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**aspect_ratio_options** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**default_steps** | **number** |  | [optional] [default to undefined]
**min_steps** | **number** |  | [optional] [default to undefined]
**max_steps** | **number** |  | [optional] [default to undefined]
**max_reference_images** | **number** |  | [optional] [default to 10]
**resolution_type** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ModelLimitsResponse } from 'flowhunt';

const instance: ModelLimitsResponse = {
    max_outputs,
    step_options,
    guidance_options,
    duration_options,
    aspect_ratio_options,
    default_steps,
    min_steps,
    max_steps,
    max_reference_images,
    resolution_type,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
