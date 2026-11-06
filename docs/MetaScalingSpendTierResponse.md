# MetaScalingSpendTierResponse

One spend tier, with per-day delivery and the shop outcome beside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier** | **string** |  | [default to undefined]
**min_spend_micros** | **number** |  | [default to undefined]
**max_spend_micros** | **number** |  | [default to undefined]
**average_spend_micros** | **number** |  | [default to undefined]
**observation_days** | **number** |  | [default to undefined]
**is_representative** | **boolean** |  | [default to undefined]
**impressions_per_day** | **number** |  | [default to undefined]
**clicks_per_day** | **number** |  | [default to undefined]
**realized_orders_per_day** | **number** |  | [default to undefined]
**new_customers_per_day** | **number** |  | [default to undefined]
**average_order_value_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { MetaScalingSpendTierResponse } from 'flowhunt';

const instance: MetaScalingSpendTierResponse = {
    tier,
    min_spend_micros,
    max_spend_micros,
    average_spend_micros,
    observation_days,
    is_representative,
    impressions_per_day,
    clicks_per_day,
    realized_orders_per_day,
    new_customers_per_day,
    average_order_value_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
