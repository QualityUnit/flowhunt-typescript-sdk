# AmICitedCompetitorCandidate

One untracked brand that AI answers name beside the tracked ones (#9844).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**domain** | **string** |  | [optional] [default to undefined]
**entity_type** | **string** |  | [optional] [default to undefined]
**mentions** | **number** |  | [default to undefined]
**answers** | **number** |  | [default to undefined]
**co_cited_answers** | **number** |  | [default to undefined]
**prompt_count** | **number** |  | [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [default to undefined]
**products** | **Array&lt;string&gt;** |  | [default to undefined]
**prompts** | [**Array&lt;AmICitedCompetitorCandidatePrompt&gt;**](AmICitedCompetitorCandidatePrompt.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedCompetitorCandidate } from 'flowhunt';

const instance: AmICitedCompetitorCandidate = {
    name,
    domain,
    entity_type,
    mentions,
    answers,
    co_cited_answers,
    prompt_count,
    providers,
    products,
    prompts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
