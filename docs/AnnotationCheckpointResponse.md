# AnnotationCheckpointResponse

A scheduled checkpoint with its latest live evaluation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkpoint_id** | **string** |  | [default to undefined]
**expectation_id** | **string** |  | [default to undefined]
**horizon_days** | **number** |  | [optional] [default to undefined]
**evaluate_on** | **string** |  | [default to undefined]
**status** | [**CheckpointStatus**](CheckpointStatus.md) |  | [default to undefined]
**final_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | [optional] [default to undefined]
**resolved_by_user_id** | **string** |  | [optional] [default to undefined]
**resolved_reason** | **string** |  | [optional] [default to undefined]
**resolved_at** | **string** |  | [optional] [default to undefined]
**resolved_evaluation_id** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**latest_evaluation** | [**AnnotationEvaluationResponse**](AnnotationEvaluationResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationCheckpointResponse } from 'flowhunt';

const instance: AnnotationCheckpointResponse = {
    checkpoint_id,
    expectation_id,
    horizon_days,
    evaluate_on,
    status,
    final_verdict,
    resolved_by_user_id,
    resolved_reason,
    resolved_at,
    resolved_evaluation_id,
    created_at,
    updated_at,
    latest_evaluation,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
