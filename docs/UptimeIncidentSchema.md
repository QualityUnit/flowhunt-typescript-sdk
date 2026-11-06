# UptimeIncidentSchema

One downtime episode for the incident timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**incident_id** | **string** |  | [default to undefined]
**monitor_id** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**started_at** | **string** |  | [default to undefined]
**resolved_at** | **string** |  | [optional] [default to undefined]
**duration_seconds** | **number** |  | [default to undefined]
**is_open** | **boolean** |  | [default to undefined]
**cause** | **string** |  | [optional] [default to undefined]
**status_code_at_open** | **number** |  | [optional] [default to undefined]
**comment** | **string** |  | [optional] [default to undefined]
**acknowledged_at** | **string** |  | [optional] [default to undefined]
**acknowledged_by_email** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeIncidentSchema } from 'flowhunt';

const instance: UptimeIncidentSchema = {
    incident_id,
    monitor_id,
    url,
    started_at,
    resolved_at,
    duration_seconds,
    is_open,
    cause,
    status_code_at_open,
    comment,
    acknowledged_at,
    acknowledged_by_email,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
