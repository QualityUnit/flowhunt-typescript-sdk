# MetaPerformanceResponse

Carry daily Meta performance and optional window comparisons.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**days** | [**Array&lt;MetaPerformanceDayResponse&gt;**](MetaPerformanceDayResponse.md) |  | [default to undefined]
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]
**day_comparisons** | [**Array&lt;ComparisonResponseMetaPerformanceDayResponse&gt;**](ComparisonResponseMetaPerformanceDayResponse.md) |  | [optional] [default to undefined]
**per_day_comparison_unavailable_reason** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MetaPerformanceResponse } from 'flowhunt';

const instance: MetaPerformanceResponse = {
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
