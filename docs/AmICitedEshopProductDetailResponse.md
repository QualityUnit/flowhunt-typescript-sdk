# AmICitedEshopProductDetailResponse

One product\'s identity, day-by-day story and cost history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity** | [**AmICitedEshopProductIdentity**](AmICitedEshopProductIdentity.md) |  | [default to undefined]
**days** | [**Array&lt;AmICitedEshopProductDay&gt;**](AmICitedEshopProductDay.md) |  | [default to undefined]
**cost_periods** | [**Array&lt;AmICitedEshopCostPeriod&gt;**](AmICitedEshopCostPeriod.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**has_recorded_cost** | **boolean** | False means no purchase cost has ever been recorded for this product -- every margin below is unknown, not zero. | [default to undefined]
**trend** | [**AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend**](AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md) |  | [default to undefined]
**price_study** | [**AmICitedEshopPriceStudy**](AmICitedEshopPriceStudy.md) | Dispersion, price bands and price steps, read at the line level over their own long lookback rather than this window. | [default to undefined]
**partners** | [**Array&lt;AmICitedEshopProductPartner&gt;**](AmICitedEshopProductPartner.md) | What this product is bought with, strongest lift first. Empty when no pairing of it reaches the floor, which is the common case for a product in a wide catalogue. | [optional] [default to undefined]
**partner_baskets** | **number** | Orders holding this product at all. The denominator of every attach rate above. | [optional] [default to 0]
**partner_min_baskets** | **number** | Orders a pairing had to reach to appear here, stated so a missing partner is not mistaken for a partner never bought together. | [optional] [default to 0]

## Example

```typescript
import { AmICitedEshopProductDetailResponse } from 'flowhunt';

const instance: AmICitedEshopProductDetailResponse = {
    identity,
    days,
    cost_periods,
    currency_code,
    has_recorded_cost,
    trend,
    price_study,
    partners,
    partner_baskets,
    partner_min_baskets,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
