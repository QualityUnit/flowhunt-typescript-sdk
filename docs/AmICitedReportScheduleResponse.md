# AmICitedReportScheduleResponse

One scheduled report email as stored.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedule_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**report_slugs** | **Array&lt;string&gt;** |  | [default to undefined]
**frequency** | **string** |  | [default to undefined]
**send_hour_utc** | **number** |  | [default to undefined]
**recipient_user_ids** | **Array&lt;string&gt;** |  | [default to undefined]
**enabled** | **boolean** |  | [default to undefined]
**last_sent_at** | **string** |  | [optional] [default to undefined]
**created_by** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedReportScheduleResponse } from 'flowhunt';

const instance: AmICitedReportScheduleResponse = {
    schedule_id,
    domain_id,
    name,
    report_slugs,
    frequency,
    send_hour_utc,
    recipient_user_ids,
    enabled,
    last_sent_at,
    created_by,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
