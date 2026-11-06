# CannibalizationQuerySummaryResponse

One cannibalized query as the list shows it, before any URL detail.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  | [default to undefined]
**url_count** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**flipped** | **boolean** |  | [default to undefined]
**flip_count** | **number** |  | [default to undefined]
**average_position** | **number** |  | [optional] [default to 0.0]
**ctr** | **number** |  | [optional] [default to 0.0]
**prior_url_count** | **number** |  | [optional] [default to undefined]
**prior_impressions** | **number** |  | [optional] [default to undefined]
**prior_clicks** | **number** |  | [optional] [default to undefined]
**prior_flip_count** | **number** |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { CannibalizationQuerySummaryResponse } from 'flowhunt';

const instance: CannibalizationQuerySummaryResponse = {
    query,
    url_count,
    impressions,
    clicks,
    flipped,
    flip_count,
    average_position,
    ctr,
    prior_url_count,
    prior_impressions,
    prior_clicks,
    prior_flip_count,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
