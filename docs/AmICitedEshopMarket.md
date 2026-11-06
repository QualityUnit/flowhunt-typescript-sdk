# AmICitedEshopMarket

One market\'s totals, with its ratios withheld when too small to trust.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **string** |  | [default to undefined]
**city** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**units** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**revenue_gross_micros** | **number** |  | [default to undefined]
**discount_micros** | **number** |  | [default to undefined]
**shipping_charged_micros** | **number** |  | [default to undefined]
**payment_fee_micros** | **number** |  | [default to undefined]
**product_cost_micros** | **number** |  | [default to undefined]
**packaging_cost_micros** | **number** |  | [default to undefined]
**shipping_net_cost_micros** | **number** |  | [default to undefined]
**cm2_micros** | **number** |  | [default to undefined]
**has_confidence** | **boolean** | Whether the market has enough orders for its ratios to mean anything. | [default to undefined]
**aov_micros** | **number** |  | [default to undefined]
**contribution_margin** | **number** |  | [default to undefined]
**cost_per_order_micros** | **number** |  | [default to undefined]
**latitude** | **number** |  | [optional] [default to undefined]
**longitude** | **number** |  | [optional] [default to undefined]
**region** | **string** |  | [optional] [default to undefined]
**organic_clicks** | **number** |  | [optional] [default to undefined]
**organic_impressions** | **number** |  | [optional] [default to undefined]
**organic_average_position** | **number** |  | [optional] [default to undefined]
**organic_only** | **boolean** | A country with Search Console demand and no orders in the window, listed as a potential market. Not counted in the confidence summary. | [optional] [default to false]

## Example

```typescript
import { AmICitedEshopMarket } from 'flowhunt';

const instance: AmICitedEshopMarket = {
    country,
    city,
    orders,
    units,
    revenue_net_micros,
    revenue_gross_micros,
    discount_micros,
    shipping_charged_micros,
    payment_fee_micros,
    product_cost_micros,
    packaging_cost_micros,
    shipping_net_cost_micros,
    cm2_micros,
    has_confidence,
    aov_micros,
    contribution_margin,
    cost_per_order_micros,
    latitude,
    longitude,
    region,
    organic_clicks,
    organic_impressions,
    organic_average_position,
    organic_only,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
