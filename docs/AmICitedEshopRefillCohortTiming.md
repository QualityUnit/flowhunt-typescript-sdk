# AmICitedEshopRefillCohortTiming

Refill timing and second-order value for the acquired cohort.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entry_customers** | **number** |  | [default to undefined]
**refill_by_window** | [**{ [key: string]: AmICitedEshopRefillWindow; }**](AmICitedEshopRefillWindow.md) |  | [default to undefined]
**average_days_to_second_order** | **number** |  | [default to undefined]
**second_order_value_micros** | **number** |  | [default to undefined]
**dominant_bucket** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopRefillCohortTiming } from 'flowhunt';

const instance: AmICitedEshopRefillCohortTiming = {
    entry_customers,
    refill_by_window,
    average_days_to_second_order,
    second_order_value_micros,
    dominant_bucket,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
