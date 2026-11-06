# UptimeSlaReportResponse

Monthly SLA report for every monitor in a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**month** | **string** |  | [default to undefined]
**monitors** | [**Array&lt;UptimeSlaReportMonitorSchema&gt;**](UptimeSlaReportMonitorSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeSlaReportResponse } from 'flowhunt';

const instance: UptimeSlaReportResponse = {
    workspace_id,
    domain_id,
    month,
    monitors,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
