# AmICitedEshopKpiDeckResponse

The executive deck: a window, its baseline, and the change between.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**AmICitedEshopKpiValuesResponse**](AmICitedEshopKpiValuesResponse.md) |  | [default to undefined]
**previous** | [**AmICitedEshopKpiValuesResponse**](AmICitedEshopKpiValuesResponse.md) |  | [default to undefined]
**changes** | [**{ [key: string]: AvgPositionsValue; }**](AvgPositionsValue.md) | Percentage change per figure. Null where either side is missing, or where the baseline was zero -- a change from nothing is not a percentage. | [default to undefined]
**sparklines** | **{ [key: string]: Array&lt;number&gt;; }** | One value per day the window actually holds. Days with no mart row are absent rather than zero-filled, so a quiet day does not draw as a collapse. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**has_ad_data** | **boolean** |  | [default to undefined]
**has_comparison** | **boolean** |  | [default to undefined]
**margin_is_estimate** | **boolean** | Whether profit and the three margins rest on assumed costs: the shop has no cost inputs, or some revenue in the window has no purchase cost and took the assumed margin. The figures are estimates then. | [default to undefined]

## Example

```typescript
import { AmICitedEshopKpiDeckResponse } from 'flowhunt';

const instance: AmICitedEshopKpiDeckResponse = {
    current,
    previous,
    changes,
    sparklines,
    currency_code,
    has_ad_data,
    has_comparison,
    margin_is_estimate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
