# AnnotationExpectationUpsertRequest

A metric expectation and the checkpoints that evaluate it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | [**ExpectationId**](ExpectationId.md) |  | [optional] [default to undefined]
**metric_key** | **string** |  | [default to undefined]
**channel** | [**MetricChannelInput**](MetricChannelInput.md) |  | [default to undefined]
**operator** | [**ExpectationOperator**](ExpectationOperator.md) |  | [default to undefined]
**target_type** | [**ExpectationTargetType**](ExpectationTargetType.md) |  | [default to undefined]
**target_value** | **number** |  | [default to undefined]
**currency_code** | [**CurrencyCode**](CurrencyCode.md) |  | [optional] [default to undefined]
**dimensions** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**baseline_days** | **number** |  | [default to undefined]
**detrend** | [**DetrendReference**](DetrendReference.md) |  | [optional] [default to undefined]
**checkpoints** | [**Array&lt;AnnotationCheckpointUpsertRequest&gt;**](AnnotationCheckpointUpsertRequest.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationExpectationUpsertRequest } from 'flowhunt';

const instance: AnnotationExpectationUpsertRequest = {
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
    checkpoints,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
