# AmICitedStrikingDistancePageResponse

One page and the striking-distance queries it owns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **string** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**position** | **number** |  | [default to undefined]
**query_count** | **number** |  | [default to undefined]
**modelled_clicks** | **number** |  | [default to undefined]
**opportunity_clicks** | **number** |  | [default to undefined]
**authority_score** | **number** |  | [optional] [default to undefined]
**feasibility** | **number** |  | [optional] [default to undefined]
**adjusted_opportunity_clicks** | **number** |  | [default to undefined]
**previous_clicks** | **number** |  | [optional] [default to undefined]
**clicks_change** | **number** |  | [optional] [default to undefined]
**suggested_action** | [**StrikingDistanceAction**](StrikingDistanceAction.md) |  | [default to undefined]
**effort** | [**StrikingDistanceEffort**](StrikingDistanceEffort.md) |  | [default to undefined]
**priority_score** | **number** |  | [default to undefined]
**revenue_per_visit** | [**Array&lt;AmICitedStrikingDistanceMoneyResponse&gt;**](AmICitedStrikingDistanceMoneyResponse.md) |  | [optional] [default to undefined]
**opportunity_value** | [**Array&lt;AmICitedStrikingDistanceMoneyResponse&gt;**](AmICitedStrikingDistanceMoneyResponse.md) |  | [optional] [default to undefined]
**value_source** | [**StrikingDistanceValueSource**](StrikingDistanceValueSource.md) |  | [optional] [default to undefined]
**value_covered_share** | **number** |  | [optional] [default to undefined]
**queries** | [**Array&lt;AmICitedStrikingDistanceQueryResponse&gt;**](AmICitedStrikingDistanceQueryResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedStrikingDistancePageResponse } from 'flowhunt';

const instance: AmICitedStrikingDistancePageResponse = {
    page,
    impressions,
    clicks,
    position,
    query_count,
    modelled_clicks,
    opportunity_clicks,
    authority_score,
    feasibility,
    adjusted_opportunity_clicks,
    previous_clicks,
    clicks_change,
    suggested_action,
    effort,
    priority_score,
    revenue_per_visit,
    opportunity_value,
    value_source,
    value_covered_share,
    queries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
