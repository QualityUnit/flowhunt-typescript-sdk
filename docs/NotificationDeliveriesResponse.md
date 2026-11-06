# NotificationDeliveriesResponse

One page of the authenticated recipient\'s delivery history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;NotificationDeliveryItemSchema&gt;**](NotificationDeliveryItemSchema.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**page** | **number** |  | [default to undefined]
**page_size** | **number** |  | [default to undefined]

## Example

```typescript
import { NotificationDeliveriesResponse } from 'flowhunt';

const instance: NotificationDeliveriesResponse = {
    items,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
