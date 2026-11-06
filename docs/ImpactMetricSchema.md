# ImpactMetricSchema

The metric this measurement is for -- enough to label a select option.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_key** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**unit** | [**AppDomainAmicitedAnnotationMetricsRegistryMetricUnit**](AppDomainAmicitedAnnotationMetricsRegistryMetricUnit.md) |  | [default to undefined]
**channel** | [**AppDomainAmicitedAnnotationMetricsRegistryMetricChannel**](AppDomainAmicitedAnnotationMetricsRegistryMetricChannel.md) |  | [default to undefined]

## Example

```typescript
import { ImpactMetricSchema } from 'flowhunt';

const instance: ImpactMetricSchema = {
    metric_key,
    label,
    unit,
    channel,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
