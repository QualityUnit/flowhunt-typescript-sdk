# AmICitedDailyCostMix

One day\'s cost components and the ratios formed from them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**realized_orders** | **number** |  | [default to undefined]
**units** | **number** |  | [default to undefined]
**item_lines** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**discount_micros** | **number** |  | [default to undefined]
**refund_net_micros** | **number** |  | [default to undefined]
**refund_fulfillment_cost_micros** | **number** |  | [default to undefined]
**product_cost_micros** | **number** |  | [default to undefined]
**packaging_cost_micros** | **number** |  | [default to undefined]
**shipping_net_cost_micros** | **number** |  | [default to undefined]
**payment_fee_micros** | **number** |  | [default to undefined]
**ad_spend_micros** | **number** |  | [default to undefined]
**fixed_overhead_micros** | **number** |  | [default to undefined]
**custom_cost_micros** | **number** |  | [default to undefined]
**total_cost_micros** | **number** |  | [default to undefined]
**cm1_micros** | **number** |  | [default to undefined]
**cm2_micros** | **number** |  | [default to undefined]
**cm3_micros** | **number** |  | [default to undefined]
**company_profit_micros** | **number** |  | [default to undefined]
**cost_covered_revenue_micros** | **number** |  | [default to undefined]
**cost_estimated_revenue_micros** | **number** |  | [default to undefined]
**cost_missing_revenue_micros** | **number** |  | [default to undefined]
**ad_platform_breakdown** | [**Array&lt;AmICitedAdPlatformCost&gt;**](AmICitedAdPlatformCost.md) |  | [default to undefined]
**cm1_margin** | **number** |  | [default to undefined]
**cm2_margin** | **number** |  | [default to undefined]
**contribution_per_order** | **number** |  | [default to undefined]
**items_per_order** | **number** |  | [default to undefined]
**units_per_order** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedDailyCostMix } from 'flowhunt';

const instance: AmICitedDailyCostMix = {
    date,
    orders,
    realized_orders,
    units,
    item_lines,
    revenue_net_micros,
    discount_micros,
    refund_net_micros,
    refund_fulfillment_cost_micros,
    product_cost_micros,
    packaging_cost_micros,
    shipping_net_cost_micros,
    payment_fee_micros,
    ad_spend_micros,
    fixed_overhead_micros,
    custom_cost_micros,
    total_cost_micros,
    cm1_micros,
    cm2_micros,
    cm3_micros,
    company_profit_micros,
    cost_covered_revenue_micros,
    cost_estimated_revenue_micros,
    cost_missing_revenue_micros,
    ad_platform_breakdown,
    cm1_margin,
    cm2_margin,
    contribution_per_order,
    items_per_order,
    units_per_order,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
