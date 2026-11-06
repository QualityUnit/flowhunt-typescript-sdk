# UptimeMaintenanceWindowUpdateRequest

Payload for updating an uptime maintenance window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** |  | [optional] [default to undefined]
**monitor_id** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**starts_at** | **string** |  | [optional] [default to undefined]
**ends_at** | **string** |  | [optional] [default to undefined]
**recurrence** | **string** |  | [optional] [default to undefined]
**enabled** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeMaintenanceWindowUpdateRequest } from 'flowhunt';

const instance: UptimeMaintenanceWindowUpdateRequest = {
    domain_id,
    monitor_id,
    title,
    starts_at,
    ends_at,
    recurrence,
    enabled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
