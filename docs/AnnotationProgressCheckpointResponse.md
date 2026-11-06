# AnnotationProgressCheckpointResponse

One checkpoint on an expectation\'s timeline, measured or not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkpoint_id** | **string** |  | [default to undefined]
**evaluate_on** | **string** |  | [default to undefined]
**horizon_days** | **number** |  | [optional] [default to undefined]
**status** | [**CheckpointStatus**](CheckpointStatus.md) |  | [default to undefined]
**final_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | [optional] [default to undefined]
**is_measured_here** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AnnotationProgressCheckpointResponse } from 'flowhunt';

const instance: AnnotationProgressCheckpointResponse = {
    checkpoint_id,
    evaluate_on,
    horizon_days,
    status,
    final_verdict,
    is_measured_here,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
