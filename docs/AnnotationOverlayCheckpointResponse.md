# AnnotationOverlayCheckpointResponse

One ordered checkpoint needed to draw the annotation timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**evaluate_on** | **string** |  | [default to undefined]
**status** | [**CheckpointStatus**](CheckpointStatus.md) |  | [default to undefined]
**final_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationOverlayCheckpointResponse } from 'flowhunt';

const instance: AnnotationOverlayCheckpointResponse = {
    evaluate_on,
    status,
    final_verdict,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
