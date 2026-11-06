# AmICitedPromptBulkLookupRequest

Request body asking which of a page of texts the domain already tracks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**contents** | **Array&lt;string&gt;** | Prompt texts to look up | [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkLookupRequest } from 'flowhunt';

const instance: AmICitedPromptBulkLookupRequest = {
    domain_id,
    contents,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
