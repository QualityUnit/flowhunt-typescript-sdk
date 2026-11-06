# AmICitedEshopProductContribution

One product\'s contribution, its running share of revenue, and its class.  The products arrive ranked by revenue, largest first, so the share is the cumulative revenue share up to and including this product.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **string** |  | [default to undefined]
**sku** | **string** |  | [default to undefined]
**product_name** | **string** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**product_cost_micros** | **number** |  | [default to undefined]
**contribution_micros** | **number** |  | [default to undefined]
**missing_revenue_micros** | **number** | Revenue from sales that have no purchase price. It is left out of the cost and the contribution. | [default to undefined]
**cost_basis** | **string** | measured: every line carries a mapped purchase cost or a platform cost. estimated: some lines use your assumed margin or have no cost, so the figures are partly an assumption. missing: no line has a cost, so cost and contribution are not reported. | [default to undefined]
**revenue_share** | **number** |  | [default to undefined]
**cumulative_revenue_share** | **number** |  | [default to undefined]
**abc_class** | [**AbcClass**](AbcClass.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductContribution } from 'flowhunt';

const instance: AmICitedEshopProductContribution = {
    product_key,
    sku,
    product_name,
    revenue_net_micros,
    product_cost_micros,
    contribution_micros,
    missing_revenue_micros,
    cost_basis,
    revenue_share,
    cumulative_revenue_share,
    abc_class,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
