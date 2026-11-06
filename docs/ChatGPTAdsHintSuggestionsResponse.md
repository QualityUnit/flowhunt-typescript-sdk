# ChatGPTAdsHintSuggestionsResponse

Suggestions plus the context needed to explain an empty list.  Tracked prompts are themselves suggestions, so an empty list means either the domain tracks nothing yet or everything is already a hint. `generated_any` still comes back so the picker can mention that fan-out sub-questions will appear shortly — informational now rather than a blocker.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestions** | [**Array&lt;ChatGPTAdsHintSuggestion&gt;**](ChatGPTAdsHintSuggestion.md) | Tracked prompts and their fan-out queries, deduplicated and excluding anything already present as a hint. | [optional] [default to undefined]
**tracked_prompts** | **number** | Prompts tracked for this domain. | [optional] [default to 0]
**generated_any** | **boolean** | Whether any fan-out has been generated yet. | [optional] [default to false]
**truncated** | **boolean** | True when the list hit its 500-suggestion ceiling or the scan bound, so more may exist than are shown. | [optional] [default to false]

## Example

```typescript
import { ChatGPTAdsHintSuggestionsResponse } from 'flowhunt';

const instance: ChatGPTAdsHintSuggestionsResponse = {
    suggestions,
    tracked_prompts,
    generated_any,
    truncated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
