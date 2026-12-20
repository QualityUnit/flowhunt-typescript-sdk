# KeywordListDetailResponse

A saved list with its keywords.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**country** | **string** |  | [default to undefined]
**language** | **string** |  | [default to undefined]
**is_shared** | **boolean** |  | [default to undefined]
**is_starred** | **boolean** |  | [default to undefined]
**keyword_count** | **number** |  | [default to undefined]
**is_owner** | **boolean** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**rows** | [**Array&lt;KeywordResearchRow&gt;**](KeywordResearchRow.md) |  | [default to undefined]

## Example

```typescript
import { KeywordListDetailResponse } from 'flowhunt';

const instance: KeywordListDetailResponse = {
    list_id,
    name,
    country,
    language,
    is_shared,
    is_starred,
    keyword_count,
    is_owner,
    created_at,
    updated_at,
    rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
