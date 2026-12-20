# LinkOfferEvaluationResponse

An offered source page and the priority pages it should point to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  | [default to undefined]
**source_summary** | **string** |  | [optional] [default to undefined]
**source_metrics** | [**BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional] [default to undefined]
**source_metrics_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | [default to undefined]
**source_strength** | **number** | 0 weak to 1 strong | [default to undefined]
**suggestions** | [**Array&lt;AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema&gt;**](AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.md) |  | [default to undefined]
**source_page** | [**LinkSiteSummarySchema**](LinkSiteSummarySchema.md) |  | [optional] [default to undefined]
**source_domain** | [**LinkSiteSummarySchema**](LinkSiteSummarySchema.md) |  | [optional] [default to undefined]
**insights_state** | [**SourceMetricsState**](SourceMetricsState.md) | State of the paid report: page and site summaries, content match | [optional] [default to undefined]
**content_read** | **boolean** | The offered page\&#39;s text is embedded | [optional] [default to false]
**content_complete** | **boolean** | The offered page and every covered priority page are embedded | [optional] [default to false]
**content_matches** | [**Array&lt;LinkContentMatchSchema&gt;**](LinkContentMatchSchema.md) |  | [optional] [default to undefined]
**source_labels** | [**LinkPageLabelsSchema**](LinkPageLabelsSchema.md) |  | [optional] [default to undefined]
**ai_citations** | [**LinkAiCitationsSchema**](LinkAiCitationsSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkOfferEvaluationResponse } from 'flowhunt';

const instance: LinkOfferEvaluationResponse = {
    source_url,
    source_summary,
    source_metrics,
    source_metrics_state,
    source_strength,
    suggestions,
    source_page,
    source_domain,
    insights_state,
    content_read,
    content_complete,
    content_matches,
    source_labels,
    ai_citations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
