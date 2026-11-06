# AmICitedEshopGeographyResponse

Market totals for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**Array&lt;AmICitedEshopMarket&gt;**](AmICitedEshopMarket.md) |  | [default to undefined]
**cities** | [**Array&lt;AmICitedEshopMarket&gt;**](AmICitedEshopMarket.md) |  | [default to undefined]
**regions** | [**Array&lt;AmICitedEshopMarket&gt;**](AmICitedEshopMarket.md) | Largest regions by revenue, keyed by country and region. | [default to undefined]
**market_grain** | [**MarketGrain**](MarketGrain.md) | The finest grain where at least one market reaches the order floor: city, else region, else country. | [default to undefined]
**confidence** | [**AmICitedEshopGeographyConfidence**](AmICitedEshopGeographyConfidence.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**min_orders_for_confidence** | **number** | Shown in the UI, so the guardrail is stated rather than implied. | [default to undefined]

## Example

```typescript
import { AmICitedEshopGeographyResponse } from 'flowhunt';

const instance: AmICitedEshopGeographyResponse = {
    countries,
    cities,
    regions,
    market_grain,
    confidence,
    currency_code,
    min_orders_for_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
