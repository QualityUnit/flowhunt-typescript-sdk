# AmICitedPromptDetailInfo

Identifying info and run count for a prompt detail view.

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
**runs** | **number** |  | [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] [default to undefined]
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptDetailInfo } from 'flowhunt';

const instance: AmICitedPromptDetailInfo = {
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
    runs,
    search_volume,
    freshness_sensitivity,
    freshness_sensitivity_evidence,
    web_vitals_sensitivity,
    cpc,
    competition,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
