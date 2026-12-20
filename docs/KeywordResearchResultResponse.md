# KeywordResearchResultResponse

A search with every researched keyword.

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
**rows** | [**Array&lt;KeywordResearchRow&gt;**](KeywordResearchRow.md) |  | [default to undefined]

## Example

```typescript
import { KeywordResearchResultResponse } from 'flowhunt';

const instance: KeywordResearchResultResponse = {
    search_id,
    source,
    keywords,
    country,
    language,
    row_count,
    created_at,
    rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
