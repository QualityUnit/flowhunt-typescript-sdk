# AmICitedCampaignPerformanceRowResponse

One stable-ID campaign cost and return aggregate.  `attributed_value_micros` and the three ratios are in the reporting currency, which is what `value_currency` names. The service converts each campaign-day at that day\'s rate before summing, so a shop buying ads in one currency and measuring value in another gets figures here rather than the NULLs the currency-equality guard used to return.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**channel** | **string** |  | [default to undefined]
**cost_micros** | **number** |  | [default to undefined]
**cost_currency** | **string** |  | [default to undefined]
**attributed_conversions** | **number** |  | [default to undefined]
**attributed_value_micros** | **number** |  | [default to undefined]
**value_currency** | **string** |  | [default to undefined]
**cac_micros** | **number** |  | [default to undefined]
**cpa_micros** | **number** |  | [default to undefined]
**roas** | **number** |  | [default to undefined]
**match_state** | **string** |  | [default to undefined]
**currency_diagnostic** | **string** |  | [default to undefined]
**unpriced_value_currencies** | **Array&lt;string | null&gt;** |  | [default to undefined]

## Example

```typescript
import { AmICitedCampaignPerformanceRowResponse } from 'flowhunt';

const instance: AmICitedCampaignPerformanceRowResponse = {
    platform,
    campaign_id,
    campaign_name,
    channel,
    cost_micros,
    cost_currency,
    attributed_conversions,
    attributed_value_micros,
    value_currency,
    cac_micros,
    cpa_micros,
    roas,
    match_state,
    currency_diagnostic,
    unpriced_value_currencies,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
