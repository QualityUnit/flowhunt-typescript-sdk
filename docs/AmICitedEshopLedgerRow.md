# AmICitedEshopLedgerRow

One day of the ledger.  Money stays in integer micros all the way to the client, which formats it once. Every layer that converts to a float rounds a little more off the same figure, and a ledger that does not add up is worse than no ledger.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**realized_orders** | **number** |  | [default to undefined]
**cancelled_orders** | **number** |  | [default to undefined]
**units** | **number** |  | [default to undefined]
**item_lines** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**revenue_gross_micros** | **number** |  | [default to undefined]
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
**cm1_micros** | **number** |  | [default to undefined]
**cm2_micros** | **number** |  | [default to undefined]
**cm3_micros** | **number** |  | [default to undefined]
**company_profit_micros** | **number** |  | [default to undefined]
**cost_covered_revenue_micros** | **number** | Goods revenue whose purchase cost was measured on the order line. | [default to undefined]
**cost_estimated_revenue_micros** | **number** | Goods revenue whose purchase cost was estimated from a cost price. | [default to undefined]
**cost_missing_revenue_micros** | **number** | Goods revenue with no purchase cost at all. | [default to undefined]
**cost_assumed_revenue_micros** | **number** | Revenue whose purchase cost was the assumed margin. Above zero, the day\&#39;s product cost, contribution and profit are estimates. | [default to undefined]

## Example

```typescript
import { AmICitedEshopLedgerRow } from 'flowhunt';

const instance: AmICitedEshopLedgerRow = {
    date,
    orders,
    realized_orders,
    cancelled_orders,
    units,
    item_lines,
    revenue_net_micros,
    revenue_gross_micros,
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
    cm1_micros,
    cm2_micros,
    cm3_micros,
    company_profit_micros,
    cost_covered_revenue_micros,
    cost_estimated_revenue_micros,
    cost_missing_revenue_micros,
    cost_assumed_revenue_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
