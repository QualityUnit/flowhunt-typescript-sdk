# PromptCoverageAnalyzeOwnerResponse

Result of warming and scoring one selected owner page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **string** |  | [default to undefined]
**n_page_vectors** | **number** |  | [optional] [default to 0]
**n_new_page_vectors** | **number** |  | [optional] [default to 0]
**estimated_page_embedding_credits** | **number** |  | [optional] [default to 0]
**recompute** | [**PromptCoverageRecomputeResponse**](PromptCoverageRecomputeResponse.md) |  | [default to undefined]

## Example

```typescript
import { PromptCoverageAnalyzeOwnerResponse } from 'flowhunt';

const instance: PromptCoverageAnalyzeOwnerResponse = {
    page_url,
    n_page_vectors,
    n_new_page_vectors,
    estimated_page_embedding_credits,
    recompute,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
