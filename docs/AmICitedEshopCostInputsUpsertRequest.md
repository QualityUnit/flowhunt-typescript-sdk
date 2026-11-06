# AmICitedEshopCostInputsUpsertRequest

The per-order and per-month costs in force over one period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **string** |  | [default to undefined]
**effective_to** | **string** |  | [optional] [default to undefined]
**packaging_cost_per_order_micros** | **number** |  | [default to undefined]
**shipping_net_per_order_micros** | **number** | Signed, and negative for most shops: delivery charged rarely covers what the carrier bills, and the gap is a real cost per order. | [default to undefined]
**shipping_net_per_order_by_country** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**fixed_monthly_overhead_micros** | **number** | Monthly, not daily. The mart allocates it across the month\&#39;s real day count so a 28-day and a 31-day month stay comparable. | [default to undefined]
**payment_fee_pct** | [**PaymentFeePct**](PaymentFeePct.md) |  | [default to undefined]
**missing_cost_margin_pct** | [**MissingCostMarginPct**](MissingCostMarginPct.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCostInputsUpsertRequest } from 'flowhunt';

const instance: AmICitedEshopCostInputsUpsertRequest = {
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
