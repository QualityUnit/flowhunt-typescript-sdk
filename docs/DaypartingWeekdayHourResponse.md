# DaypartingWeekdayHourResponse

Carry one present weekday-hour cell and its effectiveness values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekday** | **number** |  | [default to undefined]
**hour_of_day** | **number** |  | [default to undefined]
**meta_spend_micros** | **number** |  | [default to undefined]
**realized_orders** | **number** |  | [default to undefined]
**realized_net_revenue_micros** | **number** |  | [default to undefined]
**cost_per_realized_order_micros** | **number** |  | [default to undefined]
**cost_per_realized_order_unavailable_reason** | **string** |  | [default to undefined]
**roas** | **number** |  | [default to undefined]
**roas_unavailable_reason** | **string** |  | [default to undefined]
**orders_per_thousand_impressions** | **number** |  | [default to undefined]
**orders_per_thousand_impressions_unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { DaypartingWeekdayHourResponse } from 'flowhunt';

const instance: DaypartingWeekdayHourResponse = {
    weekday,
    hour_of_day,
    meta_spend_micros,
    realized_orders,
    realized_net_revenue_micros,
    cost_per_realized_order_micros,
    cost_per_realized_order_unavailable_reason,
    roas,
    roas_unavailable_reason,
    orders_per_thousand_impressions,
    orders_per_thousand_impressions_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
