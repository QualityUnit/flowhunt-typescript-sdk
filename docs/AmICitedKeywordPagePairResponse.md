# AmICitedKeywordPagePairResponse

One (keyword, page) pair, aggregated over the requested window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_raw** | **string** |  | [default to undefined]
**keyword_norm** | **string** |  | [default to undefined]
**page** | **string** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**average_position** | **number** |  | [default to undefined]
**page_language** | **string** |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedKeywordPagePairResponse } from 'flowhunt';

const instance: AmICitedKeywordPagePairResponse = {
    keyword_raw,
    keyword_norm,
    page,
    clicks,
    impressions,
    ctr,
    average_position,
    page_language,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
