# LinkedInPerformanceResponse

Carry availability, filters and comparisons for daily performance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**days** | [**Array&lt;LinkedInPerformanceDayResponse&gt;**](LinkedInPerformanceDayResponse.md) |  | [default to undefined]
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]
**day_comparisons** | [**Array&lt;ComparisonResponseLinkedInPerformanceDayResponse&gt;**](ComparisonResponseLinkedInPerformanceDayResponse.md) |  | [optional] [default to undefined]
**per_day_comparison_unavailable_reason** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkedInPerformanceResponse } from 'flowhunt';

const instance: LinkedInPerformanceResponse = {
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
