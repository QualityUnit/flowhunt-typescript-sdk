# AmICitedEshopPriceDispersionCard

The dispersion card: a statistic, or the reason there is not one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dispersion** | [**AmICitedEshopPriceDispersion**](AmICitedEshopPriceDispersion.md) |  | [default to undefined]
**gap** | **string** |  | [default to undefined]
**currency_codes** | **Array&lt;string&gt;** |  | [default to undefined]
**variant_count** | **number** |  | [default to undefined]
**coupon_unit_share** | **number** |  | [default to undefined]
**b2b_unit_share** | **number** |  | [default to undefined]
**is_fx_contaminated** | **boolean** | Sold in more than one currency, so dispersion would measure the FX market rather than a pricing decision. | [default to undefined]
**is_variant_collapsed** | **boolean** | More than one variant under this product_key, so dispersion measures the variant mix. | [default to undefined]

## Example

```typescript
import { AmICitedEshopPriceDispersionCard } from 'flowhunt';

const instance: AmICitedEshopPriceDispersionCard = {
    dispersion,
    gap,
    currency_codes,
    variant_count,
    coupon_unit_share,
    b2b_unit_share,
    is_fx_contaminated,
    is_variant_collapsed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
