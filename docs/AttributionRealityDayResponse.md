# AttributionRealityDayResponse

Compare one day\'s Meta conversion claims with realized shop outcomes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**meta_observed** | **boolean** |  | [default to undefined]
**meta_spend_micros** | **number** |  | [default to undefined]
**meta_conversions** | **number** |  | [default to undefined]
**meta_conversion_value_micros** | **number** |  | [default to undefined]
**realized_orders** | **number** |  | [default to undefined]
**realized_net_revenue_micros** | **number** |  | [default to undefined]
**conversion_divergence_ratio** | **number** |  | [default to undefined]
**realized_orders_unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { AttributionRealityDayResponse } from 'flowhunt';

const instance: AttributionRealityDayResponse = {
    date,
    meta_observed,
    meta_spend_micros,
    meta_conversions,
    meta_conversion_value_micros,
    realized_orders,
    realized_net_revenue_micros,
    conversion_divergence_ratio,
    realized_orders_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
