# AnnotationBulkResponse

Affected count and explicit partial failures for a bulk mutation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affected_count** | **number** |  | [default to undefined]
**skipped_count** | **number** |  | [default to undefined]
**skipped** | [**Array&lt;AnnotationBulkSkippedResponse&gt;**](AnnotationBulkSkippedResponse.md) |  | [default to undefined]

## Example

```typescript
import { AnnotationBulkResponse } from 'flowhunt';

const instance: AnnotationBulkResponse = {
    affected_count,
    skipped_count,
    skipped,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
