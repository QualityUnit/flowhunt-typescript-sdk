# ChatGPTAdsInsightsRequest

An insights query, as the explorer builds it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aggregation_level** | **string** |  | [optional] [default to undefined]
**campaign_id** | **string** |  | [optional] [default to undefined]
**ad_group_id** | **string** |  | [optional] [default to undefined]
**ad_id** | **string** |  | [optional] [default to undefined]
**time_granularity** | **string** |  | [optional] [default to undefined]
**time_ranges** | **Array&lt;{ [key: string]: any; }&gt;** |  | [optional] [default to undefined]
**fields** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**filters** | **Array&lt;{ [key: string]: any; }&gt;** |  | [optional] [default to undefined]
**sort** | **Array&lt;{ [key: string]: any; }&gt;** |  | [optional] [default to undefined]
**segments** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**includes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**limit** | **number** |  | [optional] [default to undefined]
**after** | **string** |  | [optional] [default to undefined]
**before** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsInsightsRequest } from 'flowhunt';

const instance: ChatGPTAdsInsightsRequest = {
    aggregation_level,
    campaign_id,
    ad_group_id,
    ad_id,
    time_granularity,
    time_ranges,
    fields,
    filters,
    sort,
    segments,
    includes,
    limit,
    after,
    before,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
