# AmICitedEshopPriceDispersion

How much the price moved, unit-weighted, in the currency charged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **string** |  | [default to undefined]
**mean_micros** | **number** |  | [default to undefined]
**coefficient_of_variation** | **number** |  | [default to undefined]
**min_micros** | **number** |  | [default to undefined]
**p25_micros** | **number** |  | [default to undefined]
**median_micros** | **number** |  | [default to undefined]
**p75_micros** | **number** |  | [default to undefined]
**max_micros** | **number** |  | [default to undefined]
**distinct_price_levels** | **number** | How many distinct prices this product has actually sold at. | [default to undefined]
**across_day_coefficient_of_variation** | **number** | The price moving over time -- promo intensity. | [default to undefined]
**within_day_coefficient_of_variation** | **number** | The same product sold at different prices on one day -- coupon leakage, B2B pricing, quantity breaks, collapsed variants. | [default to undefined]
**days** | **number** |  | [default to undefined]
**units** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopPriceDispersion } from 'flowhunt';

const instance: AmICitedEshopPriceDispersion = {
    currency_code,
    mean_micros,
    coefficient_of_variation,
    min_micros,
    p25_micros,
    median_micros,
    p75_micros,
    max_micros,
    distinct_price_levels,
    across_day_coefficient_of_variation,
    within_day_coefficient_of_variation,
    days,
    units,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
