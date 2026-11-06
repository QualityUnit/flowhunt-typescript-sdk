# AmICitedPromptSuggestionListResponse

Response payload for a cursor-paginated list of prompt suggestions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestions** | [**Array&lt;AmICitedPromptSuggestionResponse&gt;**](AmICitedPromptSuggestionResponse.md) |  | [default to undefined]
**has_more** | **boolean** |  | [default to undefined]
**next_cursor_count** | **number** |  | [optional] [default to undefined]
**next_cursor_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptSuggestionListResponse } from 'flowhunt';

const instance: AmICitedPromptSuggestionListResponse = {
    suggestions,
    has_more,
    next_cursor_count,
    next_cursor_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
