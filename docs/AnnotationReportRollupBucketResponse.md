# AnnotationReportRollupBucketResponse

Represent one dimension bucket and its locally correct denominator.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**met** | **number** |  | [default to undefined]
**missed** | **number** |  | [default to undefined]
**inconclusive** | **number** |  | [default to undefined]
**due** | **number** |  | [default to undefined]
**pending** | **number** |  | [default to undefined]
**manually_overridden** | **number** |  | [default to undefined]
**key** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**resolved_denominator** | **number** |  | [default to undefined]
**success_rate** | **number** |  | [default to undefined]

## Example

```typescript
import { AnnotationReportRollupBucketResponse } from 'flowhunt';

const instance: AnnotationReportRollupBucketResponse = {
    met,
    missed,
    inconclusive,
    due,
    pending,
    manually_overridden,
    key,
    label,
    resolved_denominator,
    success_rate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
