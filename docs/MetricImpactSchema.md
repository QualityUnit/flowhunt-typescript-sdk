# MetricImpactSchema

One metric\'s complete, honest answer within a multi-metric response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric** | [**ImpactMetricSchema**](ImpactMetricSchema.md) |  | [default to undefined]
**status** | [**ImpactStatus**](ImpactStatus.md) |  | [default to undefined]
**reason** | [**ImpactReason**](ImpactReason.md) |  | [default to undefined]
**available_through** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**baseline** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | [default to undefined]
**lead_up** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | [default to undefined]
**after** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | [default to undefined]
**lead_vs_baseline_pct** | **number** |  | [default to undefined]
**lead_vs_baseline_abs** | **number** |  | [default to undefined]
**lead_percent_reason** | [**ImpactReason**](ImpactReason.md) |  | [default to undefined]
**after_vs_baseline_pct** | **number** |  | [default to undefined]
**after_vs_baseline_abs** | **number** |  | [default to undefined]
**after_percent_reason** | [**ImpactReason**](ImpactReason.md) |  | [default to undefined]
**daily** | [**Array&lt;ImpactDailyPointSchema&gt;**](ImpactDailyPointSchema.md) |  | [default to undefined]
**yoy** | [**YoyMeasurementSchema**](YoyMeasurementSchema.md) |  | [default to undefined]

## Example

```typescript
import { MetricImpactSchema } from 'flowhunt';

const instance: MetricImpactSchema = {
    metric,
    status,
    reason,
    available_through,
    currency_code,
    baseline,
    lead_up,
    after,
    lead_vs_baseline_pct,
    lead_vs_baseline_abs,
    lead_percent_reason,
    after_vs_baseline_pct,
    after_vs_baseline_abs,
    after_percent_reason,
    daily,
    yoy,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
