# AmICitedEshopPromotion

One explicit promotion\'s allocated discount and associated revenue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**promotion_code** | **string** |  | [default to undefined]
**promotion_id** | **string** |  | [default to undefined]
**promotion_name** | **string** |  | [default to undefined]
**promotion_type_raw** | **string** |  | [default to undefined]
**allocated_discount_micros** | **number** |  | [default to undefined]
**affected_orders** | **number** |  | [default to undefined]
**associated_revenue_micros** | **number** | Revenue of realized orders carrying the promotion; not attribution. | [default to undefined]

## Example

```typescript
import { AmICitedEshopPromotion } from 'flowhunt';

const instance: AmICitedEshopPromotion = {
    promotion_code,
    promotion_id,
    promotion_name,
    promotion_type_raw,
    allocated_discount_micros,
    affected_orders,
    associated_revenue_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
