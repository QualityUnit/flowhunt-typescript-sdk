# ChatGPTAdsAdGroupCreateRequest

A new ad group within a campaign.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**status** | **string** | Required by the API; paused unless asked for. | [optional] [default to StatusEnum_Paused]
**description** | **string** |  | [optional] [default to undefined]
**idempotency_key** | **string** |  | [optional] [default to undefined]
**context_hints** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**product_set** | [**ChatGPTAdsProductSet**](ChatGPTAdsProductSet.md) |  | [optional] [default to undefined]
**billing_event_type** | **string** | impression or click — what you are billed for. | [optional] [default to 'click']
**max_bid_micros** | **number** | Bid ceiling per billed event, in micros. | [default to undefined]
**custom_audience_bid_multipliers** | [**Array&lt;ChatGPTAdsCustomAudienceBidMultiplier&gt;**](ChatGPTAdsCustomAudienceBidMultiplier.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsAdGroupCreateRequest } from 'flowhunt';

const instance: ChatGPTAdsAdGroupCreateRequest = {
    campaign_id,
    name,
    status,
    description,
    idempotency_key,
    context_hints,
    product_set,
    billing_event_type,
    max_bid_micros,
    custom_audience_bid_multipliers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
