# AmICitedMarketingChannelResponse

A marketing channel and how much is recorded under it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**kind** | **string** |  | [default to undefined]
**ad_platform** | **string** |  | [optional] [default to undefined]
**cost_count** | **number** | Custom costs assigned to the channel | [optional] [default to 0]
**day_count** | **number** | Days with imported daily rows | [optional] [default to 0]
**first_day** | **string** |  | [optional] [default to undefined]
**last_day** | **string** |  | [optional] [default to undefined]
**spend_micros** | **number** | All money recorded under the channel, invoice periods | [optional] [default to 0]
**monthly** | [**Array&lt;AmICitedChannelSpendBucket&gt;**](AmICitedChannelSpendBucket.md) | Every month from the first money to the last, zeros included | [optional] [default to undefined]
**sub_labels** | [**Array&lt;AmICitedChannelSpendBucket&gt;**](AmICitedChannelSpendBucket.md) | Money per detail, largest first | [optional] [default to undefined]
**ga4_match** | **Array&lt;{ [key: string]: any; } | null&gt;** | UTM rules pairing the channel with GA4 visits; empty if none | [optional] [default to undefined]
**ga4_total** | [**AmICitedChannelGa4Bucket**](AmICitedChannelGa4Bucket.md) |  | [optional] [default to undefined]
**ga4_monthly** | [**Array&lt;AmICitedChannelGa4Bucket&gt;**](AmICitedChannelGa4Bucket.md) | Matched GA4 traffic per month | [optional] [default to undefined]

## Example

```typescript
import { AmICitedMarketingChannelResponse } from 'flowhunt';

const instance: AmICitedMarketingChannelResponse = {
    channel_id,
    name,
    kind,
    ad_platform,
    cost_count,
    day_count,
    first_day,
    last_day,
    spend_micros,
    monthly,
    sub_labels,
    ga4_match,
    ga4_total,
    ga4_monthly,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
