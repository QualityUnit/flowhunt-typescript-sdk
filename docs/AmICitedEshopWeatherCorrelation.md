# AmICitedEshopWeatherCorrelation

How one weather measure moved with one outcome, over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attribute** | [**WeatherAttribute**](WeatherAttribute.md) |  | [default to undefined]
**outcome** | [**TradeOutcome**](TradeOutcome.md) |  | [default to undefined]
**paired_days** | **number** |  | [default to undefined]
**coefficient** | **number** |  | [default to undefined]
**is_significant** | **boolean** | Whether it clears what a sample this size produces by chance. | [default to undefined]

## Example

```typescript
import { AmICitedEshopWeatherCorrelation } from 'flowhunt';

const instance: AmICitedEshopWeatherCorrelation = {
    attribute,
    outcome,
    paired_days,
    coefficient,
    is_significant,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
