# AmICitedSentimentResponse

The Sentiment report for one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**bands** | [**AmICitedSentimentBands**](AmICitedSentimentBands.md) |  | [default to undefined]
**coverage** | [**AmICitedSentimentCoverage**](AmICitedSentimentCoverage.md) |  | [default to undefined]
**you** | [**AmICitedSentimentBrand**](AmICitedSentimentBrand.md) |  | [default to undefined]
**others** | [**AmICitedSentimentOthers**](AmICitedSentimentOthers.md) |  | [default to undefined]
**competitors** | [**AmICitedSentimentCompetitors**](AmICitedSentimentCompetitors.md) |  | [optional] [default to undefined]
**brands** | [**Array&lt;AmICitedSentimentBrand&gt;**](AmICitedSentimentBrand.md) |  | [default to undefined]
**per_day** | [**Array&lt;AmICitedSentimentDay&gt;**](AmICitedSentimentDay.md) |  | [default to undefined]
**by_provider** | [**Array&lt;AmICitedSentimentProvider&gt;**](AmICitedSentimentProvider.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedSentimentResponse } from 'flowhunt';

const instance: AmICitedSentimentResponse = {
    workspace_id,
    domain_id,
    range,
    bands,
    coverage,
    you,
    others,
    competitors,
    brands,
    per_day,
    by_provider,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
