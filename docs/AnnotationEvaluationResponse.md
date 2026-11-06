# AnnotationEvaluationResponse

The latest live automatic evaluation for a checkpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**evaluation_id** | **string** |  | [default to undefined]
**method_version** | **number** |  | [default to undefined]
**baseline_start** | **string** |  | [default to undefined]
**baseline_end** | **string** |  | [default to undefined]
**post_start** | **string** |  | [default to undefined]
**post_end** | **string** |  | [default to undefined]
**baseline_value** | **string** |  | [optional] [default to undefined]
**post_value** | **string** |  | [optional] [default to undefined]
**delta_absolute** | **string** |  | [optional] [default to undefined]
**delta_percent** | **string** |  | [optional] [default to undefined]
**reference_delta_percent** | **string** |  | [optional] [default to undefined]
**net_delta_percent** | **string** |  | [optional] [default to undefined]
**automatic_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | [default to undefined]
**inconclusive_reason** | [**InconclusiveReason**](InconclusiveReason.md) |  | [optional] [default to undefined]
**sample_size** | **number** |  | [optional] [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**superseded_by_evaluation_id** | **string** |  | [optional] [default to undefined]
**evaluated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AnnotationEvaluationResponse } from 'flowhunt';

const instance: AnnotationEvaluationResponse = {
    evaluation_id,
    method_version,
    baseline_start,
    baseline_end,
    post_start,
    post_end,
    baseline_value,
    post_value,
    delta_absolute,
    delta_percent,
    reference_delta_percent,
    net_delta_percent,
    automatic_verdict,
    inconclusive_reason,
    sample_size,
    currency_code,
    superseded_by_evaluation_id,
    evaluated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
