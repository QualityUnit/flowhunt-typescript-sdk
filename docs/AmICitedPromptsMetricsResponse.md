# AmICitedPromptsMetricsResponse

Response payload for the AmICited prompts metrics view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**stats** | [**AmICitedPromptsStats**](AmICitedPromptsStats.md) |  | [optional] [default to undefined]
**prompts** | [**Array&lt;AmICitedPromptMetricRow&gt;**](AmICitedPromptMetricRow.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**sov** | [**Array&lt;AmICitedCompetitorEntry&gt;**](AmICitedCompetitorEntry.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptsMetricsResponse } from 'flowhunt';

const instance: AmICitedPromptsMetricsResponse = {
    workspace_id,
    domain_id,
    domain_name,
    brand_name,
    range,
    stats,
    prompts,
    total,
    sov,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
