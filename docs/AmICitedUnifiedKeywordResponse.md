# AmICitedUnifiedKeywordResponse

One keyword\'s demand across every channel.  An empty channel list means the keyword drew no demand of that kind at all — a different statement from a list of zeros, which is why the warehouse stores those metrics as NULL rather than 0.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **string** |  | [default to undefined]
**keyword_raw** | **string** |  | [default to undefined]
**is_brand** | **boolean** |  | [default to undefined]
**organic** | [**Array&lt;AmICitedUnifiedOrganicResponse&gt;**](AmICitedUnifiedOrganicResponse.md) |  | [optional] [default to undefined]
**paid** | [**Array&lt;AmICitedUnifiedPaidResponse&gt;**](AmICitedUnifiedPaidResponse.md) |  | [optional] [default to undefined]
**previous_organic_clicks** | **number** |  | [optional] [default to undefined]
**previous_organic_impressions** | **number** |  | [optional] [default to undefined]
**previous_paid_clicks** | **number** |  | [optional] [default to undefined]
**previous_paid_impressions** | **number** |  | [optional] [default to undefined]
**previous_paid_spend** | [**Array&lt;AmICitedUnifiedKeywordMoneyResponse&gt;**](AmICitedUnifiedKeywordMoneyResponse.md) |  | [optional] [default to undefined]
**previous_organic_position** | **number** |  | [optional] [default to undefined]
**organic_clicks_change** | **number** |  | [optional] [default to undefined]
**revenue** | [**Array&lt;AmICitedUnifiedKeywordMoneyResponse&gt;**](AmICitedUnifiedKeywordMoneyResponse.md) |  | [optional] [default to undefined]
**conversions** | **number** |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]
**search_demand** | **number** |  | [optional] [default to undefined]
**search_demand_status** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedUnifiedKeywordResponse } from 'flowhunt';

const instance: AmICitedUnifiedKeywordResponse = {
    keyword_norm,
    keyword_raw,
    is_brand,
    organic,
    paid,
    previous_organic_clicks,
    previous_organic_impressions,
    previous_paid_clicks,
    previous_paid_impressions,
    previous_paid_spend,
    previous_organic_position,
    organic_clicks_change,
    revenue,
    conversions,
    intent,
    intent_confidence,
    search_demand,
    search_demand_status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
