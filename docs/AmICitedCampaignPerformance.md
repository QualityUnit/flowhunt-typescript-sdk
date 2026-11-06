# AmICitedCampaignPerformance

One campaign\'s tracked measurements beside its labelled estimates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **string** |  | [default to undefined]
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**spend_micros** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**cpc_micros** | **number** |  | [default to undefined]
**cpm_micros** | **number** |  | [default to undefined]
**platform_conversions** | **number** | Conversions measured and reported by the ad platform. | [default to undefined]
**platform_conversion_value_micros** | **number** | Conversion value measured and reported by the ad platform. | [default to undefined]
**attributed_orders_est** | **number** | Estimated attributed orders; never substituted for platform conversions. | [default to undefined]
**attributed_revenue_est_micros** | **number** | Estimated attributed revenue; never substituted for tracked value. | [default to undefined]
**attribution_method** | **string** |  | [default to undefined]
**attribution_confidence** | **string** |  | [default to undefined]
**cost_per_attributed_order_micros** | **number** |  | [default to undefined]
**estimated_roas** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedCampaignPerformance } from 'flowhunt';

const instance: AmICitedCampaignPerformance = {
    ad_platform,
    campaign_id,
    campaign_name,
    spend_micros,
    impressions,
    clicks,
    ctr,
    cpc_micros,
    cpm_micros,
    platform_conversions,
    platform_conversion_value_micros,
    attributed_orders_est,
    attributed_revenue_est_micros,
    attribution_method,
    attribution_confidence,
    cost_per_attributed_order_micros,
    estimated_roas,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
