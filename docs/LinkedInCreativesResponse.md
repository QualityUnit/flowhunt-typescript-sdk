# LinkedInCreativesResponse

Carry ranked LinkedIn creative delivery and fatigue signals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**baseline_days** | **number** |  | [default to undefined]
**trailing_days** | **number** |  | [default to undefined]
**rows** | [**Array&lt;LinkedInCreativeRowResponse&gt;**](LinkedInCreativeRowResponse.md) |  | [default to undefined]
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | [default to undefined]

## Example

```typescript
import { LinkedInCreativesResponse } from 'flowhunt';

const instance: LinkedInCreativesResponse = {
    filter_options,
    availability_reason,
    currency_code,
    baseline_days,
    trailing_days,
    rows,
    totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
