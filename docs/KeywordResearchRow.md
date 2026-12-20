# KeywordResearchRow

Metrics of one researched keyword.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** |  | [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**monthly_searches** | [**Array&lt;KeywordMonthlySearch&gt;**](KeywordMonthlySearch.md) |  | [optional] [default to undefined]
**keyword_difficulty** | **number** |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **string** |  | [optional] [default to undefined]
**competition_index** | **number** |  | [optional] [default to undefined]
**low_top_of_page_bid** | **number** |  | [optional] [default to undefined]
**high_top_of_page_bid** | **number** |  | [optional] [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { KeywordResearchRow } from 'flowhunt';

const instance: KeywordResearchRow = {
    keyword,
    search_volume,
    monthly_searches,
    keyword_difficulty,
    cpc,
    competition,
    competition_index,
    low_top_of_page_bid,
    high_top_of_page_bid,
    currency_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
