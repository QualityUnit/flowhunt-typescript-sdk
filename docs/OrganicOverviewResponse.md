# OrganicOverviewResponse

Serialize organic values together with comparison coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**current** | **number** |  | [optional] [default to undefined]
**previous** | **number** |  | [optional] [default to undefined]
**delta_percent** | **number** |  | [optional] [default to undefined]
**current_start** | **string** |  | [optional] [default to undefined]
**current_end** | **string** |  | [optional] [default to undefined]
**previous_start** | **string** |  | [optional] [default to undefined]
**previous_end** | **string** |  | [optional] [default to undefined]
**coverage_days_current** | **number** |  | [optional] [default to 0]
**coverage_days_previous** | **number** |  | [optional] [default to 0]
**series** | [**Array&lt;DailyValueResponse&gt;**](DailyValueResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { OrganicOverviewResponse } from 'flowhunt';

const instance: OrganicOverviewResponse = {
    availability,
    current,
    previous,
    delta_percent,
    current_start,
    current_end,
    previous_start,
    previous_end,
    coverage_days_current,
    coverage_days_previous,
    series,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
