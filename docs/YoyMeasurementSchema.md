# YoyMeasurementSchema

Last year\'s same comparison, for the two \"vs last year\" deltas.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**YoyStatus**](YoyStatus.md) |  | [default to undefined]
**prior_occurrence_date** | **string** |  | [default to undefined]
**baseline** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | [default to undefined]
**lead_up** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | [default to undefined]
**after** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | [default to undefined]
**lead_vs_last_year_pct** | **number** |  | [default to undefined]
**after_vs_last_year_pct** | **number** |  | [default to undefined]
**lead_prior_lift_pct** | **number** |  | [default to undefined]
**after_prior_lift_pct** | **number** |  | [default to undefined]
**daily** | [**Array&lt;ImpactDailyPointSchema&gt;**](ImpactDailyPointSchema.md) |  | [default to undefined]

## Example

```typescript
import { YoyMeasurementSchema } from 'flowhunt';

const instance: YoyMeasurementSchema = {
    status,
    prior_occurrence_date,
    baseline,
    lead_up,
    after,
    lead_vs_last_year_pct,
    after_vs_last_year_pct,
    lead_prior_lift_pct,
    after_prior_lift_pct,
    daily,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
