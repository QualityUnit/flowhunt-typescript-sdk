# AmICitedEshopProductsResponse

A bounded product page with global catalogue and filtered context.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | [**Array&lt;AmICitedEshopProduct&gt;**](AmICitedEshopProduct.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**filtered_total** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**page_size** | **number** |  | [default to undefined]
**measured_products** | **number** |  | [default to undefined]
**estimated_products** | **number** |  | [default to undefined]
**unsold_products** | **number** |  | [default to undefined]
**categories** | **Array&lt;string&gt;** |  | [default to undefined]
**brands** | **Array&lt;string&gt;** |  | [default to undefined]
**chart_products** | [**Array&lt;AmICitedEshopProduct&gt;**](AmICitedEshopProduct.md) |  | [default to undefined]
**revenue_leaders** | [**Array&lt;AmICitedEshopProduct&gt;**](AmICitedEshopProduct.md) |  | [default to undefined]
**units_leaders** | [**Array&lt;AmICitedEshopProduct&gt;**](AmICitedEshopProduct.md) |  | [default to undefined]
**trend_products** | [**Array&lt;AmICitedEshopProductTrendItem&gt;**](AmICitedEshopProductTrendItem.md) |  | [default to undefined]
**trend_summary** | [**AmICitedEshopProductTrendSummary**](AmICitedEshopProductTrendSummary.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**matched_to_catalogue** | **number** | How many rows carry stock and list price. The rest could not be matched, which is not the same as having no stock. | [default to undefined]
**variants_of_listed** | **number** | How many rows are a size of a listed product: they link to its page, and its stock and price stay on the listing. | [default to undefined]
**inventory_coverage** | [**AmICitedEshopProductFactCoverage**](AmICitedEshopProductFactCoverage.md) |  | [default to undefined]
**cost_coverage** | [**AmICitedEshopProductFactCoverage**](AmICitedEshopProductFactCoverage.md) |  | [default to undefined]
**price_coverage** | [**AmICitedEshopProductFactCoverage**](AmICitedEshopProductFactCoverage.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductsResponse } from 'flowhunt';

const instance: AmICitedEshopProductsResponse = {
    products,
    total,
    filtered_total,
    offset,
    page_size,
    measured_products,
    estimated_products,
    unsold_products,
    categories,
    brands,
    chart_products,
    revenue_leaders,
    units_leaders,
    trend_products,
    trend_summary,
    currency_code,
    matched_to_catalogue,
    variants_of_listed,
    inventory_coverage,
    cost_coverage,
    price_coverage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
