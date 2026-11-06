# AmICitedPromptDetailResponse

Response payload for the AmICited single-prompt detail view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**freshness_impact** | [**AmICitedFreshnessImpact**](AmICitedFreshnessImpact.md) |  | [optional] [default to undefined]
**source_signal_comparison** | [**AmICitedPromptSourceSignalComparison**](AmICitedPromptSourceSignalComparison.md) |  | [optional] [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**prompt** | [**AmICitedPromptDetailInfo**](AmICitedPromptDetailInfo.md) |  | [default to undefined]
**totals** | [**AmICitedPromptDetailTotals**](AmICitedPromptDetailTotals.md) |  | [default to undefined]
**responses** | [**Array&lt;AmICitedPromptDetailResponseEntry&gt;**](AmICitedPromptDetailResponseEntry.md) |  | [default to undefined]
**mentions** | [**Array&lt;AmICitedPromptDetailMention&gt;**](AmICitedPromptDetailMention.md) |  | [default to undefined]
**trend** | [**AmICitedPromptDetailTrend**](AmICitedPromptDetailTrend.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptDetailResponse } from 'flowhunt';

const instance: AmICitedPromptDetailResponse = {
    workspace_id,
    domain_id,
    domain_name,
    brand_name,
    freshness_impact,
    source_signal_comparison,
    range,
    prompt,
    totals,
    responses,
    mentions,
    trend,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
