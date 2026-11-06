# AmICitedBlendedAcquisition

Connected-platform spend against measured new customers and shop revenue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**included_platforms** | **Array&lt;string&gt;** |  | [default to undefined]
**included_custom_channels** | **Array&lt;string&gt;** | Custom marketing channels whose spend is in total_spend_micros | [optional] [default to undefined]
**missing_platforms** | **Array&lt;string&gt;** |  | [default to undefined]
**unobserved_platforms** | **Array&lt;string&gt;** |  | [default to undefined]
**unavailable_reasons** | **Array&lt;string&gt;** |  | [default to undefined]
**is_partial** | **boolean** |  | [default to undefined]
**total_spend_micros** | **number** |  | [default to undefined]
**new_customers** | **number** |  | [default to undefined]
**revenue_micros** | **number** |  | [default to undefined]
**cac_micros** | **number** |  | [default to undefined]
**blended_roas** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedBlendedAcquisition } from 'flowhunt';

const instance: AmICitedBlendedAcquisition = {
    included_platforms,
    included_custom_channels,
    missing_platforms,
    unobserved_platforms,
    unavailable_reasons,
    is_partial,
    total_spend_micros,
    new_customers,
    revenue_micros,
    cac_micros,
    blended_roas,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
