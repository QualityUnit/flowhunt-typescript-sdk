# AmICitedKeywordPagePairsResponse

One page of (keyword, page) pairs the domain already ranks for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedKeywordPagePairsDateRangeResponse**](AmICitedKeywordPagePairsDateRangeResponse.md) |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedKeywordPagePairResponse&gt;**](AmICitedKeywordPagePairResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedKeywordPagePairsResponse } from 'flowhunt';

const instance: AmICitedKeywordPagePairsResponse = {
    date_range,
    platforms,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
