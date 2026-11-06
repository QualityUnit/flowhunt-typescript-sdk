# AmICitedEshopGeoProfitLine

One market\'s profitability, with its ratios withheld when too small to trust.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **string** |  | [default to undefined]
**city** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**cm2_micros** | **number** |  | [default to undefined]
**has_confidence** | **boolean** | Whether the market has enough orders for its ratios to mean anything. | [default to undefined]
**contribution_margin** | **number** |  | [default to undefined]
**contribution_per_order_micros** | **number** |  | [default to undefined]
**latitude** | **number** |  | [optional] [default to undefined]
**longitude** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopGeoProfitLine } from 'flowhunt';

const instance: AmICitedEshopGeoProfitLine = {
    country,
    city,
    orders,
    revenue_net_micros,
    cm2_micros,
    has_confidence,
    contribution_margin,
    contribution_per_order_micros,
    latitude,
    longitude,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
