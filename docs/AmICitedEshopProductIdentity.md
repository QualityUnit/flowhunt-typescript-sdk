# AmICitedEshopProductIdentity

What the product is, as the catalogue and the mart currently agree.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **string** |  | [default to undefined]
**product_name** | **string** |  | [default to undefined]
**sku** | **string** |  | [default to undefined]
**ean** | **string** |  | [default to undefined]
**category_path** | **string** |  | [default to undefined]
**brand** | **string** |  | [default to undefined]
**product_url** | **string** | The product\&#39;s page on the shop; empty when it has none. | [default to undefined]
**is_listed** | **boolean** | Whether a current catalogue entry could be matched to this. | [default to undefined]
**stock_quantity** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductIdentity } from 'flowhunt';

const instance: AmICitedEshopProductIdentity = {
    product_key,
    product_name,
    sku,
    ean,
    category_path,
    brand,
    product_url,
    is_listed,
    stock_quantity,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
