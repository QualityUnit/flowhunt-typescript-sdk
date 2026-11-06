# AmICitedEshopLtvLifespan

One cohort: how long its customers stayed, and how many are gone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **string** |  | [default to undefined]
**customers** | **number** |  | [default to undefined]
**churned** | **number** | Customers the segment mart calls lost, which each shop\&#39;s own median gap between orders defines. A fixed 90 days would call a mattress shop\&#39;s healthy customers churned. | [default to undefined]
**lifespan_days** | **number** |  | [default to undefined]
**recency_days** | **number** |  | [default to undefined]
**churn_rate** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopLtvLifespan } from 'flowhunt';

const instance: AmICitedEshopLtvLifespan = {
    cohort_month,
    customers,
    churned,
    lifespan_days,
    recency_days,
    churn_rate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
