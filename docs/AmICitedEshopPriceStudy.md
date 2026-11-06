# AmICitedEshopPriceStudy

Every line-level price view for one product, refusals included.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dispersion** | [**AmICitedEshopPriceDispersionCard**](AmICitedEshopPriceDispersionCard.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**bands** | [**Array&lt;AmICitedEshopPriceBand&gt;**](AmICitedEshopPriceBand.md) |  | [default to undefined]
**profit_max_band_index** | **number** |  | [default to undefined]
**volume_max_band_index** | **number** |  | [default to undefined]
**steps** | [**Array&lt;AmICitedEshopPriceStep&gt;**](AmICitedEshopPriceStep.md) |  | [default to undefined]
**elasticity** | [**AmICitedEshopPriceElasticity**](AmICitedEshopPriceElasticity.md) |  | [default to undefined]
**elasticity_gap** | **string** |  | [default to undefined]
**lookback_days** | **number** | How far back this study reads, independent of the report header\&#39;s window. | [default to undefined]

## Example

```typescript
import { AmICitedEshopPriceStudy } from 'flowhunt';

const instance: AmICitedEshopPriceStudy = {
    dispersion,
    currency_code,
    bands,
    profit_max_band_index,
    volume_max_band_index,
    steps,
    elasticity,
    elasticity_gap,
    lookback_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
