# AmICitedPromptResponse

Response payload representing a single AmICited prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**content** | **string** |  | [default to undefined]
**country** | **string** |  | [optional] [default to undefined]
**status** | [**AmICitedPromptStatus**](AmICitedPromptStatus.md) |  | [default to undefined]
**status_timestamp** | **string** |  | [default to undefined]
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [default to undefined]
**semantic_map_enabled** | **boolean** |  | [optional] [default to false]
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**collector** | **string** |  | [optional] [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity** | **number** |  | [optional] [default to undefined]
**freshness_sensitivity_evidence** | [**FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional] [default to undefined]
**web_vitals_sensitivity** | [**WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]
**volume_fetched_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptResponse } from 'flowhunt';

const instance: AmICitedPromptResponse = {
    prompt_id,
    workspace_id,
    domain_id,
    tag_id,
    content,
    country,
    status,
    status_timestamp,
    schedule,
    semantic_map_enabled,
    providers,
    collector,
    search_volume,
    freshness_sensitivity,
    freshness_sensitivity_evidence,
    web_vitals_sensitivity,
    cpc,
    competition,
    volume_fetched_at,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
