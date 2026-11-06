# ImportantEventImpactResponse

The complete, honest event-impact answer, one entry per requested metric.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event** | [**ImportantEventSchema**](ImportantEventSchema.md) |  | [default to undefined]
**requested_country_code** | **string** |  | [default to undefined]
**effective_country_code** | **string** |  | [default to undefined]
**geography** | [**ImpactGeography**](ImpactGeography.md) |  | [default to undefined]
**lead_days** | **number** |  | [default to undefined]
**after_days** | **number** |  | [default to undefined]
**metrics** | [**Array&lt;MetricImpactSchema&gt;**](MetricImpactSchema.md) |  | [default to undefined]
**confounders** | [**Array&lt;ImportantEventSchema&gt;**](ImportantEventSchema.md) |  | [default to undefined]
**method** | **string** |  | [default to undefined]

## Example

```typescript
import { ImportantEventImpactResponse } from 'flowhunt';

const instance: ImportantEventImpactResponse = {
    event,
    requested_country_code,
    effective_country_code,
    geography,
    lead_days,
    after_days,
    metrics,
    confounders,
    method,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
