# AnnotationMetricResponse

A selectable metric filtered for the domain and requested scope.  Serialized as ``metric_key`` to match the outcome ledger and the expectation builder, which both identify a metric by that name; the registry\'s own dataclass calls the attribute ``key``, hence the validation alias.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_key** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**unit** | [**AppDomainAmicitedAnnotationsEnumsMetricUnit**](AppDomainAmicitedAnnotationsEnumsMetricUnit.md) |  | [default to undefined]
**channel** | [**AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  | [default to undefined]
**scope_support** | [**ScopeSupport**](ScopeSupport.md) |  | [default to undefined]
**availability_delay_days** | **number** |  | [default to undefined]
**requires_currency** | **boolean** |  | [default to undefined]
**higher_is_better** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AnnotationMetricResponse } from 'flowhunt';

const instance: AnnotationMetricResponse = {
    metric_key,
    label,
    unit,
    channel,
    scope_support,
    availability_delay_days,
    requires_currency,
    higher_is_better,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
