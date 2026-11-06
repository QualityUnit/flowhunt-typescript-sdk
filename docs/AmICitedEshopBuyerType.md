# AmICitedEshopBuyerType

One side of the B2B/B2C split: its size, basket and typical costs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buyer_type** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**has_confidence** | **boolean** | Whether this side has enough orders for its ratios to mean anything -- this shop\&#39;s B2B side can be a few dozen orders. | [default to undefined]
**aov_micros** | **number** |  | [default to undefined]
**avg_items_per_order** | **number** |  | [default to undefined]
**avg_units_per_order** | **number** |  | [default to undefined]
**avg_discount_micros** | **number** |  | [default to undefined]
**avg_payment_fee_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopBuyerType } from 'flowhunt';

const instance: AmICitedEshopBuyerType = {
    buyer_type,
    orders,
    revenue_net_micros,
    has_confidence,
    aov_micros,
    avg_items_per_order,
    avg_units_per_order,
    avg_discount_micros,
    avg_payment_fee_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
