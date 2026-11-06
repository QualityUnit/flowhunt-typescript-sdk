# AmICitedEshopLtvProjection

The cautious twelve-month estimate, or what it still needs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**horizon_months** | **number** |  | [default to undefined]
**is_available** | **boolean** |  | [default to undefined]
**low_micros** | **number** |  | [default to undefined]
**point_micros** | **number** |  | [default to undefined]
**high_micros** | **number** |  | [default to undefined]
**eligible_cohorts** | **number** | Cohorts with at least required_months complete months. | [default to undefined]
**eligible_customers** | **number** |  | [default to undefined]
**developed_months** | **number** | The most complete months any cohort has; months past it are assumed to add nothing. | [default to undefined]
**required_cohorts** | **number** |  | [default to undefined]
**required_months** | **number** |  | [default to undefined]
**required_customers** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopLtvProjection } from 'flowhunt';

const instance: AmICitedEshopLtvProjection = {
    horizon_months,
    is_available,
    low_micros,
    point_micros,
    high_micros,
    eligible_cohorts,
    eligible_customers,
    developed_months,
    required_cohorts,
    required_months,
    required_customers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
