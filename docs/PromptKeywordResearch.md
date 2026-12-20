# PromptKeywordResearch

The top Keyword Planner ideas for one tracked prompt, as last researched.  Related Google search demand for the prompt\'s topic, never a measure of how often the prompt itself is asked of an AI engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**status** | [**PromptResearchStatus**](PromptResearchStatus.md) |  | [default to undefined]
**seed_keywords** | **Array&lt;string&gt;** |  | [default to undefined]
**targeting** | [**PlannerTargetingEcho**](PlannerTargetingEcho.md) |  | [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**fetched_at** | **string** |  | [default to undefined]
**keywords** | [**Array&lt;KeywordIdeaRow&gt;**](KeywordIdeaRow.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PromptKeywordResearch } from 'flowhunt';

const instance: PromptKeywordResearch = {
    prompt_id,
    status,
    seed_keywords,
    targeting,
    currency_code,
    fetched_at,
    keywords,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
