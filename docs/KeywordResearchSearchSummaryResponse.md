# KeywordResearchSearchSummaryResponse

A search without its rows, with a UTC timestamp.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search_id** | **string** |  | [default to undefined]
**source** | [**KeywordResearchSource**](KeywordResearchSource.md) |  | [default to undefined]
**keywords** | **Array&lt;string&gt;** |  | [default to undefined]
**country** | **string** |  | [default to undefined]
**language** | **string** |  | [default to undefined]
**row_count** | **number** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]

## Example

```typescript
import { KeywordResearchSearchSummaryResponse } from 'flowhunt';

const instance: KeywordResearchSearchSummaryResponse = {
    search_id,
    source,
    keywords,
    country,
    language,
    row_count,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
