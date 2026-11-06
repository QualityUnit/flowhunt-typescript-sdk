# UptimeOverviewResponse

Serialize fixed-window uptime and current monitor state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**window_days** | **number** |  | [optional] [default to 30]
**percentage** | **number** |  | [optional] [default to undefined]
**eligible_checks** | **number** |  | [optional] [default to 0]
**reachable_checks** | **number** |  | [optional] [default to 0]
**degraded_checks** | **number** |  | [optional] [default to 0]
**enabled_count** | **number** |  | [optional] [default to 0]
**down_count** | **number** |  | [optional] [default to 0]
**degraded_count** | **number** |  | [optional] [default to 0]
**paused_credits_count** | **number** |  | [optional] [default to 0]
**start** | **string** |  | [optional] [default to undefined]
**end** | **string** |  | [optional] [default to undefined]
**days** | [**Array&lt;UptimeDayOverviewResponse&gt;**](UptimeDayOverviewResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeOverviewResponse } from 'flowhunt';

const instance: UptimeOverviewResponse = {
    availability,
    window_days,
    percentage,
    eligible_checks,
    reachable_checks,
    degraded_checks,
    enabled_count,
    down_count,
    degraded_count,
    paused_credits_count,
    start,
    end,
    days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
