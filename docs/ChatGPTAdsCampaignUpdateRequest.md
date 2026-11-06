# ChatGPTAdsCampaignUpdateRequest

Fields of an existing campaign that the API lets you change.  Every field is optional and only what the caller *set* is forwarded, which is not a nicety: `targeting.locations.include` replaces the whole list, so sending it unasked wipes a campaign\'s geo targeting. `model_fields_set` is what separates \"left alone\" from \"deliberately cleared\".  Not editable, verified against the live API rather than assumed: `bidding_type` and `mode` are both rejected as \"Unknown parameter\" on update, so a campaign\'s bidding basis is fixed at creation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**lifetime_spend_limit_micros** | **number** |  | [optional] [default to undefined]
**daily_spend_limit_micros** | **number** |  | [optional] [default to undefined]
**start_time** | **number** |  | [optional] [default to undefined]
**end_time** | **number** |  | [optional] [default to undefined]
**location_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**custom_audience_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**excluded_custom_audience_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**conversion_event_setting_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsCampaignUpdateRequest } from 'flowhunt';

const instance: ChatGPTAdsCampaignUpdateRequest = {
    name,
    description,
    lifetime_spend_limit_micros,
    daily_spend_limit_micros,
    start_time,
    end_time,
    location_ids,
    custom_audience_ids,
    excluded_custom_audience_ids,
    conversion_event_setting_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
