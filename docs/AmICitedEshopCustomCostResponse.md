# AmICitedEshopCustomCostResponse

One cost no order line explains, and the period it is spread over.  ``daily_share_micros`` is derived rather than stored, and how it is derived depends on ``recurrence`` — see :func:`~app.application.amicited.eshop_settings.custom_cost_share.daily_share_micros`. Derived here rather than in each client because it is the figure a reader checks a total against, and two clients computing it is how they disagree.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**cost_type** | **string** |  | [default to undefined]
**recurrence** | **string** |  | [default to undefined]
**amount_micros** | **number** |  | [default to undefined]
**effective_from** | **string** |  | [default to undefined]
**effective_to** | **string** |  | [default to undefined]
**daily_share_micros** | **number** |  | [default to undefined]
**channel_id** | **string** |  | [optional] [default to undefined]
**sub_label** | **string** |  | [optional] [default to undefined]
**delivery_from** | **string** |  | [optional] [default to undefined]
**delivery_to** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopCustomCostResponse } from 'flowhunt';

const instance: AmICitedEshopCustomCostResponse = {
    cost_id,
    name,
    cost_type,
    recurrence,
    amount_micros,
    effective_from,
    effective_to,
    daily_share_micros,
    channel_id,
    sub_label,
    delivery_from,
    delivery_to,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
