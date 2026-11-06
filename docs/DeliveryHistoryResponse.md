# DeliveryHistoryResponse

One email the dispatcher decided about — sent, failed, or suppressed.  ``sent_at`` is the processing moment for every status, not a delivery time. Personal digests are filed under the public workspace and flagged ``is_personal`` so the console can label them honestly.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**workspace_name** | **string** |  | [optional] [default to undefined]
**is_personal** | **boolean** |  | [optional] [default to false]
**recipient_email** | **string** |  | [optional] [default to undefined]
**recipient_name** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [default to undefined]
**suppressed_reason** | **string** |  | [optional] [default to undefined]
**event_count** | **number** |  | [optional] [default to 0]
**event_types** | **Array&lt;string | null&gt;** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**sent_at** | **string** |  | [default to undefined]
**event_payloads** | **Array&lt;{ [key: string]: any; } | null&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { DeliveryHistoryResponse } from 'flowhunt';

const instance: DeliveryHistoryResponse = {
    delivery_id,
    workspace_id,
    workspace_name,
    is_personal,
    recipient_email,
    recipient_name,
    status,
    suppressed_reason,
    event_count,
    event_types,
    title,
    sent_at,
    event_payloads,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
