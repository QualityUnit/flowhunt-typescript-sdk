# AnnotationSparklineItemResponse

Measured metric trend and pace verdict for one annotation row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **string** |  | [default to undefined]
**metric_key** | **string** |  | [default to undefined]
**metric_label** | **string** |  | [default to undefined]
**verdict** | **string** |  | [default to undefined]
**daily_series** | [**Array&lt;AnnotationSparklineDailyPointResponse&gt;**](AnnotationSparklineDailyPointResponse.md) |  | [default to undefined]

## Example

```typescript
import { AnnotationSparklineItemResponse } from 'flowhunt';

const instance: AnnotationSparklineItemResponse = {
    annotation_id,
    metric_key,
    metric_label,
    verdict,
    daily_series,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
