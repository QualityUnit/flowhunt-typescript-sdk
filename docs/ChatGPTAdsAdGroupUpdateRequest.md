# ChatGPTAdsAdGroupUpdateRequest

Fields of an existing ad group that the API lets you change.  `bidding_config` is all-or-nothing: sending `max_bid_micros` alone is rejected with \"Missing required parameter: \'bidding_config.billing_event_type\'\", and sending the billing event alone with \"fixed_bid bidding_config requires max_bid_micros\". Both verified live. The flat `max_bid_micros` the *bulk* endpoint demands is rejected here as an unknown parameter — the two shapes genuinely differ.  An ad group cannot be moved between campaigns (`campaign_id` is rejected).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**billing_event_type** | **string** |  | [optional] [default to undefined]
**max_bid_micros** | **number** |  | [optional] [default to undefined]
**custom_audience_bid_multipliers** | [**Array&lt;ChatGPTAdsCustomAudienceBidMultiplier&gt;**](ChatGPTAdsCustomAudienceBidMultiplier.md) |  | [optional] [default to undefined]
**context_hints** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**product_set** | [**ChatGPTAdsProductSet**](ChatGPTAdsProductSet.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsAdGroupUpdateRequest } from 'flowhunt';

const instance: ChatGPTAdsAdGroupUpdateRequest = {
    name,
    description,
    billing_event_type,
    max_bid_micros,
    custom_audience_bid_multipliers,
    context_hints,
    product_set,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
