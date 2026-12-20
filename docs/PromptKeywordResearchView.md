# PromptKeywordResearchView

What the prompt detail shows: the stored research, or why there is none.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**state** | [**PlannerConnectionState**](PlannerConnectionState.md) |  | [default to undefined]
**research** | [**PromptKeywordResearch**](PromptKeywordResearch.md) |  | [optional] [default to undefined]
**refreshable_after** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { PromptKeywordResearchView } from 'flowhunt';

const instance: PromptKeywordResearchView = {
    prompt_id,
    state,
    research,
    refreshable_after,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
