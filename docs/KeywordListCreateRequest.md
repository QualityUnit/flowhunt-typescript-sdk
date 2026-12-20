# KeywordListCreateRequest

A new saved list, optionally filled with researched keywords.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**country** | **string** | ISO 3166-1 alpha-2 country code. | [default to undefined]
**language** | **string** | ISO 639-1 language code. | [default to undefined]
**name** | **string** |  | [default to undefined]
**is_shared** | **boolean** |  | [optional] [default to false]
**keywords** | [**Array&lt;KeywordResearchRow&gt;**](KeywordResearchRow.md) |  | [optional] [default to undefined]

## Example

```typescript
import { KeywordListCreateRequest } from 'flowhunt';

const instance: KeywordListCreateRequest = {
    workspace_id,
    domain_id,
    country,
    language,
    name,
    is_shared,
    keywords,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
