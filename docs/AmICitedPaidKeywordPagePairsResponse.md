# AmICitedPaidKeywordPagePairsResponse

One page of paid (keyword, page) pairs the domain already pays for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedPaidKeywordPagePairsDateRangeResponse**](AmICitedPaidKeywordPagePairsDateRangeResponse.md) |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedPaidKeywordPagePairResponse&gt;**](AmICitedPaidKeywordPagePairResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedPaidKeywordPagePairsResponse } from 'flowhunt';

const instance: AmICitedPaidKeywordPagePairsResponse = {
    date_range,
    platforms,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
