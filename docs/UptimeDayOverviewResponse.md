# UptimeDayOverviewResponse

Serialize one day of maintenance-aware uptime checks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**eligible_checks** | **number** |  | [default to undefined]
**reachable_checks** | **number** |  | [default to undefined]
**degraded_checks** | **number** |  | [default to undefined]

## Example

```typescript
import { UptimeDayOverviewResponse } from 'flowhunt';

const instance: UptimeDayOverviewResponse = {
    date,
    status,
    eligible_checks,
    reachable_checks,
    degraded_checks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
