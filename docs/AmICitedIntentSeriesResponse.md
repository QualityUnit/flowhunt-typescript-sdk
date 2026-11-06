# AmICitedIntentSeriesResponse

Ranked keywords per day, split by search intent.  Always carries the `unlabelled` band alongside the closed set: the bands sum to the same total `KeywordRankBandsChart`\'s own `keywords` series reports for the same window, and a response that dropped a band silently would draw fewer keywords than the report beside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bands** | [**Array&lt;AmICitedIntentBandSeries&gt;**](AmICitedIntentBandSeries.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedIntentSeriesResponse } from 'flowhunt';

const instance: AmICitedIntentSeriesResponse = {
    bands,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
