# UptimeMaintenanceWindowCreateRequest

Payload for creating an uptime maintenance window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** |  | [optional] [default to undefined]
**monitor_id** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [default to undefined]
**starts_at** | **string** |  | [default to undefined]
**ends_at** | **string** |  | [default to undefined]
**recurrence** | **string** |  | [optional] [default to 'none']
**enabled** | **boolean** |  | [optional] [default to true]

## Example

```typescript
import { UptimeMaintenanceWindowCreateRequest } from 'flowhunt';

const instance: UptimeMaintenanceWindowCreateRequest = {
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
