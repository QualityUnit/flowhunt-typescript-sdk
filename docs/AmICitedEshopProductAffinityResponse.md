# AmICitedEshopProductAffinityResponse

What this product\'s customers are worth, and what they do next.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lifetime** | [**AmICitedEshopProductBuyerLifetime**](AmICitedEshopProductBuyerLifetime.md) |  | [default to undefined]
**repeat** | [**AmICitedEshopProductRepeat**](AmICitedEshopProductRepeat.md) |  | [default to undefined]
**next_products** | [**Array&lt;AmICitedEshopNextProduct&gt;**](AmICitedEshopNextProduct.md) | Bought strictly after the first order containing this product, so a product that shared the basket is not reported as what came next — that is an attach rate, and the assortment report owns it. | [default to undefined]
**next_order** | [**AmICitedEshopNextOrderGap**](AmICitedEshopNextOrderGap.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**next_product_rows** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductAffinityResponse } from 'flowhunt';

const instance: AmICitedEshopProductAffinityResponse = {
    lifetime,
    repeat,
    next_products,
    next_order,
    currency_code,
    next_product_rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
