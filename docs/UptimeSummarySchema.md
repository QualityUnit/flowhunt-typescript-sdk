# UptimeSummarySchema

Uptime roll-up over a single window (e.g. 24h / 7d / 30d / 90d).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **number** |  | [default to undefined]
**total_checks** | **number** |  | [default to undefined]
**up_checks** | **number** |  | [default to undefined]
**down_checks** | **number** |  | [default to undefined]
**maintenance_checks** | **number** |  | [default to undefined]
**avg_response_time_ms** | **number** |  | [optional] [default to undefined]
**uptime_ratio** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeSummarySchema } from 'flowhunt';

const instance: UptimeSummarySchema = {
    window_days,
    total_checks,
    up_checks,
    down_checks,
    maintenance_checks,
    avg_response_time_ms,
    uptime_ratio,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
