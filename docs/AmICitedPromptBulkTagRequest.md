# AmICitedPromptBulkTagRequest

Request body to assign (or clear) a tag on multiple AmICited prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** | Prompt IDs to tag | [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkTagRequest } from 'flowhunt';

const instance: AmICitedPromptBulkTagRequest = {
    domain_id,
    prompt_ids,
    tag_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
