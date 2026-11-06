# AmICitedWaterfallContributorResponse

One query, page or directory\'s share of its bucket\'s change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **string** |  | [default to undefined]
**current_clicks** | **number** |  | [default to undefined]
**prior_clicks** | **number** |  | [default to undefined]
**delta_clicks** | **number** |  | [default to undefined]
**current_impressions** | **number** |  | [default to undefined]
**prior_impressions** | **number** |  | [default to undefined]
**is_brand** | **boolean** |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedWaterfallContributorResponse } from 'flowhunt';

const instance: AmICitedWaterfallContributorResponse = {
    dimension,
    current_clicks,
    prior_clicks,
    delta_clicks,
    current_impressions,
    prior_impressions,
    is_brand,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
