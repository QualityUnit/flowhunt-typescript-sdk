# AmICitedRankedKeywordResponse

One keyword a target ranks for in Google organic, with its SEO metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** |  | [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]
**competition_level** | **string** |  | [optional] [default to undefined]
**keyword_difficulty** | **number** |  | [optional] [default to undefined]
**rank_absolute** | **number** |  | [optional] [default to undefined]
**rank_group** | **number** |  | [optional] [default to undefined]
**etv** | **number** |  | [optional] [default to undefined]
**ranked_url** | **string** |  | [optional] [default to undefined]
**search_intent** | **string** |  | [optional] [default to undefined]
**monthly_searches** | [**Array&lt;AmICitedRankedKeywordMonthlySearchResponse&gt;**](AmICitedRankedKeywordMonthlySearchResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedRankedKeywordResponse } from 'flowhunt';

const instance: AmICitedRankedKeywordResponse = {
    keyword,
    search_volume,
    cpc,
    competition,
    competition_level,
    keyword_difficulty,
    rank_absolute,
    rank_group,
    etv,
    ranked_url,
    search_intent,
    monthly_searches,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
