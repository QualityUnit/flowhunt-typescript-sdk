# UptimeTimeseriesPointSchema

One bucket of the availability, response-time, and page-size chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket_start** | **string** |  | [default to undefined]
**checks** | **number** |  | [default to undefined]
**up_checks** | **number** |  | [default to undefined]
**maintenance_checks** | **number** |  | [default to undefined]
**blocked_checks** | **number** |  | [optional] [default to 0]
**avg_response_time_ms** | **number** |  | [optional] [default to undefined]
**avg_response_bytes** | **number** |  | [optional] [default to undefined]
**uptime_ratio** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeTimeseriesPointSchema } from 'flowhunt';

const instance: UptimeTimeseriesPointSchema = {
    bucket_start,
    checks,
    up_checks,
    maintenance_checks,
    blocked_checks,
    avg_response_time_ms,
    avg_response_bytes,
    uptime_ratio,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
