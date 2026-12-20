# AmICitedPromptMetricRow

One prompt\'s metrics row for the prompts metrics table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**content** | **string** |  | [default to undefined]
**schedule** | **string** |  | [default to undefined]
**semantic_map_enabled** | **boolean** |  | [optional] [default to false]
**country** | **string** |  | [optional] [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**collector** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [default to undefined]
**processing_status** | **string** |  | [default to undefined]
**error_message** | **string** |  | [optional] [default to undefined]
**runs** | **number** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**share** | **number** |  | [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**engines** | [**Array&lt;AmICitedPromptEngine&gt;**](AmICitedPromptEngine.md) |  | [default to undefined]
**brands** | [**Array&lt;AmICitedPromptBrand&gt;**](AmICitedPromptBrand.md) |  | [optional] [default to undefined]
**more_brands** | **number** |  | [optional] [default to 0]
**search_volume** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] [default to undefined]
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptMetricRow } from 'flowhunt';

const instance: AmICitedPromptMetricRow = {
    prompt_id,
    content,
    schedule,
    semantic_map_enabled,
    country,
    tag_id,
    providers,
    collector,
    status,
    processing_status,
    error_message,
    runs,
    citations,
    share,
    rank,
    engines,
    brands,
    more_brands,
    search_volume,
    freshness_sensitivity,
    freshness_sensitivity_evidence,
    web_vitals_sensitivity,
    intent,
    intent_confidence,
    cpc,
    competition,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
