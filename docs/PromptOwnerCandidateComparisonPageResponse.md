# PromptOwnerCandidateComparisonPageResponse

Cache-only semantic proximity for one shortlisted owner page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **string** |  | [default to undefined]
**prompt_similarity** | **number** |  | [optional] [default to undefined]
**fanout_similarities** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**organic_clicks** | **number** |  | [optional] [default to undefined]
**organic_impressions** | **number** |  | [optional] [default to undefined]
**organic_average_position** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { PromptOwnerCandidateComparisonPageResponse } from 'flowhunt';

const instance: PromptOwnerCandidateComparisonPageResponse = {
    page_url,
    prompt_similarity,
    fanout_similarities,
    organic_clicks,
    organic_impressions,
    organic_average_position,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
