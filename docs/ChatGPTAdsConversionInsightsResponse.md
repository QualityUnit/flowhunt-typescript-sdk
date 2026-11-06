# ChatGPTAdsConversionInsightsResponse

One cursor page of conversion-attribution insights.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **Array&lt;{ [key: string]: any; } | null&gt;** | Insights rows. Keys depend on aggregation level and segment; hierarchical names arrive flat (campaign_id) and nested (campaign.id). | [optional] [default to undefined]
**count** | **number** |  | [optional] [default to undefined]
**first_id** | **string** |  | [optional] [default to undefined]
**last_id** | **string** |  | [optional] [default to undefined]
**has_more** | **boolean** | Whether another page is available. | [optional] [default to false]

## Example

```typescript
import { ChatGPTAdsConversionInsightsResponse } from 'flowhunt';

const instance: ChatGPTAdsConversionInsightsResponse = {
    data,
    count,
    first_id,
    last_id,
    has_more,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
