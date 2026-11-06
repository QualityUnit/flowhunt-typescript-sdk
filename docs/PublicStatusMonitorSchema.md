# PublicStatusMonitorSchema

One public monitor row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**current_status** | **string** |  | [default to undefined]
**intraday_slots** | [**Array&lt;UptimeIntervalStatusSchema&gt;**](UptimeIntervalStatusSchema.md) |  | [optional] [default to undefined]
**days** | [**Array&lt;UptimeDayStatusSchema&gt;**](UptimeDayStatusSchema.md) |  | [optional] [default to undefined]
**uptime_percentage** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { PublicStatusMonitorSchema } from 'flowhunt';

const instance: PublicStatusMonitorSchema = {
    monitor_id,
    label,
    current_status,
    intraday_slots,
    days,
    uptime_percentage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
