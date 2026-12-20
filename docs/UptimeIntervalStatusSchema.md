# UptimeIntervalStatusSchema

One 15-minute cell of the 24h availability bar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket_start** | **string** |  | [default to undefined]
**checks** | **number** |  | [default to undefined]
**up_checks** | **number** |  | [default to undefined]
**degraded_checks** | **number** |  | [default to undefined]
**down_checks** | **number** |  | [default to undefined]
**maintenance_checks** | **number** |  | [default to undefined]
**blocked_checks** | **number** |  | [optional] [default to 0]
**uptime_ratio** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeIntervalStatusSchema } from 'flowhunt';

const instance: UptimeIntervalStatusSchema = {
    bucket_start,
    checks,
    up_checks,
    degraded_checks,
    down_checks,
    maintenance_checks,
    blocked_checks,
    uptime_ratio,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
