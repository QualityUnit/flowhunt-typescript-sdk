# AuditErrorPagesOverviewResponse

Serialize the error-page count for one exact audit run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**pages_with_errors** | **number** |  | [optional] [default to undefined]
**run_id** | **string** |  | [optional] [default to undefined]
**scan_date** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AuditErrorPagesOverviewResponse } from 'flowhunt';

const instance: AuditErrorPagesOverviewResponse = {
    availability,
    pages_with_errors,
    run_id,
    scan_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
