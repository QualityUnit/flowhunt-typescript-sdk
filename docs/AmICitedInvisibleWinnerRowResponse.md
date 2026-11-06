# AmICitedInvisibleWinnerRowResponse

One query we win organically and lose in the assistants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **string** |  | [default to undefined]
**keyword_raw** | **string** |  | [default to undefined]
**position** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**prompts** | [**Array&lt;AmICitedMatchedPromptResponse&gt;**](AmICitedMatchedPromptResponse.md) |  | [optional] [default to undefined]
**runs** | **number** |  | [default to undefined]
**cited_runs** | **number** |  | [default to undefined]
**citation_rate** | **number** |  | [optional] [default to undefined]
**citation_rate_low** | **number** |  | [optional] [default to undefined]
**citation_rate_high** | **number** |  | [optional] [default to undefined]
**sufficient_runs** | **boolean** |  | [default to undefined]
**previous_citation_rate** | **number** |  | [optional] [default to undefined]
**citation_rate_change** | **number** |  | [optional] [default to undefined]
**by_provider** | [**Array&lt;AmICitedProviderCitationRateResponse&gt;**](AmICitedProviderCitationRateResponse.md) |  | [optional] [default to undefined]
**competitors** | [**Array&lt;AmICitedCompetitorCitationResponse&gt;**](AmICitedCompetitorCitationResponse.md) |  | [optional] [default to undefined]
**readiness** | [**AmICitedPageReadinessResponse**](AmICitedPageReadinessResponse.md) |  | [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedInvisibleWinnerRowResponse } from 'flowhunt';

const instance: AmICitedInvisibleWinnerRowResponse = {
    keyword_norm,
    keyword_raw,
    position,
    clicks,
    impressions,
    prompts,
    runs,
    cited_runs,
    citation_rate,
    citation_rate_low,
    citation_rate_high,
    sufficient_runs,
    previous_citation_rate,
    citation_rate_change,
    by_provider,
    competitors,
    readiness,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
