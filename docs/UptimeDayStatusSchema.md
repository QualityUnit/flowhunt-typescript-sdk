# UptimeDayStatusSchema

One cell of the 90-day availability bar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **string** |  | [default to undefined]
**checks** | **number** |  | [default to undefined]
**up_checks** | **number** |  | [default to undefined]
**down_checks** | **number** |  | [default to undefined]
**maintenance_checks** | **number** |  | [default to undefined]
**uptime_ratio** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeDayStatusSchema } from 'flowhunt';

const instance: UptimeDayStatusSchema = {
    day,
    checks,
    up_checks,
    down_checks,
    maintenance_checks,
    uptime_ratio,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
