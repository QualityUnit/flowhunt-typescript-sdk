# DaypartingHourResponse

Compare one hour\'s Meta spend share with realized shop order share.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hour_of_day** | **number** |  | [default to undefined]
**meta_observed** | **boolean** |  | [default to undefined]
**meta_spend_micros** | **number** |  | [default to undefined]
**meta_impressions** | **number** |  | [default to undefined]
**meta_clicks** | **number** |  | [default to undefined]
**realized_orders** | **number** |  | [default to undefined]
**realized_net_revenue_micros** | **number** |  | [default to undefined]
**meta_spend_share** | **number** |  | [default to undefined]
**realized_order_share** | **number** |  | [default to undefined]
**share_gap** | **number** |  | [default to undefined]
**absolute_share_gap** | **number** |  | [default to undefined]
**cost_per_realized_order_micros** | **number** |  | [default to undefined]
**cost_per_realized_order_unavailable_reason** | **string** |  | [default to undefined]
**roas** | **number** |  | [default to undefined]
**roas_unavailable_reason** | **string** |  | [default to undefined]
**orders_per_thousand_impressions** | **number** |  | [default to undefined]
**orders_per_thousand_impressions_unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { DaypartingHourResponse } from 'flowhunt';

const instance: DaypartingHourResponse = {
    hour_of_day,
    meta_observed,
    meta_spend_micros,
    meta_impressions,
    meta_clicks,
    realized_orders,
    realized_net_revenue_micros,
    meta_spend_share,
    realized_order_share,
    share_gap,
    absolute_share_gap,
    cost_per_realized_order_micros,
    cost_per_realized_order_unavailable_reason,
    roas,
    roas_unavailable_reason,
    orders_per_thousand_impressions,
    orders_per_thousand_impressions_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
