# AmICitedEshopCohortCell

One cohort, one month after acquisition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **string** |  | [default to undefined]
**months_since** | **number** |  | [default to undefined]
**cohort_customers** | **number** |  | [default to undefined]
**active_customers** | **number** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**cumulative_revenue_micros** | **number** |  | [default to undefined]
**cumulative_cm2_micros** | **number** |  | [default to undefined]
**cohort_age_days** | **number** |  | [default to undefined]
**retention** | **number** |  | [default to undefined]
**revenue_per_customer_micros** | **number** |  | [default to undefined]
**is_mature** | **boolean** | Whether the cohort is old enough for its curve to have settled. | [default to undefined]

## Example

```typescript
import { AmICitedEshopCohortCell } from 'flowhunt';

const instance: AmICitedEshopCohortCell = {
    cohort_month,
    months_since,
    cohort_customers,
    active_customers,
    orders,
    revenue_net_micros,
    cumulative_revenue_micros,
    cumulative_cm2_micros,
    cohort_age_days,
    retention,
    revenue_per_customer_micros,
    is_mature,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
