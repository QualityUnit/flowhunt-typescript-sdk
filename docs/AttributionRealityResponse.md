# AttributionRealityResponse

Carry currency and availability with the daily attribution comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**days** | [**Array&lt;AttributionRealityDayResponse&gt;**](AttributionRealityDayResponse.md) |  | [default to undefined]
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]
**day_comparisons** | [**Array&lt;ComparisonResponseAttributionRealityDayResponse&gt;**](ComparisonResponseAttributionRealityDayResponse.md) |  | [optional] [default to undefined]
**per_day_comparison_unavailable_reason** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AttributionRealityResponse } from 'flowhunt';

const instance: AttributionRealityResponse = {
    availability_reason,
    currency_code,
    days,
    filter_options,
    window_totals,
    day_comparisons,
    per_day_comparison_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
