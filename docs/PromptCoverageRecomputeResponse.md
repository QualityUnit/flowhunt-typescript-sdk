# PromptCoverageRecomputeResponse

Outcome of a recompute request.  ``status`` is ``recomputed`` when work was done and ``skipped`` when every input was already current — a repeat click costs nothing.  The owner and the coverage rows themselves are not repeated here: the client re-reads ``GET /coverage`` once the mutation settles, so a second copy of those shapes would only be one more thing to keep in sync.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**n_queries** | **number** |  | [optional] [default to 0]
**n_candidate_pages** | **number** |  | [optional] [default to 0]
**credits_charged** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { PromptCoverageRecomputeResponse } from 'flowhunt';

const instance: PromptCoverageRecomputeResponse = {
    status,
    n_queries,
    n_candidate_pages,
    credits_charged,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
