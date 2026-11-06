# AmICitedEshopLtvCohort

One acquisition month, and what it has been worth so far.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **string** |  | [default to undefined]
**customers** | **number** |  | [default to undefined]
**age_days** | **number** |  | [default to undefined]
**months_observed** | **number** | How far along its own curve this cohort has travelled. A young cohort is not worth less; it has had less time. | [default to undefined]
**revenue_per_customer_micros** | **number** |  | [default to undefined]
**contribution_per_customer_micros** | **number** |  | [default to undefined]
**is_mature** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopLtvCohort } from 'flowhunt';

const instance: AmICitedEshopLtvCohort = {
    cohort_month,
    customers,
    age_days,
    months_observed,
    revenue_per_customer_micros,
    contribution_per_customer_micros,
    is_mature,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
