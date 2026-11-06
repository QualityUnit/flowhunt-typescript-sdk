# NotificationDeliveryItemSchema

One delivery outcome visible to its authenticated recipient.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**suppressed_reason** | **string** |  | [optional] [default to undefined]
**recipient_email** | **string** |  | [optional] [default to undefined]
**event_count** | **number** |  | [default to undefined]
**event_types** | **Array&lt;string&gt;** |  | [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**items** | **Array&lt;string&gt;** |  | [default to undefined]
**sent_at** | **string** |  | [default to undefined]

## Example

```typescript
import { NotificationDeliveryItemSchema } from 'flowhunt';

const instance: NotificationDeliveryItemSchema = {
    delivery_id,
    status,
    suppressed_reason,
    recipient_email,
    event_count,
    event_types,
    title,
    items,
    sent_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
