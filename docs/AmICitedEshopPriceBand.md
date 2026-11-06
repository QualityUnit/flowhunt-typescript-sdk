# AmICitedEshopPriceBand

One price level the product held, normalized by how long it held it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**low_micros** | **number** |  | [default to undefined]
**high_micros** | **number** |  | [default to undefined]
**days** | **number** |  | [default to undefined]
**units** | **number** |  | [default to undefined]
**units_per_day** | **number** | Units per day *at this band* -- never a total, which would always rank the everyday price top for having more days. | [default to undefined]
**median_units_per_day** | **number** | The overlay step line. Not a fitted regression: this data has not earned a causal read. | [default to undefined]
**gross_profit_per_day_micros** | **number** |  | [default to undefined]
**coupon_unit_share** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopPriceBand } from 'flowhunt';

const instance: AmICitedEshopPriceBand = {
    low_micros,
    high_micros,
    days,
    units,
    units_per_day,
    median_units_per_day,
    gross_profit_per_day_micros,
    coupon_unit_share,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
