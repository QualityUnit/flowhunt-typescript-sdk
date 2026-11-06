# AmICitedMarketingChannelUpsertRequest

One marketing channel no ad platform reports.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **string** |  | [optional] [default to undefined]
**name** | **string** | What the reports call it, e.g. Heureka.sk or Influencers | [default to undefined]
**kind** | [**MarketingChannelKind**](MarketingChannelKind.md) |  | [default to undefined]
**ad_platform** | [**AdPlatform**](AdPlatform.md) |  | [optional] [default to undefined]
**ga4_match** | [**Array&lt;AmICitedGa4MatchRule&gt;**](AmICitedGa4MatchRule.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedMarketingChannelUpsertRequest } from 'flowhunt';

const instance: AmICitedMarketingChannelUpsertRequest = {
    channel_id,
    name,
    kind,
    ad_platform,
    ga4_match,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
