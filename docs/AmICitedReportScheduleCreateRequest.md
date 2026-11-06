# AmICitedReportScheduleCreateRequest

A new recurring email of chosen reports about one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | The tracked domain the reports are about | [default to undefined]
**name** | **string** |  | [default to undefined]
**report_slugs** | **Array&lt;string&gt;** | Which reports the email links to, as &#x60;report_link&#x60; slugs such as &#x60;reports_striking_distance&#x60; or &#x60;dashboard&#x60;. Each link opens the report with the email\&#39;s period as its window. | [default to undefined]
**frequency** | [**ReportScheduleFrequency**](ReportScheduleFrequency.md) | weekly covers the last 7 days, monthly the last calendar month | [default to undefined]
**send_hour_utc** | **number** | Hour of the day (UTC) the email goes out | [optional] [default to 8]
**recipient_user_ids** | **Array&lt;string&gt;** | Workspace member user ids that receive the email | [default to undefined]
**enabled** | **boolean** |  | [optional] [default to true]

## Example

```typescript
import { AmICitedReportScheduleCreateRequest } from 'flowhunt';

const instance: AmICitedReportScheduleCreateRequest = {
    domain_id,
    name,
    report_slugs,
    frequency,
    send_hour_utc,
    recipient_user_ids,
    enabled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
