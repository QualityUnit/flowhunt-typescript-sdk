# AiShareOfVoiceOverviewResponse

Serialize AI share of voice counts, changes, and daily values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**current_percent** | **number** |  | [optional] [default to undefined]
**previous_percent** | **number** |  | [optional] [default to undefined]
**delta_percentage_points** | **number** |  | [optional] [default to undefined]
**current_numerator** | **number** |  | [optional] [default to undefined]
**current_denominator** | **number** |  | [optional] [default to undefined]
**previous_numerator** | **number** |  | [optional] [default to undefined]
**previous_denominator** | **number** |  | [optional] [default to undefined]
**series** | [**Array&lt;DailyValueResponse&gt;**](DailyValueResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AiShareOfVoiceOverviewResponse } from 'flowhunt';

const instance: AiShareOfVoiceOverviewResponse = {
    availability,
    current_percent,
    previous_percent,
    delta_percentage_points,
    current_numerator,
    current_denominator,
    previous_numerator,
    previous_denominator,
    series,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
