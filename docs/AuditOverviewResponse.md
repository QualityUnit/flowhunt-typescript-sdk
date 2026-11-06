# AuditOverviewResponse

Serialize latest audit state and the last reportable run separately.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**run_id** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**stop_reason** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**finished_at** | **string** |  | [optional] [default to undefined]
**scan_date** | **string** |  | [optional] [default to undefined]
**active_run_id** | **string** |  | [optional] [default to undefined]
**active_status** | **string** |  | [optional] [default to undefined]
**active_created_at** | **string** |  | [optional] [default to undefined]
**report_run_id** | **string** |  | [optional] [default to undefined]
**report_scan_date** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AuditOverviewResponse } from 'flowhunt';

const instance: AuditOverviewResponse = {
    availability,
    run_id,
    status,
    stop_reason,
    created_at,
    finished_at,
    scan_date,
    active_run_id,
    active_status,
    active_created_at,
    report_run_id,
    report_scan_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
