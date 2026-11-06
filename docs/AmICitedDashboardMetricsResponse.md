# AmICitedDashboardMetricsResponse

Response payload for the full AmICited dashboard metrics view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**kpis** | [**AmICitedDashboardKpis**](AmICitedDashboardKpis.md) |  | [default to undefined]
**platforms** | [**Array&lt;AmICitedPlatformEntry&gt;**](AmICitedPlatformEntry.md) |  | [default to undefined]
**timeseries** | [**AmICitedMetricsTimeseries**](AmICitedMetricsTimeseries.md) |  | [default to undefined]
**top_sources** | [**Array&lt;AmICitedTopSource&gt;**](AmICitedTopSource.md) |  | [default to undefined]
**competitors** | [**Array&lt;AmICitedCompetitorEntry&gt;**](AmICitedCompetitorEntry.md) |  | [default to undefined]
**cited_by_segment** | **{ [key: string]: Array&lt;AmICitedSegmentItem&gt;; }** |  | [optional] [default to undefined]
**prompts** | [**Array&lt;AmICitedPromptStat&gt;**](AmICitedPromptStat.md) |  | [default to undefined]
**recent_citations** | [**Array&lt;AmICitedRecentMention&gt;**](AmICitedRecentMention.md) |  | [default to undefined]
**ribbon** | **Array&lt;number&gt;** |  | [default to undefined]

## Example

```typescript
import { AmICitedDashboardMetricsResponse } from 'flowhunt';

const instance: AmICitedDashboardMetricsResponse = {
    workspace_id,
    domain_id,
    domain_name,
    brand_name,
    range,
    kpis,
    platforms,
    timeseries,
    top_sources,
    competitors,
    cited_by_segment,
    prompts,
    recent_citations,
    ribbon,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
