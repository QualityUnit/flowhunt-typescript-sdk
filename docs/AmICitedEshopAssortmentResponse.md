# AmICitedEshopAssortmentResponse

The assortment group: Pareto ranking, attach-rate pairs, and trends.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pareto** | [**Array&lt;AmICitedEshopProductContribution&gt;**](AmICitedEshopProductContribution.md) | Every product that sold in the window, ranked by revenue with ties broken by product key. | [default to undefined]
**pareto_ranked_by** | [**ParetoBasis**](ParetoBasis.md) | Revenue, the measured basis used by the monotonic ABC curve. | [default to undefined]
**catalogue_product_count** | **number** | Every product the Pareto lists plus the products the Products report lists that did not sell in the window, counted once by product key. Never below the length of &#x60;pareto&#x60;. | [default to undefined]
**pairs** | [**Array&lt;AmICitedEshopAttachRatePair&gt;**](AmICitedEshopAttachRatePair.md) |  | [default to undefined]
**trends** | [**Array&lt;AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend&gt;**](AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**attach_rate_pair_limit** | **number** | How many pairs &#x60;pairs&#x60; was capped at, so a truncated list is never mistaken for the whole. | [default to undefined]
**rising_growth_threshold** | **number** | Shown in the UI, so the rising/falling split is stated rather than implied. | [default to undefined]
**falling_growth_threshold** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopAssortmentResponse } from 'flowhunt';

const instance: AmICitedEshopAssortmentResponse = {
    pareto,
    pareto_ranked_by,
    catalogue_product_count,
    pairs,
    trends,
    currency_code,
    attach_rate_pair_limit,
    rising_growth_threshold,
    falling_growth_threshold,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
