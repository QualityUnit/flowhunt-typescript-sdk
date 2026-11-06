# AmICitedPromptBulkProvidersRequest

Request body to set the scraper-provider allow-list on many prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** | Prompt IDs to update | [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkProvidersRequest } from 'flowhunt';

const instance: AmICitedPromptBulkProvidersRequest = {
    domain_id,
    prompt_ids,
    providers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
