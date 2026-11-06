# AmICitedEshopLifecycleSummary

Platform-neutral order milestone coverage, counts, and timings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**AmICitedEshopFactCoverage**](AmICitedEshopFactCoverage.md) |  | [default to undefined]
**paid_events** | **number** |  | [default to undefined]
**invoiced_events** | **number** |  | [default to undefined]
**fulfilled_events** | **number** |  | [default to undefined]
**shipped_events** | **number** |  | [default to undefined]
**delivered_events** | **number** |  | [default to undefined]
**cancelled_events** | **number** |  | [default to undefined]
**refunded_events** | **number** |  | [default to undefined]
**returned_events** | **number** |  | [default to undefined]
**paid_to_ship_median_seconds** | **number** |  | [default to undefined]
**paid_to_ship_p90_seconds** | **number** |  | [default to undefined]
**order_to_fulfill_median_seconds** | **number** |  | [default to undefined]
**order_to_fulfill_p90_seconds** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopLifecycleSummary } from 'flowhunt';

const instance: AmICitedEshopLifecycleSummary = {
    coverage,
    paid_events,
    invoiced_events,
    fulfilled_events,
    shipped_events,
    delivered_events,
    cancelled_events,
    refunded_events,
    returned_events,
    paid_to_ship_median_seconds,
    paid_to_ship_p90_seconds,
    order_to_fulfill_median_seconds,
    order_to_fulfill_p90_seconds,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
