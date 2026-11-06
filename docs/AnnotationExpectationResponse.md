# AnnotationExpectationResponse

A persisted expectation and all of its checkpoints.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | **string** |  | [default to undefined]
**metric_key** | **string** |  | [default to undefined]
**channel** | [**AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  | [default to undefined]
**operator** | [**ExpectationOperator**](ExpectationOperator.md) |  | [default to undefined]
**target_type** | [**ExpectationTargetType**](ExpectationTargetType.md) |  | [default to undefined]
**target_value** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**dimensions** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**baseline_days** | **number** |  | [default to undefined]
**detrend** | [**DetrendReference**](DetrendReference.md) |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**checkpoints** | [**Array&lt;AnnotationCheckpointResponse&gt;**](AnnotationCheckpointResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationExpectationResponse } from 'flowhunt';

const instance: AnnotationExpectationResponse = {
    expectation_id,
    metric_key,
    channel,
    operator,
    target_type,
    target_value,
    currency_code,
    dimensions,
    baseline_days,
    detrend,
    created_at,
    updated_at,
    checkpoints,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
