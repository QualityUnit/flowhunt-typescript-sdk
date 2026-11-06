# AmICitedEshopWeatherResponse

What the weather did to the shop\'s trade over the window.  Every figure is a revenue-weighted mean over ``places``, so a shop selling into several climates is measured against the sky its revenue stood in rather than one town\'s.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uplifts** | [**Array&lt;AmICitedEshopWeatherUplift&gt;**](AmICitedEshopWeatherUplift.md) |  | [default to undefined]
**overlay** | [**Array&lt;AmICitedEshopWeatherDay&gt;**](AmICitedEshopWeatherDay.md) |  | [default to undefined]
**correlations** | [**Array&lt;AmICitedEshopWeatherCorrelation&gt;**](AmICitedEshopWeatherCorrelation.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**places** | [**Array&lt;AmICitedEshopWeatherPlace&gt;**](AmICitedEshopWeatherPlace.md) | The markets read, largest first. Empty when none could be placed, which is the one state with trade and no sky. | [optional] [default to undefined]
**covered_revenue_share** | **number** | Share of the window\&#39;s whole revenue those markets carry, 0 to 1. Below one when the tail was left out or a town could not be placed. | [optional] [default to 0.0]
**minimum_paired_days** | **number** | Days an outcome needs before a coefficient is computed at all, so a caller can say why a thin series was not measured. | [optional] [default to 28]

## Example

```typescript
import { AmICitedEshopWeatherResponse } from 'flowhunt';

const instance: AmICitedEshopWeatherResponse = {
    uplifts,
    overlay,
    correlations,
    currency_code,
    places,
    covered_revenue_share,
    minimum_paired_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
