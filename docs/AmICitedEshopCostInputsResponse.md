# AmICitedEshopCostInputsResponse

One cost-input period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **string** |  | [default to undefined]
**effective_to** | **string** |  | [default to undefined]
**packaging_cost_per_order_micros** | **number** |  | [default to undefined]
**shipping_net_per_order_micros** | **number** |  | [default to undefined]
**shipping_net_per_order_by_country** | **{ [key: string]: number; }** |  | [default to undefined]
**fixed_monthly_overhead_micros** | **number** |  | [default to undefined]
**payment_fee_pct** | **string** |  | [default to undefined]
**missing_cost_margin_pct** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCostInputsResponse } from 'flowhunt';

const instance: AmICitedEshopCostInputsResponse = {
    effective_from,
    effective_to,
    packaging_cost_per_order_micros,
    shipping_net_per_order_micros,
    shipping_net_per_order_by_country,
    fixed_monthly_overhead_micros,
    payment_fee_pct,
    missing_cost_margin_pct,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
