# AmICitedReportScheduleUpdateRequest

A partial edit; omitted fields keep their value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**report_slugs** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**frequency** | [**ReportScheduleFrequency**](ReportScheduleFrequency.md) |  | [optional] [default to undefined]
**send_hour_utc** | **number** |  | [optional] [default to undefined]
**recipient_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**enabled** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedReportScheduleUpdateRequest } from 'flowhunt';

const instance: AmICitedReportScheduleUpdateRequest = {
    name,
    report_slugs,
    frequency,
    send_hour_utc,
    recipient_user_ids,
    enabled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
