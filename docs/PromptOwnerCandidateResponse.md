# PromptOwnerCandidateResponse

A page that already earns traffic for queries matched to the prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **string** |  | [default to undefined]
**matched_keywords** | [**Array&lt;PromptOwnerKeywordEvidenceResponse&gt;**](PromptOwnerKeywordEvidenceResponse.md) |  | [default to undefined]
**organic_clicks** | **number** |  | [default to undefined]
**organic_impressions** | **number** |  | [default to undefined]
**average_position** | **number** |  | [optional] [default to undefined]
**semantic_score** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { PromptOwnerCandidateResponse } from 'flowhunt';

const instance: PromptOwnerCandidateResponse = {
    page_url,
    matched_keywords,
    organic_clicks,
    organic_impressions,
    average_position,
    semantic_score,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
