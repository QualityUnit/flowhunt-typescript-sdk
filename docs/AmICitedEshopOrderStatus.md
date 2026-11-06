# AmICitedEshopOrderStatus

One raw status: what it means, and how much of the window it explains.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_status_raw** | **string** |  | [default to undefined]
**classification** | **string** | realized, cancelled, not_realized (mapped and uncancelled, but the payment/state matrix still counts no revenue -- a rejected payment is the case that named this), mixed (this status earns on some orders and not others, because realization also depends on the payment kind), or unclassified when the operator has not mapped this status yet. Never realized by default. | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**realized_orders** | **number** |  | [default to undefined]
**realized_revenue_micros** | **number** |  | [default to undefined]
**orders_share** | **number** |  | [default to undefined]
**revenue_share** | **number** |  | [default to undefined]
**average_age_days** | **number** |  | [optional] [default to undefined]
**is_open** | **boolean** | Whether orders in this status are still waiting on the shop: uncancelled and pending or paid. Fulfilled, completed, cancelled and unmapped statuses are not open. | [default to undefined]
**stuck_orders** | **number** | Orders placed in the window more than &#x60;stuck_after_days&#x60; days before its end and still in this open status. Always 0 on a status that is not open, and on a window shorter than the threshold. An order placed before the window starts is not counted. | [default to undefined]
**stuck_revenue_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopOrderStatus } from 'flowhunt';

const instance: AmICitedEshopOrderStatus = {
    order_status_raw,
    classification,
    orders,
    revenue_net_micros,
    realized_orders,
    realized_revenue_micros,
    orders_share,
    revenue_share,
    average_age_days,
    is_open,
    stuck_orders,
    stuck_revenue_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
