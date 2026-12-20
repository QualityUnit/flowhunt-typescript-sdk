# KeywordResearchSearchRequest

Seed keywords to find related keywords for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**country** | **string** | ISO 3166-1 alpha-2 country code. | [default to undefined]
**language** | **string** | ISO 639-1 language code. | [default to undefined]
**keywords** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { KeywordResearchSearchRequest } from 'flowhunt';

const instance: KeywordResearchSearchRequest = {
    workspace_id,
    domain_id,
    country,
    language,
    keywords,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
