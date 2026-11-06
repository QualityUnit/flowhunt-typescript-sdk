# AmICitedPromptBulkDeleteRequest

Request body to delete multiple AmICited prompts at once.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** | Prompt IDs to delete | [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkDeleteRequest } from 'flowhunt';

const instance: AmICitedPromptBulkDeleteRequest = {
    domain_id,
    prompt_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
