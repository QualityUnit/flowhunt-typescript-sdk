# AmICitedPromptBulkReprocessRequest

Request body to trigger an on-demand reprocess of multiple prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** | Prompt IDs to reprocess | [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkReprocessRequest } from 'flowhunt';

const instance: AmICitedPromptBulkReprocessRequest = {
    domain_id,
    prompt_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
