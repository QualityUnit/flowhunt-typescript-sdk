# AnnotationOverlayItemResponse

Thin chart overlay item; intentionally excludes nested history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **string** |  | [default to undefined]
**event_date** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**category** | [**AnnotationCategory**](AnnotationCategory.md) |  | [default to undefined]
**scope_type** | [**AnnotationScopeType**](AnnotationScopeType.md) |  | [default to undefined]
**scope_label** | **string** |  | [default to undefined]
**created_by_name** | **string** |  | [optional] [default to undefined]
**outcome** | [**AnnotationOutcome**](AnnotationOutcome.md) |  | [default to undefined]
**net_delta_percent** | **string** |  | [optional] [default to undefined]
**next_evaluate_on** | **string** |  | [optional] [default to undefined]
**checkpoint_count** | **number** |  | [default to undefined]
**checkpoints** | [**Array&lt;AnnotationOverlayCheckpointResponse&gt;**](AnnotationOverlayCheckpointResponse.md) |  | [default to undefined]

## Example

```typescript
import { AnnotationOverlayItemResponse } from 'flowhunt';

const instance: AnnotationOverlayItemResponse = {
    annotation_id,
    event_date,
    title,
    category,
    scope_type,
    scope_label,
    created_by_name,
    outcome,
    net_delta_percent,
    next_evaluate_on,
    checkpoint_count,
    checkpoints,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
