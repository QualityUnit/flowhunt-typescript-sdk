# MmmChannelMapping

Explicitly map observed platform delivery or selected marketing costs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **string** |  | [default to undefined]
**source** | [**MmmChannelSource**](MmmChannelSource.md) |  | [default to undefined]
**ad_platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**custom_cost_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**marketing_channel_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**campaign_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**campaign_rule** | [**MmmCampaignNameRule**](MmmCampaignNameRule.md) |  | [optional] [default to undefined]
**delivery_start** | **string** |  | [optional] [default to undefined]
**delivery_end** | **string** |  | [optional] [default to undefined]
**missing_days_are_zero** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { MmmChannelMapping } from 'flowhunt';

const instance: MmmChannelMapping = {
    channel,
    source,
    ad_platforms,
    custom_cost_ids,
    marketing_channel_ids,
    campaign_ids,
    campaign_rule,
    delivery_start,
    delivery_end,
    missing_days_are_zero,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
