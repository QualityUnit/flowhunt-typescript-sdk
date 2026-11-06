# DaypartingResponse

Preserve why realized order share may be unavailable across hours.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**realized_order_share_unavailable_reason** | **string** |  | [default to undefined]
**hours** | [**Array&lt;DaypartingHourResponse&gt;**](DaypartingHourResponse.md) |  | [default to undefined]
**weekday_hours** | [**Array&lt;DaypartingWeekdayHourResponse&gt;**](DaypartingWeekdayHourResponse.md) |  | [default to undefined]
**days_of_month** | [**Array&lt;DaypartingDayOfMonthResponse&gt;**](DaypartingDayOfMonthResponse.md) |  | [default to undefined]
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]
**hour_comparisons** | [**Array&lt;ComparisonResponseDaypartingHourResponse&gt;**](ComparisonResponseDaypartingHourResponse.md) |  | [optional] [default to undefined]
**day_of_month_comparisons** | [**Array&lt;ComparisonResponseDaypartingDayOfMonthResponse&gt;**](ComparisonResponseDaypartingDayOfMonthResponse.md) |  | [optional] [default to undefined]
**day_of_month_comparison_unavailable_reason** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { DaypartingResponse } from 'flowhunt';

const instance: DaypartingResponse = {
    availability_reason,
    currency_code,
    realized_order_share_unavailable_reason,
    hours,
    weekday_hours,
    days_of_month,
    filter_options,
    window_totals,
    hour_comparisons,
    day_of_month_comparisons,
    day_of_month_comparison_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
