# AmICitedPromptStat

Per-prompt run/citation summary for the dashboard prompts panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**content** | **string** |  | [default to undefined]
**schedule** | **string** |  | [default to undefined]
**semantic_map_enabled** | **boolean** |  | [optional] [default to false]
**country** | **string** |  | [optional] [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [default to undefined]
**runs** | **number** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] [default to undefined]
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]
**competitors** | [**Array&lt;AmICitedPromptCompetitorRank&gt;**](AmICitedPromptCompetitorRank.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptStat } from 'flowhunt';

const instance: AmICitedPromptStat = {
    prompt_id,
    content,
    schedule,
    semantic_map_enabled,
    country,
    tag_id,
    status,
    runs,
    citations,
    rank,
    search_volume,
    freshness_sensitivity,
    freshness_sensitivity_evidence,
    web_vitals_sensitivity,
    cpc,
    competition,
    competitors,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
