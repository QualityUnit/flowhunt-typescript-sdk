# AmICitedPromptBulkCountryRequest

Request body to move many AmICited prompts to another tracking country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** | Prompt IDs to move | [default to undefined]
**country** | **string** | ISO alpha-2 target tracking country | [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkCountryRequest } from 'flowhunt';

const instance: AmICitedPromptBulkCountryRequest = {
    domain_id,
    prompt_ids,
    country,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
