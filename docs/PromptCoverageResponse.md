# PromptCoverageResponse

Stored ownership + fan-out coverage for one prompt.  ``gaps`` is the brief-generator input: the not-fully-covered sub-questions in the same weakest-first order as ``coverage``, each with its score and the page (if any) that comes closest — structured data, never prose.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | [**PromptOwnerResponse**](PromptOwnerResponse.md) |  | [default to undefined]
**coverage** | [**Array&lt;PromptCoverageEntryResponse&gt;**](PromptCoverageEntryResponse.md) |  | [optional] [default to undefined]
**gaps** | [**Array&lt;PromptCoverageEntryResponse&gt;**](PromptCoverageEntryResponse.md) |  | [optional] [default to undefined]
**new_page_candidates** | [**Array&lt;NewPageCandidateResponse&gt;**](NewPageCandidateResponse.md) |  | [optional] [default to undefined]
**thresholds** | [**CoverageThresholdsResponse**](CoverageThresholdsResponse.md) |  | [default to undefined]
**transform_version** | **string** |  | [default to undefined]
**computed_at** | **string** |  | [optional] [default to undefined]
**is_stale** | **boolean** |  | [optional] [default to true]
**owner_candidates** | [**Array&lt;PromptOwnerCandidateResponse&gt;**](PromptOwnerCandidateResponse.md) |  | [optional] [default to undefined]
**owner_candidate_comparison** | [**PromptOwnerCandidateComparisonResponse**](PromptOwnerCandidateComparisonResponse.md) |  | [optional] [default to undefined]
**owner_candidate_context** | [**PromptOwnerCandidateContextResponse**](PromptOwnerCandidateContextResponse.md) |  | [default to undefined]

## Example

```typescript
import { PromptCoverageResponse } from 'flowhunt';

const instance: PromptCoverageResponse = {
    owner,
    coverage,
    gaps,
    new_page_candidates,
    thresholds,
    transform_version,
    computed_at,
    is_stale,
    owner_candidates,
    owner_candidate_comparison,
    owner_candidate_context,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
