# UptimeMaintenanceWindowSchema

One maintenance window configured for an uptime workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [optional] [default to undefined]
**monitor_id** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [default to undefined]
**starts_at** | **string** |  | [default to undefined]
**ends_at** | **string** |  | [default to undefined]
**recurrence** | **string** |  | [default to undefined]
**enabled** | **boolean** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { UptimeMaintenanceWindowSchema } from 'flowhunt';

const instance: UptimeMaintenanceWindowSchema = {
    window_id,
    domain_id,
    monitor_id,
    title,
    starts_at,
    ends_at,
    recurrence,
    enabled,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
