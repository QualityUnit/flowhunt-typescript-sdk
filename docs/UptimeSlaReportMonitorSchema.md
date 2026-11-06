# UptimeSlaReportMonitorSchema

One monitor row in a monthly SLA report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**kind** | **string** |  | [optional] [default to KindEnum_Monitor]
**uptime_pct** | **number** |  | [optional] [default to undefined]
**target_pct** | **string** |  | [optional] [default to undefined]
**met** | **boolean** |  | [optional] [default to undefined]
**downtime_minutes** | **number** |  | [optional] [default to undefined]
**error_budget_minutes_total** | **number** |  | [optional] [default to undefined]
**error_budget_minutes_consumed** | **number** |  | [optional] [default to undefined]
**error_budget_minutes_remaining** | **number** |  | [optional] [default to undefined]
**incident_count** | **number** |  | [default to undefined]
**longest_incident_minutes** | **number** |  | [default to undefined]

## Example

```typescript
import { UptimeSlaReportMonitorSchema } from 'flowhunt';

const instance: UptimeSlaReportMonitorSchema = {
    monitor_id,
    domain_id,
    url,
    kind,
    uptime_pct,
    target_pct,
    met,
    downtime_minutes,
    error_budget_minutes_total,
    error_budget_minutes_consumed,
    error_budget_minutes_remaining,
    incident_count,
    longest_incident_minutes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
