# AmICitedEshopProduct

One product\'s performance over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **string** |  | [default to undefined]
**sku** | **string** |  | [default to undefined]
**product_name** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**units** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**product_cost_micros** | **number** |  | [default to undefined]
**contribution_micros** | **number** |  | [default to undefined]
**missing_revenue_micros** | **number** | Revenue from sales that have no purchase price. It is left out of the cost and the contribution. | [default to undefined]
**margin** | **number** |  | [default to undefined]
**revenue_per_unit_micros** | **number** |  | [default to undefined]
**cost_basis** | **string** | measured: every line carries a mapped purchase cost or a platform cost. estimated: some lines use your assumed margin or have no cost, so the figures are partly an assumption. missing: no line has a cost, so cost, contribution and margin are not reported. | [default to undefined]
**list_price_micros** | **number** |  | [default to undefined]
**regular_price_micros** | **number** |  | [default to undefined]
**sale_price_micros** | **number** |  | [default to undefined]
**sale_starts_at** | **string** |  | [default to undefined]
**sale_ends_at** | **string** |  | [default to undefined]
**markdown** | **number** |  | [default to undefined]
**purchase_cost_micros** | **number** |  | [default to undefined]
**stock_value_cost_micros** | **number** |  | [default to undefined]
**stock_quantity** | **number** |  | [default to undefined]
**on_hand_quantity** | **number** |  | [default to undefined]
**available_quantity** | **number** |  | [default to undefined]
**inventory_location_count** | **number** |  | [default to undefined]
**is_listed** | **boolean** | Whether a current catalogue entry could be matched to this. | [default to undefined]
**is_variant** | **boolean** | Whether this is a size of a listed product rather than a listing of its own. It carries the product\&#39;s page but not its stock or list price, which describe the listing and cover every size. | [default to undefined]
**sold_nothing** | **boolean** |  | [default to undefined]
**margin_over_list** | **number** |  | [default to undefined]
**product_url** | **string** | The product\&#39;s page on the shop; empty when it has none. | [default to undefined]
**category_path** | **string** | The whole catalogue path, \&#39; &gt; \&#39;-separated; empty when the product is shelved nowhere or no listing matched it. | [default to undefined]
**brand** | **string** | Empty when the catalogue records none. | [default to undefined]
**trend** | [**AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend**](AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProduct } from 'flowhunt';

const instance: AmICitedEshopProduct = {
    product_key,
    sku,
    product_name,
    orders,
    units,
    revenue_net_micros,
    product_cost_micros,
    contribution_micros,
    missing_revenue_micros,
    margin,
    revenue_per_unit_micros,
    cost_basis,
    list_price_micros,
    regular_price_micros,
    sale_price_micros,
    sale_starts_at,
    sale_ends_at,
    markdown,
    purchase_cost_micros,
    stock_value_cost_micros,
    stock_quantity,
    on_hand_quantity,
    available_quantity,
    inventory_location_count,
    is_listed,
    is_variant,
    sold_nothing,
    margin_over_list,
    product_url,
    category_path,
    brand,
    trend,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
