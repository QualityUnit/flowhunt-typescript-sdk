# AmICitedEshopProductBundleResponse

The bundles report: basket sizes, measured sets, and anchors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sizes** | [**Array&lt;AmICitedEshopBasketSizeBand&gt;**](AmICitedEshopBasketSizeBand.md) |  | [default to undefined]
**comparison_sizes** | [**Array&lt;AmICitedEshopBasketSizeBand&gt;**](AmICitedEshopBasketSizeBand.md) | The same distribution over the baseline window, empty when the reader turned comparison off. Only the sizes are read twice: the other four statements self-join the order lines, and a baseline nobody asked to rank would double the page\&#39;s cost for one chart. | [optional] [default to undefined]
**itemsets** | [**Array&lt;AmICitedEshopProductItemset&gt;**](AmICitedEshopProductItemset.md) | Every qualifying combination, strongest lift first. | [default to undefined]
**substitutes** | [**Array&lt;AmICitedEshopProductItemset&gt;**](AmICitedEshopProductItemset.md) | Sets bought together less often than chance: alternatives rather than bundles, which should not be merchandised side by side. | [default to undefined]
**untapped** | [**Array&lt;AmICitedEshopProductItemset&gt;**](AmICitedEshopProductItemset.md) | Strong pairings hardly any basket holds yet. | [default to undefined]
**anchors** | [**Array&lt;AmICitedEshopAnchorProduct&gt;**](AmICitedEshopAnchorProduct.md) |  | [default to undefined]
**product_names** | **{ [key: string]: string; }** | Product name by key, so a set can be labelled without a second read. Falls back to the key where the shop reported no name. | [default to undefined]
**total_baskets** | **number** | Realized orders holding at least one identified product. Cancelled and unrealized orders are not baskets: a cancelled order holding two products is not evidence they are bought together. | [default to undefined]
**min_baskets** | **number** | Baskets a set had to reach to appear here. Rendered rather than implied, because a reader who does not know the floor cannot tell a missing pairing from a filtered one. | [default to undefined]
**strongest_pairing_baskets** | **number** |  | [optional] [default to undefined]
**itemsets_truncated** | **boolean** | True when the cap bound. The sets dropped are the least-supported ones that still qualified. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**itemset_limit** | **number** | How many sets each pass was capped at, so a truncated list is never mistaken for the whole. | [default to undefined]
**untapped_min_lift** | **number** | Shown in the UI, so the untapped and substitute bars are stated rather than implied. | [default to undefined]
**untapped_max_support** | **number** |  | [default to undefined]
**substitute_max_lift** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductBundleResponse } from 'flowhunt';

const instance: AmICitedEshopProductBundleResponse = {
    sizes,
    comparison_sizes,
    itemsets,
    substitutes,
    untapped,
    anchors,
    product_names,
    total_baskets,
    min_baskets,
    strongest_pairing_baskets,
    itemsets_truncated,
    currency_code,
    itemset_limit,
    untapped_min_lift,
    untapped_max_support,
    substitute_max_lift,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
