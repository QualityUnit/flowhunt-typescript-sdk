# AmICitedChannelPerformance

One channel\'s measured delivery and separately named attribution estimates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **string** |  | [default to undefined]
**is_connected** | **boolean** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]
**spend_micros** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**tracked_conversions** | **number** |  | [default to undefined]
**attributed_orders_est** | **number** |  | [default to undefined]
**attributed_revenue_est_micros** | **number** |  | [default to undefined]
**cm2_contribution_est_micros** | **number** |  | [default to undefined]
**cm3_after_channel_spend_est_micros** | **number** |  | [default to undefined]
**attribution_method** | **string** |  | [default to undefined]
**attribution_confidence** | **string** |  | [default to undefined]
**contribution_unavailable_reason** | **string** |  | [default to undefined]
**organic_average_position** | **number** |  | [default to undefined]
**custom_channel_kind** | **string** |  | [optional] [default to undefined]
**ctr** | **number** |  | [default to undefined]
**roas** | **number** |  | [default to undefined]
**cpo_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedChannelPerformance } from 'flowhunt';

const instance: AmICitedChannelPerformance = {
    channel,
    is_connected,
    unavailable_reason,
    spend_micros,
    clicks,
    impressions,
    tracked_conversions,
    attributed_orders_est,
    attributed_revenue_est_micros,
    cm2_contribution_est_micros,
    cm3_after_channel_spend_est_micros,
    attribution_method,
    attribution_confidence,
    contribution_unavailable_reason,
    organic_average_position,
    custom_channel_kind,
    ctr,
    roas,
    cpo_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
