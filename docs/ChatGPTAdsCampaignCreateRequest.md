# ChatGPTAdsCampaignCreateRequest

A new campaign. Budget is micros — 1000000 is 1.00 in account currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**status** | **string** | Required by the API. Defaults to paused so a create never starts spending before the campaign has been reviewed. | [optional] [default to StatusEnum_Paused]
**description** | **string** |  | [optional] [default to undefined]
**lifetime_spend_limit_micros** | **number** | Lifetime budget in micros; the API\&#39;s minimum is 1000000. | [default to undefined]
**bidding_type** | **string** | impressions, clicks, or conversions. | [optional] [default to 'impressions']
**conversion_event_setting_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**mode** | **string** |  | [optional] [default to undefined]
**product_feed_id** | **string** |  | [optional] [default to undefined]
**idempotency_key** | **string** |  | [optional] [default to undefined]
**location_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**custom_audience_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**excluded_custom_audience_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**start_time** | **number** |  | [optional] [default to undefined]
**end_time** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsCampaignCreateRequest } from 'flowhunt';

const instance: ChatGPTAdsCampaignCreateRequest = {
    name,
    status,
    description,
    lifetime_spend_limit_micros,
    bidding_type,
    conversion_event_setting_ids,
    mode,
    product_feed_id,
    idempotency_key,
    location_ids,
    custom_audience_ids,
    excluded_custom_audience_ids,
    start_time,
    end_time,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
