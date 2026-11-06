# AmICitedStrikingDistanceQueryResponse

One striking-distance query on the page that owns it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **string** |  | [default to undefined]
**keyword_raw** | **string** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**position** | **number** |  | [default to undefined]
**modelled_clicks** | **number** |  | [default to undefined]
**opportunity_clicks** | **number** |  | [default to undefined]
**opportunity_value** | [**Array&lt;AmICitedStrikingDistanceMoneyResponse&gt;**](AmICitedStrikingDistanceMoneyResponse.md) |  | [optional] [default to undefined]
**value_source** | [**StrikingDistanceValueSource**](StrikingDistanceValueSource.md) |  | [optional] [default to undefined]
**engines** | [**Array&lt;AmICitedStrikingDistanceEngineResponse&gt;**](AmICitedStrikingDistanceEngineResponse.md) |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedStrikingDistanceQueryResponse } from 'flowhunt';

const instance: AmICitedStrikingDistanceQueryResponse = {
    keyword_norm,
    keyword_raw,
    impressions,
    clicks,
    position,
    modelled_clicks,
    opportunity_clicks,
    opportunity_value,
    value_source,
    engines,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
