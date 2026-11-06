# AmICitedPromptSuggestionResponse

Response payload representing a single AmICited prompt suggestion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestion_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**prompt_id** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [default to undefined]
**source_type** | **string** |  | [default to undefined]
**occurrence_count** | **number** |  | [default to undefined]
**first_seen** | **string** |  | [default to undefined]
**last_seen** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptSuggestionResponse } from 'flowhunt';

const instance: AmICitedPromptSuggestionResponse = {
    suggestion_id,
    workspace_id,
    domain_id,
    prompt_id,
    title,
    source_type,
    occurrence_count,
    first_seen,
    last_seen,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
