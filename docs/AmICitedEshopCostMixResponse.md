# AmICitedEshopCostMixResponse

The cost-mix group: the ladder, its daily trend, and the basket distribution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ladder** | [**AmICitedContributionLadder**](AmICitedContributionLadder.md) |  | [default to undefined]
**days** | [**Array&lt;AmICitedDailyCostMix&gt;**](AmICitedDailyCostMix.md) |  | [default to undefined]
**revenue_trailing** | **Array&lt;number | null&gt;** |  | [default to undefined]
**cm2_trailing** | **Array&lt;number | null&gt;** |  | [default to undefined]
**profit_trailing** | **Array&lt;number | null&gt;** |  | [default to undefined]
**corridor** | [**Array&lt;AmICitedMarginCorridorPoint&gt;**](AmICitedMarginCorridorPoint.md) |  | [default to undefined]
**revenue_buckets** | [**Array&lt;AmICitedRevenueBucket&gt;**](AmICitedRevenueBucket.md) |  | [default to undefined]
**item_count_buckets** | [**Array&lt;AmICitedItemCountBucket&gt;**](AmICitedItemCountBucket.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**ad_platform_costs** | [**Array&lt;AmICitedAdPlatformCost&gt;**](AmICitedAdPlatformCost.md) |  | [default to undefined]
**ad_platform_costs_reconcile** | **boolean** | Whether platform spend sums to the merged ad spend total. | [default to undefined]
**marketing_channel_costs** | [**Array&lt;AmICitedMarketingChannelCost&gt;**](AmICitedMarketingChannelCost.md) | Custom marketing channels (influencers, Heureka, ...), largest first. | [optional] [default to undefined]
**trailing_window_days** | **number** | Shown in the UI, so the smoothing window is stated rather than implied. | [default to undefined]
**cost_comparison** | [**Array&lt;AmICitedCostComparison&gt;**](AmICitedCostComparison.md) | Each cost line against the comparison window. Empty when no comparison window was requested. | [optional] [default to undefined]
**fastest_growing_component** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopCostMixResponse } from 'flowhunt';

const instance: AmICitedEshopCostMixResponse = {
    ladder,
    days,
    revenue_trailing,
    cm2_trailing,
    profit_trailing,
    corridor,
    revenue_buckets,
    item_count_buckets,
    currency_code,
    ad_platform_costs,
    ad_platform_costs_reconcile,
    marketing_channel_costs,
    trailing_window_days,
    cost_comparison,
    fastest_growing_component,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
