# AmICitedPromptSuggestionRecordRequest

Request body to record an observed AmICited prompt suggestion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**source_type** | **string** |  | [default to undefined]
**seen_at** | **string** |  | [optional] [default to undefined]
**prompt_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptSuggestionRecordRequest } from 'flowhunt';

const instance: AmICitedPromptSuggestionRecordRequest = {
    title,
    source_type,
    seen_at,
    prompt_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
