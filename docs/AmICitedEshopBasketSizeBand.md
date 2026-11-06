# AmICitedEshopBasketSizeBand

How many baskets held this many distinct products.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | **number** |  | [default to undefined]
**baskets** | **number** |  | [default to undefined]
**share** | **number** |  | [default to undefined]
**is_overflow** | **boolean** | True for the last band, which has absorbed every wider basket, so the axis label can say &#x60;5+&#x60; rather than &#x60;5&#x60;. | [default to undefined]

## Example

```typescript
import { AmICitedEshopBasketSizeBand } from 'flowhunt';

const instance: AmICitedEshopBasketSizeBand = {
    products,
    baskets,
    share,
    is_overflow,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
